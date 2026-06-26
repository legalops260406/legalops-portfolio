# Izumi Mandato — AI Workflow Designer / Legal Operations Specialist (UK, Remote)

**Founder, ParalegAI Solutions** — UK-based pre-legal document drafting service (launched April 2026)  
Focus: UK property & employment law workflows (aligned with the Renters' Rights Act 2025 — the new law reforming England's private rented sector from May 2026)  
🌐 paralegaisolutions.com | ✉️ creatizpippo0704@gmail.com

---

## Who I Am

I build AI-assisted legal operations workflows for the UK property and employment sectors, helping teams standardise documentation and reduce drafting time without sacrificing compliance.

I am not a solicitor. My work sits at the intersection of document design, workflow automation, and AI prompt engineering — translating complex legal processes into structured, repeatable, auditable systems.

**Background:**
- 15+ years of document management and administrative experience across legal, editorial, and logistics sectors (Sony Computer Entertainment, Kadokawa Shoten, Toshiba Logistics — Japan)
- 9 years based in the UK
- Sole founder and operator of ParalegAI Solutions since April 2026
- Native Japanese speaker; working in English

---

## What I Build

### ParalegAI Solutions — Core Service Pipeline

A multi-agent document generation system built with Claude Code (LLM CLI), handling UK residential tenancy documentation under the Renters' Rights Act 2025 — the primary legislation governing private residential tenancies in England.

**Pipeline architecture:**
```
Client Intake (Google Forms)
        ↓
  Gatekeeper Agent        ← validates input, flags missing fields
        ↓
  Specialist Drafter      ← generates jurisdiction-specific document
        ↓
  Compliance Auditor      ← checks against RRA 2025 requirements and UK regulatory standards
        ↓
  Reuse Agent             ← extracts reusable clauses for future drafts
        ↓
  Final Document Output   ← delivered within 72 hours
```

This pipeline moved document production from manual drafting to a semi-automated, standardised workflow — reducing per-document time while maintaining RRA 2025 compliance at every output gate.

**Documents produced:**
- Assured Periodic Tenancy (APT) — standard UK periodic residential tenancy under RRA 2025 ✅
- Deed of Variation (DoV) — contract amendment deed ✅
- Form 4A (tenancy agreement in prescribed statutory format) ✅
- Rent arrears letter series + Section 8 notice pipeline (UK housing law eviction grounds) 🔨 in build

**Tech stack:**
- Claude Code (LLM CLI) + CLAUDE.md behavioural rules
- Google Forms (structured intake)
- Google Workspace
- Notion (product detail pages and payment hub)
- Stripe (payment processing)
- Carrd (landing page)
- Perplexity (real-time browser-based research tool for checking current UK regulations)

---

## How I Work
- Landing pages are built in Carrd, with each service linking to a Notion-based product detail page. From there, clients can proceed directly to Stripe checkout — the entire flow from information to payment is handled through a self-built, no-code funnel.
- All pipelines designed for async, solo operation
- Every agent has a defined role, error-handling rules, and compliance checkpoints
- Prompt files are versioned and stored locally
- Regulatory updates verified via Perplexity before any pipeline change

**Design principles:**
- Human review at every output gate — AI drafts, human approves
- Compliance first — RRA 2025 requirements (UK renters' rights and tenancy rules) baked into every prompt layer
- Auditability — all decisions logged, all versions tracked

---

## Current Build (June 2026)

- ✅ APT / DoV / Form 4A pipeline — complete and tested end-to-end
- 🔨 Property management company monthly subscription pack (MVP)
  - Rent arrears letter series
  - Section 8 notice pipeline
- 🔨 Intake form system (hybrid Google Forms design)
- ⏳ Employment document pack (Workplace AI Use Policy) — scoped and planned for Q3 2026

---

## Skills Demonstrated

| Skill | How it shows up |
|---|---|
| Multi-agent prompt engineering | Gatekeeper → Drafter → Auditor → Reuse pipeline |
| Workflow decomposition | Breaking legal processes into discrete, automatable steps |
| Compliance integration | RRA 2025 requirements embedded in audit layer |
| Intake form design | Google Forms structured for downstream AI processing |
| Solo ops design | Fully async, no-dependency architecture |
| AI tool orchestration | LLM CLI + Google Workspace + Notion + Perplexity |

---

## What's Next

- B2B subscription pack for UK property management companies
- Case State Tracker and Evidence Pack Builder
- Employment documentation pipeline (Workplace AI Use Policy Pack)
- AI business operations consulting (Japanese market — in exploration)

---

*All client data is confidential. Prompt files and CLAUDE.md are not published in this repository. This README reflects work completed as of June 2026 and will be updated as the pipeline expands.*
