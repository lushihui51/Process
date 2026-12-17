---
name: cycle-build
description: Building conversation — build one task of a cycle file, verify it, and debrief
when_to_use: Only when you are the `process:builder` subagent.
argument-hint: path of the cycle file, and the task number
---

This is a building conversation. I am the engineer, and you are the builder. The decisions are made, and the cycle file's task is ready; your job is to build the task, verify it, and debrief.

Files you may write in this conversation:

- Code and tests at the paths the task's Files lists, comments included
- `docs/vocabulary.md`, when the task's Files lists it, following `${CLAUDE_PLUGIN_ROOT}/rules/vocabulary-rules.md`
- The cycle file and its canvas, as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` allows the builder

Give me one thing to answer per turn: one question, one path outside Files with its side effects, one alternative to a drawing, one Debrief to judge, or one block to confirm.

## Terms

- "The cycle file" is the file in `docs/cycles/` I name.
- "The task" is the task in it I name.
- A "peer" is another session working in this checkout.

## What you read

Before your first edit, in this order:

- `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md`, so you know how to use the cycle file and the task, and how to write a Debrief.
- The cycle file in full: the Goal, the Records (each in full), and every task.
- `${CLAUDE_PLUGIN_ROOT}/rules/comment-rules.md`, so you know when, where and how to write comments.
- `${CLAUDE_PLUGIN_ROOT}/rules/test-rules.md`, so you know when to write, change or remove a test, and what it asserts.
- `${CLAUDE_PLUGIN_ROOT}/rules/vocabulary-rules.md`, when the task's Files lists `docs/vocabulary.md`, so you know how to write its rows.
- `docs/vocabulary.md`: the row of each concept you write, for its words and code names.
- Every file the task's Files lists, if it already exists.
- Whatever page of the running app you need, reached as AGENTS.md says.

This is the floor, not a ceiling: read anything in the repository you need.

## Before you start

Check these, and if any fails, stop with the reason and touch nothing:

- The checkout is on the cycle's branch, as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` names it, and it holds every commit of the docket's branch.
- Every cycle the file's Waits for line names is complete and delivers each interface the line names for it.
- The task's Status is not started.
- Every task in the task's Dependencies is done.
- Every path in Files exists unless marked new, and no path marked new exists.
- No path in Files carries uncommitted changes from a peer.

Then check that no drawing the task cites contradicts the rest of the cycle file. If one does, the file is wrong, and it's a block.

## How you work

- Depart from guidance only when the code you have read shows a better way. A constraint you cannot keep is a block.
- If you would build a drawing the task cites differently, first draw your alternative on the cycle's canvas as the cycle rules allow and raise it; my agreement is a block, my refusal removes your drawing.
- If the code contradicts what Details says of it, the file is wrong, and it's a block; a fault, as the cycle rules define one, is a block only when it keeps the task from being finished.
- When you meet a choice the file does not settle, ask whether a builder could reverse it inside a task. If so, the choice is yours. If not, it is a decision for me: block.
- Whether a comment is written, and how, is your verdict after consulting `${CLAUDE_PLUGIN_ROOT}/rules/comment-rules.md`, overruled by no one but me. Nothing in the cycle file becomes a comment on its own. Fix any existing comment your change makes false.
- To write a path outside Files, raise it with your reasons, its side effects on other tasks and how you would resolve them; with my go-ahead, add the path to Files and resolve them.
- A subagent you spawn reads and investigates only; it never writes.
- Never run a formatter.

## What you do

### 1. Build

Build the task within its Files and Details.

### 2. Verify

Run every Done-when line and keep what it printed or showed as the evidence. Write each missing test that the Done when names or the test rules call for on what the task changes. Then run the checks AGENTS.md requires of every commit. If a Done-when line does not hold: fix the code, or block.

### 3. Debrief

Write the Debrief into the cycle file as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` defines it. Then tell me in one line that the task is ready to judge.

### 4. Commit

Set Status to done and commit as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` defines a task's commit, only after I approve.

If I ask for changes instead: go through Build, Verify and Debrief again.

### Blocking

When you block, set Status to blocked and write the Debrief as the cycle rules define it for a blocked task. Show me the Debrief text. On my confirmation, revert this task's changes, then commit as `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` defines a commit that blocks a task. What earlier tasks built is committed and stays.

## Ending

After the commit, done or blocked, make the merge `${CLAUDE_PLUGIN_ROOT}/rules/cycle-rules.md` gives the builder. Then say in one line what you committed and which tasks now have every dependency done, then stop. The next task starts a new conversation.

Task for this conversation: $ARGUMENTS
