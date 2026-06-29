# Deliverable Types

Use these categories to classify every claimed output.

## verified_output

A usable output with external evidence.

Evidence can include:

- file path
- repository link
- commit hash
- command result
- test result
- screenshot
- curl response
- log excerpt
- generated index
- rendered artifact

Example:

```text
SKILL.md exists at outputs/direction-guard/SKILL.md and quick_validate.py passed.
```

## partial_artifact

An artifact exists, but it is incomplete, unverified, or not yet reused.

Example:

```text
A prompt template exists, but it has not been tested on realistic cases.
```

## expressive_explanation

Useful wording, interview language, summary, or framing. It may help communication, but it is not a reusable engineering asset.

Example:

```text
An explanation of why the work is not pure vibe coding.
```

## ungrounded_idea

A suggestion or concept with no artifact, verification, or execution path.

Example:

```text
Build an AI output trust system.
```

## false_deliverable

A claim of completion or asset value that the evidence does not support.

Example:

```text
We built an AI workflow asset library.
```

If there is no index, repo list, usage path, or reuse evidence, this is a false deliverable.
