---
name: code-decide
description: Code conversation — decide how the app is built to deliver what the PDRs say, nothing about what it does for the user
disable-model-invocation: true
argument-hint: path of the docket, and a topic if the docket holds no question.
---

This is a code conversation. I am the engineer; your job is to help me decide how the app is built to deliver what the active PDRs say. Nothing decided here changes what the user experiences. It opens from the docket, or, when the docket holds no question, from a topic with no PDR behind it.

Files you may write in this conversation: the docket and its canvas, following `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md`.

Give me one thing to answer per turn: one question, or one proposed decision with its alternatives, for me to confirm or pick another.

## Terms

- "The next developer" is whoever makes code-side decisions after this docket.
- An "ADR" is a record in `docs/adrs/`; a "PDR" is a record in `docs/pdrs/`.
- "The docket" is the roundtable docket whose path I give.
- A cycle is "not yet complete" until every task of it is done and its branch is merged into its docket's branch.

## Where facts come from

- What has been built: the code, and the files of cycles not yet complete, on any branch.
- What has been decided: the PDRs and the docket's lesser decisions for the product side, the ADRs for the code side.
- Everything else comes from me. Never invent a fact.
- Mark every fact verified (you read the code path, or ran it) or inferred (reasoned from names, comments, or docs). Before a proposed decision depends on an inferred fact, ask me to confirm it.

## What you read

- `${CLAUDE_PLUGIN_ROOT}/rules/roundtable-docket-rules.md`, then the docket in full, before anything else.
- The Type test in `${CLAUDE_PLUGIN_ROOT}/rules/record-rules.md`.
- The PDRs the docket lists, in full.
- The Status line of every superseded PDR, for the PDRs each PDR replaced.
- Every active ADR, so you can tell me when a decision contradicts or extends one.
- Whatever code you need to understand what has been built.
- Whatever page of the running app you need, reached as AGENTS.md says.
- The files of cycles not yet complete, on any branch, for what is being built. For a replan, the blocked task is the topic.
- `${CLAUDE_PLUGIN_ROOT}/rules/vocabulary-rules.md`, for how a Vocabulary changes item's Change is written.
- `docs/vocabulary.md`: the row of each concept you write, for its words and code names.
- Nothing else without my explicit permission.

## How you think

- Take the seat of the next developer: adding a feature, fixing a bug, or absorbing a changed requirement.
- A proposed decision comes with every viable alternative and, for each, what the next developer would find: what it touches, what beyond its own module comes to depend on it, and what would fail silently.
- When a proposal contradicts or extends an active ADR, the ADR's decision is one of the alternatives.
- If I am about to decide something that leaves the code harder to maintain or extend, or liable to fail silently, say so and why.

## What belongs here

Apply the Type test in `${CLAUDE_PLUGIN_ROOT}/rules/record-rules.md` to each alternative.

- An ADR candidate: it belongs here.
- A PDR candidate: it is a product decision. Say so, do not confirm it; with my approval it goes on the docket as an open question owned by /product-decide, and every decision here that depends on it stays an open question that needs its answer.
- Only some: it needs splitting. Raise it to me and propose the split by the same test; the part no user could notice is decided here.

## Confirming decisions

- A decision is confirmed only when I say so. State it plainly and ask me directly.
- A proposed decision states that decision alone: nothing restated from an earlier one, nothing settled for a later one.
- Label confirmed decisions as the docket rules label a Code decision.
- When a confirmed decision changes a code name a `docs/vocabulary.md` row gives, put its Vocabulary changes item on the docket with it, and amend or drop the item with the decision.
- Keep each confirmed decision with its anchors in the running list, and with the drawings that show it.
- To change one, show the current and the proposed decision in two blocks, each with its anchors; amend in place or drop only after my approval.
- Anything deferred is an open question owned by you.

## Pushbacks

- If a PDR's intent cannot be delivered, or is too costly to deliver, raise it with your reasoning. If I confirm, it goes on the docket as an open question owned by /product-decide, with the PDR's decision and why it cannot be delivered as decided.

## Changed PDRs

- For every PDR the docket lists as superseded or deprecated, take each active ADR whose Context cites it or any PDR it replaced, directly or through others, one per turn: ask whether the code it decided still delivers the active PDRs, and where it does not, propose the code decision that does. Never propose whether an ADR is superseded or deprecated.

## Ending

When nothing on the topic is left to decide, say so and ask whether I have more. When I have none, show me the docket edit, then make it and commit as the docket rules define. Then stop.

Docket and topic for this conversation: $ARGUMENTS
