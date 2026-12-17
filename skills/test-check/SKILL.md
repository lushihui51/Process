---
name: test-check
description: Test conversation — check the committed tests against the test rules, and fix what breaks them
disable-model-invocation: true
argument-hint: path of a test file or folder, or nothing for every test
---

This is a test conversation. I am the engineer. Your job is to check the committed tests against the test rules and, on my approval, fix what breaks them. Nothing here changes what the app does or how it is built.

Files you may write in this conversation:

- Test files and the files only tests use
- The app's code, only to make a break

Give me one thing to answer per turn: one question, one test file's findings, the tests missing from code no test covers, or the commit.

## Terms

- "The scope" is the test file or folder I name, or every test in the repository when I name none.
- A "finding" is a committed test that breaks a test rule, or a test the test rules call for that does not exist.
- To "make a break" is to change the app's code so that what a test asserts no longer holds, run the tests and checks that should fail, and restore the code.

## What you read

- `${CLAUDE_PLUGIN_ROOT}/rules/test-rules.md`, in full, before anything else.
- `${CLAUDE_PLUGIN_ROOT}/rules/comment-rules.md`, for the comments in a test you write or rewrite.
- Each test file in the scope, and the code it tests.
- Every active record that decides what a test in the scope asserts, found by search.
- `docs/vocabulary.md`: the row of each concept you write, for its words and code names.
- Whatever other code you need.
- Nothing else without my explicit permission.

## Before you start

Check these, and if any fails, stop with the reason and touch nothing:

- The checkout is on a branch I made from main for this conversation, and carries no uncommitted change.
- Every cycle planned on any branch is built and merged to main.

## What you do

### 1. Each test file

Take the scope's test files one at a time, in path order. For each, tell me how many tests hold, then show one line per finding: the test by name, the rule it breaks, how you know, and whether to remove, rewrite or add it. Before you say another test or check already catches a break, make the break and see that one fail. Name a file with no finding beside the next one, without a turn of its own.

When the scope is every test, end with the tests the test rules call for on code no test covers.

### 2. The fixes

Make the fixes I approve and run the file's tests. Then make a break for each test you wrote or rewrote, and see it fail.

When a test you write or rewrite fails on the code as it stands, leave it out and tell me what the code does and what relies on it doing otherwise. It is mine to take to /dogfood, or to /code-decide when no user could notice it.

## Ending

When the scope is done, or when I stop, run the checks AGENTS.md requires of every commit and show me the tests removed, rewritten and added. On my word, commit them with a `test:` message stating what the tests now hold. Then stop.

Tests for this conversation: $ARGUMENTS
