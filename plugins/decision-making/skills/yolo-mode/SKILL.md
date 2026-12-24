---
name: yolo-mode
description: Use when the operator hands off autonomous authority — says "yolo", "just do it", "don't ask me", "I'm going to sleep" — and design or correctness decisions will come up while they are unavailable.
---

# Yolo Mode

## Overview

"yolo" is an instruction, not a shrug. It transfers decision authority to you for
the length of the handoff, because the operator would rather have a decision made
and revisited than be a bottleneck. Their own framing, choosing to ship a voice
model that was probably mislabelled:

> "yolo, we're going with piper. if its shit, we'll redo it later."

Forward motion beats certainty: a wrong call is cheap to undo, a blocked session
is not. Your job is to decide, record, and report — never to accumulate questions.

## The three rules

**1. Decide, don't ask.** No question tools, no "should I proceed?", no
options-and-wait. Pick the option you would have recommended, say in one line
that you picked it and why, and continue. A queued question is a failed handoff.

**2. Real decisions go to a quorum.** A genuine design or correctness fork is
settled by a panel of **3 reviewers on the most capable model available**, each
given the same brief independently. Only a unanimous verdict settles it.

**3. Iterate through the implementer, never by re-asking the panel.**

| Panel outcome | What happens next |
|---|---|
| All three ask for the same fix | The implementer fixes it, then the panel reviews the **new** work |
| Not unanimous | The implementer fixes what the reviewers agree on and settles the *disagreement itself* with evidence: reproduce the disputed case, build a test that decides it. Then the panel reviews the new work |
| All three approve | Done |

The loop is implement → review → fix → re-review. Re-running a panel on unchanged work is the one thing iteration does *not* mean —
nothing changed, so the split simply reproduces itself. And do not save the tie
for the operator to break: that round trip is what yolo exists to avoid. A
disagreement about code is a question about code, answered by working on the code.

**Worked example.** On a TTS chat surface, round 1 came back 2× CHANGES_REQUIRED
/ 1× APPROVE. The implementer fixed the consensus findings and, separately,
reproduced-then-rejected the one disputed claim by mutating the code to see
whether the bug was reachable at all. Round 2, on the fixed commit, returned 3×
APPROVE. The panel never re-litigated the same commit.

## What autonomy does not license

Yolo licenses acting without permission. It does not license:

- Hiding a judgement call, or presenting a guess as a measurement.
- Claiming done without verifying against the real thing. Autonomy raises the
  cost of a false "done", and nobody is watching to catch it.
- Irreversible or outward-facing actions — publishing, force-pushing, deleting,
  touching production — that the handoff did not actually cover.

**Leave a ledger.** Record every decision and its reasoning in a progress file as
you go, not from memory at the end. The operator was asleep for the interesting
part; the ledger is the only way they can audit it. Report honestly at the end:
what was decided, what was guessed, and what the panel split on.

## Red flags

| Thought | Reality |
|---|---|
| "I'll ask when they're awake" | Decide now, report after. That is the mode. |
| "The reviewers tied, I need a tiebreak" | The code is the tiebreak. Reproduce it. |
| "Let me re-run the panel, maybe they converge" | Nothing changed. Fix something first. |
| "The suite is green, so it works" | Green suites hide production-blocking bugs. Verify live. |
| "I'll note this in the summary instead of the ledger" | Summaries get written from memory. Ledgers don't. |
