# OpenClaw Platform (moltcompany)

A Next.js 14 SaaS platform for one-click deployment of private OpenClaw AI assistant instances on AWS EC2. Users authenticate with Google via Supabase Auth, configure their AI model and API keys, and the platform automatically provisions a dedicated EC2 instance running Docker containers with OpenClaw.

## Tech Stack

- **Language:** TypeScript
- **Framework:** Next.js 14 (App Router)
- **Database & Auth:** Supabase (PostgreSQL + Google OAuth)
- **Infrastructure:** AWS EC2 via `@aws-sdk/client-ec2`
- **Payments:** Stripe (integrated but currently commented out for testing)
- **UI:** React 18, Tailwind CSS
- **Analytics:** Vercel Analytics
- **Teams bridge:** Dockerized service in `teams-bridge/`

## Setup

```bash
npm install
```

Required environment variables (`.env.local`):

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=

STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=

NEXTAUTH_URL=
NEXTAUTH_SECRET=
```

Database migrations are in `supabase/migrations/` and SQL files at the root (apply in numeric order). The `supabase/` directory also contains a `config.toml` for local Supabase CLI usage.

## Build / Run / Test

```bash
# Development server
npm run dev

# Production build
npm run build

# Start production server
npm run start

# Lint
npm run lint
```

No test suite is configured.

## Project Structure

```
app/                    Next.js App Router pages and API routes
  api/
    deploy/route.ts     POST — launches a new EC2 instance
    clone/              Clone/copy instance API
    companions/         Companion bot management API
    skills/             Skills API
    (other routes)
  dashboard/            User dashboard (shows running instances)
  deploy/               Deployment form (model, API key, Telegram token)
  companions/           Companion management UI
  login/                Auth (Google OAuth via Supabase)
  onboarding/           New user onboarding flow
  (other pages)
components/             Reusable React components
  AuthProvider.tsx      Supabase auth context
  DeployButton.tsx      One-click deploy trigger
  BotCard.tsx / BotGrid.tsx
  CompanionCard.tsx
  (other components)
lib/                    Shared utilities and service clients
  aws.ts                AWS SDK client + EC2 launch logic
  supabase.ts           Supabase server-side client
  supabase-browser.ts   Supabase browser-side client
  stripe.ts             Stripe client
  auth.ts               Auth helpers
  bots.ts               Bot management logic
  encryption.ts         Credential encryption utilities
  skills.ts             Skills management
  sanitize.ts           Input sanitization
supabase/
  config.toml           Supabase CLI config
  migrations/           Database migration files
  seed.sql              Seed data
supabase-migration*.sql Additional migration files (v2–v4, teams)
teams-bridge/           Dockerized Teams integration bridge
scripts/                Utility scripts
output/                 Build/export output
public/                 Static assets
```

## Architecture & Key Files

- **`lib/aws.ts`** — core EC2 provisioning logic; launches `m7i-flex.large` instances with user-data scripts that start Docker and configure OpenClaw containers.
- **`app/api/deploy/route.ts`** — the main deploy endpoint; creates the Supabase instance record then calls `lib/aws.ts`.
- **`lib/supabase.ts` / `lib/supabase-browser.ts`** — server vs. browser Supabase clients; use the correct one per context.
- **`lib/encryption.ts`** — encrypts user API keys before storing; always use this, never store keys in plaintext.
- **Database migrations** — apply `supabase-migration.sql` first, then v2–v4 in order, then run `supabase/migrations/` via the Supabase CLI.

## Conventions & Notes for Agents

- App Router only — all pages/routes are under `app/`; no Pages Router.
- Never store user API keys (Anthropic/OpenAI/Gemini) in plaintext; always go through `lib/encryption.ts`.
- EC2 instances expose port 8080 (OpenClaw UI) and 22 (SSH); security group config lives in `lib/aws.ts`.
- Stripe payment integration is present but commented out — do not remove it, just leave it disabled until explicitly activated.
- `teams-bridge/` is a separate Dockerized service; it has its own `Dockerfile` and is not part of the Next.js app.
- No test runner is configured; `npm test` will fail.
- The `supabase/` directory supports local development with the Supabase CLI (`supabase start`).
- Multiple SQL migration files exist at root level in addition to `supabase/migrations/` — keep them in sync.
