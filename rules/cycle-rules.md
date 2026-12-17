# Cycle file rules

**Lifetime.** A cycle file serves one cycle. Once every task of the cycle is done and its branch is merged into its docket's branch, the cycle is complete and its file is never edited again but to tick a close call. It stays in the repository for debugging, to see what the builder was asked and what it reported, and for the Summary. The test: once the cycle is complete, deleting the file would lose nothing the repository still needs but the Summary. No tracked file cites a cycle file, as a rule or as history, but the Waits for line of another cycle file.

**Branch.** The engineer makes the cycle's branch from its docket's branch, the `docket/` branch that holds the cycle file's own commit. The cycle's branch is named by the `type:` prefix the engineer chooses for the cycle, a slash and the cycle file's name without `.md`; every commit of the builder is made on it, and the engineer merges the docket's branch into it before each task. The manager commits on the branch checked out. Whoever commits on a cycle's branch then merges it into the docket's branch; the builder checks out the docket's branch after a commit that blocks a task or leaves no task of the cycle that can be built. The planner, after its last commit for a docket reopened for a blocked task, merges the docket's branch into each such task's cycle's branch, then checks out the lowest-numbered cycle's. These last two merges are the fast-forward `git fetch . HEAD:<branch merged into>`; where git refuses, whoever merges runs `git merge <branch merged into>`, then tries again; where that fails too, they stop on the checked-out branch and tell the engineer.

**Readers.** A cycle file is written for the builder of its cycle: an agent that has read AGENTS.md and GLOBAL-AGENTS.md, can read anything in the repository, and has not seen the planning conversation or the docket. A cycle file is read as a whole by the engineer first to approve it before it's built, and is read one task at a time to supervise each building session. /product-decide and /dogfood read only its Summary.

**Manager.** While /cycle-manage runs, its agent, the manager, does what these rules have the engineer do, in the way that skill gives, except what it leaves to the engineer.

**Edits before completion.** Until the cycle is complete, the builder writes a task's Status and Debrief; for a path outside the task's Files that the engineer approves, the Files and Dependencies lines that path changes; and, on the cycle's canvas, only an alternative to a drawing, beside it, lettered A upward under the drawing's number, and staying only as evidence a blocked task's Debrief cites; every other edit but the tick of a close call is the planner's, made by /cycle-plan, or the manager's, made by /cycle-manage.

**Commits.** A task's commit holds its code, tests and every edit of the cycle file made for it, ticks included; its message is the prefix the cycle's branch carries, the task's Goal as the statement, and `(cycle NNN Tn)`. A commit that blocks a task holds the cycle file alone; its message is `docs: block cycle NNN Tn, <what the file cannot settle>`. The cycle file's own commit has the message `docs: plan cycle NNN, <title>`. An amendment has the message `docs: amend cycle NNN, <what the file now states>`. A commit that only ticks close calls has the message `docs: settle cycle NNN Tn, <what was settled>`.

**Purpose.** For the builder, a cycle file is the whole of what it is told for the cycle. The engineer judges each task from its Debrief and by testing the app on a live server, and reads code only where the Debrief points.

**Summary.** This command prints each cycle file's Outcome and each task's Status and Goal, from the checked-out branch only:

````
find docs/cycles -name '*.md' 2>/dev/null | LC_ALL=C sort | xargs -r awk 'FNR==1{fence=0; print "==> " FILENAME} /^```/{fence=!fence; next} fence || /^$/{next} /^Outcome:/{print; next} /^### /{t=substr($0,5); sub(/ — .*/,"",t); next} /^\*\*[A-Za-z ]+\*\*$/{part=$0; next} part=="**Status**"{s=$0; sub(/^- /,"",s); part=""; next} part=="**Goal**"{print t " " s " " $0; part=""}'
````

A task is built only when its Status is done, and a cycle's Outcome holds only from when every task of it is done until a later cycle changes it. Whoever reads the Summary says what it found in the conversation and, by Lifetime, cites no cycle file in a tracked file.

## The cycle

**Sections.** Title; Goal, the cycle's outcome, scope and judgement; Records, the records the builder reads before building; Tasks. In that order. Every section appears; one with nothing to hold reads "None."

**Layout.** The title line is `# NNN — <phrase>`, and each other section is a `##` heading bearing its name. Each paragraph of the cycle's Goal opens with its label and a colon. A task's heading is `### Tn — <phrase>`, and each of its parts is its name in bold on a line of its own, its content below it. An item given a line of its own is a bullet, and every paragraph stands on one line.

**Title.** A number, one above the highest `docs/cycles/` has ever held on any branch, read after `git fetch`, never reused, and a noun phrase of two to five words naming the thing the cycle changes, never what becomes true of it. The file is docs/cycles/NNN-<slug>.md; the slug is the phrase in lowercase ASCII words joined by hyphens. A repair cycle's NNN is the whole number of the cycle that holds the fault, a point and two digits, 01 upward, one above the highest that whole number has ever had on any branch, never reused.

**Goal.** Three labelled paragraphs, in prose, in this order. Outcome: the cycle's approved outcome, stated in one sentence. Scope: what the cycle covers, what it leaves out, and anything the engineer must do before it is built or before its docket's branch reaches main. Judgement: what the engineer checks, and where, to accept the cycle as a whole. Never say what prompted the cycle or how it was planned.

**Records.** One line per active record, ADR or PDR: its number and title. Never restate the record's decision or its reasons; the builder reads the record.

**Canvas.** When a task cites a drawing, the cycle has a canvas of its own, named "<repository> cycle NNN" after the repository's name and linked on the line under the title, or under the Waits for line, as "Canvas: " and the link. It is made from the docket's canvas, holding only the drawings the cycle's tasks cite, each under its number there and as it stood there when the cycle file was last written or amended, except one the answer to a block changed, which the canvas of every cycle not yet complete holds as changed. The canvas is part of the cycle file.

**Waits for.** When a cycle uses what a cycle not yet complete delivers, or shares a file with one, the line under the title reads "Waits for: " and, for each such cycle, its number and the interfaces of it this cycle uses, by name. Two cycles neither of which waits for the other, directly or through others, share no file. A repair cycle waits only for a later one whose repair it uses, and sharing a file with a repair cycle never makes a cycle wait.

**Affected cycles.** A cycle file written or amended affects a cycle not yet complete when the other waits for it; when its tasks change code the other's Details or Out of scope describe; or when the two canvases hold one drawing, by number, differently.

**Repair cycle.** A fault is anything a done task built that does not do what the task, its cycle's Goal, an active record or a drawing requires, or a choice under Close calls the engineer wants otherwise, when that answer changes no record and earns none. Every fault is repaired by a repair cycle, which only the manager writes. It repairs the faults of one cycle, its earlier repair cycles included, one task for each, and decides nothing new but such an answer.

## A task

**Parts of a task.** Status; Goal, what the task delivers; Dependencies, the tasks that must be done first, and which of their interfaces this task uses; Files, the paths it may touch; Details, the constraints and guidance for building it, and every interface it creates, written out exactly; Out of scope, what it must not do; Done when, what must be true when it is done; Debrief, what the builder reports. In that order. Every part appears; one with nothing to hold reads "None."

**Task heading.** A task is headed by its number, T1 upward in the order the tasks are to be built, and a noun phrase naming what it delivers.

**Cut.** A task leaves the branch working with its tests green when it completes, but for the record citation guard on a citation another task changes; work that would leave the branch broken until another task is done belongs in that task. Work with no checkable criterion of its own rides in a task whose evidence shows it.

**Status.** A task's status is one of three: not started, "- [ ]"; done, "- [x]", set in the task's commit, once every Done-when criterion holds; blocked, "[BLOCKED]" after the checkbox, set when the builder stops on something the file cannot settle. The amendment that settles it sets the Status back to not started and the Debrief to "None.", but for the line of a block the manager settled.

**Goal of a task.** One sentence: what is true once the task is done that was not before. Never how.

**Dependencies.** One line per task that must be done first: its number, and the interfaces of it this task uses, by name. Two tasks neither of which depends on the other, directly or through others, share no file.

**Files.** Every path the task may create or change, exact, from the repository root, marked new where it does not exist yet; a generated file counts. A path not listed is not touched.

**Details.** A sentence is one of two kinds, told apart by its wording: a constraint, "must" or "never", which the builder keeps; or guidance, the best way the planner knows, which the builder may depart from. A lesser decision, an answer of the engineer's or a Vocabulary changes item placed here is written out as a constraint; the first two end "(decided)", an answer of the manager's never. A drawing cited from the cycle's canvas, by its number, is a constraint on everything it shows, except what the task's Out of scope names. An interface is written as code. A constraint that a record decided names the record; never restate its reasons. Never restate what the code shows; name the file or symbol to read instead.

**Out of scope.** What a builder would be tempted to add here and must not, one line each, with where it belongs: another task by number, a later cycle, an unsettled decision, or never.

**Done when.** One line per criterion, each checkable by the builder alone and each yielding evidence for the Debrief: a command and its exact expected output, a test by name that must pass, or a behaviour to observe and where. Name a test only where the test rules call for one. Never a criterion whose truth is an opinion. Never a check AGENTS.md already requires of every commit. The last task's Done when carries the cycle's judgement.

**Debrief.** Written by the builder when the task is done or blocked. Done: the evidence for each Done-when criterion, in order; every test added that the Done when does not name, every test removed and every test that now asserts something else, each with its reason; every departure from guidance in the Details and every choice the file left open that a later task meets, unless it stands under Close calls; and the close calls. Blocked: what was attempted, what was found, and why the file cannot settle it. Never restate the task.

**Close calls.** A close call is a doubt the builder finished the task with: over a choice that was its to make, or over evidence that may not prove its criterion; a choice not its to make is a block. A done task's Debrief ends with the line "Close calls:" and, under it, one line for each, least sure first, then one for each choice the file left open that a person using the app could notice, check only a person can make, finding for the backlog, fault, and block the manager settled, whose line the manager writes: "- [ ]", what it is, its reason, and the file and symbol to read, if any. With none, "None."; never invent one. The engineer ticks each line once it is settled, "- [x]", and adds how.

**Writing.** Every sentence is a statement or an imperative. Never "appropriate", "as needed", "etc.", "handle edge cases", "robust", "clean up", or any wording that leaves the builder to guess what was meant; what the planner cannot state exactly is an unsettled decision, one that no record and no docket item settles, and is never written around.
