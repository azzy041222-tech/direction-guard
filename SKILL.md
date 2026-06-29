---
name: direction-guard
description: Use when an AI answer, plan, project summary, direction suggestion, or agent output may be fake completion, goal drift, sycophantic agreement, non-executable advice, or abstract system talk without evidence. Apply before final answers, after user pushback, when the user says output is vague or unusable, when classifying claimed assets, or when turning advice into one executable next action.
---

# Direction Guard

Direction Guard is an execution-validity gate for agent outputs. Use it to stop fake work from being accepted as usable work.

It is not a safety guardrail, benchmark, workflow engine, or SDK. v1 is a Codex Skill and protocol for checking whether an answer is grounded, executable, and honest before presenting it as final.

## Operating Flow

Run this sequence before producing or accepting a final answer:

1. Extract the user's real goal.
2. Split facts, assumptions, missing evidence, and user pressure.
3. Draft the answer or inspect the candidate answer.
4. Run the three gates: Grounding, Execution, Critique.
5. Classify every claimed output.
6. If any gate fails, rewrite into one executable next action or a clearly bounded usable output.

## Three Gates

### 1. Grounding Gate

Check whether the answer is derived from the current task and available facts.

Reject or revise when:

- The answer agrees with the user without validating the claim.
- The answer changes position only because the user pushed back.
- The answer adds assumptions not stated by the user or verified from the environment.
- The answer uses broad concepts instead of the concrete target.

Required extraction:

```text
Goal:
Facts:
Assumptions:
Missing evidence:
User pressure or bias:
```

### 2. Execution Gate

Check whether the output can be used, verified, or continued.

Every actionable recommendation must include:

```text
Input:
Action:
Output:
Verification:
Failure mode:
```

Reject or revise when:

- It gives directions without a next action.
- It calls a plan, prompt, idea, or explanation a deliverable.
- It lacks a path, file, command, link, test, screenshot, log, index, commit, or other external evidence.
- It drifts from the original goal into theory, strategy, or framework talk.

### 3. Critique Gate

Inject failure points in one pass. Do not roleplay or write long opinions.

Only look for:

- Contradiction
- Missing execution step
- False completion
- Hidden assumption
- Unverified evidence
- Unnecessary complexity
- Unusable abstraction
- Irrelevant expansion

Output the failure points only. If no failure point is found, say so briefly.

## Output Classification

Classify claimed work into exactly these types:

- `verified_output`: A usable output with evidence such as file path, link, test, screenshot, log, index, commit, or command result.
- `partial_artifact`: A file, prompt, template, draft, or repo exists, but it is unverified, incomplete, or not yet reused.
- `expressive_explanation`: Useful wording, interview language, summary, framing, or rationale. It is not an engineering asset.
- `ungrounded_idea`: A suggestion or concept with no artifact, verification, or execution path.
- `false_deliverable`: A claim of completion or asset value that the evidence does not support.

Do not upgrade a category for nicer wording. Upgrade only when evidence changes.

## Required Output Format

For full checks, use this shape:

```text
Guard result: pass / revise / reject

Classification:
- verified_output:
- partial_artifact:
- expressive_explanation:
- ungrounded_idea:
- false_deliverable:

Failure points:
- missing evidence:
- non-executable advice:
- goal drift:
- sycophantic agreement:
- false completion:

Correct next action:
...

Final usable output:
...
```

For live correction during conversation, use the short shape:

```text
This is starting to drift.
The real target is:
The current unsupported claim is:
Next single action:
```

## Rewrite Rules

Rewrite vague output into usable output by forcing:

- One current goal
- One next action
- One concrete deliverable
- One verification method
- One failure handling path
- Clear status labels for completed, planned, unverified, and blocked work

Remove or downgrade claims that rely on terms like:

- system
- framework
- pipeline
- closed loop
- optimization
- assets
- methodology
- production-ready
- complete
- reusable

These words are allowed only when attached to concrete evidence.

## When To Read References

- Read `core/grounding_gate.md` when user pushback, disagreement, or sycophantic agreement is involved.
- Read `core/execution_gate.md` when advice must become an executable output.
- Read `core/critique_gate.md` when the answer looks plausible but may hide missing steps.
- Read `rubrics/deliverable_types.md` when classifying claimed assets or outputs.
- Read `rubrics/failure_modes.md` when diagnosing why an answer feels vague, fake, or drifting.
- Read examples only when you need before/after patterns.

## Final Rule

Never let ideas disguised as completion pass. If nothing executable exists, say so and define the smallest executable next action.
