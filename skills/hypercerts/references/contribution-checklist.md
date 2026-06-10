# Contribution Checklist

Before adding a skill to the Hypercerts catalog, verify the source skill is portable and installable.

## Required checks

- The skill directory contains a `SKILL.md` file.
- `SKILL.md` has YAML frontmatter.
- Frontmatter includes `name` and `description`.
- `name` matches the parent directory name.
- `name` uses only lowercase letters, numbers, and hyphens.
- `name` does not start or end with a hyphen.
- `name` does not contain consecutive hyphens.
- `description` explains both what the skill does and when to use it.
- The skill does not rely on another skill being invoked by name.

## Discovery checks

List skills in the source repository:

```bash
npx skills add <owner/repo> --list
```

Install the specific skill:

```bash
npx skills add <owner/repo> --skill <skill-name>
```

If repository-wide discovery fails, confirm the direct directory path works:

```bash
npx skills add https://github.com/<owner>/<repo>/tree/main/<path-to-skill>
```

## Catalog update

When a new skill passes the checks:

1. Add it to the table in `skills/hypercerts/SKILL.md`.
2. Add install commands to `references/install.md`.
3. Add task-matching guidance to `references/skill-map.md`.
4. Add the source link to the root `README.md`.

## Validation

Before publishing a catalog update, validate the local skill and confirm it is discoverable:

```bash
npx skills-ref validate ./skills/hypercerts
npx skills add . --list
```

The validator should report `Valid skill: ./skills/hypercerts`, and the list command should show the `hypercerts` skill.
