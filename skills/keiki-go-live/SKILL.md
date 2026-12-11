---
name: keiki-go-live
description: Put an agent on iMessage, WhatsApp, Slack, Telegram or email through Keiki, from an agent already in this codebase or a new one built on Keiki. Use when someone asks to make their agent reachable by text, give it a phone number, or connect it to a messaging channel.
---

# Put an agent on iMessage, WhatsApp and Slack

The goal is a live agent the person can text. Finish the whole flow from one prompt, and
stop only for what needs the person: signing in, paying, or creating a channel credential.

Keiki runs the line, the conversation and the delivery. The agent's model loop either runs
on Keiki (a hosted agent) or stays in this codebase (an external harness: Keiki sends each
turn to the app, and the app's reply goes back out on the channel).

## Rules

- Ask before anything that spends money or reaches real people: an `imessage` channel buys a
  line, and a production channel puts the agent in front of real contacts.
- Never ask for an API key, bot token or secret in chat, and never put one in a Code Mode
  program. Credentials go through OAuth, the Keiki dashboard, or an environment variable the
  person sets and your shell reads.
- Never commit a secret. Env files you write go in `.gitignore`.

## 1. Connect to Keiki

Use the `keiki` MCP server if this client already has one. Otherwise add it; the client opens
a browser for the person to sign in:

- Claude Code: `claude mcp add --transport http keiki https://onkeiki.com/mcp`
- Codex: `codex mcp add keiki --url https://onkeiki.com/mcp`
- opencode: add `{ "mcp": { "keiki": { "type": "remote", "url": "https://onkeiki.com/mcp" } } }` to `opencode.json`, then `opencode mcp auth keiki`

The server has two tools. `search` returns an operation's exact TypeScript signature;
`execute` runs an async JavaScript function in which every operation is a call on `keiki`.
Search for a signature before calling anything you have not seen. Start with
`await keiki.current_context({})` to confirm the organization and that the role is owner or
admin. Operations marked destructive need the person's OK first.

If the person has no account, send them to https://onkeiki.com/signup and continue once they
are in. An organization without a plan can test agents, but channels return `402
plan_required` until a plan is added at https://onkeiki.com/settings?tab=billing.

## 2. Find the agent

Look for an agent in this repository before building one:

| Signal | Framework | Wire it with |
| --- | --- | --- |
| `ai` (AI SDK) in `package.json` | AI SDK | `@onkeiki/ai-sdk` |
| `@flue/*` | Flue | `@onkeiki/flue` |
| `eve` | Eve | `@onkeiki/eve` |
| `@openai/agents`, `@mastra/core`, `langchain`, `@anthropic-ai/sdk`, `openai`, or a Python agent | Any other loop | `@onkeiki/channels`, or inbox polling (step 3c) |

Read the agent's entry point: its system prompt, model, tools and where it answers today (a
route, a CLI, a test). Keep that behavior. You are adding a channel, not rewriting the agent.

If there is no agent, skip to step 4b.

## 3. Bring the existing agent

### 3a. Create the external-harness agent

Pick a stable `external_ref` (the repo or package name). Every later `deploy_agent` call with
the same ref updates the same agent.

```js
async () => keiki.deploy_agent({
  external_ref: 'support-bot',
  agent: { name: 'Support bot', harness: 'external', harness_config: { mode: 'inbox' } },
})
```

Use `mode: 'inbox'` while the app has no public URL. Switch to
`{ mode: 'push', dispatchUrl: 'https://…' }` once it is deployed (step 3d).

### 3b. Add the Keiki handler

The handler receives a turn, runs the existing model loop on it, and Keiki delivers the reply.
Signatures are verified against Keiki's public keys, so no secret is needed for push mode.

AI SDK, in a Hono or Node server:

```ts
import { createKeikiHandler } from '@onkeiki/ai-sdk'
import { streamText } from 'ai'

export const keikiTurn = createKeikiHandler({
  onTurn: async ({ instructions, messages, tools, prepareStep, abortSignal }) =>
    streamText({
      model,                                  // the agent's existing model
      instructions: `${systemPrompt}\n\n${instructions}`,
      messages,
      tools: { ...existingTools, ...(await tools()) },
      prepareStep,
      abortSignal,
    }),
})
// app.post('/keiki/turn', (c) => keikiTurn(c.req.raw))
```

Next.js: export it as `POST` from `app/api/keiki/route.ts` and pass `waitUntil` from
`@vercel/functions`. Workers: pass `waitUntil: (p) => ctx.waitUntil(p)`.

`npx @onkeiki/cli init` writes this file for AI SDK, Flue and Eve apps when the person can sign
in in a browser (`npx @onkeiki/cli login`); pass `--agent <id> --framework ai-sdk --yes`.

Any other framework, with `@onkeiki/channels`:

```ts
import { createTurnClient, keikiMessagesPrompt, verifyKeikiDispatch } from '@onkeiki/channels'

// turnKeys: {} accepts Keiki's platform signature, so the app holds no secret.
const request = await verifyKeikiDispatch({ rawBody, headers }, { turnKeys: {} })
if (request.kind === 'turn') {
  const turn = createTurnClient({ turnUrl: request.turn.keiki.turnUrl, turnToken: request.turnToken })
  const answer = await runExistingAgent(keikiMessagesPrompt(request.turn.messages))
  await turn.message(answer, { idempotencyKey: request.turn.turnId })
  await turn.complete({ status: 'completed' })
}
```

Answer the dispatch with `202` before the model runs, and always complete the turn, with
`{ status: 'failed', error }` when the agent throws.

### 3c. No public URL yet: poll the inbox

Inbox mode needs neither a URL nor a signing secret, only a key bound to the agent:
`keiki.keys.post({ body: { name: 'support-bot harness', agentId } })`. It is destructive and
returns the full key once. Write it straight into the app's env file as `KEIKI_API_KEY`
without printing it, or have the person create it under the agent's **Setup → Connect your
agent → Pull → Create key**. Then loop:

```
GET https://onkeiki.com/api/v1/harness/inbox/next?wait=25   Authorization: Bearer $KEIKI_API_KEY
→ { turn: null } | { turn: { messages, turnToken, keiki: { turnUrl } } }
POST {turnUrl}/messages  { text, idempotencyKey }            Authorization: Bearer <turnToken>
POST {turnUrl}/complete  { status: 'completed' }             Authorization: Bearer <turnToken>
```

The inbox returns Keiki messages, not AI SDK `ModelMessage[]`. If the existing agent
takes a text prompt, pass `keikiMessagesPrompt(turn.messages)` from `@onkeiki/channels`.
If it takes AI SDK messages, append
`{ role: 'user', content: keikiMessagesPrompt(turn.messages) }` to its existing history.
The `messages` passed to `onTurn` by `createKeikiHandler` in step 3b are already converted.

To push to a local server instead, run the tunnel with the same key:
`curl -fsSL https://onkeiki.com/api/v1/harness/tunnel.sh | KEIKI_API_KEY=… PORT=3000 TURN_PATH=/keiki/turn sh`.

### 3d. Deployed app

Point the agent at the deployed route:

```js
async () => keiki.agents.put_harness_connection({
  id: agentId,
  body: { mode: 'push', dispatchUrl: 'https://app.example.com/keiki/turn' },
})
```

## 4b. Build the agent on Keiki

With no agent in the codebase, call `keiki.list_agent_templates({})` and pick the closest, or
write a system prompt from what the person asked for:

```js
async () => keiki.deploy_agent({
  external_ref: 'front-desk',
  agent: { name: 'Front desk', system_prompt: '…' },   // or { template: '<id>', name }
})
```

If the response lists `deployment.missingSecrets`, tell the person which secrets to add in
the dashboard.

## 5. Test before going live

Send a real first message and two or three follow-ups that exercise its tools and limits:

```js
async () => keiki.talk_to_agent({ agent: 'Support bot', message: 'Hi, my order never arrived', fresh: true })
```

Nothing reaches a real line, but the agent's tools run for real. An external agent must be
running (push) or polling (inbox) to answer. Fix and test again until the replies are right.

## 6. Connect the channels

`keiki.list_channel_types({})` lists the fields each channel needs. Channels are additive:
send only the ones to add, with `agent: {}` to leave the agent unchanged.

- **iMessage**: `{ type: 'imessage' }`. Buys a line; confirm first.
- **WhatsApp**: the guided path needs no token in chat. `keiki.identities.post_whatsapp_kapso_start`
  returns a signup link for the person to open; then connect the number with
  `keiki.identities.post_whatsapp_kapso`. With their own Meta app, use the dashboard's Channels page.
- **Slack**: `keiki.identities.get_slack_manifest` returns a prefilled app-creation link. The
  person creates the app and adds its bot token and signing secret on the dashboard's Channels page.
- **Telegram**, **email**: `{ type: 'telegram' }` needs a bot token from the person; `{ type: 'agentmail', region, mode: 'create' }` creates an inbox.

When the person has put channel credentials in env vars, send them from the shell rather than
through the model, with an org API key in `KEIKI_API_KEY`:

```sh
curl -sS https://onkeiki.com/api/v1/developer/deployments -H "Authorization: Bearer $KEIKI_API_KEY" \
  -H 'Content-Type: application/json' -d "$(jq -n --arg t "$SLACK_BOT_TOKEN" --arg s "$SLACK_SIGNING_SECRET" \
  '{external_ref:"support-bot", agent:{}, channels:[{type:"slack", bot_token:$t, signing_secret:$s}]}')"
```

Each channel reports `connected`, `needs_payment`, `error` or `skipped`.

## 7. Verify and report

```js
async () => keiki.get_deployment({ externalRef: 'support-bot' })
```

Every channel asked for should be `connected`; an iMessage channel shows its `phoneNumber`.
Then tell the person, in a few lines:

- The agent's name and how to reach it: the number to text, the bot to message.
- Suggest they send the first message themselves.
- Anything still on them: a plan, a payment, a channel credential, deploying the app.
