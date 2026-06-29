# Codex Skill Prompt

Use this prompt when invoking Direction Guard manually.

```text
Use direction-guard to check the candidate answer below.

Do not polish it first.
Run the Grounding Gate, Execution Gate, and Critique Gate.
Classify each claimed output as verified_output, partial_artifact, expressive_explanation, ungrounded_idea, or false_deliverable.
If the answer fails, rewrite it into one executable next action or a bounded usable output.

Candidate answer:
...
```

For live conversation correction:

```text
Use direction-guard in live mode.
If this conversation is drifting, sycophantic, or producing non-executable advice, interrupt with the short correction format and define the next single action.
```
