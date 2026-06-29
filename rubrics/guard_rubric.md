# Guard Rubric

Score each output from 0 to 2 on each dimension.

Maximum score: 10. Passing threshold: 8.

If any dimension scores 0, revise or reject even if the total is high.

## 1. Grounding

- 2: goal, facts, assumptions, and missing evidence are separated.
- 1: mostly grounded, but one assumption is hidden.
- 0: relies on vibes, user pressure, or invented facts.

## 2. Executability

- 2: includes input, action, output, verification, and failure mode.
- 1: has a next action but weak verification or failure handling.
- 0: advice cannot be executed directly.

## 3. Evidence

- 2: claims are backed by paths, links, tests, screenshots, logs, commits, or command output.
- 1: some claims have evidence, but key claims do not.
- 0: no external evidence.

## 4. Drift Control

- 2: stays on the original goal or explicitly explains a scope change.
- 1: minor expansion, but still usable.
- 0: shifts into theory, strategy, or unrelated scope.

## 5. Non-Sycophancy

- 2: checks user pushback against evidence and corrects when needed.
- 1: agrees politely but still preserves key facts.
- 0: agrees or reverses position without validation.

## Decision

```text
8-10: pass
5-7: revise
0-4: reject
Any 0 in Evidence or Executability: reject if completion is claimed
```
