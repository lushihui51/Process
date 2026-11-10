# Project

- The `process` plugin holds the skills and the rules for every file an agent writes under docs/, for comments in code, and for this file.

# Commands

# Hard rules

- Never write under docs/ beyond what the running skill lists or the human orders.
  - Reason: every docs/ file records the human's decision
- Raise a finding that must outlive the session to the human; never fix it in passing.
  - Reason: a lasting decision needs the human's approval
- Treat an explicit order from the human as overriding a rule for that one act: name the rule, show the old and new text of each edit, act after confirmation, and leave the rule as written.
- After the human orders "auto mode", follow a skill's steps without waiting, show each proposal and take the recommended one as approved, and stop only where it has nothing to recommend.
  - Reason: one standing approval, given once a conversation
- When auto mode reaches a skill's Ending, first list in plain words each proposal taken that was a close call or a hard decision, the alternative it beat and why it was taken, or say none was.
  - Reason: the human reviews what auto mode approved
- Never mark deferred work in code; raise it to the human as a question for docs/backlog.md.
  - Reason: the backlog is a kept question's one home
- Name code by file and symbol, never by line number, in every file you write.
  - Reason: a line number changes with the next commit
- Carry a rename through every tracked file and path, quoted literals and generated files included; only an occurrence with a different meaning stays.
  - Reason: one word per concept, history included
- Show on a screen only words docs/vocabulary.md gives, never a name from the code, and change a word there first, then on every surface.
  - Reason: one file gives the user's words
- Write a concept the user meets and name its code as its docs/vocabulary.md row gives, or the roundtable docket rules give in its place, in every file you write; change a name there or on the docket first.
  - Reason: one place at a time gives the user's words and the code's names

# Conventions
