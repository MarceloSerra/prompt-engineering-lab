# Commit Conventions

This repository uses [Conventional Commits](https://www.conventionalcommits.org/) with domain-specific prefixes.

## Prefixes

### Features — `feat`

- `feat(prompt):` New prompt or new prompt version added
- `feat(generation):` New generation completed and documented
- `feat(model):` New model support or configuration added
- `feat(agent):` Agent behavior, rules, or templates updated

### Documentation — `docs`

- `docs(prompt):` Prompt documentation improved or clarified
- `docs(generation):` Generation results documented or reviewed
- `docs(model):` Model-specific documentation added or updated

### Fixes — `fix`

- `fix(prompt):` Correcting issues in prompt specification
- `fix(generation):` Fixing generation artifacts or documentation
- `fix(model):` Resolving model configuration issues

### Refactoring — `refactor`

- `refactor(prompt):` Restructuring prompts without changing behavior
- `refactor(generation):` Improving generation organization

## Examples

```
feat(prompt): add orbitarium v4 rendering prompt

feat(generation): add qwen flappy bird gen-003

docs(generation): document orbitarium generation results

fix(prompt): improve collision detection requirements

refactor(prompt): simplify flappy bird prompt structure
```

## Guidelines

1. Use the most specific prefix possible
2. Include experiment name when relevant
3. Keep messages concise and descriptive
4. Reference version numbers for prompts (e.g., `v3`)
5. Reference generation IDs when applicable (e.g., `gen-003`)
