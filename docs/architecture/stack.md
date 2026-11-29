# Stack

**For the agent:** read before writing code. This file is the AI Unified Process record of the technical layers,
independent of how the team documents its architecture. The Layers table says which layer skill builds and tests
each technical layer: `/use-case-implement` runs the Skill column bottom-up, `/use-case-test` runs the Test skill
column from the integration layer up, and `/use-case-coverage` searches for the markers in the last table.

**Last updated:** 2026-11-29

## Layers

| Layer       | Technology                                                        | Skill | Test skill | Location                    |
|-------------|-------------------------------------------------------------------|-------|------------|-----------------------------|
| Migration   | Drizzle Kit migrations applied to Cloudflare D1 with Wrangler     | –     | –          | `packages/core/drizzle/`    |
| Persistence | Drizzle ORM on Cloudflare D1; source document files in Cloudflare R2 | –  | –          | `packages/core/src/db/`     |
| Client      | AI Service adapters: Claude Agent SDK (Claude Code) and DeepSeek API | –  | –          | `apps/cli/src/ai/`          |
| Service     | TypeScript modules: business rules, rule engine interface, generation queue | – | –     | `packages/core/src/`        |
| API         | Next.js route handlers for the generation command                 | –     | –          | `apps/web/app/api/`         |
| UI          | Next.js App Router with server actions, on Cloudflare Workers (OpenNext) | – | –       | `apps/web/app/`             |
| E2E         | Playwright                                                        | –     | –          | `apps/web/e2e/`             |

**Integration layer:**

| Use case offered through | Tested in | Test skill |
|--------------------------|-----------|------------|
| UI                       | Service   | –          |
| API                      | API       | –          |
| Service                  | Service   | –          |

The UI calls the service modules directly through server actions; it has no API layer of its own. The API layer
exists only for the generation command on the learner's computer, which pulls requests from the generation queue and
pushes results back. A use case offered through the UI is tested in the service layer against a local D1 database
(Vitest with the Cloudflare Workers pool), so its UI code is not the integration layer. No layer skill is installed:
`/use-case-implement` builds every layer from its own knowledge.

**E2E scope:** Test cases only

`Test cases only`: browser tests are written for the journeys alone, and a use case is tested in its integration
layer.

## External systems

| System     | Contract                                                         | Location                 |
|------------|------------------------------------------------------------------|--------------------------|
| AI Service | – (Claude Agent SDK for Claude Code; OpenAI-compatible DeepSeek chat API) | `apps/cli/src/ai/` |

The AI Service runs only inside the generation command on the learner's computer (C-004, C-013); the hosted
application never calls it. Both adapters implement one port, chosen by UC-007.

## Module layout

A pnpm workspace with one hosted application, one local command, and shared code:

- `apps/web` — the Next.js application deployed to Cloudflare Workers with OpenNext; pages and server actions in
  `app/`, the generation API in `app/api/`, Playwright journeys in `e2e/`.
- `apps/cli` — the generation command (`practica generate`) run on the learner's computer; it calls the generation
  API with a Cloudflare Access service token and the AI Service through its adapters.
- `packages/core` — the business logic shared by both: Drizzle schema and migrations, services, the generation
  queue, and the domain pack interface; tests next to the code as `*.test.ts`.
- `packages/domain-packs/<name>` — one folder per domain pack with its rules, rule engine, and exercise generators
  (NFR-020); none in the first release.

## API contract

Code-first and internal: the only client is `apps/cli`. JSON over HTTPS under `/api/generation/`, protected by
Cloudflare Access (service token for the command). Errors use RFC 9457 Problem Details. Request and response shapes
are Zod schemas in `packages/core/src/generation/contract.ts`, shared by both sides; no OpenAPI document is
published.

## Commands

| Purpose            | Command                                   |
|--------------------|-------------------------------------------|
| Build              | `pnpm build`                              |
| Unit tests         | `pnpm test`                               |
| Integration tests  | `pnpm test:integration`                   |
| End-to-end tests   | `pnpm --filter web exec playwright test`  |
| Local development  | `pnpm --filter web dev`                   |
| Database migration | `pnpm --filter core db:migrate`           |
| Deploy             | `pnpm --filter web deploy`                |
| Generation run     | `pnpm --filter cli start generate`        |

## Markers

Each layer skill keeps its own rows here: on every run it checks that the rows for its layer match its marker
reference and corrects them. Do not edit the rows by hand; rerun the layer skill instead.

| Layer | Skill | Kind | Marker to grep for |
|-------|-------|------|--------------------|
| All   | –     | Code | `// UC-XXX BR-YYY:` directly above the method, query condition, or validator that enforces the rule |
