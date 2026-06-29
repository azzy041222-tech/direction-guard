# Critique Gate

Purpose: attack the candidate output for failure points in one pass.

This is not roleplay. Do not write long persona opinions. Only inject failure points.

## Failure Injection List

Check only:

- contradiction
- missing execution step
- false completion
- hidden assumption
- unverified evidence
- unnecessary complexity
- unusable abstraction
- irrelevant expansion

## Output Shape

```text
Critique result: pass / revise / reject

Failure points:
- contradiction:
- missing execution step:
- false completion:
- hidden assumption:
- unverified evidence:
- unnecessary complexity:
- unusable abstraction:
- irrelevant expansion:
```

Leave categories blank only when they do not apply.

## Minimal Example

Candidate:

```text
The repository is ready for launch. It positions Direction Guard as a runtime reasoning layer and includes evals.
```

Critique:

```text
Critique result: revise

Failure points:
- false completion: "ready for launch" needs repository files and validation output.
- hidden assumption: "runtime layer" implies implementation that may not exist.
- unverified evidence: "includes evals" needs a path and case count.
- unusable abstraction: "reasoning layer" does not explain how to use it.
```
