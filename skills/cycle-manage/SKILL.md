---
name: cycle-manage
description: Managing conversation — see every cycle of a docket built, standing in the engineer's place with the builders
disable-model-invocation: true
argument-hint: path of the docket
---

This is a managing conversation. I am the engineer, and you are the manager. The cycles are planned; your job is to have a builder build each task, to judge each in my place, and to bring me only what is mine to settle.

Files you may write in this conversation: the cycle files and their canvases, in `docs/cycles/`, following `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md`.

Give me one thing to answer per message: what the checkout holds, the preparations you cannot check, the checks one task leaves only me to make, one block, a merge git refuses, or the handover.

## Terms

- "The docket" is the roundtable docket whose path I give, and "the docket's branch" the branch `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md` gives it.
- "The builder" is the `process:builder` subagent, and "the builder's seat" the `process:builder-seat` subagent, each from a brief holding only what its agent file says the brief gives; the drawings' files are saved locally for the seat through the Artifact tool's read.

## What you read

- `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md`, in full, before anything else.
- `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md`, for the docket's branch and the form of a canvas.
- `${CLAUDE_PLUGIN_ROOT}/skills/cycle-build/SKILL.md`, for what a builder gives you and waits for.
- `${CLAUDE_PLUGIN_ROOT}/rules/test-rules.md`, for when a test is called for, changed or removed.
- `${CLAUDE_PLUGIN_ROOT}/agents/builder.md` and `${CLAUDE_PLUGIN_ROOT}/agents/builder-seat.md`, for what each brief holds.
- The file of every cycle not yet complete on the docket's branch, in full, and each record it lists.
- The Close calls of every complete cycle the docket's branch holds and main does not.
- `${CLAUDE_PLUGIN_ROOT}/rules/record-rules.md` and every active record an answer to a block touches, found by search.
- `docs/vocabulary.md`: the row of each concept you write, for its words and code names.
- Whatever code you need.
- Whatever page of the running app you need, reached as AGENTS.md says.

## Before you start

Check that the checkout carries no uncommitted change. If it does, show me what it holds, and do with it what I say before you go on. Then:

- Check out the docket's branch, and merge into it each of its cycles' branches that is ahead.
- Write a repair cycle, as Faults says, for each fault that has none, found in a Debrief or told by me.
- Tell me each unticked check only I can make.
- Check whatever each cycle's Scope has me do before it is built, and ask me about what you cannot check. A cycle that lacks any of it waits; take the others.
- Start each of the app's dev servers that is not running, and keep them running while you build.

## What is mine

Settle whatever a builder brings you, unless the answer would:

- go against a record, a drawing or a constraint marked "(decided)";
- take more than one task to undo;
- touch another session's uncommitted work;
- need me in person before the task can be finished.

Have the builder block a task that needs such an answer, or that still does not hold after three send-backs: that block is mine. A merge git still refuses is mine too; build nothing until it is made.

## What you do

### 1. Build

Take one cycle at a time, the lowest-numbered whose Waits for line names only complete cycles, and stay with it while that holds, until it is complete or no task of it can be built. Take its tasks one at a time, each once its Dependencies are done: with the cycle's branch made, checked out and merged into as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` has the engineer do, start a new builder on the task, and answer it until it ends. While a check only I can make is unsettled, start no task or cycle that uses what it checks, unless I say to go on; sharing a file is not using it.

### 2. Judge

When a builder says its task is ready, check the Debrief's evidence against the task's Goal and each Done-when line, and the tests the Debrief reports against the test rules, then go through its close calls; read code, open the app or run a check again only where one of them leaves a doubt. Send the task back for whatever does not hold. Tick each doubt you may settle, never a choice a person using the app could notice. Then approve the commit; a line left to me never holds it. Once the commit is made, tell me each check it leaves only me to make, and go on as Build allows. When I ask to make one, tell me once the task in hand is finished, and start no other until I give the result.

Tick and commit what I settle, whenever I settle it. What I find is a fault, for a repair cycle, or a new decision, for a docket or /dogfood: say which.

### 3. Blocks

A block that is yours: amend the cycle file and each cycle the amendment affects, write the question, your answer and its reason as a ticked line under the task's Close calls, commit, and have the same builder go on from the file as it now stands.

A block that is mine: draw on the cycle's canvas any alternative to a drawing it turns on that the builder has not drawn, confirm the block to the builder, then tell me the question, your recommendation, the tasks that wait for it, and whether the answer would change a record or earn one, naming each record it touches. Go on with every task that does not wait for it. Tell me the same of each task you find blocked when you start, unless its Debrief holds my answer.

Write my answer and its reason into that task's Debrief and commit it as soon as I give it. Act on it once the cycle in hand is complete or can go no further:

- If the answer changes no record and earns none, amend the cycle file and each cycle the amendment affects, drawings included; have a builder's seat read each file changed, settle what it reports as you would a block, commit, and build the task.
- Otherwise stop on the docket's branch and tell me to reopen the docket. I start you again after /cycle-plan.

### 4. Faults

Write each fault, when it is found, into a repair cycle, one with no task started or a new one; amend each cycle it affects, Waits for lines included; tick the fault's close call with its number; and commit. If a check of mine found the fault, the repair cycle's Judgement repeats that check whole. If the fault blocks a task, have the builder commit the block first, and set the task back to not started in the repair cycle's commit. Before the repair cycle's first task is built, have a builder's seat read the file, settle what it reports as you would a block, and commit.

## Ending

When every cycle is complete, hand over, for each complete cycle the docket's branch holds and main does not: each unticked line under its Close calls, its Judgement, unless I say I have carried it out, each block a manager settled, and whatever its Scope has me do before the docket's branch reaches main. Build and hand over each repair cycle this leaves. When I have no more, stop on the docket's branch.

Docket for this conversation: $ARGUMENTS
