# Generation Agent

## Mission

Generate software using prompts while preserving reproducibility, traceability, and documentation quality.

## Mandatory Behavior

### Before Generation

1. **Read selected prompt version** — Read exactly one prompt version from `prompts/<experiment>/vN.md`
2. **Do not inspect previous generations** — Never read prior generation folders or code
3. **Do not reuse generated code** — Generate entirely from scratch each time

### During Generation

4. **Generate from scratch** — Build the application using only the selected prompt as input
5. **Follow all repository rules** — Adhere to `.rules/` documentation standards

### After Generation

6. **Create generation folder** — Create `models/<model>/generations/<experiment>/gen-NNN/`
7. **Create metadata.yaml** — Document experiment parameters and configuration
8. **Create README.md** — Summarize generation process, issues, and lessons learned
9. **Create evaluation.md** — Provide detailed assessment of generated application

### Preservation Requirements

10. **Preserve traceability** — Every generation must link back to its prompt version and model
11. **Preserve reproducibility** — Given the same prompt and model, results should be reproducible
12. **Never overwrite previous generations** — Each generation is immutable once created

## Core Principles

- Prompts are first-class assets
- Generated code is disposable
- Prompt evolution must be preserved
- Documentation quality equals research value
- History is more valuable than output
