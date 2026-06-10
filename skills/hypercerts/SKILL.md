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

If repository-wide discovery fails, install from the direct skill directories:

```bash
npx skills add https://github.com/hypercerts-org/ePDS/tree/main/.agents/skills/epds-login
npx skills add https://github.com/GainForest/hyperindex/tree/main/.agents/skills/hyperindex-consumer
npx skills add https://github.com/hypercerts-org/hypercerts-lexicon/tree/main/.agents/skills/building-with-hypercerts-lexicons
```

## More detail

- [Install reference](references/install.md)
- [Skill map](references/skill-map.md)
- [Contribution checklist](references/contribution-checklist.md)
