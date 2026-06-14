# Prompt Versioning

## Principles

Prompt versions are **immutable**. Once a version is created, it becomes part of the permanent record.

## Rules

### Immutable Versions

- Never edit `v1.md` after `v2.md` exists
- Never modify any existing prompt version
- Changes always create new versions

### Version Numbering

Versions use sequential numbering: `v1.md`, `v2.md`, `v3.md`. Each version represents a complete, self-contained prompt.

### Creating New Versions

When refining a prompt:

1. Read the current latest version
2. Identify changes needed based on lessons learned
3. Create new version file (e.g., `v4.md`)
4. Document all changes in `CHANGELOG.md`

## CHANGELOG Format

Every prompt folder must contain `CHANGELOG.md`:

```markdown
# Changelog

## v1

- Date: YYYY-MM-DD
- Changes: Initial prompt creation
- Expected Outcome: Description of expected behavior
- Observed Outcome: What actually happened
- Lessons Learned: Key insights for next iteration

## v2

- Date: YYYY-MM-DD
- Changes: Specific changes made from v1
- Expected Outcome: Updated expectations
- Observed Outcome: Results observed
- Lessons Learned: New insights gained
```

## Forbidden Actions

- Editing `v1.md` after `v2.md` exists
- Deleting previous versions
- Overwriting version files
- Merging multiple versions into one file

## Required Actions

- Create new `.md` file for each version change
- Document changes in `CHANGELOG.md`
- Preserve complete prompt history
