# SaaS Production Audit Playbook

**English** | [Türkçe](README.tr.md)

[Full Playbook (EN)](PLAYBOOK.md) · [Tam Kılavuz (TR)](PLAYBOOK.tr.md)

A battle-tested, 13-module launch, security, billing, AI quality, free-tier scaling, WAF/CSP, and SEO/GEO (`llms.txt`) audit playbook for **Next.js + Supabase + Vercel + Merchant-of-Record (Dodo Payments / Stripe)** SaaS products.

Most checklists stop at "set up HTTPS and add a privacy policy." This playbook covers the real production bugs that actually cost founders money, break subscriptions, leak private data, trigger spam filters, or get AI-generated writing rejected by users.

---

## Who This Playbook Is For

| Audience | What You Get |
| --- | --- |
| **Solo Founders & Indie Hackers** | Ship a global SaaS on lean/free stacks (Vercel Hobby + Supabase Free) with production-grade security, cron orchestration, and billing discipline. |
| **Next.js + Supabase + MoR Engineers** | Close real-world gaps: RLS leaks, `cancel-at-period-end` edge cases, 24-hour free-credit leaks after cancellation, webhook replay/out-of-order bugs, temp-mail signups, and SPF/DKIM/DMARC setup. |
| **AI-Assisted Builders** *(Antigravity, Cursor, Claude Code, Codex)* | Drop `PLAYBOOK.md` into your repo and run the ready-to-paste audit prompt so your coding agent flags `P0`/`P1`/`P2` gaps with file-and-line proof. |
| **AI-Powered SaaS Founders** | Guard LLM costs with atomic reservations, eliminate robotic AI writing tells, avoid hallucinations, and optimize for AI search engines (GEO + `llms.txt`). |

---

## Quick Start (30 Seconds)

1. Copy [`PLAYBOOK.md`](PLAYBOOK.md) into the root of your SaaS repository.
2. Paste this prompt into your AI coding agent:

```text
Audit this entire repository against every checklist item in PLAYBOOK.md.
For each section:
1. Report PASS / PARTIAL / FAIL with exact file and line references.
2. Prioritize every security, billing, subscription, cancellation/expiry, webhook, RLS, WAF/CSP, SEO/GEO, and UX gap as P0 (critical), P1 (important), or P2 (improvement).
3. Fix all P0 and P1 gaps first, add tests, run the full build, and report live verification evidence.
Never touch unrelated projects, brands, or databases.
```

---

## 13-Module Overview

| # | Module | Focus |
| --- | --- | --- |
| 1 | [Quick Usage & AI Agent Audit Prompt](PLAYBOOK.md#1-quick-usage--ai-agent-audit-prompt) | Copy-paste workflow for auditing any SaaS repo |
| 2 | [Security, Injection & Storage Hardening](PLAYBOOK.md#2-security-injection--storage-hardening) | Input limits, Zod, XSS/CRLF, magic bytes, SSRF pinning, AES-256-GCM, sensitive env vars |
| 3 | [Auth, Supabase RLS & Anti-Abuse](PLAYBOOK.md#3-auth-supabase-rls--anti-abuse) | RLS, atomic `SECURITY DEFINER` RPCs, 3-layer $0 temp-mail blocker, admin & cron auth |
| 4 | [Payments, Subscriptions, Cancellation & MoR](PLAYBOOK.md#4-payments-subscriptions-cancellation--merchant-of-record) | Brand isolation, idempotent webhooks, tier ladder, `cancel-at-period-end`, 1-click resume |
| 5 | [Email Infrastructure](PLAYBOOK.md#5-email-infrastructure-resend--supabase-custom-smtp--user-smtpimap) | Resend subdomain + DMARC, Supabase Custom SMTP, HTML templates, optional user SMTP/IMAP |
| 6 | [AI Pipeline, Human-Grade Prose & Guards](PLAYBOOK.md#6-ai-pipeline-human-grade-prose--costhallucination-guards) | Credit reservation/refund, prompt fences, prose humanizer, System-1 + LLM hybrid |
| 7 | [Free-Tier Scaling Optimization](PLAYBOOK.md#7-free-tier-scaling-optimization-vercel-hobby--supabase-free) | `pg_cron` + `pg_net` + Vault, pure-SQL cleanup, egress/storage caps, ISR caching |
| 8 | [Conversion (CRO) & Growth Architecture](PLAYBOOK.md#8-conversion-cro--growth-architecture) | Value-first onboarding, data-backed upgrade hooks, transparent billing, UGC rewards |
| 9 | [UI/UX, Responsive & Visual Quality Audit](PLAYBOOK.md#9-uiux-responsive--visual-quality-audit) | 3-viewport testing, table-to-card breakpoints, optimistic state, clean nav |
| 10 | [SEO, GEO (AI Search) & Analytics](PLAYBOOK.md#10-seo-geo-ai-search--analytics) | Metadata, OG/Twitter images, JSON-LD, `/llms.txt`, `/llms-full.txt`, AI-friendly `robots.txt` |
| 11 | [DDoS, Edge WAF & HTTP Security Headers](PLAYBOOK.md#11-ddos-edge-waf--http-security-headers) | Free Hobby WAF rules, scanner blocking, rate limits, non-breaking CSP & HSTS |
| 12 | [2027 Global Legal Compliance](PLAYBOOK.md#12-2027-global-legal-compliance) | GDPR/UK GDPR/US privacy/KVKK, EU AI Act transparency, 1-click account deletion |
| 13 | [Pre-Deploy Gate & Live Smoke Test](PLAYBOOK.md#13-pre-deploy-gate--live-smoke-test-go-live-checklist) | Build gates, live HTTP/WAF/webhook/auth probe matrix, post-launch secret rotation |

---

## Built by OcalirLabs

This playbook was distilled from real production launches, bug hunts, and live API verifications at **OcalirLabs**, including [FirstApply](https://tryfirstapply.com) (verified direct-employer job search, fact-locked tailored ATS resumes, and personal inbox outreach).

No proprietary app code, credentials, or internal thresholds are included. All identifiers and rate-limit figures are generalized for safe, universal reuse.

---

## Contributing & License

Pull requests that add practical, production-verified checks (with zero fluff and zero vendor lock-in) are welcome.

Licensed under the [MIT License](LICENSE). Copyright (c) 2026 OcalirLabs.
