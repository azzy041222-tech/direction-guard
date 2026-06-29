# Direction Guard

A Codex Skill that prevents AI from producing fake completion, ungrounded advice, and non-executable outputs.

It acts as an AI Output Execution Validity Filter for LLM agents.

Direction Guard v0.1.0 is a Codex Skill and reusable reasoning protocol, not an SDK, benchmark, or standalone guardrail service.

## Before / After

Bad:

```text
We designed a complete AI workflow system with iterative optimization and closed-loop feedback.
```

Direction Guard:

```text
Status: false_deliverable

Why:
- no executable steps
- no system boundary
- no artifact
- no verification method

Correct next step:
Define the smallest runnable loop:
Input -> Action -> Output -> Validation
```

## Quick Use

Copy `SKILL.md` into your Codex skill directory, or paste `prompts/codex_skill_prompt.md` before asking an agent to produce project direction, summaries, or deliverables.

Use it when the agent:

- agrees too quickly
- drifts away from the task
- claims something is done without evidence
- gives vague advice without executable next steps

## What It Catches

- Fake completion
- Goal drift
- Sycophantic agreement
- Non-executable advice
- Abstract system talk without grounding

## How To Use In Codex

Copy this folder into your Codex skills directory or reference `SKILL.md` directly.

Example prompt:

```text
Use direction-guard to check whether this answer is grounded, executable, and honest. If it fails, rewrite it into one usable next action.
```

Use it when:

- An AI answer sounds polished but not usable.
- A project summary claims assets without files, links, tests, or verification.
- A conversation is drifting from the original goal into theory.
- The assistant agrees with user pushback without checking evidence.
- Advice lists many directions but no executable next step.

## Output Types

Every claimed output is classified as one of:

- `verified_output`: usable output with evidence.
- `partial_artifact`: artifact exists but is incomplete, unverified, or not yet reused.
- `expressive_explanation`: useful wording or framing, not an engineering asset.
- `ungrounded_idea`: suggestion without artifact, verification, or execution path.
- `false_deliverable`: completion claim unsupported by evidence.

## The Three Gates

Direction Guard checks output through three gates:

1. `Grounding Gate`: extracts goal, facts, assumptions, missing evidence, and user pressure.
2. `Execution Gate`: checks input, action, output, verification, failure mode, and drift.
3. `Critique Gate`: injects failure points such as contradiction, hidden assumption, missing step, or false completion.

## Positioning

Direction Guard sits between prompt rules and full eval frameworks.

It is not:

- a safety or compliance guardrail
- a schema validator
- a benchmark
- an agent workflow engine
- an SDK

v0.1.0 is:

- a Codex Skill
- a reasoning integrity protocol
- a set of examples and eval cases
- a practical execution-validity gate for agent outputs

## Repository Contents

```text
direction-guard/
  README.md
  SKILL.md
  LICENSE
  core/
    grounding_gate.md
    execution_gate.md
    critique_gate.md
  rubrics/
    deliverable_types.md
    failure_modes.md
    guard_rubric.md
  examples/
    01_sycophancy_before_after.md
    02_drift_case.md
    03_fake_deliverable_case.md
    04_executability_rewrite.md
    05_adversarial_breakdown.md
  evals/
    cases.jsonl
  prompts/
    codex_skill_prompt.md
```

## More Examples

See `examples/` for five before/after cases:

- sycophantic agreement
- goal drift
- fake deliverable claim
- non-executable direction advice
- adversarial failure breakdown

## Roadmap

v0.1.0:

- Codex Skill
- 3 Gate protocol
- deliverable classification
- failure modes
- before/after examples
- 12 eval cases

Later:

- CLI checker
- promptfoo runner
- visual demo page
- fake completion scoring
- Codex hardening prompt pack

## License

MIT
