---
name: hypercerts
description: Find and install Hypercerts agent skills for ePDS login, Hyperindex GraphQL querying, Hypercerts lexicons, ATProto records, and related developer workflows. Use when the user asks about Hypercerts, ePDS auth, ATProto OAuth, Hyperindex, org.hypercerts.* records, app.certified.* records, lexicons, or which Hypercerts skill to install.
---

# Hypercerts Skills

This is a meta-skill for discovering and installing focused Hypercerts agent skills.

Use this skill when a user asks about Hypercerts but the right focused skill is not installed yet, or when they ask which Hypercerts skill they need.

Do not try to invoke another skill by name from this skill. The portable Agent Skills format does not define cross-skill invocation. Instead:

1. Identify the focused skill that matches the task.
2. If the user wants to install it, use the `npx skills add` command for that source repository.
3. After installation, rely on the installed skill's own `description` and instructions for future matching.

## Skill map

| User task | Install this skill | Source repository |
| --- | --- | --- |
| Implement ePDS login, AT Protocol OAuth, OTP login, email-first auth, PAR, PKCE, DPoP, or `NodeOAuthClient` flows | `epds-login` | `hypercerts-org/ePDS` |
| Query Hypercerts Hyperindex GraphQL, read `org.hypercerts.*` or `app.certified.*` records, build filters, pagination, or sorting | `hyperindex-consumer` | `GainForest/hyperindex` |
| Build applications with Hypercerts lexicons, consume `@hypercerts-org/lexicon`, or read/write Hypercerts records on AT Protocol | `building-with-hypercerts-lexicons` | `hypercerts-org/hypercerts-lexicon` |

## Install commands

List available ePDS skills:

```bash
npx skills add hypercerts-org/ePDS --list
```

Install the ePDS login skill:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login
```

### Agent/non-interactive install

When installing skills from an automated agent, script, CI job, or any other non-interactive environment, always prefer `--yes` to avoid prompts:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login --yes
```

Without `--yes`, the installer may wait for interactive input, such as where to install the skill. Agents and scripts can get stuck or time out when that happens.

List available Hyperindex skills:

```bash
npx skills add GainForest/hyperindex --list
```

Install the Hyperindex consumer skill:

```bash
npx skills add GainForest/hyperindex --skill hyperindex-consumer
```

List available Hypercerts lexicon skills:

```bash
npx skills add hypercerts-org/hypercerts-lexicon --list
```

Install the Hypercerts lexicon skill:

```bash
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons
```

## Direct-directory fallback install

If installing from the named source repository does not work, install directly from the skill directory and still include `--yes` in non-interactive environments:

```bash
npx skills add https://github.com/hypercerts-org/ePDS/tree/main/.agents/skills/epds-login --yes
npx skills add https://github.com/GainForest/hyperindex/tree/main/.agents/skills/hyperindex-consumer --yes
npx skills add https://github.com/hypercerts-org/hypercerts-lexicon/tree/main/.agents/skills/building-with-hypercerts-lexicons --yes
```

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

## More detail

- [Install reference](references/install.md)
- [Skill map](references/skill-map.md)
- [Contribution checklist](references/contribution-checklist.md)
