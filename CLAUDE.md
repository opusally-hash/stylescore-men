# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

StyleScore is a Next.js (App Router) marketing/lead-gen site for a men's style quiz. Visitors take a free style quiz, get a scored diagnosis, and can pay $9 for an AI-generated 30-day style blueprint (PDF). The site also runs a fully automated SEO blog: a GitHub Actions cron job asks Claude (Anthropic API) to write and publish new articles twice a day, committing the results straight to `main`.

## Commands

```bash
npm run dev                    # start dev server (webpack, not turbopack)
npm run build                  # production build (webpack)
npm run start                  # run the production build
npm run lint                   # eslint

# Article generation pipeline (used by CI, runnable locally)
npm run seo:next-keyword       # print the next eligible keyword/slug from keywords.json queue
npm run seo:generate-article   # generate + publish the next queued article via Anthropic API
npm run seo:validate-fixture   # dry-run article generation against a fixture (no network writes/indexing)
```

There is no test suite configured in this repo. `npm run lint` and `npm run build` (which runs `tsc` via Next) are the available correctness checks.

`npm run seo:generate-article` (`scripts/generate-article.js`) accepts flags: `--keyword`, `--slug`, `--input <fixture.json>`, `--dry-run`, `--skip-indexing`. Use `--dry-run --skip-indexing` with a fixture (see `scripts/fixtures/article-input.sample.json`) to iterate on prompt/output logic without touching `content/generated-articles/`, `keywords.json`, or Google Search Console.

## Architecture

### Two parallel product surfaces

1. **The quiz funnel** (`app/page.tsx` → `app/style-quiz` → `app/assessment`, plus `app/onboarding` which just redirects to `/assessment`): the core product. `app/assessment/page.tsx` is a large single client component (~2000 lines) that runs the quiz, scores it, shows the free report, handles the Stripe upgrade, and renders/downloads the paid PDF report.
2. **The SEO blog** (`app/blog/**`): a mix of hand-written legacy article pages (one `page.tsx` per slug, e.g. `app/blog/casual-outfits-men/page.tsx`) and machine-generated articles stored as JSON and served through the catch-all `app/blog/[slug]/page.tsx`. Both funnel traffic back into the quiz via internal links and CTAs.

### Scoring & report pipeline (free path)

- `app/lib/onboarding.ts` — onboarding form shape/options (age, climate, work style, budget, style preference, build, goals, constraints).
- `app/lib/scoring.ts` — pure function `calculateScore(onboarding, answers)`. Quiz answers map to fixed option-index scores (`OPTION_SCORES`), averaged per category (`fit`, `wardrobe`, `color`, `shoes`, `grooming`, `occasion`), producing an overall score, `focus_top_3` weakest categories, and a confidence level.
- `app/lib/assessment-report.ts` — takes scoring output and derives the free report: style archetype (rule-based on score + strongest/weakest category), archetype copy, personalized tips and "recommended needs" per weak category, and radar chart data. `buildFallbackDiagnosis` is the non-AI fallback text used when OpenAI is unavailable/times out.
- `app/api/style-diagnosis/route.ts` — optional AI-generated 3–4 sentence diagnosis (OpenAI `gpt-4o-mini`, 4s timeout race), falls back to `buildFallbackDiagnosis` if no `OPENAI_API_KEY` or on timeout/error.
- `app/api/free-report/route.ts` — server wrapper around `buildFreeAssessmentReport`.

### Premium report pipeline (paid path)

- `app/api/create-checkout-session/route.ts` / `verify-checkout-session/route.ts` — Stripe Checkout for the $9 upgrade; success/cancel both redirect back to `/assessment` with query params, and payment is confirmed client-side via the verify endpoint.
- `app/api/style-report/route.ts` — builds a `ClientProfile` (`types/clientProfile.ts`) from quiz + onboarding data and calls `generatePremiumReport`.
- `lib/openai/generateReport.ts` — calls OpenAI `gpt-4o` with the system/user prompts from `prompts/premium-report-v2.ts`, requesting an ~3,500–5,000 word markdown blueprint with a fixed set of required headings (`REQUIRED_HEADINGS`), 10 outfits, and 30 daily actions. `validateReport()` checks word count, required headings, outfit/day counts, and rejects AI self-references; a single retry with repair instructions is attempted before falling back to `buildDeterministicPremiumReport` (a fully hand-authored markdown template also used whenever `OPENAI_API_KEY` is missing). The markdown is parsed back into structured sections (`extractSection`/`extractBullets`/`extractDailyActions`) for the UI.
- `app/lib/pdf.ts` — client-side `downloadAIReportPDF` renders the report to a multi-page PDF with `jspdf` (cover page, section cards, score bars, 30-day checklist page). No server-side PDF generation.
- `app/api/request-refund/route.ts` — Stripe refund by checkout `sessionId`, used when report generation fails after payment.

### Leads & analytics

- `lib/supabase.ts` — Supabase client using `NEXT_PUBLIC_SUPABASE_URL`/`NEXT_PUBLIC_SUPABASE_ANON_KEY`. `app/api/leads/route.ts` upserts into the `style_leads` table by email, with a fallback retry if the `first_name` column doesn't exist yet (defensive against schema drift).
- `lib/analytics.ts` — thin wrapper around `window.gtag`; every quiz/funnel/purchase event has a named `track*` helper. Use these instead of calling `gtag` directly.
- `app/api/contact/route.ts` — sends contact form submissions via the Resend API (`RESEND_API_KEY`).

### SEO blog / automated article generation

This is a queue-driven content pipeline, not a CMS:

- `keywords.json` — the single source of truth queue: each entry has `keyword`, `slug`, `priority`, `status` (`queued`/`published`), `scheduledFor`, and once published, `publishedAt`/`updatedAt`/`title`. `scripts/lib/publishing-helpers.js` (`selectNextQueueEntry`) picks the highest-priority queued+due entry, capped at `MAX_DAILY_PUBLISHES = 2` per calendar day (checked by scanning already-published articles' `publishedAt`).
- `scripts/get-next-keyword.js` — CLI to read the next queue entry (used by CI to decide whether there's anything to publish).
- `scripts/generate-article.js` — the generator: builds prompts (`scripts/lib/prompt-templates.js`), calls the Anthropic Messages API, runs post-processing (banned-word/AI-tell phrase replacement, keyword coverage checks, expansion/repair passes), and on success writes a JSON file into `content/generated-articles/<slug>.json`, updates the matching `keywords.json` entry to `status: "published"`, updates `content/related-articles.json` for internal linking, and (optionally) pings Google Search Console indexing (`scripts/lib/google-indexing.js`, needs `GSC_SERVICE_ACCOUNT`) unless `--skip-indexing` is passed. It also contains a `DETERMINISTIC_RESCUE_LIBRARY` / `SHORT_MEN_RESCUE_SPECS` of hand-written fallback content for specific slugs, used when the AI generation path can't produce a valid article.
- `content/generated-articles/*.json` — one file per generated article, shape defined by `GeneratedBlogArticle` in `app/blog/_lib/generated-articles.ts` (extends `BlogArticle` from `short-men-articles.ts` with author/category/dates/reading time/keywords/FAQ/`status`). Only articles with `status: "published"` and `publishedAt <= today` are served.
- `app/blog/[slug]/page.tsx` — statically generates one page per published generated article (`generateStaticParams`, `dynamicParams = false`) and renders it through the shared `ArticlePage` component.
- `app/blog/_components/article-page.tsx` — shared renderer: parses article markdown into typed blocks (h2/h3/paragraph/lists/table), injects CTAs at computed positions, builds `BlogPosting`/`BreadcrumbList` JSON-LD, and OpenGraph/Twitter metadata via `buildBlogMetadata`.
- Legacy articles under `app/blog/<slug>/page.tsx` (hand-written, one directory per article) predate the generator and coexist with it; `app/blog/_components/legacy-*.tsx` are shared helpers for that older format. New articles should go through the generator/queue rather than being hand-added as new directories.
- `.github/workflows/daily-articles.yml` — runs `seo:next-keyword` then `seo:generate-article` twice daily (cron `0 15,21 * * *`), commits and pushes generated content straight to whatever branch the workflow runs on (normally `main`); Vercel deploys on push. Requires `ANTHROPIC_API_KEY` secret; `ANTHROPIC_MODEL` var defaults to `claude-sonnet-4-6` in the workflow (script default differs — check `scripts/lib/prompt-templates.js`/`plan-articles.js` if changing models).
- `scripts/plan-articles.js` — separate, manually-run tool that analyzes existing coverage and asks Claude to propose new queue entries for `keywords.json`; not part of the daily publish workflow.

### Env vars

No `.env.example` exists; vars are referenced directly in code. Required per feature:

- Free quiz diagnosis (optional AI): `OPENAI_API_KEY`
- Premium report (optional AI, falls back to deterministic template): `OPENAI_API_KEY`
- Stripe checkout/refunds: `STRIPE_SECRET_KEY`, `STRIPE_STYLE_BLUEPRINT_PRICE_ID` or `STRIPE_PREMIUM_PRICE_ID_9` (falls back to inline `price_data` if unset), `NEXT_PUBLIC_APP_URL`
- Leads: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- Contact form: `RESEND_API_KEY`, `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`
- Article generation (CI): `ANTHROPIC_API_KEY` (or `CLAUDE_API_KEY` locally), `ANTHROPIC_MODEL`/`CLAUDE_MODEL`, `GSC_SERVICE_ACCOUNT`

Every API route that depends on an external service degrades gracefully (fallback content or explicit error JSON) rather than crashing when the corresponding key is missing — follow that pattern for new routes.

## Conventions

- Path alias `@/*` maps to the repo root (`tsconfig.json`), so both `app/lib/...` and root-level `lib/...`/`prompts/...`/`types/...` are imported as `@/...`. Note the two separate `lib` directories: `app/lib/` (quiz scoring/report logic, client + server shared) and root `lib/` (Supabase, analytics, OpenAI report generation) — check both before assuming a helper doesn't exist.
- Route handlers return `NextResponse.json(...)` with explicit status codes and always log server-side errors via `console.error` before returning a generic user-facing error message.
- `eslint.config.mjs` disables `@next/next/no-html-link-for-pages` under `app/blog/**` and `@typescript-eslint/no-require-imports` under `scripts/**` (the SEO scripts are plain CommonJS Node scripts, not part of the Next app).
