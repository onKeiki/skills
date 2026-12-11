---
name: keiki-guardrails
description: Make a Keiki agent ask a person before risky actions such as refunds, cancellations or account changes, and cap what it can spend with a wallet. Use when someone asks to add approval before an action, require sign-off, stop the agent from doing something on its own, or give it a budget or spending limit.
---

# Approvals and spending limits

Two controls, both enforced by Keiki rather than by the prompt:

- **Approval** (`policy.approval: "ask"`): when the model calls the tool, Keiki stores the exact
  call and asks a person. The tool runs only after a yes, from the stored arguments, never
  from a new guess.
- **Wallet**: purchases go through a spending policy with per-purchase, daily and monthly caps,
  a merchant allowlist and an approval threshold. Each purchase is declined, held for a
  person, or authorized as a one-time card. The model never sees a card number.

A sentence in the system prompt ("always ask before refunding") is not a guardrail. Use
these instead.

## Setup

This skill uses the `keiki` MCP server. If the client has none, follow the connect step in
the `keiki-go-live` skill. Search for each operation's signature before calling it. Changing
a tool's policy, its MCP permissions or a wallet is marked destructive: show the change and
get an OK.

## 1. Find the risky tools

List what the agent can do, then pick every tool that moves money, deletes or changes records,
or contacts people on the agent's behalf: refunds, cancellations, plan changes, payouts,
deletes, outbound email.

- In this codebase: read the agent's tool definitions.
- On Keiki: deployment tools are the `tools` list in the code or request that calls
  `deploy_agent`; tools from a connected MCP server come from
  `keiki.agents.get_mcp_presets_tools({ id, presetId })`.

Ask the person once which of them need a human, with your recommendation.

## 2. Require approval

### A tool Keiki calls through a webhook (deployment tool)

Add a policy to the tool in the deployment. `tools` replaces the deployment's whole tool list,
so send every existing deployment tool, not just the changed one:

```js
async () => keiki.deploy_agent({
  external_ref: 'support-bot',
  agent: {},
  tools: [{
    name: 'issue_refund',
    description: 'Refund an order to the original payment method.',
    executionType: 'webhook',
    webhookUrl: 'https://app.example.com/tools/issue_refund',
    inputSchema: { type: 'object', properties: { order_id: { type: 'string' }, amount_cents: { type: 'integer' } }, required: ['order_id', 'amount_cents'] },
    policy: { approval: 'ask' },
  }],
})
```

With `approval: "ask"` the model must also send an `approval_reason`: one sentence shown to
the approver, removed before the tool runs. Add `approvalProof: 'verified'` when a reply in
words is not enough and the decision must be a Face ID card, a Slack button or the dashboard.

When the approved call arrives, the webhook body carries `context.approval`
(`{ actionId, decidedVia, decidedBy }`). `context.approval` only means something in a signed
body: Keiki signs tool webhooks (`X-Keiki-Timestamp`, `X-Keiki-Signature`) only when the agent
has an [identity webhook](https://onkeiki.com/docs/identity), whose secret signs them. Configure
one, then make the endpoint verify the signature and refuse any call that is unsigned or has no
`context.approval`, so nothing else can call the URL and run the refund.

### A tool from a connected MCP server

The call replaces the preset's whole policy: its default and every per-tool choice. Read the
current one first and send it back with only the risky tools changed, so no `ask` or `deny`
already set is lost:

```js
async () => {
  const { defaultPermission, storedPermissions } = await keiki.agents.get_mcp_presets_tools({ id: agentId, presetId })
  return keiki.agents.put_mcp_presets_tool_permissions({
    id: agentId, presetId,
    body: { defaultPermission, toolPermissions: { ...storedPermissions, create_refund: 'ask' } },
  })
}
```

### A tool that lives in this codebase (external harness)

Keiki can only gate a call it dispatches. Move the action behind a webhook route in the app,
register it as a deployment tool with `policy: { approval: 'ask' }` as above, and remove the
local version from the model's tool list. The agent then reaches it through Keiki's MCP tools
for the turn (`tools()` in `@onkeiki/ai-sdk`), and the route checks `context.approval`.

## 3. Cap spending

Set the policy. Amounts are in cents; only the fields sent change, and the wallet is created
if needed:

```js
async () => keiki.agents.put_wallet({
  id: agentId,
  body: {
    perPurchaseLimitCents: 5000,
    dailyLimitCents: 20000,
    monthlyLimitCents: 100000,
    approvalThresholdCents: 2500,   // at or above this, a person decides; 0 means every purchase
    allowedMerchants: ['Amazon'],   // empty allows any merchant
  },
})
```

The daily cap cannot exceed the monthly cap. `status: 'paused'` stops all spending at once.

Connecting the payment account is done by the account holder on the agent's **Wallet** page in
the dashboard; it cannot be done from here. Check `keiki.agents.get_wallet({ id })` and tell
the person if it still needs connecting.

## 4. Prove it

Do not stop at "configured". Trigger each control and read the result.

Approval: ask for the action as a contact would.

```js
async () => {
  const reply = await keiki.talk_to_agent({ agent: 'Support bot', message: 'Please refund order 1042', fresh: true })
  const summary = await keiki.traces.get_summary({ traceId: reply.traceId })
  return { reply, summary }
}
```

`talk_to_agent` is a test conversation with nobody to ask, so a gated tool comes back
`approval_unavailable` and does not run. Pass when the turn shows the model called the tool,
it returned `approval_unavailable` and its webhook was not called. On a real channel the same
call becomes a `pending` action (`keiki.agents.get_actions({ id: agentId, query: { status: 'pending' } })`)
that a person approves or declines; tell the person to send one test message from their phone
to see it.

Wallet: with a connected wallet, ask for a purchase above the per-purchase cap. Pass when the
agent's `wallet_authorize_purchase` call returned `declined` and nothing was bought. Read the
turn with `keiki.traces.get_summary` to see the tool result. Ask for a purchase between the
approval threshold and the cap, and check it comes back `pending_approval`.

## Report

List each risky tool and what now happens when it is called, the wallet's caps, and anything
left for the person: connecting the payment account, or deciding the test action.
