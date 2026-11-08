# AGENTS.md rules

**Purpose.** AGENTS.md tells an agent what it must know to work in this repository that no tool enforces.

**Readers.** An agent reads it at the start of every session and inside every subagent, before any other file.

**Location.** One file, `AGENTS.md`, at the repository root, and none in any subdirectory.

**Birth.** /initiate creates the file before any other skill runs, with the four headers, the standing lines, and under Project what the product is, who its users are, and a drawing's screen size; it is never deleted.

**Sections.** Four, fixed, in this order, each a header with bullets under it and nothing else. An empty section keeps its header.

- Project: where things live, what the product is, who the product's users are, and a drawing's screen size.
- Commands: the commands an agent cannot guess.
- Hard rules: the acts never done or always done; an agent who would break one stops and asks.
- Conventions: the default judgment calls, an agent who departs from one says so and why.

**Standing lines.** Every repository's AGENTS.md holds these lines, the first under Project and the rest under Hard rules, each with the Reason given here unless a record of the repository decides it, in which case the Reason names the record.

- The `process` plugin holds the skills and the rules for every file an agent writes under docs/, for comments in code, and for this file.
- Never write under docs/ beyond what the running skill lists or the human orders.
  - Reason: every docs/ file records the human's decision
- Raise a finding that must outlive the session to the human; never fix it in passing.
  - Reason: a lasting decision needs the human's approval
- Treat an explicit order from the human as overriding a rule for that one act: name the rule, show the old and new text of each edit, act after confirmation, and leave the rule as written.
- After the human orders "auto mode", follow a skill's steps without waiting, show each proposal and take the recommended one as approved, and stop only where it has nothing to recommend.
  - Reason: one standing approval, given once a conversation
- Never mark deferred work in code; raise it to the human as a question for docs/backlog.md.
  - Reason: the backlog is a kept question's one home
- Name code by file and symbol, never by line number, in every file you write.
  - Reason: a line number changes with the next commit
- Carry a rename through every tracked file and path, quoted literals and generated files included; only an occurrence with a different meaning stays.
  - Reason: one word per concept, history included
- Show on a screen only words docs/vocabulary.md gives, never a name from the code, and change a word there first, then on every surface.
  - Reason: one file gives the user's words
- Write a concept the user meets in the words its docs/vocabulary.md row gives and name code by the row's Code cell, in every file you write; change a name there first.
  - Reason: one file gives the user's words and the code's names

**Line.** One bullet is a statement and two optional sub-lines under it, `Reason:` and `Guard:`.

**Statement.** The facts or rules about one topic, in one sentence that states them unambiguously in about 200 characters; split a longer one into its facts, or cut it. A rule is an imperative. Present tense. Name a thing by the stablest handle that still identifies it: a command, a directory, a file, a symbol. Never a count, a date, a version, or any value the next commit can change. Give no mechanism or example; they live in the record the Reason names. Add no emphasis marker: a rule agents keep breaking gets a guard, not capitals.

**Reason.** Names the records behind the line, as `ADR NNN` or `PDR NNN`. With no record, gives the reason in about 50 characters. With neither, exclude this sub-line.

**Guard.** Names the test file that enforces the line and nothing else. With no test, exclude this sub-line.

**Inclusion Test.** A line earns its place in one of two ways. It prevents a mistake an agent makes without it and nothing else prevents at the time the work is done: a rule broken, a wrong command run, or work done on a wrong fact, where the agent would not ask the human first and no check catches it before the work would have to be redone. Or it saves a question the human would otherwise answer every session.

**Skills.** A line never restates what a skill says for an act an agent reaches only through that skill. An act an agent can reach with no skill loaded keeps its line even where a skill states the same rule.

**Budget.** The file holds at most fifty lines, the standing lines counted. Once it is full, a line that enters names the line it displaces.

**Changes.** Only the human can start a change, but any agents can edit the file under the human's command.
