# SaaS Production Audit Playbook (`PLAYBOOK.md`)

> **Purpose:** A field-tested checklist for building a new SaaS or auditing an existing one before launch so no security, billing, subscription, AI-cost, email, SEO/GEO, WAF, free-tier scaling, or UI/UX gap reaches production. Distilled from real production bugs, API responses, and live audits at **OcalirLabs** (including [FirstApply](https://tryfirstapply.com)).

> **Security Rule:** Never put real API keys, tokens, passwords, live project IDs, or personal emails into this file. Always use placeholders such as `<DOMAIN>`, `<PROJECT_REF>`, `<TEAM_ID>`, and `ops@yourdomain.com`.

---

## Table of Contents

1. [Quick Usage & AI Agent Audit Prompt](#1-quick-usage--ai-agent-audit-prompt)
2. [Security, Injection & Storage Hardening](#2-security-injection--storage-hardening)
3. [Auth, Supabase RLS & Anti-Abuse](#3-auth-supabase-rls--anti-abuse)
4. [Payments, Subscriptions, Cancellation & Merchant of Record](#4-payments-subscriptions-cancellation--merchant-of-record)
5. [Email Infrastructure (Resend + Supabase Custom SMTP + User SMTP/IMAP)](#5-email-infrastructure-resend--supabase-custom-smtp--user-smtpimap)
6. [AI Pipeline, Human-Grade Prose & Cost/Hallucination Guards](#6-ai-pipeline-human-grade-prose--costhallucination-guards)
7. [Free-Tier Scaling Optimization (Vercel Hobby + Supabase Free)](#7-free-tier-scaling-optimization-vercel-hobby--supabase-free)
8. [Conversion (CRO) & Growth Architecture](#8-conversion-cro--growth-architecture)
9. [UI/UX, Responsive & Visual Quality Audit](#9-uiux-responsive--visual-quality-audit)
10. [SEO, GEO (AI Search) & Analytics](#10-seo-geo-ai-search--analytics)
11. [DDoS, Edge WAF & HTTP Security Headers](#11-ddos-edge-waf--http-security-headers)
12. [2027 Global Legal Compliance](#12-2027-global-legal-compliance)
13. [Pre-Deploy Gate & Live Smoke Test (Go-Live Checklist)](#13-pre-deploy-gate--live-smoke-test-go-live-checklist)

---

## 1. Quick Usage & AI Agent Audit Prompt

Copy this file into the root of any new or existing SaaS repository and give your AI coding agent this prompt:

```text
Audit this entire repository against every checklist item in PLAYBOOK.md.
For each section:
1. Report PASS / PARTIAL / FAIL with exact file and line references.
2. Prioritize every security, billing, subscription, cancellation/expiry, webhook, RLS, WAF/CSP, SEO/GEO, and UX gap as P0 (critical), P1 (important), or P2 (improvement).
3. Fix all P0 and P1 gaps first, add tests, run the full build, and report live verification evidence.
Never touch unrelated projects, brands, or databases.
```

---

## 2. Security, Injection & Storage Hardening

### 2.1 Forms, Inputs & URL Safety
- [ ] **Every** `<input>` and `<textarea>` element declares an explicit `maxLength` limit (`0` unbounded inputs).
- [ ] Password inputs default to `maxLength={128}` and include a properly centered show/hide visibility toggle.
- [ ] Every API `POST`/`PATCH` route validates input with a strict `zod` schema (string `min/max`, array `.max(...)`, numeric bounds, UUID format).
- [ ] Server-side validation rejects `<script`, `onerror=`, `javascript:`, `vbscript:`, `data:`, `file:`, and CRLF (`\r\n`) header-injection patterns in user-supplied fields.
- [ ] Every outbound link wrapper allows only `http:` / `https:` schemes and sets `rel="noopener noreferrer nofollow"`.
- [ ] Untrusted HTML (for example, third-party API descriptions) is sanitized with an allowlist library (`sanitize-html`), and **re-sanitized after any character truncation** so no unclosed tag remains.
- [ ] CSV/Excel exports neutralize formula injection by prefixing values starting with `=`, `+`, `-`, `@`, `\t`, or `\r` with a single quote (`'`).

### 2.2 File Uploads & Storage Security
- [ ] Never trust file extensions or MIME headers alone; verify **magic bytes** server-side (PDF `%PDF-`, PNG/JPG/WebP/MP4/WebM signatures).
- [ ] For archive-based formats (such as `.docx`), enforce **ZIP-bomb protection** (maximum uncompressed byte limit, entry count cap, and expected internal XML presence).
- [ ] Store all private user files (resumes, generated PDFs, raw videos) in private buckets under `{user_id}/...`; reject `..`, `\`, and `/` path-traversal attempts.
- [ ] Download endpoints verify ownership before streaming or returning short-lived signed URLs.

### 2.3 Network, SSRF & Cryptography
- [ ] Before connecting to any user-supplied hostname (SMTP, IMAP, webhooks, etc.), resolve DNS, block private/internal IP ranges (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, `172.16.0.0/12`, `192.168.0.0/16`, `::1`, `fc00::/7`), and **pin the connection to the resolved IP** to stop DNS rebinding.
- [ ] Enforce `rejectUnauthorized: true` and `minVersion: 'TLSv1.2'` on outbound TLS sockets.
- [ ] Encrypt user credentials (such as SMTP App Passwords) at rest using **AES-256-GCM** with key versioning and AAD bound to `(user_id, account_id, secret_kind)`; never return plaintext secrets to the client or write them to logs.
- [ ] Keep a tested key-rotation script ready and read the active encryption key version from environment variables.

### 2.4 Environment Variables & Automated Guardrails
- [ ] No non-`NEXT_PUBLIC_*` secret is imported or referenced inside any `'use client'` module.
- [ ] On Vercel, every server secret (`*_KEY`, `*_SECRET`, `*_SERVICE_ROLE_*`) is stored as **`sensitive` (write-only Secret)** rather than standard `encrypted`, leaving zero yellow warning triangles in the dashboard.
- [ ] `.env`, `.env.local`, and `.env*.local` are listed in both `.gitignore` and `.vercelignore`.
- [ ] An automated guardrail script runs before every build to catch banned patterns (for example, `window.alert`/`confirm`/`prompt`, forbidden styling classes, accidental client-side secret imports, or unapproved modal libraries).

> **Common Mistake:** Adding server API keys on Vercel as plain `encrypted` variables. They still work, but they remain readable in the dashboard and show warning icons. Always use `type: "sensitive"`.

---

## 3. Auth, Supabase RLS & Anti-Abuse

### 3.1 Supabase RLS & Atomic RPC Rules
- [ ] `ENABLE ROW LEVEL SECURITY` is active on every user-owned table.
- [ ] High-risk tables (subscriptions, AI usage ledger, email send logs, webhook event logs, encrypted credential tables, alert logs, tailored records) are **read-only or completely closed** to browser roles; writes run strictly server-side via `service_role` and atomic Postgres RPCs.
- [ ] Every privileged `SECURITY DEFINER` function explicitly sets `SET search_path = public, pg_temp;` and applies `REVOKE ALL ... FROM PUBLIC, anon, authenticated; GRANT EXECUTE ... TO service_role;`.
- [ ] Credit deductions and rate-limited slot reservations acquire row locks in a **consistent order** (`FOR UPDATE`) and enforce a unique `idempotency_key` constraint to prevent race conditions.

### 3.2 3-Layer Disposable / Temp-Mail Blocker ($0 Cost)
- [ ] **Layer 1 — Domain, Subdomain & Pattern List:** Block 150–200+ well-known disposable domains (`mailinator`, `yopmail`, `guerrillamail`, `10minutemail`, `temp-mail`, `1secmail`, `trashmail`, `getnada`, `mail.tm`, etc.), any subdomains (`sub.yopmail.com`), and obvious throwaway domain patterns.
- [ ] **Layer 2 — Server-Side MX Verification (`/api/auth/check-email`):** Before calling `signUp`, run an IP-rate-limited check that verifies MX records, blocking freshly registered throwaway domains backed by disposable MX sinks and non-receiving domains (`ENOTFOUND` / `ENODATA`).
- [ ] **Layer 3 — Unbypassable Supabase Auth `Before User Created` Postgres Hook:**
  - Keep a dedicated disposable-domain blocklist table (RLS enabled, `SELECT` granted to `supabase_auth_admin`).
  - Implement `public.hook_before_user_created(event jsonb)` returning `{"error":{"http_code":403,"message":"..."}}` when blocked and `'{}'::jsonb` when allowed (returning `NULL` causes GoTrue to fail with `500`).
  - Apply `GRANT USAGE ON SCHEMA public TO supabase_auth_admin; GRANT EXECUTE ... TO supabase_auth_admin; REVOKE ... FROM authenticated, anon, public;`.
  - Enable `hook_before_user_created_enabled = true` pointing to `pg-functions://postgres/public/hook_before_user_created`.
- [ ] Confirm legitimate providers (`gmail.com` including `+` aliases, `outlook.com`, `icloud.com`, `yahoo.com`, `proton.me`, `fastmail.com`, `zoho.com`, corporate and university domains) are **never** falsely blocked.

> **Common Mistake:** Probing the Auth Hook 100ms after enabling it. GoTrue takes ~2–3 seconds to reload hook configuration. Wait 3 seconds, verify that direct signup with a disposable email returns `HTTP 403`, and delete any probe account created before reload.

### 3.3 Admin & Session Flow
- [ ] `/admin/*` pages and `/api/admin/*` routes use **dual-layer protection** (middleware gate plus server-side database admin-flag check).
- [ ] Authenticated users visiting `/signup` are redirected to `/dashboard` (or `/billing/upgrade?plan=...` when a plan query param is present).
- [ ] Redirect targets (`next` params) pass through a strict internal-redirect sanitizer allowing only single-slash relative paths (preventing open redirects).
- [ ] Cron endpoints validate bearer tokens with `crypto.timingSafeEqual` and **fail closed (`401`)** when `CRON_SECRET` is missing or shorter than 16 characters.
- [ ] Unauthenticated preview/funnel routes combine **durable IP rate-limiting** with a **signed `httpOnly` HMAC cookie quota**.

---

## 4. Payments, Subscriptions, Cancellation & Merchant of Record

*(Patterns apply to Dodo Payments, Stripe, Paddle, Lemon Squeezy, and any Merchant of Record.)*

### 4.1 Brand & Project Isolation (Critical for Multi-SaaS Teams)
- [ ] Create a **dedicated Brand (`brand_id`)**, separate products (`product_id`), and a separate webhook endpoint for every SaaS product. Never mix products, brands, or webhooks across projects.
- [ ] Include `brand_id`, `metadata.app`, and `metadata.user_id` on every checkout creation request.
- [ ] Before launch, execute a live checkout-session API probe and verify `HTTP 200` with a valid `https://` checkout URL *(no card is charged; the unused session expires automatically)*.
- [ ] Confirm the live webhook endpoint returns **`HTTP 401`** on an unsigned `POST` request.

### 4.2 Webhook Durability & Idempotency
- [ ] Verify webhook signatures against the **raw request body** using HMAC + `timingSafeEqual` + timestamp replay window.
- [ ] Use **insert-before-process**: insert the unique webhook event ID into an idempotency events table before mutating billing state.
- [ ] Return `200 { deduped: true }` for already `processed`/`ignored` events; return `503` for concurrent in-flight `received` events so the provider retries safely; ignore stale events whose timestamp is older than `last_webhook_at` (**out-of-order protection**).
- [ ] Process one-time pass payments (`payment.succeeded`) **only** when `subscription_id IS NULL` and it is not a subscription renewal.
- [ ] On subscription renewal (`subscription.renewed`), reset period usage counters and clear `cancel_at_period_end = false` and `cancelled_at = null`.

### 4.3 Progressive Tier Upgrade Ladder (`free`, `trial_pass`, `starter`, `pro`, `max`)
- [ ] Paid or active trial-pass users **never** see the one-time trial pass again.
- [ ] `starter` users only see `pro`/`max`, and `pro` users only see `max`. Plan switches route through the **MoR Billing Portal** instead of starting a second parallel checkout (preventing double billing).
- [ ] **Top-tier (`max`) users see ZERO upgrade banners, ZERO upsell prompts, and ZERO upgrade navigation links anywhere in the app.**
- [ ] Checkout APIs enforce server-side `409` guards for invalid transitions (`SUBSCRIPTION_PAST_DUE`, `ALREADY_ON_MAX`, `PASS_BLOCKED_ON_RECURRING`, `USE_PORTAL_FOR_PLAN_CHANGE`, `USE_PORTAL_FOR_DOWNGRADE`, `PASS_ALREADY_ACTIVE`, `PASS_RATE_LIMITED`).
- [ ] Rate-limit abuse of one-time trial passes: disallow stacking while active and cap purchases over a rolling window (for example, max 2 purchases in 90 days).
- [ ] Avoid nagging mid-tier subscribers with generic "Subscribe" calls; surface contextual upgrade nudges only when usage nears quota (`80%+`) or hits a tier limit.
- [ ] On downgrades (e.g., `pro`/`max` to `starter`), pause excess connected accounts and disable higher-tier-only features (such as automatic IMAP reply polling).

### 4.4 Cancellation, Period-End Access & 1-Click Resume (Critical!)
- [ ] **Never drop a user to `free` immediately when they cancel before period end:** keep `status = 'active'` and their paid `plan_tier`; set only `cancel_at_period_end = true` and `cancelled_at`.
- [ ] Guarantee **100% paid access** (remaining AI credits, full content access, connected inboxes, reply tracking) until exact `current_period_end`.
- [ ] **Sync portal-initiated cancellations:** handle `subscription.updated` events containing `cancel_at_next_billing_date: true|false` and send a confirmation email.
- [ ] **1-click resume:** allow users who change their mind before period end to resume their subscription (`cancel_at_next_billing_date: false`) via a dedicated API route.
- [ ] **Close the 24-hour post-cancel free-leak bug:** inside quota/credit Postgres RPCs:
  - Keep a short webhook-delay grace window (e.g., 24 hours) for active auto-renewing plans.
  - Apply **0 seconds of grace** for **one-time passes AND `cancel_at_period_end = true` plans** so access cuts off the exact second `current_period_end <= now()`.
- [ ] **Missed-webhook sweep:** run a scheduled job that expires past-due `cancel_at_period_end = true` rows, flips them to `free`/`expired`, pauses linked SMTP accounts, and turns off automated polling.
- [ ] **Server-side paywall redaction:** in locked previews, strip brand/company names, contact emails, and external URLs from descriptions on the server before returning JSON/HTML.
- [ ] **Transparent billing copy:** no hidden weekly renewals; state clearly that one-time passes never auto-renew and monthly plans cancel in one click without emailing support.

> **Common Mistake:** Setting `status = 'cancelled'` immediately on cancellation (stealing days the customer already paid for), OR forgetting to check `cancel_at_period_end` in quota RPCs (granting an extra 24 hours of free usage after expiry).

---

## 5. Email Infrastructure (Resend + Supabase Custom SMTP + User SMTP/IMAP)

### 5.1 Resend & Sending Subdomain Setup
- [ ] Send transactional mail from a **dedicated subdomain** (`mail.<domain>`) to isolate and protect apex-domain reputation.
- [ ] Use **Auto configure** (if DNS is on Vercel/Cloudflare) to attach SPF/DKIM/MX records, and add **`_dmarc.mail` and `_dmarc`** TXT records (`v=DMARC1; p=none;`).
- [ ] Click **Verify DNS Records** in Resend and confirm status reaches **`Verified`** (unverified domains fail with `HTTP 403`).
- [ ] Use a **Sending-only (restricted)** Resend API key inside application environment variables.
- [ ] Deduplicate alert emails with a `dedupe_key` unique column in your alert logs table and pass all interpolated values through `escapeHtml`.
- [ ] Never send user-initiated cold outreach or bulk campaigns through your app's transactional Resend domain.

### 5.2 Supabase Auth Custom SMTP & Branded HTML Templates
- [ ] Replace Supabase's built-in mailer (heavily rate-limited on Free) with **Resend Custom SMTP** (`smtp.resend.com:465`, user `resend`, from `noreply@mail.<domain>`).
- [ ] Customize all 6 Auth email templates (Confirm Signup, Reset Password, Magic Link, Email Change, Invite, OTP Token `{{ .Token }}`) with your brand logo, clean light-mode table layout, and plain-text URL fallback.
- [ ] Set `mailer_autoconfirm` intentionally based on your onboarding model (`true` for frictionless instant entry; `false` when email verification must precede access).

### 5.3 Optional User-Connected SMTP / IMAP
- [ ] Auto-detect provider settings from the email domain (`gmail`, `fastmail`, `yahoo`, `icloud`) and via **MX lookup** for custom business domains (`Google Workspace`, `Microsoft 365`, `Fastmail`, `iCloud+`) to prefill setup forms in one click.
- [ ] Warn personal `@outlook.com` / `@hotmail.com` / `@live.com` users that Basic SMTP Auth is disabled and offer fast alternatives.
- [ ] Strip whitespace from copied App Passwords (`xxxx xxxx xxxx xxxx`) on both client and server (except for `custom` SMTP passwords).
- [ ] Enforce daily warm-up caps, minimum inter-send spacing (e.g., 8–15 min), single-recipient rules, `noreply@`/`legal@` trap-address blocking, and automatic **circuit breakers** on repeated errors.
- [ ] Include **zero tracking pixels** and **zero bulk-mail headers** on personal outbound messages.
- [ ] Run optional IMAP reply checks in `readOnly: true` mode; never store unrelated emails or raw inbox bodies in your database.

---

## 6. AI Pipeline, Human-Grade Prose & Cost/Hallucination Guards

### 6.1 Cost Control, Reliability & Schema Validation
- [ ] Reserve credits atomically **before** calling any LLM; automatically refund credits on API failure or timeout.
- [ ] Configure a primary model + fallback model with strict request timeouts.
- [ ] Wrap untrusted user or third-party text inside explicit delimiter tags (`<TAG>`) and strip closing delimiter tags to block prompt injection.
- [ ] Validate every LLM output against a strict `zod` schema (`.strict()`); allow at most one bounded JSON-repair retry.
- [ ] Send an ops alert when LLM API credits drop below a safe threshold.

### 6.2 Human-Grade Writing & Zero AI Tells
- [ ] Require plain-text output in all user-facing writing prompts: zero markdown (`**`, `*`, `` ` ``, `#`, `[text](url)`), zero em-dashes (`—`) / en-dashes (`–`), zero curly quotes, and zero emojis.
- [ ] Run a deterministic post-processor that strips markdown, chatbot wrappers (*"Here is..."*, *"I hope this helps!"*), smart quotes, and em-dashes while preserving technical underscores (`user_id`) and simple `- ` list bullets.
- [ ] Scan for banned AI/corporate clichés (*"delve"*, *"testament"*, *"tapestry"*, *"pivotal"*, *"meticulous"*, *"spearheaded"*, *"leveraged"*, *"results-driven"*, *"I hope this email finds you well"*, *"thrilled to apply"*, *"not just X, but Y"*) and unfilled placeholders (`[Company Name]`, `{{Role}}`).
- [ ] If the first draft triggers cliché, markdown, dash, or readability checks, trigger a **single fact-locked humanization rewrite** without altering verified facts.
- [ ] Replace em/en-dashes inside PDF templates with clean commas, pipes (`|`), or hyphens (`-`).

### 6.3 Hybrid System-1 (Fast Classifier) + System-2 (LLM) Architecture
- [ ] Reserve structured fast-classifier calls for high-value moments (output audits, pre-send email checks, reply classification, entity verification) rather than scanning every database row.
- [ ] Combine all three typed primitives in a single parallel call where supported: binary probability (`yes/no`), categorical choice with confidence, and calibrated ordinal score.
- [ ] Verify the live API response schema before shipping (never assume array vs. map shape for probability distributions).
- [ ] Block severe hallucinations, wrong recipient/company names, or unfilled `[Company Name]` placeholders with `HTTP 400` before send.
- [ ] Degrade gracefully to deterministic fallbacks if the classifier is slow or unavailable.
- [ ] **Never expose internal vendor/model names (LLM provider, classifier vendor, DB host, payment processor, email API) in customer-facing UI copy.**

---

## 7. Free-Tier Scaling Optimization (Vercel Hobby + Supabase Free)

- [ ] Remove any legacy `"crons"` array from `vercel.json` (Hobby plans limit/reject frequent Vercel crons).
- [ ] Accept both `GET` and `POST` on `/api/cron/*` routes and trigger them from **Supabase `pg_cron` + `pg_net` + Supabase Vault**.
- [ ] Run daily database hygiene (stale closed records, expired rate-limit rows, 90-day-old processed webhook logs) via **pure Postgres SQL `pg_cron`** (`0` serverless invocations).
- [ ] Cap stored third-party text/HTML sizes (for example, `16 KB` HTML / `10 KB` plain text) and purge inactive/closed items after a short window (e.g., 7 days).
- [ ] Protect storage and egress budgets: enforce tight upload caps (e.g., `<= 20 MB` video, `<= 2 MB` image), delete raw copies immediately after publishing approved media, and render videos as **click-to-play thumbnails (`0 bytes` loaded until clicked)**.
- [ ] Apply ISR caching (`revalidate = 300..3600`) to marketing pages; isolate auth-aware header buttons inside a tiny client component.

---

## 8. Conversion (CRO) & Growth Architecture

- [ ] Deliver **real upfront value** before asking for payment (real data samples, useful free score/builder); avoid blurry dark-pattern bait screens.
- [ ] Replace generic *"Unlock"* prompts on detail pages with **data-backed opportunity hooks** based on the user's own input (for example, *"Current fit: 58/100 · Missing 4 key skills"*). Never fabricate a score if the user has not provided input yet.
- [ ] Display live product metrics alongside clear billing trust badges (*"No hidden weekly charges · 1-click cancel anytime"*).
- [ ] Keep exit-intent prompts non-blocking (a subtle bottom bar shown at most once per session to logged-out visitors only).
- [ ] Protect UGC/video reward programs against abuse: require at least 1 paid monthly cycle, cap rewards at 1 per 12 months, include revocable publishing consent, and provide 1-click deletion.

---

## 9. UI/UX, Responsive & Visual Quality Audit

- [ ] Verify every key screen at **3 viewports**: Desktop (`1440px`), Tablet/narrow laptop (`768–1024px`), and Mobile (`375px`).
- [ ] Switch wide data tables to stacked cards below **`lg:`** (`1024px`) and wrap tables in `overflow-x-auto`.
- [ ] Ensure page headers never collide with right-aligned action buttons on narrow screens (`lg:flex-row`, `flex-1`, `break-words`).
- [ ] Expose **every** core section in the collapsed icon sidebar so nothing becomes unreachable on medium viewports.
- [ ] Eliminate duplicate empty-state CTAs when the same primary button already exists in the top bar.
- [ ] Avoid unreadable `...` truncation where users need to read titles or descriptions; prefer wrapping or full text.
- [ ] Make interactive actions (Save/Favorite, Hide/Restore) update with **0ms optimistic UI** and sync across open tabs via custom events; center numeric badges properly (`leading-none`).
- [ ] Always provide a **Hidden / Restore** view with 1-click undo when items can be hidden.
- [ ] Stay consistent with your design system: cohesive theme, zero accidental blur overlays, dedicated routes instead of cluttered modal chains, styled select controls, and `Dashboard →` instead of `Sign in` for authenticated users on marketing pages.

---

## 10. SEO, GEO (AI Search) & Analytics

### 10.1 Technical SEO & Search Engines
- [ ] Every marketing route defines unique `title`, `description`, `alternates.canonical`, `openGraph` (`locale`, `url`, `siteName`), and `twitter` (`summary_large_image`) metadata.
- [ ] Dynamic `opengraph-image`, `twitter-image` (`1200×630` PNG), and `manifest.webmanifest` return `HTTP 200`.
- [ ] `sitemap.xml` lists home, pricing, comparison pages, guides hub, individual guides, and legal pages with accurate `priority` and `changeFrequency`.
- [ ] Add Google Search Console verification (`verification.google`) and submit `sitemap.xml`.
- [ ] Register the site in **Bing Webmaster Tools** *(important for ChatGPT Search discovery)*.
- [ ] Emit truthful Schema.org JSON-LD (`Organization`, `WebSite`, `SoftwareApplication` with real pricing, `FAQPage`, `HowTo`, `Article`, `CollectionPage`, `BreadcrumbList`) with **zero fake `AggregateRating` stars**.

### 10.2 GEO (ChatGPT Search, Perplexity, Claude, Gemini)
- [ ] Publish live ISR-cached **`/llms.txt`** (summary, live stats, transparent pricing, key links) and **`/llms-full.txt`** (complete quotable Markdown reference and guide summaries) with `text/markdown; charset=utf-8`.
- [ ] Configure **`/robots.txt`** to explicitly allow `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `ClaudeBot`, `Google-Extended`, and `Applebot` on public pages plus `/llms.txt` and `/llms-full.txt`, while disallowing `/api/`, `/dashboard`, `/admin`, `/settings`, and other private paths.
- [ ] Ship high-intent **`/compare/<competitor>`** pages (honest comparison table + concise direct-answer summary + `FAQPage` JSON-LD) and a **`/guides`** hub linked from navigation and footer.

### 10.3 Analytics
- [ ] Install lightweight analytics (such as `@vercel/analytics`) and mount `<Analytics />` in the root layout. *(Note: On some Next.js 15 + `vitest@3` / `vite@7` setups, `@vercel/analytics@2.x` can hit an optional `@sveltejs/kit` peer conflict; pinning `1.3.2` installs cleanly and exports `./next`.)*

---

## 11. DDoS, Edge WAF & HTTP Security Headers

- [ ] Confirm platform-level automatic L3/L4/L7 DDoS protection is active (included free on Vercel Hobby).
- [ ] Configure your **3 free Hobby Vercel WAF custom edge rules**:
  1. **Exploit scanner block (`deny` / 403):** block `/wp-admin`, `/wp-login.php`, `/xmlrpc.php`, `/.env`, `/.git/config`, `/phpmyadmin`, `/phpinfo.php`.
  2. **Public & signup pre-check rate limit (e.g., `30–60 req/min/IP`):** protect public preview and email pre-check APIs.
  3. **Sensitive authenticated API rate limit (e.g., `50–100 req/min/IP`):** protect AI generation, email sending, and billing endpoints.
  *(Always exempt payment webhooks, cron endpoints, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and legitimate search/AI bots.)*
- [ ] Set `poweredByHeader: false` and emit these live response headers:
  - `Content-Security-Policy` (allow only self + required API/analytics/checkout hosts; `frame-ancestors 'none'`, `object-src 'none'`, `base-uri 'self'`, and `upgrade-insecure-requests` in production only).
  - `Strict-Transport-Security: max-age=63072000`
  - `X-Content-Type-Options: nosniff`
  - `X-Frame-Options: DENY`
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Permissions-Policy` (disable unused hardware sensors)

---

## 12. 2027 Global Legal Compliance

- [ ] Keep `/privacy` and `/terms` up to date with legal operator name, city/country, and contact email (GDPR, UK GDPR, US state privacy laws, and local laws such as KVKK).
- [ ] **EU AI Act transparency:** disclose how AI is used, state whether user data is used for model training, and clarify that no automated hiring/eligibility decisions are made.
- [ ] **Cookie transparency:** disclose zero third-party ad/fingerprinting cookies (or wire explicit consent if added later).
- [ ] **1-click full account deletion (`/settings/account/delete`):** cancel any active subscription, purge database rows, encrypted credentials, uploaded/generated files, and raw or published user media permanently.

---

## 13. Pre-Deploy Gate & Live Smoke Test (Go-Live Checklist)

### 13.1 Required Local Checks (All Must Exit `0`)
```bash
npm run check:guardrails
npm run typecheck
npm run lint
npm test
npm run build
```

### 13.2 Live Smoke Test Matrix (`https://<DOMAIN>`)
| Endpoint / Check | Expected Result |
| --- | --- |
| `GET /api/health` | `HTTP 200` (`status: ok`) |
| `HEAD /` | `HTTP 200` + `Content-Security-Policy`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` |
| `GET /` | `HTTP 200` + search-console verification tag + `SoftwareApplication` / `FAQPage` / `Organization` JSON-LD |
| `GET https://www.<DOMAIN>/` | `HTTP 308` redirect to apex `<DOMAIN>` |
| `GET /pricing`, `/guides`, `/compare/<competitor>` | `HTTP 200` + `application/ld+json` |
| `GET /robots.txt` | `HTTP 200` (`OAI-SearchBot`, `PerplexityBot`, `/llms.txt` allowed) |
| `GET /sitemap.xml` | `HTTP 200` (`application/xml`, all public routes listed) |
| `GET /llms.txt` & `/llms-full.txt` | `HTTP 200` (`text/markdown; charset=utf-8`, live stats) |
| `GET /manifest.webmanifest` & `HEAD /opengraph-image` | `HTTP 200` (`application/manifest+json` / `image/png`) |
| `GET /wp-login.php` & `GET /.env` | **`HTTP 403`** (Edge WAF block) |
| `POST /api/webhooks/<provider>` (unsigned) | **`HTTP 401`** (HMAC signature guard) |
| `POST /api/cron/<job>` (`Authorization: Bearer <CRON_SECRET>`) | `HTTP 200` JSON |
| `POST /api/auth/check-email` (disposable vs real domain) | `allowed: false` / `allowed: true` |
| Direct Auth `/auth/v1/signup` (`probe@mailinator.com`) | **`HTTP 403`** (`Before User Created` Postgres Hook) |
| Protected API routes without session | **`HTTP 401`** |
| Live transactional email (`alerts@mail.<DOMAIN>`) | `HTTP 200` (after DNS status is `Verified`) |
| Scheduled jobs (`SELECT jobname, active FROM cron.job`) | All required jobs `active = true` |

### 13.3 Post-Launch Security Hygiene
- [ ] Rotate **every** token or key pasted into chats, screenshots, or temporary setup scripts (Vercel Token, Supabase PAT, email API key, etc.) and update Vercel Env Vars, `.env.local`, and Supabase Vault.
- [ ] Monitor Edge Firewall Traffic, application logs, and database logs during the first 24 hours to catch false positives early.
- [ ] Do not launch paid ads or high-volume traffic until every item above passes cleanly.
