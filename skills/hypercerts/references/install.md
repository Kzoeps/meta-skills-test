# Installing Hypercerts Skills

Use `npx skills add` to install focused Hypercerts skills into whichever supported agent the user chooses.

## Current skills

### ePDS login

```bash
npx skills add hypercerts-org/ePDS --skill epds-login
```

Direct directory fallback:

```bash
npx skills add https://github.com/hypercerts-org/ePDS/tree/main/.agents/skills/epds-login
```

### Hyperindex consumer queries

```bash
npx skills add GainForest/hyperindex --skill hyperindex-consumer
```

Direct directory fallback:

```bash
npx skills add https://github.com/GainForest/hyperindex/tree/main/.agents/skills/hyperindex-consumer
```

### Hypercerts lexicons

```bash
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons
```

Direct directory fallback:

```bash
npx skills add https://github.com/hypercerts-org/hypercerts-lexicon/tree/main/.agents/skills/building-with-hypercerts-lexicons
```

## Useful flags

- `--list` lists skills in the source without installing them.
- `--skill <name>` installs one named skill from a multi-skill repository.
- `-g` installs globally instead of in the current project.
- `-a <agent>` targets a specific agent.
- `-y` skips prompts for non-interactive installs.
- `--all` installs all discovered skills to all detected agents without prompts.

## Examples

List skills before installing:

```bash
npx skills add hypercerts-org/ePDS --list
npx skills add GainForest/hyperindex --list
npx skills add hypercerts-org/hypercerts-lexicon --list
```

Install all current Hypercerts component skills globally for Codex:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login -g -a codex -y
npx skills add GainForest/hyperindex --skill hyperindex-consumer -g -a codex -y
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons -g -a codex -y
```
