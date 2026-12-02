<div align="center">

<h1>AI-Powered Text-to-Speech &amp; Voice Cloning Platform</h1>

<p>Full-stack, multi-tenant AI audio studio for expressive speech synthesis and zero-shot voice cloning.</p>

<p>Built with Next.js 16, React 19, TypeScript, tRPC, Prisma, Clerk, Cloudflare R2, Polar, and Chatterbox TTS.</p>

<p>
  <img src="https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Prisma-Postgres-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Clerk-Organizations-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk" />
  <img src="https://img.shields.io/badge/Cloudflare_R2-Storage-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare R2" />
  <img src="https://img.shields.io/badge/Polar-Metered_Billing-000000?style=for-the-badge&logo=polar&logoColor=white" alt="Polar" />
</p>

</div>

---

## Overview

This platform is a full-stack, multi-tenant AI audio studio for speech synthesis and zero-shot voice cloning. It pairs a responsive Next.js web application and type-safe tRPC API with a serverless GPU inference backend powered by [Chatterbox TTS](https://github.com/resemble-ai/chatterbox) on [Modal](https://modal.com).

Organizations can synthesize expressive speech from text using fine-grained generation controls, clone custom voices from uploaded or recorded audio samples, manage voice libraries, replay past generations on an interactive waveform player, and meter usage with Polar.

## Features

- **Expressive Text-to-Speech** — Synthesize natural speech up to 5,000 characters with tunable controls for Creativity (`temperature`), Voice Variety (`topP`), Expression Range (`topK`), and Natural Flow (`repetitionPenalty`).
- **Zero-Shot Voice Cloning** — Upload an audio file (up to 20 MB) or record directly in the browser (10 seconds minimum) to create custom organization voices without model fine-tuning.
- **Built-in Voice Library** — Includes 20 pre-configured system voices across 12 categories (`Audiobook`, `Conversational`, `Customer Service`, `Narrative`, `Characters`, `Podcast`, `Advertising`, `Voiceover`, `Corporate`, `Meditation`, `Motivational`, and `General`) and 5 locales (`en-US`, `en-GB`, `en-IN`, `en-AU`, `ru-RU`).
- **Interactive Waveform Player** — Powered by WaveSurfer.js with timeline scrubbing, play/pause controls, and one-click WAV downloads.
- **Generation History** — Automatically persists generated audio to Cloudflare R2 and tracks voice metadata and synthesis parameters in PostgreSQL.
- **Multi-Tenant Organizations** — Authentication, team management, and strict per-organization data isolation powered by Clerk Organizations.
- **Usage-Based Billing** — Pay-as-you-go metering and customer portal integration via Polar for both TTS character usage and custom voice creation.
- **Observability & Error Tracking** — Integrated Sentry monitoring across client, server, and edge runtimes.
- **Responsive Design** — Adaptive desktop and mobile layouts with drawers, quick-action prompt starters, and collapsible navigation.

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | Next.js 16 (App Router), React 19, TypeScript |
| **Styling & UI** | Tailwind CSS v4, shadcn/ui, Radix UI, Lucide Icons, WaveSurfer.js |
| **API & State** | tRPC v11, TanStack React Query, TanStack React Form, Zod, nuqs |
| **Database** | PostgreSQL with Prisma ORM (`@prisma/adapter-pg`) |
| **Authentication** | Clerk (with Organizations enabled) |
| **Object Storage** | Cloudflare R2 (`@aws-sdk/client-s3`) |
| **TTS Inference** | Chatterbox Turbo TTS (`chatterbox-tts`) hosted on Modal (NVIDIA A10G GPU) |
| **Billing** | Polar SDK (`@polar-sh/sdk`) with metered usage events |
| **Monitoring** | Sentry (`@sentry/nextjs`) |

## Prerequisites

- **Node.js** `20.9` or later
- **PostgreSQL** database (e.g., [Prisma Postgres](https://www.prisma.io/postgres), Neon, or self-hosted Postgres)
- **[Clerk](https://clerk.com)** application with **Organizations** enabled
- **[Cloudflare R2](https://developers.cloudflare.com/r2/)** bucket and S3 API credentials
- **[Modal](https://modal.com)** account (for serverless GPU TTS inference)
- **[Polar](https://polar.sh)** account (for metered billing)
- **[Sentry](https://sentry.io)** project *(optional, for error monitoring)*

## Getting Started

### 1. Clone and install dependencies

```bash
git clone https://github.com/sohilsharma0910/ai-powered-text-to-speech-and-voice-cloning-platform.git
cd ai-powered-text-to-speech-and-voice-cloning-platform
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Update `.env` with your credentials:

- **Database**: `DATABASE_URL`
- **Clerk**: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` (default Clerk auth routes are pre-configured)
- **Cloudflare R2**: `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_TOKEN`
- **Polar**: `POLAR_ACCESS_TOKEN`, `POLAR_SERVER` (`sandbox` or `production`), `POLAR_PRODUCT_ID`, and meter names
- **Chatterbox API**: `CHATTERBOX_API_URL`, `CHATTERBOX_API_KEY`, `HF_ACCESS_TOKEN`
- **App & Sentry**: `APP_URL`, and optional `SENTRY_DSN`, `NEXT_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT`

### 3. Set up Polar billing

In your [Polar](https://polar.sh) dashboard, create two **Meters**:

1. **Voice Creation** meter
   - Filter: Name equals `voice_creation`
   - Aggregation: **Count**
2. **Text-to-Speech Characters** meter
   - Filter: Name equals `tts_generation`
   - Aggregation: **Sum** over `characters`

Create a **Recurring subscription** product and attach both metered prices:

1. **Text-to-Speech Characters** meter — set your per-unit price (e.g. `$0.0003` per character) and optional cap.
2. **Voice Creation** meter — set your per-unit price (e.g. `$0.25` per voice) and optional cap.

Ensure **Allow multiple subscriptions** is disabled under billing settings, then copy the product ID into `POLAR_PRODUCT_ID`. Make sure the meter event names match `POLAR_METER_VOICE_CREATION`, `POLAR_METER_TTS_GENERATION`, and `POLAR_METER_TTS_PROPERTY`.

### 4. Run database migrations

```bash
npx prisma migrate deploy
```

### 5. Deploy the Chatterbox TTS engine on Modal

The `chatterbox_tts.py` service exposes a FastAPI `/generate` endpoint on an NVIDIA A10G GPU and reads voice reference audio directly from your Cloudflare R2 bucket via a read-only `CloudBucketMount`.

1. Update the bucket placeholders in `chatterbox_tts.py`:

   ```python
   R2_BUCKET_NAME = "<your-r2-bucket-name>"
   R2_ACCOUNT_ID = "<your-r2-account-id>"
   ```

2. Create the required Modal secrets:

   | Secret Name | Keys | Purpose |
   |-------------|------|---------|
   | `cloudflare-r2` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Read-only R2 bucket mount |
   | `chatterbox-api-key` | `CHATTERBOX_API_KEY` | API key protecting `/generate` |
   | `hf-token` | `HF_TOKEN` | Hugging Face token for model download |

3. Deploy the service to Modal:

   ```bash
   modal deploy chatterbox_tts.py
   ```

4. Copy the deployed endpoint URL into `CHATTERBOX_API_URL` in `.env`, then regenerate the OpenAPI TypeScript client definitions if needed:

   ```bash
   npm run sync-api
   ```

### 6. Seed built-in system voices

Upload the 20 bundled `.wav` reference samples from `scripts/system-voices/` to R2 and register them in PostgreSQL:

```bash
npx prisma db seed
```

### 7. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```text
├── chatterbox_tts.py                 # Modal FastAPI GPU service for Chatterbox TTS
├── prisma/
│   ├── schema.prisma                 # Voice and Generation models
│   └── migrations/                   # PostgreSQL migrations
├── public/
│   └── logo.svg                      # Application icon
├── scripts/
│   ├── seed-system-voices.ts         # Seeds 20 system voices into DB and R2
│   ├── sync-api.ts                   # Generates TypeScript types from OpenAPI spec
│   └── system-voices/                # Bundled reference WAV files
└── src/
    ├── app/                          # Next.js App Router pages and API routes
    │   ├── (dashboard)/              # Authenticated routes (home, TTS, voices)
    │   ├── api/                      # Audio streaming proxy, voice creation, tRPC
    │   ├── org-selection/            # Clerk organization switcher gate
    │   ├── sign-in/ & sign-up/       # Clerk authentication pages
    ├── components/                   # Shared UI primitives (shadcn/ui) & layout parts
    ├── features/
    │   ├── billing/                  # Polar usage container & checkout hooks
    │   ├── dashboard/                # Dashboard overview, quick actions, sidebar
    │   ├── text-to-speech/           # TTS form, sliders, waveform player, history
    │   └── voices/                   # Voice catalog, search/filter, recorder & upload
    ├── hooks/                        # Shared React hooks
    ├── lib/                          # Prisma, R2, Polar, env, and Chatterbox clients
    ├── trpc/                         # tRPC initialization, context, and routers
    └── types/                        # Generated OpenAPI TypeScript types
```

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint across the repository |
| `npm run sync-api` | Regenerate `src/types/chatterbox-api.d.ts` from `$CHATTERBOX_API_URL/openapi.json` |

## Acknowledgements

- [Chatterbox TTS](https://github.com/resemble-ai/chatterbox) by Resemble AI for the open-source zero-shot voice cloning model
- [Modal](https://modal.com) for serverless GPU hosting and the reference voice sample pack

## Contact

For questions or support, reach out at [sohil.sharma.k1901@gmail.com](mailto:sohil.sharma.k1901@gmail.com).
