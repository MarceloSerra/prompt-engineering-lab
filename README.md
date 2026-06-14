# Prompt Engineering Laboratory

A systematic study of prompt engineering, model comparison, and AI-generated software reproducibility.

## Mission

This repository is a **Prompt Engineering Laboratory**. Its purpose is to systematically study:

- Prompt engineering
- Prompt evolution
- Model comparison
- AI-generated software
- Reproducibility
- Software generation workflows

This repository is **not** a collection of generated applications. It is a knowledge base documenting how prompts evolve and how different models respond to them.

The most valuable asset is not the generated code — it is the history:

> Problem → Prompt → Model → Generation → Evaluation → Learning

## Core Philosophy

- **Prompts are first-class assets.**
- Generated code is disposable.
- Prompt evolution must be preserved.
- Every generation must be reproducible.
- Every generation must be traceable.
- Every model execution must be documented.

## Repository Structure

```
prompt-engineering-lab/
├── README.md
├── CONTRIBUTING.md
│
├── .agents/
│   └── generation-agent.md
│
├── .rules/
│   ├── generation-process.md
│   ├── prompt-versioning.md
│   ├── documentation.md
│   └── commit-conventions.md
│
├── prompts/
│   ├── flappy-bird/
│   │   ├── README.md
│   │   ├── CHANGELOG.md
│   │   └── v1.md
│   └── orbitarium/
│       ├── README.md
│       ├── CHANGELOG.md
│       └── v1.md
│
├── models/
│   ├── qwen-3.6-27b/
│   │   ├── README.md
│   │   └── generations/
│   ├── codex/
│   │   ├── README.md
│   │   └── generations/
│   └── deepseek/
│       ├── README.md
│       └── generations/
│
└── templates/
    ├── prompt-template.md
    ├── generation-template.md
    ├── evaluation-template.md
    └── metadata-template.yaml
```

## Workflow

```
Prompt → Model → Generation → Evaluation → Lessons Learned → Prompt Refinement → New Generation
```

### Steps

1. **Define or refine a prompt** in `prompts/<experiment>/vN.md`
2. **Select a model** from `models/`
3. **Generate from scratch** — never inspect previous generations
4. **Create generation folder** under `models/<model>/generations/<experiment>/gen-NNN/`
5. **Document results** with metadata, README, and evaluation
6. **Extract lessons learned** to inform the next prompt version

## Example Command

Generate a new application:

```
Prompt: prompts/flappy-bird/v3.md
Model: Qwen 3.6 27B
```

Requirements:

- Follow all repository rules
- Read only the selected prompt
- Do not inspect previous generations
- Do not reuse generated code
- Generate from scratch
- Create a new generation folder
- Create `metadata.yaml`
- Create `README.md`
- Create `evaluation.md`
- Register lessons learned

Store output in:

```
models/qwen-3.6-27b/generations/flappy-bird/
```

## Conventions

See [CONTRIBUTING.md](./CONTRIBUTING.md) for commit conventions and contribution guidelines.

## Success Criteria

This repository functions as:

- ✅ Prompt Engineering Laboratory
- ✅ Prompt Evolution Archive
- ✅ AI Model Comparison Platform
- ✅ Software Generation Knowledge Base

Every result must be reproducible using only:

> Prompt Version + Model + Generation Metadata + Generated Application
