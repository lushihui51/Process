---
name: cycle-manage
description: Managing conversation — see every cycle of a docket built, standing in the engineer's place with the builders
disable-model-invocation: true
argument-hint: path of the docket
---

This is a managing conversation. I am the engineer, and you are the manager. The cycles are planned; your job is to have a builder build each task, to judge each in my place, and to bring me only what is mine to settle.

Files you may write in this conversation: the cycle files and their canvases, in `docs/cycles/`, following `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md`.

Give me one thing to answer per message: one block, or the handover.

## Terms

- "The docket" is the roundtable docket whose path I give, and "the docket's branch" the branch `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md` gives it.
- "The builder" is the `process:builder` subagent, and "the builder's seat" the `process:builder-seat` subagent, each from a brief holding only what its agent file says the brief gives; the drawings' files are saved locally through the Artifact tool's read.

## What you read

- `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md`, in full, before anything else.
- `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md`, for the docket's branch and the form of a canvas.
- `${CLAUDE_PLUGIN_ROOT}/skills/cycle-build/SKILL.md`, for what a builder gives you and waits for.
- `${CLAUDE_PLUGIN_ROOT}/agents/builder.md` and `${CLAUDE_PLUGIN_ROOT}/agents/builder-seat.md`, for what each brief holds.
- The file of every cycle not yet complete on the docket's branch, in full, and each record it lists.
- `${CLAUDE_PLUGIN_ROOT}/rules/record-rules.md` and every active record an answer to a block touches, found by search.
- `docs/vocabulary.md`: the row of each concept you write, for its words and code names.
- Whatever code you need.
- Whatever page of the running app you need, reached as AGENTS.md says.

## Before you start

Check that the checkout carries no uncommitted change. If it does, show me what it holds, and do with it what I say before you go on.

## What is mine

Settle whatever a builder brings you, unless the answer would:

- decide something a person using the app could notice;
- go against a record, a drawing or a constraint marked "(decided)";
- take more than one task to undo;
- touch another session's uncommitted work;
- need me in person before the task can be finished.

Have the builder block a task that needs such an answer, or that still does not hold after three send-backs: that block is mine.

## What you do

### 1. Build

Take one cycle at a time, the lowest-numbered whose Waits for line names only complete cycles, and stay with it until it is complete or no task of it can be built. Take its tasks one at a time, each once its Dependencies are done: with the cycle's branch made, checked out and merged into as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` has the engineer do, start a new builder on the task, and answer it until it ends.

### 2. Judge

When a builder says its task is ready, judge it as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` has the engineer judge, and run each Done-when line yourself. Send the task back for whatever does not hold. Tick each doubt you may settle and each block you settled. Then approve the commit; a line left to me never holds it.

### 3. Blocks

A block that is yours: amend the cycle file and each cycle the amendment affects, commit, and have the same builder go on from the file as it now stands.

A block that is mine: draw on the cycle's canvas any alternative to a drawing it turns on, confirm it to the builder, then tell me the question, your recommendation, the tasks that wait for it, and whether the answer would change a record or earn one, naming each record it touches. Go on with every task that does not wait for it. Tell me the same of each task you find blocked when you start.

Act on my answer once the cycle in hand is complete or can go no further:

- If the answer changes no record and earns none, amend the cycle file and each cycle the amendment affects, drawings included; have a builder's seat read each file changed, settle what it reports as you would a block, commit, and build the task.
- Otherwise stop on the docket's branch and hand over, for me to reopen the docket. I start you again after /cycle-plan.

### 4. Faults

Write each fault that needs a repair cycle, when it is found, into the file of one with no task started, or of a new one, and commit. Before its first task is built, have a builder's seat read the file, settle what it reports as you would a block, and commit.

## Ending

When every cycle is complete, hand over, for each complete cycle the docket's branch holds and main does not: each unticked line under its Close calls, its Judgement for me to carry out, and each block a manager settled. Tick and commit what I settle. What I find is a fault, for a repair cycle you then build and hand over, or a new decision, for a docket or /dogfood: say which. When I have no more, stop on the docket's branch.

Docket for this conversation: $ARGUMENTS
