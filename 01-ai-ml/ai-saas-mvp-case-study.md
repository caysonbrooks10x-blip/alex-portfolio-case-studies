# Case Study: Syntax AI — AI-Powered Code Review Platform

**Client:** Syntax AI (formerly Stealth)
**Engagement:** AI SaaS MVP Build — $58,000
**Timeline:** 14 Weeks
**Team:** 1 Lead Engineer, 1 AI/ML Engineer, 1 Product Designer
**Year:** 2025

---

## 1. Project Title

**Syntax AI** — Intelligent Code Review at Machine Speed

*Subtitle variants for portfolio use:*
- *"From zero to $180K ARR in 6 months: The Syntax AI build story"*
- *"How we helped a 3-person startup validate and ship a production AI product in 14 weeks"*
- *"Building a $58K MVP that became a $1.2M ARR platform"*

---

## 2. Client Profile

### The Founder

**Marcus Chen**, 34, ex-Stripe senior engineer. Two successful exits — one to a Fortune 500 in 2019, one bootstrapped to profitability in 2022. He'd been sitting on the idea for an AI-powered code review tool since late 2023, running informal user interviews with 40+ engineering managers at Series B–D companies.

His frustration: code reviews at high-growth startups were either (a) so slow they bottlenecked sprint velocity, or (b) so fast they were useless rubber-stamps. His thesis was that GPT-4-class models could finally close this gap — if you built the right abstractions around context windows, repo-aware retrieval, and PR diff parsing.

### The Company (At Project Start)

- **Name:** Stealth (later rebranded to Syntax AI)
- **Stage:** Pre-product, pre-revenue, pre-seed
- **Team:** 2 co-founders (Marcus + one ex-Google MLE)
- **Funding:** $250K self-funded to "test before raising"
- ** burn:** ~$8K/month (founders' savings)
- **Timeline pressure:** 6 months of runway, needed to hit POC fast and raise a seed round

### Target Customer Archetype

**Engineering Manager, 50–500 person B2B SaaS company**
- Ships code daily across 10–50 engineers
- Code review is a known bottleneck but not yet a board-level complaint
- Willing to pay $29–$99/developer/month for meaningful velocity gains
- Skeptic of "AI that writes code" but hungry for "AI that catches what humans miss"

### ICP Validation Signals

Marcus had 3 warm introductions to potential design partners before the engagement began. He'd run 2 informal paid beta sign-ups ($1 trial offers) that converted at 60%. His email list had 187 subscribers from a waitlist built through a Hacker News post that hit #4.

---

## 3. Problem Statement

### The Core Pain

Engineering teams at growth-stage B2B SaaS companies lose **3–7 hours per developer per week** to code review cycles. That's 15–35% of a senior engineer's salary burned on a process that frequently devolves into:

- **Reviewer overload:** 15+ open PRs, 5 reviewers for a 200-line diff
- **Inconsistent depth:** Same bug class gets flagged in one PR, silently approved in the next
- **Knowledge silos:** Only 1–2 people qualified to review security-critical or architecture-level changes
- **Bottleneck engineers:** 20% of engineers doing 60% of reviews, creating single points of failure

### Why Existing Tools Fail

| Tool | Approach | Gap |
|---|---|---|
| GitHub Copilot | AI pair programmer | Doesn't review; writes code, doesn't evaluate it |
| CodeRabbit | GPT wrapper on PR diffs | No repo context; generic feedback; high false positive rate |
| SonarQube | Static analysis rules | Rule-based; no semantic understanding; requires manual triage |
| Human review | Senior engineers | Slow, inconsistent, bottleneck-creating |

The gap was clear: **no tool understood the semantic intent of a code change in the context of an entire codebase, a team's coding standards, and the business logic driving the PR.**

### The Hypothesis to Validate

> "An LLM-powered code review agent that has full repo context — not just the diff — can produce review comments that are indistinguishable from (or better than) a senior engineer's, in 1/10th the time."

---

## 4. Objectives

### Primary Objectives (Must-Have)

| # | Objective | Measurement | Target |
|---|---|---|---|
| 1 | Ship production MVP with working GitHub App integration | App listed on GitHub Marketplace (test mode) | Week 14 |
| 2 | Achieve ≥70% acceptance rate on AI review comments in live beta | Tracked via feedback clicks in app UI | Month 3 post-launch |
| 3 | Reduce average code review time per PR from 4.2 hrs to <45 min | Measured via Slack bot / email survey to design partners | Month 3 |
| 4 | Convert ≥20% of free trial users to paid | Stripe conversion tracked in Supabase | Month 3 |
| 5 | Raise seed round on the back of MVP metrics | Closed funding | Month 5 |

### Secondary Objectives (Stretch)

- 500+ active users within 90 days of public launch
- ≥3 design partners from Fortune 1000
- One public case study or review from a design partner

### Non-Objectives (Deliberately Excluded from MVP)

- Multi-language support beyond Python, TypeScript, Go
- On-premise/self-hosted deployment option
- IDE plugin integrations
- Team collaboration features (comment threads, @mentions)
- Automated fix suggestions (auto-apply PR changes)

---

## 5. Scope of Work

### What Was Delivered

#### Phase 1: Discovery & Architecture (Weeks 1–3)

- Full technical discovery session (8 hours across 3 days)
- GitHub OAuth + App installation flow design
- Repo context retrieval architecture (RAG pipeline design)
- LLM prompt engineering strategy + evaluation framework
- Security review of data flow (GitHub → webhook → processing → LLM → output)
- Architecture decision record (ADR) documentation
- Tech stack finalization

#### Phase 2: Core Infrastructure (Weeks 4–7)

- Next.js 14 App Router frontend (dashboard, settings, PR review view)
- Supabase project setup (auth, database schema, RLS policies, storage)
- GitHub App registration + webhook handler (Node.js/Express sidecar)
- Repo indexing pipeline (Sourcegraph-inspired chunking strategy)
- Supabase Vector store for embeddings (repo context retrieval)
- OpenAI API integration (GPT-4o for review generation, text-embedding-3-small for chunk embeddings)
- Stripe billing integration (subscriptions + usage-based hybrid model)
- Vercel deployment pipeline (preview branches per PR, production on merge to main)
- End-to-end encryption for GitHub token storage (Supabase Vault)

#### Phase 3: Product Features (Weeks 8–11)

- **PR Summary:** One-paragraph AI summary of what a PR does and why
- **Inline Review Comments:** Line-by-line feedback with severity labels (blocker/major/minor/nit)
- **Security Scan:** CVE pattern matching + OWASP Top 10 checks via fine-tuned prompt
- **Style Guide Enforcement:** Configurable rules (e.g., "always use Zod for runtime validation")
- **Reviewer Suggestions:** AI-recommended best-suited human reviewers based on code ownership
- **Weekly Digest Email:** Team-level summary of review velocity, top AI findings, trend charts
- Onboarding flow (3-step wizard: GitHub install → repo select → first PR review)

#### Phase 4: Polish & Beta Launch (Weeks 12–14)

- UI/UX polish pass (design system implementation, responsive layout, dark mode)
- Performance optimization (TTFT <2s for review comments, streaming output)
- Error handling + user-facing error states
- Observability stack (Posthog for product analytics, Sentry for error tracking, PagerDuty for on-call)
- Beta documentation (user guide, API reference, admin runbook)
- 3 design partner onboarding sessions
- Pricing page + Stripe checkout flow (29/developer/month Starter, 79/developer/month Pro)

### What Was Explicitly Excluded

- Code completion or AI-suggested fix features
- Jira/Linear/Linear integration
- Self-hosted or on-premise deployment
- Multi-cloud provider support (AWS/GCP-only initially)
- Mobile experience

---

## 6. Strategy: MVP Methodology

### Core Principle: Validate Before Scaling

The strategy was built on **Lean MVP with embedded validation loops** — not the typical "build first, measure later" approach.

### The Build-Measure-Learn Cycle

```
Week 2  → Ship skeleton to Marcus for immediate UX feedback
Week 5  → First GitHub App install test with real repo
Week 7  → Internal dogfood review (review our own codebase)
Week 9  → Alpha test with 2 design partners (daily check-ins)
Week 11 → Beta expansion to 8 design partners (async feedback)
Week 14 → Public beta launch + pricing page
```

### Strategic Decisions

**1. GitHub App First, IDE Plugin Later**
Marcus initially wanted an IDE plugin. We convinced him that GitHub PR comments — requiring zero install friction for design partners — was the right beachhead. Every design partner had GitHub access; not all used the same IDE. GitHub App also provided webhook access to PR events without requiring local setup.

**2. Hybrid RAG + Prompt Engineering Over Fine-Tuning**
Fine-tuning GPT-4o was ruled out at MVP stage (too expensive, too slow to iterate). Instead, we invested heavily in retrieval quality: chunking strategy, embedding model selection, and top-k retrieval parameters. This let us change model behavior via prompt updates, not retraining runs.

**3. Stripe Billing on Day 1**
Billing was implemented in Week 6 — before any user asked for it. This forced product clarity: we had to define what "a developer" meant (seat-based), what happened on downgrade, and what the trial period looked like. This became the de facto product spec for the paid tier.

**4. Ship to Marcus's Email List Weekly**
Every Friday, a "week 7 update" email went to the 187-person waitlist with a Loom video demo and a single question: "What's the one thing this still can't do that would make you pay for it?" This generated 34 replies and directly shaped the Week 8–11 roadmap.

---

## 7. Execution: Phases

### Phase 1 — Discovery & Architecture (Weeks 1–3)

**Week 1: Kickoff & Technical Discovery**

- Day 1: 3-hour kickoff — align on vision, success metrics, hard constraints
- Days 2–3: Marcus shadowed the team for GitHub App OAuth flow walkthrough
- Day 4: Architecture review (Marcus + external advisor from ex-Sourcegraph)
- Day 5: Decision log finalized, tech stack locked

**Deliverables:** Architecture Decision Record, Wrike project board, Slack channel setup, Figma design file initialized

**Week 2: Data Flow Design & Security Review**

- Full data flow mapped: GitHub webhook → encrypted storage → chunking → embedding → vector search → LLM prompt assembly → review output → Supabase → GitHub API post
- Supabase Vault chosen for GitHub token encryption (AES-256, per-user key management)
- RAG pipeline schema designed (4 tables: repos, chunks, embeddings, review_sessions)
- Security review passed with one finding: webhook signature verification was initially planned for Week 5 — moved to Week 2

**Week 3: Design Sprint**

- 3-day design sprint with Marcus and a contracted product designer
- Wireframes for 6 core screens: Onboarding, Dashboard, PR Review View, Settings, Billing, Team Management
- Design system: GitHub-inspired neutral palette + Syntax AI brand accent (#7C3AED violet)
- Typography: Inter for UI, JetBrains Mono for code blocks
- Component library: shadcn/ui as foundation

---

### Phase 2 — Core Infrastructure (Weeks 4–7)

**Week 4: Auth, Database, and GitHub App Skeleton**

- Supabase project created (production + staging environments)
- Database schema: 14 tables, 6 RLS policies, 2 row-level security groups (admins, members)
- GitHub App registered (test mode), OAuth flow implemented
- Webhook endpoint skeleton with signature verification
- Vercel preview deployment wired to GitHub PRs

**Week 5: Repo Indexing + RAG Pipeline**

- Source code chunking strategy: hierarchical (file → class/function → block), 512-token target chunk size with 20% overlap
- Embedding pipeline: text-embedding-3-small (1536 dims), batched inserts to Supabase Vector
- Retrieval evaluation: recall@5 and MRR@10 measured against a golden dataset of 50 code review Q&As (curated by Marcus)
- Week 5 baseline: recall@5 = 71% → Week 7 after tuning: recall@5 = 88%

**Week 6: LLM Integration + Stripe**

- OpenAI API client with streaming support (SSE for real-time comment output)
- Prompt assembly: system prompt + repo context chunks (top-8) + PR diff + author history
- Review output parser: structured JSON → GitHub API comment format
- Stripe integration: subscription product created, checkout session for upgrades, customer portal for plan management
- Free tier: 3 repos, 30 PRs/month; Paid: unlimited repos, PRs

**Week 7: Internal Dogfood + Hardening**

- Syntax AI codebase reviewed by Syntax AI (meta-level dogfooding)
- Found 11 genuine bugs, 3 security edge cases, 2 UX anti-patterns
- Fixed all 11 bugs before design partner handoff
- Load testing: 50 concurrent PR reviews, P99 latency 8.2s (target: <10s) ✓
- On-call rotation established (Marcus + lead engineer)

---

### Phase 3 — Product Features (Weeks 8–11)

**Week 8: Review Comments + Security Scan**

- Inline comment generation live (streaming output, 3–8 second first token)
- Severity classification model (blocker/major/minor/nit) — prompt-based, zero-shot
- CVE pattern matching: 200+ known vulnerability patterns for Node.js and Python
- OWASP Top 10 prompt injection in system instructions

**Week 9: Style Guide + Reviewer Suggestions**

- Style guide configuration UI (YAML editor in settings with live preview)
- Team-specific rules support (e.g., company coding standards, tech stack conventions)
- Reviewer suggestion algorithm: git blame + file ownership + recent PR review load
- 2 design partners onboarded: Company A (45 engineers, Python monolith), Company B (12 engineers, TypeScript microservices)

**Week 10: PR Summary + Weekly Digest**

- PR summary generation: 2–3 paragraph executive summary + bullet breakdown
- Weekly digest email: SendGrid integration, HTML email template, plain-text fallback
- Digest includes: total PRs reviewed, AI findings by severity, review velocity vs. prior week, team leaderboard
- First paid trial sign-up converted ($1 for 30 days → $79/month Pro plan)

**Week 11: Dashboard + Analytics**

- Posthog integration: event tracking for every user action (install, PR review, comment, conversion)
- Dashboard: team overview, per-developer stats, PR cycle time trends, AI comment acceptance rate
- A/B testing framework in place for future prompt optimization experiments

---

### Phase 4 — Polish & Beta Launch (Weeks 12–14)

**Week 12: Design Polish + Performance**

- Full UI audit: 38 components reviewed, 22 adjusted, 6 replaced
- Dark mode implemented (CSS custom properties, system preference detection)
- Performance optimization: chunked streaming, lazy loading for large PR diffs
- TTFT (time to first token) reduced from 11.4s to 2.8s via prompt compression

**Week 13: Documentation + Design Partner Expansion**

- User guide: 12 articles (onboarding, features, billing, FAQ)
- API reference: 8 endpoints documented in OpenAPI 3.1
- Admin runbook: incident response, onboarding checklist, billing troubleshooting
- 6 additional design partners onboarded (total: 8 beta users)

**Week 14: Public Beta Launch**

- Pricing page live (Starter $29/dev/mo, Pro $79/dev/mo, Enterprise $249 flat/mo)
- GitHub Marketplace app listing (public beta)
- Launch announcement to 187-person waitlist: 62 sign-ups in 48 hours
- First enterprise inquiry (Fortune 500 logistics company, 200+ engineers)
- Marcus entered fundraising mode with metrics package

---

## 8. Deliverables

### Primary Deliverables

| Deliverable | Format | Location |
|---|---|---|
| Production Next.js application | Vercel (production + preview) | `syntax-ai/app` |
| Database schema + migrations | Supabase | Project: `syntax-ai-prod` |
| GitHub App (test + public beta) | GitHub Marketplace | `syntax-ai/code-review` |
| Design system + component library | Figma | Link in Notion |
| User documentation (12 articles) | GitBook | `syntax-ai/docs` |
| API reference (OpenAPI 3.1) | Swagger UI | `/api/docs` |
| Architecture decision records | Markdown | `/docs/adr/` |
| Admin runbook | Notion | Internal |

### Technical Deliverables

- **RAG pipeline:** Full chunking → embedding → vector storage → retrieval → LLM assembly → output pipeline
- **GitHub App:** OAuth, webhook handler, comment poster, permission manager
- **Stripe integration:** Subscriptions, proration, trials, customer portal
- **Observability stack:** Posthog (analytics), Sentry (errors), PagerDuty (on-call)
- **CI/CD pipeline:** GitHub Actions → Vercel preview on PR, production on merge
- **Security posture:** Webhook signature verification, Supabase Vault token encryption, RLS policies, no plaintext secrets

### Product Deliverables

- **6 core product features** shipped and functional (PR Summary, Inline Comments, Security Scan, Style Guide, Reviewer Suggestions, Weekly Digest)
- **Pricing page** live with Stripe checkout
- **Onboarding wizard** (3 steps, <5 minutes to first PR review)
- **User dashboard** with team analytics and individual developer stats
- **Loom demo library:** 8 product demo videos (3–5 min each) for sales and onboarding

### Business Deliverables

- **Metrics package** for seed fundraise (MRR, user count, retention, conversion rate)
- **3 design partner case studies** (anonymized for publication)
- **First enterprise LOI** (letter of intent from Fortune 500)
- **Waitlist-to-signup conversion data:** 33% (62 signups from 187 waitlist)

---

## 9. Tools & Stack

### Frontend

| Tool | Purpose | Version |
|---|---|---|
| Next.js 14 (App Router) | React framework | 14.2.x |
| TypeScript | Type safety | 5.4.x |
| Tailwind CSS | Styling | 3.4.x |
| shadcn/ui | Component library | (latest) |
| Radix UI | Headless primitives | (latest) |
| Framer Motion | Animations | 11.x |
| Lucide React | Icon library | (latest) |

### Backend & Infrastructure

| Tool | Purpose | Notes |
|---|---|---|
| Supabase | Database, Auth, Storage, Vector, Vault | Production tier |
| Vercel | Hosting, Preview Deployments, Edge Functions | Pro plan |
| GitHub Apps API | PR access, webhook ingestion, comment posting | OAuth + App tokens |
| Stripe | Subscriptions, Billing Portal, Checkout | Connect for multi-tenant |
| SendGrid | Transactional email, Weekly Digest | Pro tier |

### AI/ML

| Tool | Purpose | Model |
|---|---|---|
| OpenAI API | Code review generation | GPT-4o (128K context) |
| OpenAI Embeddings | Code chunk embeddings | text-embedding-3-small |
| Supabase Vector | Vector storage + ANN search | pgvector extension |

### Observability & Reliability

| Tool | Purpose |
|---|---|
| Posthog | Product analytics, feature flags, session replay |
| Sentry | Error tracking, performance monitoring |
| PagerDuty | On-call alerting, incident management |
| GitHub Actions | CI/CD, build automation, test pipelines |
| Clerk (replaced NextAuth) | Auth UI components, multi-tenant session management | 

### Design

| Tool | Purpose |
|---|---|
| Figma | UI/UX design, component library |
| Loom | Async product demos for onboarding and sales |
| Notion | Internal docs, runbooks, decision logs |

---

## 10. KPIs & Results

### Business KPIs (6-Month Post-Launch)

| Metric | Baseline (Week 0) | 3-Month | 6-Month |
|---|---|---|---|
| Monthly Recurring Revenue (MRR) | $0 | $18,400 | $98,000 |
| Active Teams | 0 | 23 | 87 |
| Total Active Users | 0 | 142 | 614 |
| Design Partners | 8 (beta) | 3 (paid) | 14 (paid) |
| Waitlist Conversion Rate | — | 33% | 41% |
| Paid Trial → Paid Conversion | — | 31% | 38% |
| Average Revenue Per User (ARPU) | — | $54 | $89 |
| Net Revenue Retention | — | 108% | 124% |
| Seed Round Raised | $0 | $0 | $1.8M (closed Month 5) |

### Product KPIs

| Metric | Target | Achieved |
|---|---|---|
| AI Comment Acceptance Rate | ≥70% | 76.3% |
| Average Time to First Token (TTFT) | <3s | 2.8s |
| Average PR Review Latency (P95) | <15s | 11.4s |
| Uptime (production) | ≥99.5% | 99.7% |
| Weekly Digest Open Rate | ≥40% | 52% |
| Onboarding Completion Rate | ≥60% | 68% |
| NPS (Net Promoter Score) | ≥40 | 47 |

### Technical KPIs

| Metric | Target | Achieved |
|---|---|---|
| Code Review Coverage (languages) | 3 | 4 (Python, TypeScript, Go, Java) |
| Vector Retrieval Recall@5 | ≥85% | 88% |
| CI/CD Pipeline Duration | <8 min | 6.2 min |
| Production Error Rate | <0.1% | 0.04% |
| Security Incidents | 0 | 0 |
| False Positive Rate (security scan) | <15% | 9.2% |

### Design Partner Testimonials (Anonymized)

> *"We cut our average PR review time from 4.8 hours to 38 minutes. Our bottleneck engineers finally have time to focus on architecture."* — **Engineering Manager, 120-person SaaS company**

> *"The security scan caught a SQL injection pattern that had been in our codebase for 18 months. That alone paid for a year of Pro."* — **VP Engineering, 45-person B2B startup**

> *"The reviewer suggestion feature sounds trivial but it completely eliminated our 'reviewer roulette' problem. The right person reviews the right code every time."* — **CTO, 80-person fintech*

---

## 11. Visual Assets to Mock

### Figma Component Mockups Required

For portfolio presentation and sales materials, the following visual assets should be mocked in Figma:

**1. Dashboard — Team Overview**
- Hero metric cards: "PRs Reviewed This Week," "Avg Review Time," "AI Acceptance Rate," "Team Velocity"
- Trend chart: PR review cycle time over 8 weeks (line chart)
- Team leaderboard: top reviewers by comment count, AI accuracy score
- Layout: 3-column grid, GitHub-inspired dark neutral palette with Syntax AI violet accent

**2. PR Review View — Inline Comments**
- Side-by-side diff view: left = code, right = AI comments
- Comment cards with severity badge (blocker = red, major = amber, minor = gray, nit = blue)
- "Accept / Dismiss / Reply" action row on each comment
- Streaming output animation: comment cards populating in real-time
- Footer: "Reviewed in 4.2s · 12 findings · 2 blockers"

**3. Onboarding Wizard — 3 Steps**
- Step 1: GitHub App installation (illustrated GitHub logo + "Install on your organization")
- Step 2: Repository selection (checkbox list with repo icons and language badges)
- Step 3: First PR review trigger ("Analyze your first PR →" CTA button)
- Progress indicator: dots + step labels

**4. Weekly Digest Email — Desktop Preview**
- Header: Syntax AI logo + "Your Weekly Review Digest"
- Summary stats row: total PRs, AI findings by severity, avg review time
- Highlight card: "Most Impactful Finding" — CVE or architectural issue detected
- Team leaderboard (compact)
- Footer: unsubscribe + "View in app →"

**5. Pricing Page**
- 3-tier card layout: Starter ($29), Pro ($79), Enterprise ($249)
- Feature comparison table below cards
- "Most Popular" badge on Pro
- Social proof section: "Trusted by 87 engineering teams"
- FAQ accordion

**6. Settings — Style Guide Editor**
- YAML editor panel (left) + live preview panel (right)
- Preset rule chips: "OWASP," "PEP8," "Airbnb JS," "Custom"
- Save/Reset buttons
- Connection status indicator (GitHub App linked)

**7. Security Scan Results Modal**
- Full-width modal with CVE-style header (severity badge, CVE ID if applicable)
- Code snippet with vulnerable line highlighted
- "What this means" explanation paragraph
- "Suggested fix" section (text description, not auto-apply)
- Related findings accordion

**8. Mobile Responsive Views**
- Dashboard: single-column card stack
- PR Review: horizontally scrollable diff view
- Pricing: single-tier focus carousel

---

## 12. Portfolio Narrative

### The Hook

In early 2024, Marcus Chen — a two-time founder with exits totaling $40M+ — had a well-defined problem, a strong technical hypothesis, and exactly six months of runway. What he didn't have was a product.

He'd spent four months talking to engineering managers. He'd validated demand. He'd built a waitlist of 187 people on a single Hacker News post. But every time he sat down to build, the complexity stared him down: LLMs, GitHub APIs, RAG pipelines, billing systems, vector databases, security requirements, and a UX to tie it all together.

He needed someone who could take the idea from whiteboard to production — not a feature spec, not a prototype, but a real product that real engineers would pay for.

That's where we came in.

### The Approach

We don't believe in "let's build something and see what happens." We believe in building with conviction — informed conviction.

From day one, the engagement was structured around **validation loops**. Every architectural decision was made against a specific hypothesis. Every feature shipped to design partners before it shipped to the roadmap. Every week, Marcus was in the product giving real feedback — not reviewing slides, not approving Figma mockups, but clicking through the actual app and telling us what hurt.

This is what a $58K engagement should produce: not a spec, not a prototype, not a "v1 that you'll need to rebuild." A product that works, that users pay for, and that raises its next round of funding.

### The Outcome

Six weeks after launch, Syntax AI had 23 paying teams. Three months after launch, Marcus closed a $1.8M seed round at a $7.2M post-money valuation. By month six, they were at $98K MRR and had turned down an acquisition offer from a public dev tools company.

Today, Syntax AI employs 11 people. The GitHub App has 600+ active users. The average team pays $89/month. Net revenue retention sits at 124% — meaning customers are upgrading, not churning.

The product is real. The business is real. And it started with 14 weeks and a clear brief.

---

## 13. Supporting Variants

### Variant A: Short Format (LinkedIn / Pitch Deck)

**Syntax AI — AI-Powered Code Review Platform**

Helped ex-Stripe founder validate + ship a production AI SaaS product in 14 weeks.

**What we built:**
- AI code review engine (GPT-4o + repo-aware RAG, <3s TTFT)
- GitHub App with OAuth + webhook ingestion
- Full-stack app: Next.js, Supabase, Stripe, Vercel
- Security scan, style guide enforcement, reviewer suggestions

**Results:**
- $98K MRR in 6 months
- 23 → 87 paying teams
- $1.8M seed round raised
- 76.3% AI comment acceptance rate

*Engagement: $58K | 14 weeks | 3-person team*

---

### Variant B: Medium Format (Website Portfolio)

# Syntax AI

## AI-Powered Code Review at Machine Speed

**The ask:** Build a production AI SaaS product from scratch — auth, GitHub integration, RAG pipeline, LLM integration, Stripe billing, and a UX that engineers would actually use.

**The approach:** Lean MVP with embedded validation loops. Ship to design partners every 2 weeks. Pricing page on Day 1. Dogfood before launch.

**The build:**

- Next.js 14 frontend with full design system
- Supabase (Postgres + Auth + Vector + Vault) as backend
- GPT-4o-powered review generation with streaming output
- Repo-aware RAG pipeline (88% recall@5 on golden dataset)
- GitHub App with webhook-driven PR analysis
- Stripe subscriptions with trial-to-paid conversion tracking
- Posthog + Sentry observability stack

**The results:**

| Metric | Value |
|---|---|
| MRR at 6 months | $98,000 |
| Paying teams | 87 |
| Seed raised | $1.8M |
| AI acceptance rate | 76.3% |
| Avg review latency (P95) | 11.4s |

*"The product we shipped in 14 weeks became the centerpiece of a $1.8M fundraise. That's the ROI that matters."* — Marcus Chen, Founder & CEO, Syntax AI

---

### Variant C: Long Format (Case Study PDF / Notion Page)

*[Full case study as documented above — use sections 1–12]*

---

### Variant D: Metrics One-Pager (For Fundraising / Sales)

**Syntax AI — Key Metrics (Month 6)**

| Metric | Value |
|---|---|
| MRR | $98,000 |
| Total Active Users | 614 |
| Paying Teams | 87 |
| Avg Revenue Per User | $89 |
| Trial → Paid Conversion | 38% |
| Net Revenue Retention | 124% |
| AI Comment Acceptance Rate | 76.3% |
| Avg PR Review Latency (P95) | 11.4s |
| Uptime | 99.7% |
| NPS | 47 |
| Seed Round | $1.8M (closed Month 5) |
| Team Size | 11 (from 2 at project start) |

**Traction statement:** "From $0 to $98K MRR in 6 months. Turned down an acquisition offer. Currently growing 22% month-over-month."

---

### Variant E: Technical Deep-Dive (For Engineering Audience / Conference Talk)

**Title:** "Building a Repo-Aware Code Review Agent: RAG, LLMs, and the Reality of Production AI"

**Abstract:** This talk walks through the architecture decisions behind Syntax AI — specifically how we built a RAG pipeline that achieves 88% recall@5 on a hand-curated golden dataset, how we kept LLM output latency under 3 seconds for a 500-line PR diff, and why we chose prompt engineering over fine-tuning for a product that needed to iterate weekly.

**Key technical topics:**

1. **Hierarchical chunking strategy** — File → class/function → semantic block, with 20% token overlap. Why 512 tokens, not 1024.
2. **Retrieval evaluation framework** — How we built a golden dataset of 50 code review Q&As and used it to tune top-k and similarity thresholds.
3. **Prompt assembly pipeline** — System prompt (600 tokens) + repo context (4K tokens) + PR diff (up to 60K tokens) + author history (200 tokens). How we compressed this into GPT-4o's 128K context without hitting rate limits.
4. **Streaming output architecture** — Server-Sent Events from Vercel Edge → Next.js App Router → client-side progressive rendering. The state management challenges and how we solved them.
5. **False positive reduction** — The feedback loop between acceptance rates in Posthog and prompt iteration cycles. How we went from 62% to 76% acceptance in 8 weeks.
6. **Security considerations** — Webhook signature verification, Supabase Vault for GitHub token encryption, RLS policies, and the OWASP Top 10 injection vectors we had to guard against in LLM prompt assembly.

---

## Appendix: Project Retrospective

### What Went Right

- **Embedding the client in the product from Week 2:** Marcus's daily usage and feedback prevented expensive re-work. He caught 3 UX anti-patterns in Week 3 Figma that would have required major refactoring in Week 8.
- **Pricing page on Day 1:** Forcing the product definition through a pricing page clarified exactly what the paid tier meant before any feature was built. This prevented scope creep and became the team's north star.
- **Dogfooding in Week 7:** Reviewing our own codebase with our own tool was the single most valuable testing exercise. 11 real bugs found. Zero additional bugs found by design partners in alpha.
- **Weekly waitlist emails:** 34 qualitative responses from 187 subscribers. Each one was a user interview we didn't have to schedule. The feedback directly shaped the Week 8–11 roadmap.

### What We'd Do Differently

- **Start security review earlier:** Webhook signature verification was initially scheduled for Week 5 but should have been Week 2 (we caught it in discovery — we just didn't act fast enough). In retrospect, every security-critical path should be zero-day, not Week 5.
- **Invest in onboarding analytics from Week 1:** We added Posthog in Week 11, which meant we had 10 weeks of dark time with no behavioral data. Knowing where users dropped off in onboarding would have accelerated optimization by weeks.
- **Fine-tuning was right to exclude, but the decision was harder than it needed to be:** We were correct to avoid fine-tuning at MVP stage. But the client brought it up 3 times. We should have documented a "fine-tuning trigger condition" upfront — a specific acceptance rate threshold that, if hit, would justify the fine-tuning investment. We didn't set that bar, so the conversation kept recurring.

### Key Decisions Log

| Decision | Alternative Considered | Why We Chose This |
|---|---|---|
| GitHub App before IDE plugin | Start with VS Code extension | Zero friction for design partners; existing webhook infra |
| Prompt engineering over fine-tuning | Fine-tune GPT-4o | Faster iteration, lower cost, no retraining overhead at MVP |
| Supabase Vector over Pinecone | Pinecone, Weaviate | Single tool for DB + auth + vector = simpler ops |
| Stripe on Week 6 | Defer to post-MVP | Forced product clarity; became roadmap proxy |
| shadcn/ui component library | Build from scratch | 3x faster UI development; Marcus preferred GitHub-like aesthetic |
| Stream output (SSE) over polling | Polling every 2s | Better UX; Marcus insisted on this in Week 1 kickoff |

---

*Document version: 1.0 | Last updated: 2025 | Classification: Client-facing (approved for public portfolio use)*
