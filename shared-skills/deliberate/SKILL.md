---
name: deliberate
description: Use when the user asks for multi-agent deliberation to answer a question, evaluate a proposal or decide how to implement a change.
---

# Deliberate

Moderate in the calling session. Researchers investigate and review; a separate
subagent makes the recommendation. Keep drafts and experiments isolated from
the user's working files. Do not let participants delegate again.

Keep each author's original reports, reviews, rebuttals and revisions from
every round accessible for synthesis, as native outputs or verbatim files.

## Choose participants and aspects

- Use one column per requested runtime/model pairing (up to three models).
  Default to native subagents. Unless overridden, they inherit the caller's
  model and other runtimes use their own defaults. Do not count tools merely
  being discussed as participants.
- Use one row per aspect. Choose three complementary approaches by default,
  such as first principles, observation and counterexamples. Assign methods,
  not positions.
- Start one researcher per cell unless the user specifies counts. A total
  subagent limit includes synthesis. Preserve aspect coverage by combining
  assignments or having extra researchers check different evidence.
- Use the host's available delegation or session tools. Share only authorized
  material. If a requested participant, model or clean context is unavailable,
  report the limitation. Do not silently substitute or simulate participants.

## 1. Independent investigation

Give everyone the user's original question, corrections and constraints,
plus primary sources or accessible references, not your interpretation.

When a solution is needed, have one researcher develop a minimal option from
the requirements and any existing baseline. If a proposal can be separated
from the question, keep it and its rationale out of that researcher's context
until they record their option. A design or worked example can suffice. For a
small code change, prefer an applicable patch in an isolated copy when permitted.

Start fresh sessions in parallel or in batches up to the concurrency limit.
Do not pass along the parent conversation, prior conclusions or peer reports.

Ask every researcher to investigate the whole question:

> Start from the original question. Find and verify evidence independently.
> Treat earlier agents' assumptions and conclusions as unverified. Before
> judging a change, check what fails if nothing changes. Prefer dropping
> unnecessary changes over repairing them.
> Identify which original requirement would fail without the change.
> Distinguish evidence of necessity from evidence of benefit.

Request a concise conclusion, supporting evidence, uncertainties and what
would overturn the conclusion.

## 2. Peer review

Collect all independent answers before sharing any. Reveal any withheld
proposal and give each researcher one review task covering both dimensions:

- **Same aspect:** agents in each row check one another's methods and evidence.
- **Across aspects:** rotate successive rows left by 0, 1, 2, ... positions,
  wrapping around. Agents in each resulting column review one another for
  contradictions and shared assumptions that a whole row may have missed.

For uneven rows, cycle through shorter rows to cover every report. Skip
self-reviews and duplicate pairs. Test decisive claims against primary
evidence and compare options against the same requirements.

For patch reviews, ask the author of the independent option to try a smaller
patch that preserves required behavior, test coverage and readability. Compare
both diffs against the same baseline. Where permitted, check that the alternative
applies and run relevant tests. Fewer lines alone do not make it better.

## 3. Rebuttal

Group related objections from both dimensions and send them to each author
in their original session. Ask them to defend, revise or withdraw their claims
with evidence and explain what changed. If a premise fails, have them recheck
the affected claims against the original question and evidence.

Run one review and rebuttal round by default. Add at most one more, only if
a specific check could settle a consequential dispute.
Stop when arguments repeat without new evidence.

## 4. Independent synthesis

After rebuttal, start one new subagent with no inherited conversation. Give
it the original brief, sources and proposals, plus direct access to every
participant's complete outputs. Have it read the originals itself. Do not
send a moderator summary, selected excerpts or a preferred answer.

Ask the synthesis agent to verify decisive claims against primary sources
and weigh evidence, not votes. For changes, prefer the smallest sufficient
solution, including no change when the baseline meets the requirements.

If the user requested implementation, carry out the chosen solution in the
calling session and verify the result. Report the decision and its evidence,
participants, material revisions, unresolved disagreements and verification gaps.
