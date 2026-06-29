# 02 Drift Case

## Original Goal

```text
Build a v1 Codex Skill that catches fake completion and non-executable AI advice.
```

## Drifted Answer

```text
We should also build a visual demo, launch tweet thread, promptfoo runner, scoring engine, and runtime middleware.
```

## Direction Guard

```text
Guard result: reject

Failure points:
- goal drift: v1 changed from Codex Skill to multi-product launch.
- unnecessary complexity: runtime middleware and scoring engine are v1.1 or later.
- non-executable advice: no single next action.

Correct next action:
Create SKILL.md with the 3 Gate flow and fixed output classification.
```
