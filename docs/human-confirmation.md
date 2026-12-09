# Human confirmation: the agent proposes, the human confirms

The pattern that makes agent writes to a shared task board acceptable is
simple: **reads are free, writes are confirmed.**

## How it works

1. The agent reads freely — tasks, projects, activity — within its token scope.
2. Before every write, the agent states what it is about to do and waits:
   - **Start** — "Start TSK-214 and assign it to me?"
   - **Check off** — "Mark subtask 'Fix pagination in the exporter' as done?"
   - **Complete** — "All acceptance criteria are met. Mark TSK-214 done?"
3. The human confirms (or corrects) in the IDE, and only then does the MCP
   tool call execute.

## Why every write, not just the last one

- **Start** is a commitment of shared attention: the board now tells the whole
  team an agent is working this task. A wrong start creates a wrong signal.
- **Check-offs** are progress claims. Confirming them keeps the board truthful
  and catches an agent that is drifting from the brief early, not at the end.
- **Completion** closes the contract of the brief. It is the moment to check
  the acceptance criteria — before the state change, not after.

## What confirmation is not

- It is not a rubber stamp. If confirming becomes reflexive, narrow the
  agent's brief or its token scope instead of removing the gate.
- It is not needed for reads. Friction belongs on state changes only;
  an agent that must ask to *look* at the board will simply be bypassed.

## Audit trail

Each confirmed write is logged with the tool called, the timestamp, the task
reference, and the owner of the API token. Confirmation plus attribution is
what turns "the agent did something" into "a named human approved this exact
change, at this time, for this reason."
