# Hypercerts Skill Map

Use this map to choose the smallest focused skill for a user's task.

## `epds-login`

Install:

```bash
npx skills add hypercerts-org/ePDS --skill epds-login
```

Source:

https://github.com/hypercerts-org/ePDS/tree/main/.agents/skills/epds-login

Use for:

- ePDS login
- AT Protocol OAuth against an ePDS instance
- passwordless OTP login
- email-first auth flows
- PAR, PKCE, and DPoP implementation details
- `@atproto/oauth-client-node`
- client metadata setup for confidential or public OAuth clients

## `hyperindex-consumer`

Install:

```bash
npx skills add GainForest/hyperindex --skill hyperindex-consumer
```

Source:

https://github.com/GainForest/hyperindex/tree/main/.agents/skills/hyperindex-consumer

Use for:

- Hypercerts Hyperindex GraphQL queries
- hosted indexer endpoints
- `org.hypercerts.*` records
- `app.certified.*` records
- filters, pagination, sorting, and consumer query workflows
- production, staging, or label test Hyperindex endpoint selection

## `building-with-hypercerts-lexicons`

Install:

```bash
npx skills add hypercerts-org/hypercerts-lexicon --skill building-with-hypercerts-lexicons
```

Source:

https://github.com/hypercerts-org/hypercerts-lexicon/tree/main/.agents/skills/building-with-hypercerts-lexicons

Use for:

- building downstream applications with Hypercerts lexicons
- using `@hypercerts-org/lexicon`
- reading and writing Hypercerts records on AT Protocol
- generated TypeScript types and validators
- schema package entry points and release consumption guidance
