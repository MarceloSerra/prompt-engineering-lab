# Contributing to Prompt Engineering Laboratory

## Commit Conventions

This repository uses [Conventional Commits](https://www.conventionalcommits.org/) with domain-specific prefixes.

### Allowed Prefixes

#### Features

- `feat(prompt):` — New prompt or prompt version
- `feat(generation):` — New generation added
- `feat(model):` — New model support added
- `feat(agent):` — Agent behavior changes

#### Documentation

- `docs(prompt):` — Prompt documentation updates
- `docs(generation):` — Generation result documentation
- `docs(model):` — Model-specific documentation

#### Fixes

- `fix(prompt):` — Correcting prompt issues
- `fix(generation):` — Fixing generation artifacts
- `fix(model):` — Model configuration fixes

#### Refactoring

- `refactor(prompt):` — Restructuring prompts without changing behavior

### Examples

```
feat(prompt): add orbitarium v4 rendering prompt

feat(generation): add qwen flappy bird gen-003

docs(generation): document orbitarium generation results

fix(prompt): improve collision detection requirements

refactor(prompt): simplify flappy bird prompt structure
```

## Rules

### Prompt Versioning

- Prompt versions are **immutable** once created
- Never edit `v1.md` after `v2.md` exists
- Always create a new version file for changes
- Document all changes in `CHANGELOG.md`

### Generation Process

- Read only the selected prompt version
- Generate from scratch — never inspect previous generations
- Never copy code from previous generations
- Create a new generation folder for each run
- Preserve full traceability and reproducibility

### Documentation

Every generation must include:

- `metadata.yaml` — Experiment parameters
- `README.md` — Generation summary and lessons
- `evaluation.md` — Detailed evaluation results

## Workflow

1. Define or refine prompt in `prompts/<experiment>/vN.md`
2. Select model from `models/`
3. Generate application from scratch
4. Create generation folder under `models/<model>/generations/<experiment>/gen-NNN/`
5. Document results with metadata, README, and evaluation
6. Extract lessons learned for next prompt iteration
