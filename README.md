# (Project) ContribuTrack — IoT & AI Contribution Analytics

[![CI](https://github.com/kasanket64-prog/contributrack/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/kasanket64-prog/contributrack/actions/workflows/ci.yml)

ContribuTrack is a team-workspace prototype combining session records, document metrics and device observations with contribution scoring. Scores are indicators for review, not validated measures of individual effort or fairness.

## Product design and research

ContribuTrack originated as a portable device and web application concept for reviewing participation in group activities. The current software includes a local demo and a device-observation interface; physical hardware integration has not been verified.

- [Hardware concept and architecture](docs/hardware-design.md)
- [Original user journey](docs/user-journey.md)
- [Preliminary user testing](research/user-testing.md)
- [Security and responsible data handling](SECURITY.md)

## Quick Start (Zero-Config Local Demo Mode)

The app works immediately out of the box with no external accounts or API keys required. When `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are not set, ContribuTrack automatically boots into **Local Demo Mode**:

- Pre-seeded workspace (team members, active/paused sessions, sensor readings, documents, and insights)
- Full CRUD, biometric photo/voice uploads (IndexedDB), live simulated IoT readings, and deterministic rule-based scoring
- One-click **Quick Demo Sign In** on the login screen (`demo@contributrack.app` / `demo1234`), or create your own local account

```bash
npm ci
npm run dev
```

You can reset or wipe the local demo workspace anytime under **Settings → General → Local Demo Workspace**.

## Connecting to Supabase + AI Providers

1. Create a Supabase project and copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
   Fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.

2. Apply database migrations and deploy the Edge Functions (`iot-data` and `analyze-contribution`):
   ```bash
   supabase db push
   supabase functions deploy iot-data
   supabase functions deploy analyze-contribution
   ```

3. (Optional) Configure an AI provider secret for the Edge Functions — provider availability and quotas vary:
   - `GEMINI_API_KEY` (Google AI Studio — `gemini-2.5-flash`)
   - `GROQ_API_KEY` (Groq — `llama-3.3-70b-versatile`)
   - `ANTHROPIC_API_KEY` (Anthropic Claude)

   ```bash
   supabase secrets set GEMINI_API_KEY=your_key_here
   ```

   If no AI provider key is configured (or if an API call fails), both Edge Functions automatically fall back to the built-in deterministic rule-based scorer (`supabase/functions/_shared/scoring.ts`).

## Scripts

- `npm run dev` — Start Vite development server
- `npm run typecheck` — Run TypeScript type checking
- `npm run lint` — Run ESLint
- `npm run build` — Build production bundle into `dist/`

## Architecture

```mermaid
flowchart LR
    UI[React workspace] --> MODE{Backend mode}
    MODE --> LOCAL[Local demo storage]
    MODE --> SB[Supabase client]
    SB --> DB[(PostgreSQL)]
    SB --> FN[Edge functions]
    FN --> DB
```

## Verification and limitations

Run `npm test`, `npm run typecheck`, `npm run lint` and `npm run build` from the repository root. These commands are provided by package.json; results have not been reproduced in this update. Use synthetic observations in the demo. Voice, expression and biometric records require consent, strict access controls and defined retention. Do not use contribution scores as a sole basis for grading or employment decisions.
