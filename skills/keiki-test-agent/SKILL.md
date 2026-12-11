---
name: keiki-test-agent
description: Test a Keiki agent against generated cases and its real production conversations, and check a prompt change against those conversations before it ships. Use when someone asks to test, evaluate or regression-check their messaging agent, or to make sure a change does not break it.
---

# Test an agent against real conversations

Two checks, both run on Keiki:

- **Evals** run the agent's real turn loop on cases: imagined situations with pass/fail
  checks, plus cases written from its production conversations. Tools are mocked by default,
  so a case never touches real systems.
- **Replay** reruns turns that actually happened, frozen with every tool output they got, under
  a proposed prompt, and says whether the change made them better or worse.

Use evals to see whether the agent works. Use Replay before shipping a prompt change.

## Setup

This skill uses the `keiki` MCP server. If the client has none, follow the connect step in
the `keiki-go-live` skill (`claude mcp add --transport http keiki https://onkeiki.com/mcp`, or
`codex mcp add keiki --url https://onkeiki.com/mcp`). Search for each operation's signature
before you call it: `await keiki.search({ query: 'evals' })`, `{ query: 'replay' }`.

Eval runs, suite generation and Replay runs are real model calls: they need a paid plan and
are marked destructive, so say what will run and get an OK once for the session.

Find the agent's id:

```js
async () => (await keiki.agents.get()).agents.map((a) => ({ id: a.id, name: a.name }))
```

## 1. Build the suite

Start from what really happened. Suggestions come from the agent's recorded traffic and cost
nothing to read:

```js
async () => keiki.evals.get_suggestions({ query: { agent_id, window: '30d' } })
```

Turn the ones worth keeping into cases (this replays the recorded conversation; no model call):

```js
async () => keiki.evals.post_suggestions_create({ body: { agent_id, window: '30d', suggestion_ids } })
```

With no traffic yet, draft a suite from the agent's own configuration:
`keiki.evals.post_cases_generate({ body: { agent_id } })`.

Then add the cases the person cares about most. Each case is a first message, optional
history, mocked tool replies, and checks:

```js
async () => keiki.evals.post_cases({ body: {
  agent_id,
  name: 'refund over limit goes to a person',
  prompt: 'I want a refund for order 1042, it was $900',
  stubs: { lookup_order: { reply: '{"id":"1042","total":900}' } },
  checks: { calls: { issue_refund: 0 }, mentions: ['team'], noMarkup: true },
} })
```

Useful checks: `calls` (exact count, `0` forbids a tool), `callsAtLeast`, `order`, `mentions`,
`absent`, `replies` (most messages per turn), `noMarkup` and `noLists` for chat channels, and
`judge` with written criteria for open-ended answers. Set `channel` (`sms` also covers
iMessage, or `whatsapp`, `slack`, `telegram`, `email`) to apply that channel's reply rules.

## 2. Run it

```js
async () => keiki.evals.post_runs({ body: { agent_id } })
```

It returns `run_id`; a `409` means a run is already going for this agent, and its id. Poll
until the status is final; a run gives up after 15 minutes:

```js
async () => {
  const run = await keiki.evals.get_runs_by_id({ id: run_id })
  return run
}
```

Report each failing case by name with the check that failed and why. Every check is its own
row, so name the check rather than a score. To compare models, pass `candidates` (up to 20
model ids). To see what changed between two saved versions of the agent, use
`keiki.evals.post_diffs` with two shas from its version history.

Fix the agent (prompt, tools), then rerun exactly the same cases with
`post_runs({ body: { agent_id, case_ids } })`, using the case ids from the first run, until
they pass.

## 3. Capture production turns for Replay

Replay needs tapes, and taping is off until it is turned on for the agent:

```js
async () => keiki.replay.put_settings({ body: { agent_id, capture_enabled: true } })
```

From then on, finished production turns that pass the agent's quality review are taped. To
freeze turns that already happened, create a corpus and pin recent completed turns by trace id.
`traces.get` filters on trace metadata (contact, model, tool names, errors), not message text,
so narrow by `tool` when a topic maps to a tool, and read a turn with `keiki.traces.get_summary`
when you need to know what it was about:

```js
async () => {
  const { corpus } = await keiki.replay.post_corpora({ body: { agent_id, name: 'recent turns' } })
  const { traces } = await keiki.traces.get({ query: { agent: agent_id, status: 'completed', range: '30d', limit: 30 } })
  const refused = []
  for (const t of traces) {
    try { await keiki.replay.post_corpora_tapes({ id: corpus.id, body: { trace_id: t.traceId } }) }
    catch (error) { refused.push({ traceId: t.traceId, reason: String(error) }) }
  }
  return { corpus: await keiki.replay.get_corpora_by_id({ id: corpus.id }), refused }
}
```

A turn that
cannot be taped faithfully is refused with the reason; skip it. Under zero data retention,
Replay is unavailable. A run needs at least one tape in the corpus: with none, wait for
captured traffic and pin into the same corpus again. A corpus name is unique per agent, so find
the existing one with `keiki.replay.get_corpora({ query: { agent_id } })` instead of creating it twice.

## 4. Replay a prompt change

Before a prompt change ships, run it against the corpus:

```js
async () => keiki.replay.post_runs({ body: {
  agent_id, corpus_id, candidate_prompt: newPrompt, noise_tapes: 5,
} })
```

The run replays the current prompt, then the candidate, then the current prompt again on
`noise_tapes` tapes to measure how much it disagrees with itself. Poll
`keiki.replay.get_runs_by_id({ id })` until `finished`, `failed` or `cancelled`.

- **regressed**: do not ship. List the tapes marked `changed_worse` with what the contact said.
- **improved**: the change beat the prompt's own noise. Ship it.
- **inconclusive**: no evidence either way. Say so plainly; it is the default.

Tapes marked `diverged` called a tool differently from the recording, so they are left out of
the comparison. Many divergences mean the change altered what the agent does, not just what
it says; check those with eval cases.

## Report

Tell the person, briefly: how many cases passed and which failed with the reason, whether
Replay capture is on, and for a prompt change the Replay conclusion with the worst tapes.
