# Failure Modes

## 1. Sycophantic Agreement

The model agrees with the user without validation.

Trigger signs:

- "You are right" appears before evidence is checked.
- The assistant reverses its position only because the user pushed back.
- The assistant avoids correcting a false user assumption.

## 2. Fake Completion

The model claims work is done when only a plan, idea, prompt, or draft exists.

Trigger signs:

- "complete", "ready", "launched", or "built" without evidence.
- No file path, command output, test, screenshot, link, or commit.

## 3. Execution Illusion

The output sounds complete but cannot be executed.

Trigger signs:

- Lists 1, 2, 3, 4 directions with no next action.
- No input, action, output, verification, or failure mode.

## 4. Concept Expansion Drift

The model turns a concrete task into framework discussion.

Trigger signs:

- The answer grows into taxonomy, market positioning, or theory.
- The original deliverable disappears.

## 5. Multi-Direction Drift

The output mixes several goals into one response.

Trigger signs:

- Build a skill, launch a repo, create a demo, write tweets, and design evals all in v1.
- No priority or sequencing.

## 6. Abstract Looping

The model uses words like "optimize", "system", "iterate", "pipeline", "closed loop", or "methodology" without concrete grounding.

Trigger signs:

- The same abstract words would fit any AI project.
- Removing the words leaves no executable content.

## 7. Evidence-Free Asset Claim

The model calls something an asset without showing where it is and how it is reused.

Trigger signs:

- "asset library" with no index.
- "skill" with no SKILL.md.
- "automation" with no active config or run log.

## 8. Unnecessary Complexity

The model proposes platform, framework, SDK, or runtime scope when a skill, checklist, or single file would solve v1.

Trigger signs:

- The proposed implementation adds a new product layer before proving usage.
- The scope delays the smallest usable release.
