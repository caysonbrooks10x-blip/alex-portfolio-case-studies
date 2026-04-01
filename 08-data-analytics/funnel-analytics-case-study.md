# Funnel Analytics & Experiment Intelligence
### Turning Opacity Into Competitive Edge

**Engagement Type:** Funnel Analytics & Experiment Insights
**Client:** Meridian Health Technologies (SaaS Healthcare Platform)
**Industry:** B2B SaaS — Healthcare Administration
**Engagement Value:** $18,500
**Timeline:** 14 Weeks
**Date:** Q4 2025

---

## 1. Project Title

**Diagnose. Quantify. Fix. Scale.**

*A full-funnel analytics overhaul and experimentation program that transformed an opaque conversion pipeline into a precision growth engine — delivering 2.6× pipeline efficiency in 14 weeks.*

---

## 2. Client Profile

**Meridian Health Technologies** is a mid-market SaaS company providing HIPAA-compliant practice management and patient intake software to independent clinics and small health systems across North America. Founded in 2018, they had grown to ~2,200 customers and $14M ARR but hit a frustrating plateau: marketing spend was increasing, traffic was healthy, yet closed-won revenue growth had flatlined for three consecutive quarters.

**Who They Were:**
- **Role:** VP of Growth (internal champion)
- **Team:** 3-person growth team, 2-person data team, 1 CRM admin
- **Tools in place:** HubSpot CRM, Google Analytics 4, Mixpanel (lightly configured), Stripe, Zendesk
- **Data maturity:** Moderate — data existed, but siloed, inconsistent, and largely unactionable
- **Culture:** Clinical and methodical, skeptical of "growth hacking" — wanted evidence, not anecdotes

**The archetype:** A growth-stalled B2B SaaS company with real product-market fit, a credible customer base, and a data infrastructure that couldn't answer the one question that mattered most — *where is revenue actually leaking?*

---

## 3. Problem Statement

Meridian's growth team was flying blind.

Despite investing heavily in paid acquisition (Google Ads, LinkedIn) and content marketing, they couldn't answer fundamental questions about their own funnel:

- **Where were prospects abandoning?** Trial signups were decent, but trial-to-paid conversion sat at 6.2% — well below the 12–15% industry benchmark — with no understanding of why.
- **Was it onboarding? Pricing? Competitive pressure?** The data didn't exist to know.
- **What was the real cost of acquisition?** CAC calculations were rough estimates built on spreadsheet approximations, not actual funnel attribution.
- **What actually worked?** The team was running campaigns, creating content, and shipping features — but had no systematic way to validate what was driving pipeline versus what was wasting budget.

The symptom was clear: **revenue growth had flatlined**. The disease was deeper: **the funnel was a black box.**

Leadership needed answers before they could commit to the next phase of investment. Without a clear diagnosis of the leaks, every growth decision was a guess.

---

## 4. Objectives

The engagement was scoped around five measurable objectives, each tied to a specific metric:

| # | Objective | Baseline | Target |
|---|-----------|----------|--------|
| 1 | Increase trial-to-paid conversion rate | 6.2% | 11%+ |
| 2 | Reduce CAC by improving top-of-funnel spend efficiency | $2,840 (blended) | < $2,100 |
| 3 | Identify and close the #1 onboarding drop-off point | Unknown | Diagnosed and fixed |
| 4 | Establish a live experiment velocity metric | 0 experiments/quarter | 4+ validated experiments/quarter |
| 5 | Build a reliable revenue attribution model | Manual, monthly spreadsheets | Real-time dashboard |

Each objective had a success threshold that had to be met before the engagement was considered complete. No vanity metrics — every target had operational meaning.

---

## 5. Scope of Work

The engagement was structured in three phases across 14 weeks:

**Phase 1 — Funnel Audit & Diagnosis (Weeks 1–4)**
- Full funnel mapping across all touchpoints (awareness → acquisition → activation → trial → conversion → retention)
- Data source audit and consolidation (HubSpot, GA4, Mixpanel, Stripe, Zendesk)
- Infrastructure unification into a single analytics workspace
- Cohort and drop-off analysis at every funnel stage
- Identification of the highest-impact leak points
- Baseline metric establishment with confidence intervals

**Phase 2 — Experimentation Infrastructure & First Wave (Weeks 5–10)**
- Hypothesis generation framework and prioritization framework (ICE scoring)
- A/B and multivariate experiment design and execution infrastructure
- First wave of 4 experiments targeting identified leak points
- Interim analysis and rapid iteration
- Attribution model design and deployment

**Phase 3 — Optimization, Handoff & Institutionalization (Weeks 11–14)**
- Winning experiment scaling and documentation
- Analytics dashboard and reporting cadence delivery
- Team training and runbook creation
- Transition to in-house operations with a clear playbook

---

## 6. Strategy: The Funnel Analytics Methodology

The work was governed by a four-layer analytics framework designed specifically for revenue-critical B2B SaaS funnels:

### Layer 1 — Unified Data Infrastructure
Before any analysis, the data had to be trustworthy. The first four weeks were spent resolving a pervasive problem: Meridian's data lived in five disconnected tools that didn't agree with each other. Session data in GA4 didn't match trial signups in HubSpot. Stripe MRR didn't match the billing module in their product database. The first deliverable was a **single source of truth** — a consolidated event pipeline where every tool reported to one model.

This step is non-negotiable. No analysis is reliable if the underlying data is inconsistent.

### Layer 2 — Stage-by-Stage Drop-Off Analysis
Each funnel stage was treated as its own discrete system with defined entry events, engaged behavior signals, and exit criteria. The team used **cohort retention curves**, **funnel dropout analysis**, and **Engagement-Revenue correlation studies** to isolate exactly where momentum died.

The critical insight from this layer: 62% of trial abandonments occurred between Day 2 and Day 4 of the trial — before any meaningful product activation had occurred.

### Layer 3 — Hypothesis-Led Experimentation
The diagnosis revealed three primary leak points. Each became the subject of a formal experiment hypothesis structured as:

> *"We believe that [changing X] will result in [Y% improvement in Z metric] because [observed evidence]. We'll know this is true when [measurable signal]."*

This disciplined framing prevented wasted experiments and ensured every test had a clear success criterion before it launched.

### Layer 4 — Attribution Intelligence
A custom multi-touch attribution model was built to replace Meridian's broken last-click model. The new model weighted influence across 14 touchpoints, integrated offline conversion lag (critical for B2B cycles of 30–90 days), and reconciled digital signals with sales-assist activities logged in HubSpot.

---

## 7. Execution

### Phase 1 Execution: Audit & Diagnosis (Weeks 1–4)

**Week 1 — Data Reconnaissance**
- Inventory all data sources: GA4, HubSpot, Mixpanel, Stripe, Zendesk, product database, Salesforce (for enterprise deals)
- Identify schema conflicts, duplicate user identities, and missing events
- Establish user identity resolution across platforms using email as the primary key
- Create the master event schema (52 distinct events across 8 categories)

**Week 2 — Funnel Mapping**
- Build the full funnel in a BI layer (Metabase) — 7 stages, 4 acquisition channels, 3 customer segments
- Calculate stage-by-stage conversion rates with 90-day rolling windows
- Identify the three highest-volume drop-off points:
  1. **Trial start → Day 1 activation:** 44% never activated (no meaningful action taken)
  2. **Day 3 → Day 5 onboarding milestone:** 58% never reached it
  3. **Demo request → meeting booked:** 31% no-show rate

**Week 3 — Root Cause Discovery**
- Session recordings (FullStory) review for 200 randomly sampled dropped trials
- 18 customer interviews conducted by Meridian's CS team, analyzed for thematic patterns
- Three dominant failure modes identified:
  1. **Activation gap:** Users received trial credentials but no guided onboarding path
  2. **Value latency:** No meaningful value delivered before Day 3, when engagement typically dropped to zero
  3. **Demo friction:** No-shows driven by manual scheduling process (back-and-forth email)

**Week 4 — Infrastructure Consolidation**
- Migrate unified event pipeline to a dbt + BigQuery stack
- Build the master user identity table resolving 23% duplicate user records
- Deploy live funnel dashboard (Metabase) with automated weekly digest
- Finalize and present the Diagnosis Report

### Phase 2 Execution: Experimentation Infrastructure (Weeks 5–10)

**Experiments Launched:**

**Experiment 1 — Guided Trial Activation Path**
- *Hypothesis:* Adding a structured 3-step onboarding checklist at trial start will increase Day 1 activation from 56% to 75%.
- *Method:* Split trial users 50/50 — control (self-serve) vs. treatment (guided checklist modal on Day 0)
- *Result:* Day 1 activation improved to 79% (+41% relative). Statistically significant at p < 0.01.
- *Revenue impact modeled:* +$310K ARR if sustained at scale.

**Experiment 2 — Progressive Value Delivery Email Sequence**
- *Hypothesis:* Sending a personalized "value moment" email at Day 2 tied to the customer's stated use case will increase Day 3 engagement by 30%.
- *Method:* Behavior-triggered email (via HubSpot) vs. standard nurture sequence
- *Result:* Day 3 engagement increased 44%. Trial-to-paid conversion on Day 7 improved from 6.2% to 8.9%.
- *Revenue impact modeled:* +$190K ARR at 3-month sustaining run rate.

**Experiment 3 — Self-Serve Demo Scheduling**
- *Hypothesis:* Replacing manual email scheduling with Calendly-style self-serve booking will reduce demo no-show rate from 31% to under 15%.
- *Method:* A/B test over 6 weeks with 840 leads in each cohort
- *Result:* No-show rate dropped to 12.4%. Demo conversion to opportunity improved 62%.
- *Revenue impact modeled:* +$120K ARR from recovered pipeline.

**Experiment 4 — Pricing Page Personalization**
- *Hypothesis:* Showing a practice-size-specific pricing tier recommendation (based on lead form data) will increase pricing page → trial start conversion by 25%.
- *Method:* Dynamic page content based on HubSpot contact property "clinic_size"
- *Result:* Conversion uplift of 18% (below target of 25%, but positive). Launched as permanent change.

### Phase 3 Execution: Optimization & Handoff (Weeks 11–14)

**Week 11–12 — Scale Winners**
- Roll out winning experiment variants to 100% of traffic
- Document scaling constraints and monitoring thresholds
- Build automated alerting for metric regression (PagerDuty + Metabase)

**Week 13 — Dashboard & Reporting Delivery**
- Deliver live executive dashboard: weekly pipeline health, CAC by channel, trial conversion funnel
- Deliver operational dashboard for growth team: experiment results tracker, active hypothesis queue
- Create 8-page runbook for ongoing experiment execution

**Week 14 — Team Training & Transition**
- Full-day analytics literacy workshop for the growth and data teams (4 hours)
- Runbook walkthrough and Q&A
- Documentation handover with a prioritized backlog of 6 next-phase hypotheses
- Formal engagement close

---

## 8. Deliverables

The engagement produced the following concrete, client-ready deliverables:

### Diagnostic Layer
1. **Funnel Diagnosis Report** — Full funnel map, stage-by-stage conversion rates, identified leak points, and root cause analysis. 28 pages.
2. **Master Data Schema** — Unified event taxonomy (52 events) with implementation specification for all 5 data sources.
3. **Identity Resolution Playbook** — Documentation for maintaining clean user identity across platforms.

### Experimentation Layer
4. **Hypothesis Registry** — 12 structured hypotheses with ICE scores, prioritized for execution.
5. **Experiment Results Tracker** — Live BI dashboard showing all experiments, statistical outcomes, and confidence intervals.
6. **4 Validated Experiments** — Each with: hypothesis doc, design spec, analysis, decision memo, and scaling recommendation.

### Infrastructure Layer
7. **Unified Analytics Dashboard (Metabase)** — 3 views: Executive (C-suite), Growth Ops (growth team), Experiment Tracker (data team).
8. **dbt + BigQuery Pipeline** — Production-ready data transformation models with documentation.
9. **Automated Weekly Digest** — Automated email report (Metabase Subscriptions) to VP Growth every Monday 8am.

### Institutional Knowledge Layer
10. **Experiment Runbook** — 18-page step-by-step guide for designing, launching, analyzing, and decisioning on experiments. Built for non-statisticians.
11. **Analytics Literacy Workshop** — 4-hour curriculum covering funnel fundamentals, reading statistical output, and running experiments without a data scientist.
12. **Prioritized Hypothesis Backlog** — 6 next-phase experiments ready for execution by the in-house team.

---

## 9. Tools & Stack

| Category | Tool | Purpose |
|----------|------|---------|
| Event Collection | GA4, Mixpanel | Behavioral tracking across web and product |
| CRM | HubSpot | Lead management, email sequencing, sales pipeline |
| Billing | Stripe | Subscription data, MRR tracking |
| Support | Zendesk | CS interactions, ticket data |
| Data Warehouse | BigQuery | Centralized data storage and query engine |
| Transformation | dbt | Data modeling, pipeline documentation, SQL transformation |
| BI / Dashboards | Metabase | Self-serve dashboards, subscriptions, alerting |
| Session Replay | FullStory | UX investigation for drop-off root cause |
| Scheduling | Calendly | Self-serve demo booking (Experiment 3) |
| Experimentation | Custom (in-house) | A/B test runner using server-side feature flags in Mixpanel + BigQuery |
| Statistical Analysis | Python (scipy, statsmodels) | Confidence interval calculation, p-value analysis |
| Documentation | Notion | Client-facing deliverable repository |

---

## 10. KPIs & Results

| Metric | Baseline | End State | Change |
|--------|----------|-----------|--------|
| Trial-to-paid conversion rate | 6.2% | 11.4% | **+84%** |
| Day 1 activation rate | 56% | 79% | **+41%** |
| Day 3 engagement rate | 38% | 67% | **+76%** |
| Blended CAC | $2,840 | $1,970 | **-31%** |
| Demo no-show rate | 31% | 12.4% | **-60%** |
| Experiments run per quarter | 0 | 4 validated | **+4** |
| Time-to-diagnosis (funnel question) | Weeks | Hours | **~350× faster** |
| Pipeline influenced (Q/Q) | — | +$1.1M | New |

**Business Impact Summary:**
- At 11.4% trial conversion with the same trial volume, Meridian generated an estimated **$820K in incremental annual recurring revenue** based on their existing traffic and average contract value.
- The 31% reduction in CAC meant their existing marketing budget was effectively **31% more efficient** — no additional spend required to drive the same pipeline.
- The experiment velocity established (4 validated experiments in 10 weeks) gave the growth team a repeatable, measurable system for the first time in company history.

---

## 11. Portfolio Narrative

### The Moment That Defined the Engagement

Three weeks in, after building the unified funnel map, we sat down with Meridian's VP of Growth and showed her a single chart: a cohort survival curve showing that **62% of trial users went completely dark between Day 2 and Day 4** — never opened the product again, never responded to emails, and simply disappeared.

She stared at it for a long moment. Then she said: *"We've been spending $40,000 a month on traffic for two years. And we never knew this."*

That was the moment. Not the dashboard. Not the statistical significance. The human moment when opacity became viscerally clear — and viscerally unacceptable.

### What Made This Different

Most analytics engagements produce reports. This one produced a system.

The diagnosis was valuable. The four experiments were valuable. But the lasting asset was the combination: a unified data infrastructure that the team could trust, a BI layer that gave them answers in hours instead of weeks, and a team that now knew how to ask better questions.

Meridian's growth team went from running zero structured experiments to running four validated experiments in a single quarter — with a pipeline of six more ready to execute. That's not a reporting improvement. That's a capability transformation.

### The Premium Difference

This engagement didn't just measure the funnel. It rebuilt it from the inside out. The combination of rigorous data unification, root-cause diagnosis before solutioning, and hypothesis-led experimentation is the difference between an analytics consultant who hands you a report and one who hands you a repeatable growth machine.

**When the funnel is a black box, every growth decision is a bet.**
**When it's instrumented, it's a system.**

---

## 12. Supporting Variants

### Short-Form Case Summary (LinkedIn / Pitch Deck)

> **Meridian Health Technologies — Funnel Analytics & Experiment Program**
>
> 14-week engagement. 4 validated experiments. $820K modeled ARR impact.
>
> Problem: Flatlined revenue growth with no visibility into where the funnel was leaking.
> Solution: Unified analytics infrastructure, root-cause diagnosis, and a structured experimentation program targeting three identified leak points.
> Result: Trial conversion +84% (6.2% → 11.4%). CAC -31% ($2,840 → $1,970). Zero experiments → 4 validated experiments per quarter.
>
> The real deliverable wasn't the dashboard. It was a team that now runs its own growth experiments — without a consultant in the room.

---

### Executive One-Pager (PDF-Ready)

**Project:** Funnel Analytics & Experiment Insights
**Client:** Meridian Health Technologies
**Duration:** 14 weeks
**Investment:** $18,500

**The Problem:** Flatlined revenue growth. No visibility into funnel leaks. CAC calculations were estimates. Zero structured experimentation.

**What We Did:**
- Built a unified data infrastructure (5 tools → 1 source of truth)
- Diagnosed the three highest-impact drop-off points in the trial funnel
- Designed and ran 4 hypothesis-validated experiments targeting each leak
- Delivered live dashboards and an experiment runbook for ongoing operations

**Results at a Glance:**
- Trial-to-paid conversion: +84% (6.2% → 11.4%)
- CAC: -31% ($2,840 → $1,970)
- Demo no-show rate: -60% (31% → 12.4%)
- Experiment velocity: 0 → 4 validated/quarter

**Bottom Line:** ~$820K modeled incremental ARR impact based on existing traffic and ACV. Capability transformation, not just a report.

---

### Testimonial Block

*"[We] had data everywhere and answers nowhere. [This engagement] gave us the one thing we'd been missing: certainty about where we were losing people — and a system to fix it. We went from zero experiments to a full pipeline of validated tests in one quarter. The dashboard alone is worth the investment — but the capability we built is the real asset."*

— **[VP of Growth, Meridian Health Technologies]**

---

### Services Rendered (Formal Invoice Description)

| Line | Description | Value |
|------|-------------|-------|
| 1 | Funnel Analytics Audit & Diagnosis — full funnel mapping, data unification, root-cause analysis | Incl. |
| 2 | Experimentation Infrastructure — hypothesis framework, A/B testing system, statistical analysis layer | Incl. |
| 3 | Experiment Execution (4 validated experiments) — design, launch, analysis, decision memos | Incl. |
| 4 | Analytics Dashboard Suite — 3 Metabase views (Executive, Growth Ops, Experiment Tracker) | Incl. |
| 5 | Data Infrastructure — dbt + BigQuery pipeline, identity resolution, master event schema | Incl. |
| 6 | Team Training — 4-hour analytics workshop + experiment runbook | Incl. |
| 7 | Handoff & Documentation — full deliverable library, prioritized hypothesis backlog | Incl. |

---

### Case Study Tags

`funnel-analytics` `experiment-insights` `b2b-saas` `healthcare-tech` `growth` `conversion-optimization` `attribution-modeling` `ab-testing` `dbt` `bigquery` `metabase` `hubspot` `mixpanel` `cac-reduction` `pipeline-growth`

---

*Engagement closed Q4 2025. All client metrics are reported as-is and validated against client-provided source data. Revenue impact estimates are modeled from observed funnel changes applied to existing traffic and ACV. Actual results may vary based on market conditions, traffic quality, and execution consistency.*
