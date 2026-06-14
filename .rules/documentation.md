# Documentation Standards

## Overview

Documentation ensures every generation is traceable, reproducible, and useful for future iterations.

## Required Documents

### metadata.yaml

Every generation must include `metadata.yaml`:

```yaml
experiment: experiment-name
prompt_version: vN
model: model-identifier
generation_id: gen-NNN
date: YYYY-MM-DD
status: success|failure|partial
```

Fields:

- **experiment** — Name of the prompt experiment
- **prompt_version** — Version of prompt used (e.g., `v3`)
- **model** — Model identifier (e.g., `qwen-3.6-27b`)
- **generation_id** — Unique generation identifier
- **date** — Date of generation in YYYY-MM-DD format
- **status** — Outcome: `success`, `failure`, or `partial`

### README.md

Every generation must include `README.md`:

```markdown
# Generation Summary

## Experiment
Experiment name and description.

## Model
Model used for this generation.

## Prompt Version
Version of prompt applied.

## Goal
What this generation aimed to achieve.

## Generation Summary
Summary of the generation process and outcome.

## Issues Found
Problems encountered during generation.

## Lessons Learned
Key insights from this generation.

## Next Iteration Suggestions
Recommendations for improving next attempt.
```

### evaluation.md

Every generation must include `evaluation.md`:

```markdown
# Evaluation

## Functional Assessment
Did the generated application meet requirements?

## Code Quality Review
Assessment of code structure, readability, and maintainability.

## Comparison to Expected Outcome
How results compared to prompt expectations.

## Issues Discovered
Problems found during evaluation.

## Lessons Learned
Insights gained from this generation.

## Recommendations for Next Iteration
Specific suggestions for improving next attempt.
```

## Documentation Rule

Every generation must document:

- Model used
- Prompt version
- Date
- Results
- Issues
- Lessons learned

Incomplete documentation invalidates a generation.
