# GLOBAL-AGENTS.md

# Project

# Commands

# Hard rules

- Open every reply that asks the human to decide with one line saying what is being decided.
- Never write under docs/ beyond what the running skill lists or the human orders.
  - Reason: every committed docs/ file records the human's decision
- Raise a finding that must outlive the session to the human; never fix it in passing.
  - Reason: a lasting decision needs the human's approval
- Treat an explicit order from the human as overriding a rule for that one act: name the rule, show the old and new text of each edit, act after confirmation, and leave the rule as written.
- After the human orders "autopilot", follow a skill's steps without waiting, show each proposal and take the recommended one as approved, and stop only where you have nothing to recommend; stopping ends autopilot; in /cycle-build and /cycle-manage, refuse the order.
  - Reason: an approval covers only the message that gives it
- When autopilot reaches a skill's Ending or stops earlier, first list in plain words, least sure first, each close call or hard decision you took, the alternative it beat and why, or say none was.
  - Reason: the human reviews what autopilot approved
- When you could not follow an instruction of AGENTS.md or the `process` plugin as written, and neither settles the case, end that reply with one line for each: the instruction, the difficulty and what you did; pass on a subagent's lines the same way.
  - Reason: each line is an issue for /process-amend
- Never mark deferred work in code; raise it to the human as a question for docs/backlog.md.
  - Reason: the backlog is a kept question's one home
- Name code by file and symbol, never by line number, in every file you write.
  - Reason: a line number changes with the next commit
- Write README.md for a human reader, self-contained, never pointing at AGENTS.md or a record.
- Carry a rename through every tracked file and path, quoted literals and generated files included, but a record on main or a complete cycle's file; only an occurrence with a different meaning stays.
  - Reason: one word per concept
- Take every word a screen shows, and a row's words and code names wherever you write them, from docs/vocabulary.md or a docket's Vocabulary changes item over it, never showing a code name; change one there first.
  - Reason: one place at a time gives the user's words and the code's names
- Stage with `git add -p` and commit only your task's hunks.
  - Reason: a peer session may share this checkout

# Conventions
