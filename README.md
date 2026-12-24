# Top Set

Top Set is a lifting-first fitness game and installable PWA built with React, TypeScript, Vite, and Supabase. It combines durable workout logging, lifting progression, groups/competition, badges, social features, offline recovery, platform administration, and performance-aware muscle-volume intelligence.

The active product scoring model is `lifting-v1`. Lifting is primary; cardio is an accessory bonus. Versioned muscle-volume analytics are separate from XP/scoring; v1 remains readable and v2 adds granular muscle categories. The deployed methodology is determined by the database configuration. See [`docs/DOMAIN-RULES.md`](docs/DOMAIN-RULES.md) for the authoritative domain rules.

## Current development status

The checked-in package version is **1.2.1**. Phase 19 is complete; program UI/PDF and personalization (20.6) are implemented, and the 20.7 tutorial is recorded in the changelog. The full regression, safety and release checkpoint remains subject to verification; a package version or implemented feature is not itself proof of hosted deployment or acceptance.

The completed Phase 19 release includes completed-period Reports UI, idempotent frozen monthly source snapshots, deterministic development QA, real `pdf-lib` PDF generation, hosted workout-to-report E2E validation, verified private latest-PDF retention with short-lived signed downloads, and measured capacity/security validation. Long-term structured snapshots plus latest-only PDF retention remain the shipped retention contract; destructive workout-history cleanup is deferred.

See [`docs/ROADMAP.md`](docs/ROADMAP.md) for the milestone view, the completed Phase 19 release, and the active Phase 20 checkpoint.

## Engineering guide

| Reference | What to inspect |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Runtime layers and feature ownership |
| [Database](docs/DATABASE.md) | Authorization, data integrity and migration boundaries |
| [Domain rules](docs/DOMAIN-RULES.md) | Scoring and versioned analytical methodology |
| [Maintainer guide](docs/MAINTAINER-GUIDE.md) | High-risk modules, offline replay and change workflow |
| [CI validation](docs/CI-VALIDATION.md) | Local, database and browser acceptance |

## Stack

- React 19 + TypeScript
- Vite
- Supabase Auth, PostgreSQL, Storage, RPCs, RLS, and Edge Functions
- IndexedDB-backed workout recovery
- Vitest + React Testing Library
- Playwright across desktop Chromium, Android-class Chromium, and iPhone-class WebKit
- `pdf-lib` for generated monthly training-review PDFs
- Netlify hosting configuration

## Local development

Requirements: Node.js 20+ and npm; use Node.js 24 to match the checked-in CI workflow.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

On PowerShell:

```powershell
npm ci
Copy-Item .env.example .env.local
npm run dev
```

Populate `.env.local` only with browser-safe values described in [`docs/ENVIRONMENT.md`](docs/ENVIRONMENT.md). Never place service-role keys, database passwords, provider tokens, or other secrets in `VITE_*` variables.

Top Set uses a **hosted-first Supabase workflow**. Docker and a local Supabase stack are not required by the supported development path. See [`docs/SUPABASE-SETUP.md`](docs/SUPABASE-SETUP.md).

## Validation

The canonical validation contract is [`docs/CI-VALIDATION.md`](docs/CI-VALIDATION.md). Use focused tests while developing a slice, then run the applicable full acceptance/release gate before closing a phase or release checkpoint.

Phase 19 report validation included the training-report model, service, hook, screen, QA-fixture, and PDF tests. The synthetic stress fixture also re-opens its generated PDF with `pdf-lib` and requires at least three pages, so pagination is tested rather than only the PDF file signature.

## Repository layout

```text
src/                 React application, domain logic, features, PWA code
supabase/migrations/ immutable versioned database migrations
supabase/tests/      rollback-safe pgTAP database/RLS tests
supabase/functions/  trusted server-side Edge Function boundaries
tests/e2e/           Playwright browser flows
scripts/             repository validation and release guardrails
docs/                canonical technical docs + historical phase records
```

## Documentation

Start with [`docs/README.md`](docs/README.md). It identifies the source of truth for each topic and distinguishes current reference documents from historical phase records.

Repository history belongs in Git and `CHANGELOG.md`. One-off patch manifests, handoff text files, hotfix READMEs, and duplicated validation instructions should not be committed.

## Maintainer handoff

For architecture boundaries, change recipes, generated-file rules, Phase 20 ownership, and the "do not casually change this" list, read [`docs/MAINTAINER-GUIDE.md`](docs/MAINTAINER-GUIDE.md) before making cross-cutting changes.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for architecture boundaries, small-slice delivery rules, migration discipline, documentation policy, and release expectations.
