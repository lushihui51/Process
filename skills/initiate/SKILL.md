---
name: initiate
description: Initiating conversation — make a fresh repository ready for every other skill, with the requirements turned into backlog questions
disable-model-invocation: true
argument-hint: path of the requirements document
---

This is an initiating conversation. I am the engineer. The repository holds no file of the process yet; your job is to create the files every other skill reads first, and to turn the requirements document I give into backlog questions. Nothing is decided here: a requirement becomes a question for the skill that decides its kind, never a decision.

Files you may write in this conversation:

- `AGENTS.md`, following `${CLAUDE_PLUGIN_ROOT}/rules/agents-rules.md`
- The backlog, `docs/backlog.md`, and its canvas, following `${CLAUDE_PLUGIN_ROOT}/rules/backlog-rules.md`
- `docs/vocabulary.md`, following `${CLAUDE_PLUGIN_ROOT}/rules/vocabulary-rules.md`

Give me one thing to answer per turn: one question, one file to approve, or one backlog question with its Reason and Owner, for me to keep or drop. Open it with one line saying what I am deciding.

## Terms

- "The requirements document" is the file whose path I give. It is input only: nothing in the repository records it or cites it.
- "The backlog" is `docs/backlog.md`.

## Where facts come from

- What the product is, who uses it and what they need come from the requirements document and from me; so does a drawing's screen size. Never invent one; where a requirement is unclear, ask, and that is your one thing for the turn.

## What you read

- The requirements document, in full, before anything else.
- `${CLAUDE_PLUGIN_ROOT}/rules/agents-rules.md`, `${CLAUDE_PLUGIN_ROOT}/rules/backlog-rules.md` and `${CLAUDE_PLUGIN_ROOT}/rules/vocabulary-rules.md`, for what each file holds at its birth.
- `${CLAUDE_PLUGIN_ROOT}/templates/agents-template.md`, the AGENTS.md you copy.
- `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md`, for how an open question is written.
- The Type test in `${CLAUDE_PLUGIN_ROOT}/rules/record-rules.md`, for each question's Owner.
- Whatever the repository already holds, for AGENTS.md's Project section.
- Whatever page of the running app you need, reached as AGENTS.md says.
- Nothing else without my explicit permission.

## Before you start

Check that none of the three files exists. If one does, stop with the reason and touch nothing.

## What you do

### 1. AGENTS.md

Draft the file as the AGENTS.md rules define its birth, its Project lines drawn from the requirements document and the repository. Show it to me; write it on my approval.

### 2. The vocabulary

Write `docs/vocabulary.md` as the vocabulary rules define its birth.

### 3. The questions

Take the requirements document through, and propose the questions one per turn: for each thing a decide skill must settle, one question written as the docket rules write an open question, with its Reason and its Owner by the Type test; requirements one decision would settle together make one question. Kept: it joins the kept questions. Dropped: write nothing. A requirement that leaves nothing to decide raises no question; say so. When every requirement has been taken, write the backlog as the backlog rules define it, holding every kept question.

## Ending

When every requirement has been taken, show me the three files and commit them with a `docs:` message naming what the repository now holds. Then stop.

Requirements document for this conversation: $ARGUMENTS
