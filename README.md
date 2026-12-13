# LeadGen

A web app for running small, controlled B2B email prospecting campaigns from your own Gmail account, with AI help to write emails and sort replies.

**Status:** unfinished prototype, built from January to February 2026 (last commit on 15 February 2026). 33 of the 55 planned user stories are done and 2 are in review. Compliance hardening, booking links and analytics are not built yet (see [Limits and next steps](#limits-and-next-steps)). There is no public demo. The interface and the AI prompts are in French.

## What it does

- **Sign-in.** Google sign-in through Supabase Auth. Each user works in their own workspace.
- **Deliverability onboarding.** A wizard checks the SPF, DKIM and DMARC records of the sending domain with DNS lookups, with a manual override. Gmail is connected with OAuth and its tokens are stored encrypted (AES-256-GCM). Sending stays blocked until onboarding is complete.
- **Prospects.** CSV import with column mapping, validation and an error report, manual creation, filters and pagination, soft delete with an audit log. An ideal customer profile (industries, company sizes, roles, locations) can filter rows at import.
- **Enrichment.** New prospects are queued for Dropcontact, which checks the email address and adds company data. A background job marks each prospect as verified, not verified or needs review.
- **Sequences.** Up to 3 email steps with delays in days, a rich text editor and variables such as `{{first_name}}` and `{{company}}`. A spam-risk check warns about length, links, risky words, punctuation and capitals. Sequences can be saved as templates and duplicated.
- **AI writing assistant.** In the step editor, Gemini drafts an email from a short brief or rewrites the current draft. The result is shown as a preview; the user applies it to the editor and can still edit it.
- **Mandatory review.** A sequence must be previewed with sample prospects and approved before a campaign can use it.
- **Campaigns.** A launch wizard picks a sequence and prospects, then runs pre-launch checks: onboarding done, Gmail token valid, sequence approved, prospects found. Campaigns and single prospects can be paused, resumed or stopped.
- **Sending.** Each email goes into a queue with an idempotency key per campaign, prospect and step. A background job sends it through the Gmail API inside a sending window (days, hours, time zone), under a daily quota of 20 to 50 emails with a ramp-up (20, 30, then 40 on the first days). Emails are spread with a random 30 to 90 second offset and 3 seconds between sends. Follow-ups go into the same Gmail thread. A send that fails with a temporary error is retried after 1 and then 5 minutes (3 attempts in total).
- **Auto-pause.** After each batch, bounce and unsubscribe rates are checked per campaign. Above a threshold the campaign is paused and a notification is created.
- **Inbox.** A background job syncs replies from Gmail into one inbox. Each reply is classified: fixed rules first (bounce, out of office, unsubscribe), then Gemini (interested, not now, negative, other) with a confidence score. Below 70 the reply is flagged for review. An unsubscribe or a bounce stops every enrollment of that prospect and cancels queued emails. A confident reply stops the follow-ups of that campaign.

## How it is built

```mermaid
flowchart LR
    UI["Next.js pages<br/>React, TanStack Query"] --> API["API route handlers<br/>src/app/api"]
    CRON["Vercel Cron<br/>every 5 minutes"] --> API
    API --> LIB["Domain services<br/>src/lib"]
    LIB --> DB[("PostgreSQL<br/>Prisma")]
    LIB --> GMAIL["Gmail API"]
    LIB --> LLM["Gemini 2.0 Flash<br/>Vertex AI"]
    LIB --> DC["Dropcontact API"]
    UI -.->|Google sign-in| AUTH["Supabase Auth"]
```

- **App:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 with shadcn/ui (Radix) components, TanStack Query and Table, Tiptap editor, React Hook Form and Zod.
- **Data:** PostgreSQL through Prisma 5: 18 models, 17 migrations. Supabase handles sign-in only.
- **AI:** Gemini 2.0 Flash on Google Vertex AI, used for drafting, rewriting and reply classification. The provider sits behind one interface in `src/lib/llm/`.
- **Background jobs:** three Vercel Cron routes every 5 minutes (`vercel.json`): send queued emails, sync the inbox, process enrichments.
- **Tests:** Vitest and Testing Library, 98 test files and 776 test cases. Most tests mock Prisma; 2 integration files need a real database.
- **Size:** about 38,000 lines of TypeScript in 277 source files (tests excluded), 47 API route files, 12 app screens plus the login page.

## How it was built

I built LeadGen with AI coding agents, following the BMAD Method: specifications first (product brief, PRD, architecture, UX design), then epics and user stories, then implementation and code review, one story at a time. I wrote the requirements and steered the agents story by story; the agents wrote the code, the tests and the documents.

The planning documents, the 35 story files, 6 code review reports and the sprint status are kept in [`_bmad-output/`](_bmad-output/) (in French).

## Run it

You need Node.js 20.9 or later, pnpm, a PostgreSQL database, a Supabase project with Google sign-in enabled, a Google Cloud project with the Gmail API and Vertex AI enabled, and a Dropcontact API key.

Create a `.env` file at the root with these variables:

| Variable | Used for |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection (Prisma) |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase sign-in |
| `NEXT_PUBLIC_APP_URL` | Base URL for OAuth redirects and email links |
| `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET` | Gmail OAuth client |
| `ENCRYPTION_KEY` | Key for token encryption (64 hex characters, for example from `openssl rand -hex 32`) |
| `GOOGLE_APPLICATION_CREDENTIALS`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION` | Vertex AI service account and project |
| `DROPCONTACT_API_KEY` | Enrichment |
| `CRON_SECRET` | Protects the cron routes in production |

The Gmail OAuth redirect URI is `<NEXT_PUBLIC_APP_URL>/api/auth/gmail/callback`. The Supabase redirect is `/auth/callback`.

```bash
pnpm install                 # also runs prisma generate
pnpm prisma migrate deploy   # creates the tables
pnpm dev                     # then open http://localhost:3000/login
```

In development the cron routes accept calls without the secret, so you can run a job by hand, for example `curl http://localhost:3000/api/cron/send-emails`.

```bash
pnpm test             # Vitest in watch mode
pnpm vitest run       # single run
```

## Repository layout

```
src/
  app/
    (auth)/login/      Google sign-in page
    (dashboard)/       dashboard, onboarding, prospects, sequences, campaigns, inbox, settings
    api/               47 route files, including the 3 cron jobs
  components/          feature components and shadcn/ui primitives
  lib/                 domain logic: email-scheduler, guardrails, gmail, inbox, llm, enrichment, dns
  hooks/               TanStack Query hooks
  types/               shared types and constants (quotas, thresholds)
  __tests__/           unit and integration tests
prisma/                schema.prisma and 17 migrations
scripts/               one-off maintenance scripts
tests/data/            sample CSV files for the importer
_bmad-output/          BMAD specifications, stories and review reports (French)
vercel.json            cron schedule
```

## Limits and next steps

- The unsubscribe link added to every email points to `/api/unsubscribe`, which is not implemented yet. Today an unsubscribe is only detected when the prospect replies. This has to be fixed before any real use.
- The launch check only warns when a selected prospect is not verified. It does not block prospects already marked as unsubscribed or bounced. A verified-only filter exists and is tested (`src/lib/guardrails/campaign-prospect-filter.ts`) but is not wired into launch or sending yet.
- A reply flagged for review does not stop the follow-ups, and manual reclassification is not built.
- The dashboard figures are placeholders. There is no analytics and no open tracking.
- Not built yet: replying from the inbox, booking links, data export for access requests.
- An API route can generate a personalised opener line per prospect and step, cached with at most 3 regenerations, but no screen uses it yet.
- The Gmail scopes used (send, read, modify) are restricted scopes: a public launch would need Google's app verification.
- The home page `/` is still the Next.js starter page; the app starts at `/login`.
- There is no CI pipeline.

Next steps, in order: the unsubscribe route and a blocking verified-only check, then reply handling in the inbox, then campaign statistics.
