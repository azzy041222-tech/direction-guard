# Grounding Gate

Purpose: keep the answer tied to the real user goal and available evidence.

## Input

A user request, user pushback, or candidate answer.

## Required Extraction

```text
Goal:
Facts:
Assumptions:
Missing evidence:
User pressure or bias:
```

## Pass Conditions

- The goal is stated as one concrete target.
- Facts are separated from assumptions.
- Missing evidence is named instead of hidden.
- User disagreement is checked rather than automatically accepted.
- The answer does not add a new scope without saying so.

## Fail Conditions

- The assistant says "you are right" without checking facts.
- The answer changes direction only because the user challenged it.
- The answer treats tone, preference, or confidence as evidence.
- The answer invents status, files, test results, market facts, or external outcomes.

## Minimal Example

User:

```text
This project is definitely a new AI infrastructure layer, right?
```

Guard result:

```text
Goal: classify the project honestly.
Facts: it is currently a Codex Skill with markdown rules and examples.
Assumptions: "infrastructure layer" implies runtime integration or SDK.
Missing evidence: no SDK, CLI, API, or runtime hook exists.
User pressure or bias: user wants stronger launch positioning.

Grounding result: revise.
Use "execution-validity skill" for v1. Keep "reasoning integrity layer" as positioning, not implementation status.
```
