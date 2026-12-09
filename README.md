# Agent-First Task Management

**Patterns for letting coding agents work a task board safely.**

Coding agents (Claude Code, GitHub Copilot, Codex) are becoming first-class users of task managers: they read tasks, start them, check off subtasks, and mark them done. This repository collects the patterns that make that delegation safe and observable — no product required, just principles, a minimal task schema, and ready-to-adapt examples.

> Article: forthcoming on Medium — a field-notes write-up of these patterns.

## The problem

Task boards were designed for humans: drag-and-drop columns, ambiguous statuses, free-text tickets that assume shared context. An agent cannot click, cannot guess what "see with Sophie about the export bug" means, and — left unchecked — can silently write to shared state with an over-privileged token and no trace of who authorized what.

Letting agents work a board without redesigning the trust model produces three failures:

1. **Invisible work** — nobody can tell what the agent is doing right now, or what it already changed.
2. **Anonymous writes** — state changes cannot be attributed to anyone accountable.
3. **Unbounded access** — one leaked or misused token can read and write far beyond the task at hand.

## The 5 principles

### 1. MCP as the interface

The agent's interface to the board is a protocol, not a UI. An MCP (Model Context Protocol) server exposes a small set of tools — read a task, start it, check a subtask, complete it — that the agent calls from its IDE. Same board, same rules, for humans and agents.

### 2. Least-privilege tokens

An agent token gets the minimum scope it needs, and nothing more:

- `projects:read`
- `tasks:read`
- `tasks:write`

No admin, no delete, no access to other workspaces. Scopes are **re-verified server-side on every call**, not just at connection time. The token is never written in plain text into a committed config file: it is read from an environment variable backed by the OS keychain, or from the IDE's masked secret field. See the [token security checklist](#token-security-checklist) and the [example configs](examples/mcp-config/).

### 3. Attribution

Every agent write is attributed to the owner of the API token. When a task changes state "via MCP", the board says so — and says whose agent did it, and when. Auditability replaces anonymity, and every mistake has a complete trail: who launched the agent, with what brief, and what it did between start and completion.

### 4. Human confirmation before writes

The agent proposes; the human disposes. Before each write — starting a task, checking a subtask, marking a task done — the agent asks for confirmation. Autonomy ends exactly where modification of shared state begins. See [docs/human-confirmation.md](docs/human-confirmation.md).

### 5. Stable task references

Tasks carry stable, citable references (e.g. `TSK-214`, `APP-42`) that show up everywhere work happens:

- in code: `TODO(TSK-214)` surfaced by the IDE,
- in branch names: `feat/TSK-214-export-csv`,
- in prefilled commit messages.

The board and the codebase point at each other, and both humans and agents navigate between them without friction.

## A deliberately simple model

Agents fail on ambiguity, so the task model stays minimal: **three statuses, three priorities**, one due date, one assignee, subtasks. Nothing else is required.

```json
{
  "id": "TSK-214",
  "title": "Fix truncated CSV export",
  "status": "in_progress",
  "priority": "high",
  "due": "2026-12-18",
  "assignee": "aurel",
  "subtasks": [
    { "title": "Reproduce with the demo dataset", "done": true },
    { "title": "Fix pagination in the exporter", "done": false },
    { "title": "Add a regression test above 10,000 rows", "done": false }
  ]
}
```

Full schema: [examples/task-schema.json](examples/task-schema.json).

## Handing a task to an agent

Delegation starts from a **task brief** copied from the task card into the IDE: context, objective, verifiable acceptance criteria, and explicit limits (what the agent must not touch, and when it must stop and report). Template: [examples/task-brief.md](examples/task-brief.md).

Visibility completes the loop on the board itself: an agent badge on the task being worked, an activity feed of agent calls (tool, timestamp), a status line ("agent is working on TSK-214"), and notifications that name the channel ("via MCP").

## Token security checklist

- [ ] Token scope is minimal: `projects:read`, `tasks:read`, `tasks:write` — no admin, no delete.
- [ ] Scopes are re-verified by the server on **every** call.
- [ ] Token is stored in the OS keychain / secret manager, exposed to the agent only via an environment variable (e.g. `TASKBOARD_API_TOKEN`).
- [ ] Config files reference the variable; they never contain the token value.
- [ ] Config files with real values are git-ignored; only sanitized examples are committed.
- [ ] Every write made with the token is logged and attributed to the token's owner.
- [ ] Tokens are rotated regularly and revoked immediately when a machine or teammate leaves.

## Repository layout

```
examples/
  mcp-config/        Sanitized MCP client configs (Claude Code, Codex, Copilot)
  task-brief.md      Template brief for handing a task to an agent
  task-schema.json   Minimal JSON schema for a task
docs/
  human-confirmation.md   The "agent proposes, human confirms" pattern
```

## License

MIT — see [LICENSE](LICENSE).
