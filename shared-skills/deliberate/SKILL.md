---
name: deliberate
description: Use when the user asks for multi-agent deliberation on one question, with independent investigation, peer review, rebuttal and an evidence-based decision.
---

# Deliberate

Moderate the discussion in the calling session. Researchers investigate and
review; a separate subagent makes the recommendation. Do not ask participants
to delegate again or implement a proposed change.

Keep each author's original reports, reviews, rebuttals and revisions from
every round accessible for synthesis, as native outputs or verbatim files.

## Choose participants and aspects

- Use one column per requested runtime/model pairing (up to three models).
  Default to native subagents. Unless overridden, they inherit the caller's
  model and other runtimes use their own defaults. Do not count tools merely
  being discussed as participants.
- Use one row per aspect. Default to three complementary approaches: derive
  expected behavior from requirements, trace or measure actual behavior, and
  look for counterexamples or simpler alternatives. Assign methods, not positions.
- Start one researcher per cell unless the user specifies counts. A total
  subagent limit includes synthesis. Preserve aspect coverage by combining
  assignments or having extra researchers check different evidence.
- Use the host's available delegation or session tools. Share only authorized
  material. If a requested participant, model or clean context is unavailable,
  report the limitation. Do not silently substitute or simulate participants.

## 1. Independent investigation

As moderator, give everyone the same brief: the user's original request,
corrections and stated constraints, plus available primary sources. Share raw
material or accessible references (e.g. an issue, logs, a repository and
revision), not your interpretation. Vary only the assigned aspect.

Start fresh sessions in parallel or in batches up to the concurrency limit.
Do not pass along the parent conversation, prior conclusions or peer reports.

Ask every researcher to investigate the whole question:

> Start from the original requirements. Find and verify evidence independently.
> Treat earlier agents' assumptions and conclusions as unverified. Before
> judging a design, check the unchanged baseline: what fails if nothing
> changes? Prefer dropping unnecessary changes over repairing them.

Request a concise conclusion, supporting evidence, uncertainties and what
would overturn the conclusion.

## 2. Peer review

Collect all independent answers before sharing any. Give each agent one
review task covering both dimensions:

- **Same aspect:** agents in each row check one another's methods and evidence.
- **Across aspects:** rotate successive rows left by 0, 1, 2, ... positions,
  wrapping around. Agents in each resulting column review one another for
  contradictions and shared assumptions that a whole row may have missed.

For uneven rows, cycle through shorter rows to cover every report. Skip
self-reviews and duplicate pairs. Test decisive claims against primary
evidence, especially whether a change is needed at all.

## 3. Rebuttal

Group related objections from both dimensions and send them to each author
in their original session. Ask them to defend, revise or withdraw their claims
with evidence and explain what changed. If a premise fails, have them recheck
the affected claims against the original requirements and unchanged baseline.

Run one review and rebuttal round by default. Add at most one more, only if
a specific check could settle a consequential dispute.
Stop when arguments repeat without new evidence.

## 4. Independent synthesis

After rebuttal, start one new subagent with no inherited conversation. Give
it the original brief and primary sources, plus direct access to every
participant's complete outputs. Have it read the originals itself. Do not
send a moderator summary, selected excerpts or a preferred answer.

Ask the synthesis agent to verify decisive claims against primary sources
and weigh evidence, not votes. It should recommend the smallest sufficient
change, including no change when the baseline meets the requirements.

Relay its verdict and decisive evidence to the user, noting who participated,
material revisions, unresolved disagreements and missing checks.
