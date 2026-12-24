# Top Set

A lifting-first fitness game and installable PWA. People log workouts, follow their lifting progress, compete with friends in groups and get monthly PDF training reports, and an interrupted workout can be recovered after the app is closed or loses its connection.

[Live app](https://topset2026.netlify.app) · [Case study](https://stefansaladino.pages.dev/work/top-set/) · [Engineering docs](docs/README.md)

<img src="https://raw.githubusercontent.com/StefanSaladino/Personal-portfolio/main/public/projects/top-set-active-workout.jpeg" alt="Top Set active workout screen showing a barbell bench press set with weight and repetitions" width="300">

## What it does

- **Workout logging:** sets, reps and load for lifts, plus Supersets, Drop Sets, Pyramids and cardio as an accessory.
- **Progress:** per-exercise history and estimated one-rep maxes, weekly and monthly lifting summaries, and muscle-volume analytics.
- **Training programs:** personalized programs with adaptive progression and a printable program PDF.
- **Competition and social:** groups, standings, badges, group chat, reactions and a global leaderboard.
- **Reports:** monthly training-review PDFs generated with `pdf-lib`, stored privately and downloaded through short-lived signed links.
- **Administration:** platform admin tools for accounts, moderation, messaging and capacity monitoring.

## How it's built

React 19 · TypeScript · Vite · Supabase (PostgreSQL, Auth, Storage, RPCs, Row Level Security, Edge Functions) · IndexedDB · Vitest · React Testing Library · Playwright · pgTAP · Netlify

```text
React / TypeScript / Vite PWA
            ↓
screen + feature components
            ↓
focused hooks / controllers
            ↓
feature services / repositories
            ↓
Supabase Auth / Postgres / Storage / RPC / Edge Functions
```

Pure scoring and validation rules live in `src/domain/` with no React or Supabase dependency. Screens never write scoring or progression directly; those actions go through guarded database functions. [Architecture](docs/ARCHITECTURE.md) has the full picture.

## Engineering challenges

- **Fair scoring.** Raw strength can't decide who wins, so the `lifting-v1` model scores a qualifying workout, exercises completed, exercises improved and a small cardio bonus, and caps each day at 125 XP. Scoring and personal bests are owned by the server, not the browser. See [domain rules](docs/DOMAIN-RULES.md).
- **Workouts that survive interruptions.** The active session is kept in IndexedDB, and server writes are idempotent with revision checks, so an offline retry can't duplicate a workout or its XP and a conflict fails visibly instead of overwriting.
- **Advanced sets without a second data model.** Drop Sets and Pyramids are one logical set with ordered stages, so history, recovery and scoring keep working unchanged.
- **Analytics kept apart from scoring.** Muscle-volume analytics are versioned separately from XP, so the methodology can improve without changing anyone's score.

## Testing and security

- Row Level Security and database functions enforce who can read and change each record. Rollback-safe pgTAP tests cover those rules in `supabase/tests/`.
- Vitest unit and integration tests cover domain logic, services, hooks and screens.
- Playwright runs browser flows on desktop Chromium, Android-class Chromium and iPhone-class WebKit, including offline recovery and PWA install behaviour.
- GitHub Actions runs `npm run validate` (typecheck, unit and integration tests, build with a bundle-size check, and a migration and database-test contract check) on every pull request. See [CI validation](docs/CI-VALIDATION.md).
- Only browser-safe values go in `VITE_*` variables. See [environment](docs/ENVIRONMENT.md).

## Project status

Published and in active development at version 1.2.1. Phase 19 (muscle-volume analytics and monthly reports) is complete. Phase 20 adds personalized training programs; its program screens, printable plans and first-run tutorial are built, and the full release check is in progress. The [roadmap](docs/ROADMAP.md) and [changelog](CHANGELOG.md) have the details.

## Run it locally

Requires Node.js 20+ and npm; CI uses Node.js 24.

```bash
npm ci
cp .env.example .env.local   # PowerShell: Copy-Item .env.example .env.local
npm run dev
```

Top Set uses a hosted Supabase project, so Docker and a local Supabase stack aren't needed. See [Supabase setup](docs/SUPABASE-SETUP.md).

## Engineering guide

| Reference | What to inspect |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | Runtime layers and feature ownership |
| [Database](docs/DATABASE.md) | Authorization, data integrity and migration boundaries |
| [Domain rules](docs/DOMAIN-RULES.md) | Scoring and versioned analytical methodology |
| [Maintainer guide](docs/MAINTAINER-GUIDE.md) | High-risk modules, offline replay and change workflow |
| [CI validation](docs/CI-VALIDATION.md) | Local, database and browser acceptance |
| [Documentation index](docs/README.md) | Current references and historical phase records |

```text
src/                 React application, domain logic, features, PWA code
supabase/migrations/ immutable versioned database migrations
supabase/tests/      rollback-safe pgTAP database/RLS tests
supabase/functions/  trusted server-side Edge Function boundaries
tests/e2e/           Playwright browser flows
scripts/             repository validation and release guardrails
docs/                canonical technical docs + historical phase records
```

Contribution rules are in [CONTRIBUTING.md](CONTRIBUTING.md).
