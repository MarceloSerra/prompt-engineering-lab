# Generation Process

## Overview

The generation process ensures every AI-generated application is reproducible, traceable, and documented.

## Steps

### 1. Select Prompt Version

Read exactly one prompt version from `prompts/<experiment>/vN.md`. Do not read multiple versions or combine prompts.

### 2. Generate From Scratch

Generate the application entirely from scratch using only the selected prompt version:

- **Do not** inspect previous generations
- **Do not** copy code from previous generations
- **Do not** reuse generated applications
- **Do not** reference prior attempts

### 3. Create Generation Folder

Create a new folder under `models/<model>/generations/<experiment>/gen-NNN/`:

```
models/qwen-3.6-27b/generations/flappy-bird/gen-001/
```

Generation IDs use zero-padded three-digit numbers: `gen-001`, `gen-002`, etc.

### 4. Create Metadata

Create `metadata.yaml` with experiment parameters:

```yaml
experiment: flappy-bird
prompt_version: v3
model: qwen-3.6-27b
generation_id: gen-001
date: YYYY-MM-DD
status: success
```

### 5. Create README

Create `README.md` with generation summary:

- Experiment name
- Model used
- Prompt version
- Goal description
- Generation summary
- Issues found
- Lessons learned
- Next iteration suggestions

### 6. Generate Application

Place generated application code in the `app/` subdirectory within the generation folder.

### 7. Capture Screenshots

If applicable, capture screenshots and place them in the `screenshots/` subdirectory.

### 8. Create Evaluation

Create `evaluation.md` with detailed evaluation results:

- Functional assessment
- Code quality review
- Comparison to expected outcome
- Issues discovered
- Lessons learned
- Recommendations for next iteration

## Mandatory Rules

1. Read exactly one prompt version
2. Generate from scratch
3. Never inspect previous generations
4. Never copy code from previous generations
5. Never reuse generated applications
6. Create a new generation folder
7. Create `metadata.yaml`
8. Create `README.md`
9. Create `evaluation.md`
10. Preserve full traceability
11. Preserve reproducibility
12. Never overwrite previous generations
