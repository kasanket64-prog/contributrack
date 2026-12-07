# (Project) ContribuTrack — IoT & AI Contribution Analytics

[![README views](https://hits.sh/github.com/kasanket64-prog/contributrack.svg?label=README%20views)](https://hits.sh/github.com/kasanket64-prog/contributrack/)

<sub>Third-party README hit counter; not GitHub unique visitors or historical traffic.</sub>

ContribuTrack is a team-workspace prototype combining session records, document metrics and device observations with contribution scoring. Scores are indicators for review, not validated measures of individual effort or fairness.


## At a glance

| Question | Answer |
| --- | --- |
| What does it demonstrate? | A reviewable record of team activity from multiple evidence sources |
| Can I run it without credentials? | Yes, the local browser demo is the recommended evaluation path |
| Is the IoT device verified? | No; the hardware concept and software simulator are separate |
| Are scores objective measures of effort? | No; they are review indicators with important validity limitations |

## Contents

- [Problem and product scope](#problem-and-product-scope)
- [Interviewer walkthrough](#interviewer-walkthrough)
- [Hardware and software boundary](#hardware-and-software-boundary)
- [Technology and repository map](#technology-and-repository-map)
- [Quick start](#quick-start-zero-config-local-demo-mode)
- [Architecture](#architecture)
- [Verification and limitations](#verification-and-limitations)

## Problem and product scope

Team projects often leave contribution records scattered across documents, meetings and informal recollections. ContribuTrack provides a workspace for collecting those records and reviewing indicators together. It does not establish objective effort or fairness from voice, facial expression or presence.

| Module | Purpose |
| --- | --- |
| Workspace and members | Organize participants and shared project context |
| Sessions | Record group activity and session history |
| Documents | Review document-related evidence and metrics |
| Device workspace | Inspect simulated IoT observations and device records |
| Dashboard | Review contribution indicators and summaries |
| Settings | Configure the workspace and reset local demo data |

## Interviewer walkthrough

1. Start the local demo using the commands below and choose Quick Demo Sign In.
2. Inspect the seeded team workspace and session records.
3. Review document evidence and simulated device observations.
4. Compare the dashboard indicators with their underlying records; do not interpret a score as verified effort.
5. Reset the local workspace in Settings to repeat the demonstration with synthetic data.

### Engineering choices and trade-offs

| Choice | Benefit | Limitation |
| --- | --- | --- |
| Browser demo without external credentials | Reproducible first-run walkthrough | Does not validate connected infrastructure |
| Supabase-backed alternative | Separates persistent storage and server-side analysis | Requires deployment, access-control and privacy verification |
| Deterministic scoring fallback | Allows analysis when an optional AI provider fails | Consistency is not evidence of fairness or accuracy |
| Simulated device input | Enables software development without physical hardware | Cannot establish sensor accuracy or battery endurance |

The preliminary five-person study is documented in [research/user-testing.md](research/user-testing.md); raw measurements and detection denominators are unavailable. The [technical manuscript](docs/technical-manuscript.md) separates this historical evidence from proposed validation. See [citation metadata](CITATION.cff) and [release gates](docs/release-preparation.md) for publication status.

## Hardware and software boundary

```mermaid
flowchart LR
    H[Proposed camera and sensor device] -.-> I[Device data interface]
    S[Device simulator] --> I
    I --> B[Backend or local demo]
    D[Document evidence] --> B
    B --> R[Contribution indicators]
    R --> U[Human review]
```

The physical device design is documented separately in [hardware design](docs/hardware-design.md). The simulator is not proof of a working physical integration.

## Technology and repository map

| Area | Implementation |
| --- | --- |
| User interface | React, TypeScript, Vite, Tailwind CSS |
| Local mode | Browser storage and simulated observations |
| Connected mode | Supabase database, authentication and edge functions |
| Analysis | Deterministic scoring with optional AI providers |
| Tests | Vitest, TypeScript and ESLint |

The application source is under src/, database migrations and edge functions under supabase/, and research and hardware notes under research/ and docs/. The [preliminary study](research/user-testing.md) records historical findings from five participants, with methodological limitations. The [user journey](docs/user-journey.md) describes the original design intent. See [Actions](https://github.com/kasanket64-prog/contributrack/actions) for actual CI results. Dependency remediation remains open; avoid untrusted documents until the relevant security issues are addressed.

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

- `npm test` — Run Vitest regression tests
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
