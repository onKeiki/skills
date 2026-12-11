# Keiki skills

Agent Skills that let Claude Code, Codex, opencode and other coding agents put an agent on
iMessage, WhatsApp and Slack with [Keiki](https://onkeiki.com), test it against real
conversations, and put approvals and spending limits in front of what it does.

```sh
npx skills add onKeiki/skills
```

Then ask your coding agent:

| Ask | Skill | What it does |
| --- | --- | --- |
| "Make my agent reachable on iMessage, WhatsApp and Slack" | [`keiki-go-live`](skills/keiki-go-live/SKILL.md) | Finds the agent in your codebase (AI SDK, Flue, Eve, or any other loop), connects it to Keiki as an external harness, or builds one on Keiki. Tests it, connects the channels, and reports the number to text. |
| "Test my agent against real conversations" | [`keiki-test-agent`](skills/keiki-test-agent/SKILL.md) | Builds an eval suite from the agent's production conversations, runs it, turns on Replay capture, and replays real turns under a proposed prompt before it ships. |
| "Add approval before my agent issues refunds" / "Give it a spending limit" | [`keiki-guardrails`](skills/keiki-guardrails/SKILL.md) | Puts `approval: "ask"` on risky tools, sets wallet caps, then triggers both to prove a refund waits for a person and an over-limit purchase is declined. |

## Requirements

- A Keiki account. [Sign up](https://onkeiki.com/signup).
- The Keiki MCP server in your coding agent. The skills add it if it is missing:
  - Claude Code: `claude mcp add --transport http keiki https://onkeiki.com/mcp`
  - Codex: `codex mcp add keiki --url https://onkeiki.com/mcp`
  - opencode: add `{ "mcp": { "keiki": { "type": "remote", "url": "https://onkeiki.com/mcp" } } }` to `opencode.json`, then run `opencode mcp auth keiki`
- A paid plan for channels, eval runs and Replay runs. Agents can be built and tested without one.

The skills ask before anything that spends money or reaches real people, and never ask for a
token in chat.

## Install one skill, or for one agent

```sh
npx skills add onKeiki/skills --skill keiki-go-live
npx skills add onKeiki/skills --agent claude-code codex opencode
```

## Contributing

This repository is a mirror. The skills are maintained with the Keiki platform, so they change
in the same review as the API they describe. Open an issue here for a bug or a request.

## License

MIT
