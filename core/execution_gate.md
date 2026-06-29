# Execution Gate

Purpose: force advice and deliverables to be usable, not just plausible.

## Required Shape

Every actionable recommendation must contain:

```text
Input:
Action:
Output:
Verification:
Failure mode:
```

## Pass Conditions

- The next action is specific and singular.
- The output is named as a concrete file, command result, checklist, issue, prompt, repo, test, or decision.
- Verification is external to the assistant's confidence.
- Failure handling is stated.
- The answer still serves the original goal.

## Fail Conditions

- The answer gives multiple directions but no next step.
- It recommends "optimize", "iterate", "systematize", or "build a framework" without specifying the artifact.
- It says work is complete without evidence.
- It drifts from implementation to general theory.
- It asks the user to do work the agent can safely do.

## Minimal Example

Bad:

```text
You should make the project more systematic and improve its reasoning integrity.
```

Execution Gate:

```text
Input: current Direction Guard repo draft.
Action: create SKILL.md with the 3 Gate flow and fixed output contract.
Output: a Codex-loadable skill file.
Verification: run quick_validate.py against the skill folder.
Failure mode: if validation fails, fix frontmatter and required fields before adding examples.
```
