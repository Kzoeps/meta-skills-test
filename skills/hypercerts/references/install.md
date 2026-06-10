# Installing Hypercerts Skills

Read this file when installing focused Hypercerts skills, handling install failures, or locating installed skills.

Use `npx skills add` to install focused Hypercerts skills into whichever supported agent the user chooses.

## Current skills

### ePDS login

For humans, the normal install command is fine:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login
```

For automated agents, scripts, CI jobs, or other non-interactive environments, include `--yes`:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login --yes
```

Direct directory fallback:

```bash
npx skills add https://github.com/hypercerts-org/ePDS/tree/main/.agents/skills/epds-login --yes
```

### Hyperindex consumer queries

```bash
npx skills add GainForest/hyperindex --skill hyperindex-consumer
```

Direct directory fallback:

```bash
npx skills add https://github.com/GainForest/hyperindex/tree/main/.agents/skills/hyperindex-consumer --yes
```

### Hypercerts lexicons

```bash
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons
```

Direct directory fallback:

```bash
npx skills add https://github.com/hypercerts-org/hypercerts-lexicon/tree/main/.agents/skills/building-with-hypercerts-lexicons --yes
```

## Agent/non-interactive install

When installing skills from an automated agent, script, CI job, or any other non-interactive environment, always prefer `--yes` to avoid prompts.

Without `--yes`, the installer may wait for interactive input, such as where to install the skill. Agents and scripts can get stuck or time out when that happens.

## Direct-directory fallback install

If installing from the named source repository does not work, install directly from the skill directory and still include `--yes` in non-interactive environments.

## Locate the installed skill

Do not assume a specific agent runtime, project layout, or installation path. If you are unsure where the skill was installed, locate its `SKILL.md` with:

```bash
find . "$HOME" -path '*/skills/epds-login/SKILL.md' 2>/dev/null
```

For other skills, replace `epds-login` with the skill name:

```bash
find . "$HOME" -path '*/skills/<skill-name>/SKILL.md' 2>/dev/null
```

## After installing

Read the installed focused skill's `SKILL.md` before continuing.

The meta-skill only helps identify and install the right focused skill. It does not contain the full task instructions itself. After installation, follow the focused skill's own instructions.

## Example workflow

For any focused Hypercerts skill:

1. Choose the focused skill from the skill map.
2. Install it with `--yes` when working from an automated agent, script, CI job, or any other non-interactive environment.
3. If the named source repository install fails, retry with the direct-directory fallback install.
4. Locate the installed `SKILL.md` if needed.
5. Read the focused skill's `SKILL.md`.
6. Continue using that focused skill's own instructions.

## Useful flags

- `--list` lists skills in the source without installing them.
- `--skill <name>` installs one named skill from a multi-skill repository.
- `-g` installs globally instead of in the current project.
- `-a <agent>` targets a specific agent.
- `-y` / `--yes` skips prompts for non-interactive installs.
- `--all` installs all discovered skills to all detected agents without prompts.

## Examples

List skills before installing:

```bash
npx skills add hypercerts-org/ePDS --list
npx skills add GainForest/hyperindex --list
npx skills add hypercerts-org/hypercerts-lexicon --list
```

Install all current Hypercerts component skills globally for a selected agent. Replace `your-agent` with the agent name accepted by the Skills CLI:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login -g -a your-agent --yes
npx skills add GainForest/hyperindex --skill hyperindex-consumer -g -a your-agent --yes
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons -g -a your-agent --yes
```
