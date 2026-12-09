# Task brief template — handing a task to a coding agent

Copy this brief from the task card into your IDE, fill in every section, and
give it to the agent. A brief the agent can execute without guessing has four
parts: context, objective, acceptance criteria, and limits.

---

# Task TSK-000 — <short, unambiguous title>

## Context

<What is broken or needed, and how to observe it. Point to the exact module,
screen, or dataset. State how the problem reproduces.>

## Objective

<The outcome, in one or two sentences. Describe the end state, not the steps.>

## Acceptance criteria

- [ ] <Verifiable criterion 1 — a test, a measurement, an observable behaviour>
- [ ] <Verifiable criterion 2>
- [ ] Existing tests for the touched module still pass
- [ ] A regression test covers the fixed case

## Limits — what the agent must NOT touch

- Do not modify <module / file / format> — <why: consumed by a partner, frozen, out of scope>.
- Do not change <public API / column format / behaviour> without asking.
- If the root cause appears to be in <dependency / another team's code>,
  STOP and report instead of working around it.
- Ask for confirmation before every write to the task board
  (start, check off a subtask, mark done).

## Working agreement

- Reference this task as TSK-000 in branch names (`feat/TSK-000-...`),
  code comments (`TODO(TSK-000)`), and the commit message.
- Report progress by checking off subtasks as they are completed —
  after human confirmation, never silently.
