# Handoff

How an agent chooses an executor and preserves continuity across sessions, agents and stages of work.

## Routing
- Use the user's designated primary tool when one fits the task (preferences: user store).
- Otherwise, continue in the current agent when it has the required capability and access.
- Otherwise, suggest a capable executor and confirm before handing off.
- If routing remains unclear, stay with the current agent and ask; the user overrides anytime.

## When
Hand off when the user's designated primary tool fits the task and the current agent is not it, the user chooses another executor, or the current agent lacks required capability or access. Suggest and confirm first; never silently reroute or drop the task.

A handoff can also continue ordinary work with the same
executor in a fresh session, move between stages of work,
or preserve a stopping point for later.

Suggest one when a fresh context would materially help.
The user decides whether to transfer. For a pause, keep
the brief in the current conversation unless the user
chooses another destination.

For an active Longwork task, use its existing resume
mechanism.

## Mechanism
1. Compose the **brief** from the current work, tailored
   to what the next session needs to accomplish. For a
   pause without transfer, provide the brief and stop.
2. Confirm the executor and target workspace with the user.
3. Use the target runtime's configured resumable, planning-only handoff mechanism.
4. Return its explicit resume identifier or instruction to the user.

**Courier, not worker:** the handing-off agent transfers context and stops; the target executor does the task after the user resumes it.

## Brief format (the context payload — prevents context-loss)
Scale the brief to the task. Omit inapplicable fields.
Use the wrapper and handoff task only for an actual
transfer. Preserve the reasoning needed to resume without
repeating completed investigation. Exclude secrets and
material the destination cannot receive.

~~~
<wrapper: "Handed to <executor> in planning-only mode for <workspace> — orient, then STOP; the user resumes to do the work.">
# Handoff: <title>
## objective — goal and purpose of the next session in 1–2 sentences
## as of — date and time
## where we stopped — current state, why we stopped and the next concrete step
## context — relevant decisions, reasoning, options considered and rejected, and unresolved questions
## evidence — established findings and their sources, distinct from proposals and assumptions
## relevant files / paths — reference existing artifacts rather than duplicating them
## constraints — scope, approvals and their limits, planning-only = no changes, never print secret values
## definition of done
## brain context to load — agents/README.md, user/README.md when present, relevant governance and skills
## the handoff task — read the listed context, restate understanding, lay out the plan, then STOP
~~~

## Resume
Resume the explicitly identified session, never an ambiguous "most recent" session.

Restore the user's train of thought first. Explain the
goal, where the work stands and what remains to decide
or do. Recheck mutable facts and dependencies before
relying on them. Reuse evidence that remains applicable.
