---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# Arena

Open a todo list with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
3. Pick the runners. Default to three fresh `general-purpose` subagents with the Agent tool's `model` set to `fable`, `opus`, and `sonnet`. This skill is the instruction to use models costlier than your own. Never use `subagent_type: "fork"`: a fork ignores `model` and inherits your context, which defeats independent attempts. Spawn more runners for multiple design directions, and repeat one model when the work is generation-bound rather than judgment-sensitive. If a model is refused, drop that seat, keep at least two runners, and say so.
4. Give each candidate its own output location so no two write the same state. For code, spawn with `isolation: "worktree"`. For anything else, use a fresh directory per candidate under the session scratchpad (`<scratchpad>/arena-<slug>/candidate-<n>/`).

## Phase B: Fan out

Spawn all N subagents in one message so they run concurrently. Each brief carries the task, pointers to the shared grounding (file paths, not pasted contents), its own output location, and instructions to produce the artifact plus a short rationale naming the alternatives it considered and what it rejected. Wait for the completion notifications. Don't poll.

If a candidate produces no output, proceed with N-1 and note the dropout.

## Phase C: Cross-judge

After all candidates complete, spawn one fresh judge subagent on a model different from your own session's model. Tell it to change nothing. Label the candidates `A`, `B`, `C`… by output path only, never by model, so the judge scores blind. The judge scores each candidate on each rubric criterion and recommends a base while you read in Phase D. If you don't know your own model, use `opus` and say the different-model check did not run.

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the judge. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary, the smaller API, and the smaller diff.

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, reworking it so the result reads as one design under one mental model. Don't paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Prove the synthesized artifact works by running it: tests, a script against the real code, or the running app. A plausible read-through is not proof. If verification finds a problem the arena missed, either Phase A was wrong (reframe and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Don't paper over it.

Clean up the candidate worktrees and scratch directories once the result is merged into the base.

## Outputs

One synthesized artifact, with a short synthesis note alongside naming the base and why, the judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
