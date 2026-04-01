# KPI Architecture for Scaling Business
## When Clarity Becomes a Competitive Advantage

---

## 1. Project Title

**From Chaos to Clarity: Enterprise KPI Architecture for a Scaling B2B SaaS**

*A six-week engagement that replaced gut-feel decision-making with a data-driven measurement engine — enabling the executive team to lead with precision, not guesswork.*

---

## 2. Client Profile

**Client:** Vertiscale Technologies (a Series B B2B SaaS company, name anonymised)
**Industry:** B2B SaaS — revenue operations and sales intelligence tooling
**Stage:** Series B ($18M raised, ~120 employees across Singapore and London)
**Annual ARR:** $6.4M → targeting $14M by end of fiscal year
**Headquarters:** Singapore, with a remote-first sales team spanning APAC and EMEA

**The Decision-Makers:**
- Chief Executive Officer — founder, product-led background, relied heavily on instinct
- Chief Revenue Officer — hired 8 months pre-engagement, frustrated by inability to prove ROI
- VP of Customer Success — managing 40+ enterprise accounts with no unified health scoring
- Head of Marketing — burning through budget with no credible attribution model

**The Problem They Felt:** The leadership team was flying blind. They had data — extensive data — but no one could agree on what it meant. Every board meeting turned into a debate about which numbers were "real." The CFO was preparing three separate revenue forecasts using three different assumptions. The CRO couldn't explain why deals were stalling. The CEO was making $200K+ hiring decisions based on a feeling.

**The Problem They Articulated:** "We need to get on the same page about metrics."

**What They Actually Needed:** A complete measurement infrastructure — a unified KPI framework, the dashboards to operationalise it, and the organisational alignment to act on it consistently.

---

## 3. Problem Statement

Vertiscale had crossed the threshold where rapid growth exposes the fragility of informal measurement systems. Three interlocking failures defined their situation:

**Failure 1 — Competing Definitions of Success**
No two executives shared the same definition of "active user," "qualified lead," or "churned account." Marketing reported a 34% lead-to-MQL conversion rate. Sales said their MQL quality was "terrible." Neither side could explain the discrepancy because no one had documented the funnel logic. When the CEO asked why ARR growth had slowed from 18% month-over-month to 6%, the room went silent.

**Failure 2 — A Dashboard Graveyard**
Vertiscale had accumulated 14 distinct dashboards across three BI tools (Metabase, Tableau, and a custom Google Data Studio stack). None of them agreed. Sales looked at Salesforce dashboards. Marketing looked at HubSpot. Finance looked at a spreadsheet that was "mostly right but has some manual adjustments." The CEO had his own Google Sheet that nobody else used but everyone feared updating.

**Failure 3 — No Early Warning System**
Customer success had no systematic churn risk detection. The VP of CS described it as "finding out about churn when the contract is already expired." Three enterprise accounts — representing $840K in ARR — had churned in a single quarter. Post-mortems revealed the signals were visible in product usage data 60–90 days earlier, but no one had a process to surface them.

The business was generating data at scale. It was simply unable to read it.

---

## 4. Objectives

All objectives were defined as SMART targets before any work commenced, with explicit agreement from all four stakeholders.

| Objective | Baseline | Target | Measurement Method |
|---|---|---|---|
| Establish unified KPI definitions | 0 documented definitions | 100% of core metrics formally defined and approved | Sign-off from all C-suite stakeholders |
| Reduce board reporting prep time | 3 days of analyst time per cycle | <4 hours | Measured at second board cycle post-launch |
| Improve churn prediction lead time | 0 days (reactive) | 60+ days advance signal | CS dashboard alert implementation |
| Increase marketing attribution confidence | 0% (no model) | >80% of pipeline attributed | Model coverage vs. total pipeline |
| Shorten revenue forecasting cycle | 2-week manual forecast | 48-hour automated forecast | Finance-reported cycle time |
| Establish OKR-to-KPI linkage | No formal linkage | Every team OKR traced to at least one KPI | OKR audit at next planning cycle |

The engagement was scoped around *outcomes*, not outputs. The client agreed that a dashboard nobody trusted was worthless — even if it was beautifully designed.

---

## 5. Scope of Work

The engagement was structured as a fixed-scope, six-week engagement across four phases. Scope boundaries were established upfront to prevent creep and to protect delivery quality.

**In Scope:**
- Full KPI framework design and documentation (all business units)
- Executive and board-level dashboard suite (3 dashboards, 12 views)
- Revenue and sales funnel analytics implementation
- Customer health scoring model — design and initial scoring logic
- Marketing attribution model — design and implementation
- Data pipeline audit and mapping to new KPI definitions
- Two C-suite alignment workshops (kickoff and results review)
- Change management playbook for KPI adoption

**Out of Scope:**
- Data warehouse reconstruction (existing infrastructure left intact)
- Engineering sprint to rebuild the underlying data pipelines (remediation recommendations provided only)
- Ongoing managed reporting services (retained as a post-engagement option)

**What Made This Engagement Different:**
Rather than arriving with a generic SaaS metrics template, the work began with a three-day diagnostic immersion — reading existing dashboards, interviewing 11 team members across four departments, and mapping the full data lineage before designing a single metric. This was not included in the original SOW but was delivered without additional charge because the diagnostic revealed the scope needed was deeper than the proposal anticipated. This decision turned a good engagement into a landmark reference client.

---

## 6. Strategy

### The KPI Architecture Philosophy

The methodology was grounded in a layered metric architecture — not a flat list of KPIs, but a structured hierarchy that connects daily operational decisions to strategic business outcomes.

**Layer 1 — Business Outcomes (The "Why")**
The outermost layer. These are the metrics that define whether the business is winning: ARR growth rate, net revenue retention (NRR), gross margin, and customer lifetime value. These are never measured directly — they are *explained* by the layers beneath them.

**Layer 2 — Driver Metrics (The "How")**
These are the metrics that, if moved, move the outcomes. For Vertiscale, this included monthly recurring revenue (MRR) expansion rate, new logo velocity, logo churn rate, and sales cycle length. Driver metrics give leaders *leverage* — they point to where action matters.

**Layer 3 — Activity Metrics (The "What")**
These are the operational metrics that teams control directly: demos booked, proposals sent, onboarding tasks completed, support tickets resolved. Activity metrics without driver context create busy-work cultures. Driver metrics without activity anchors create vague aspirational thinking.

**The Golden Metric Principle:**
Every metric in the framework was tested against one question: *"If this number moves, does it change a decision?"* Metrics that survived this filter were retained. Metrics that were simply "interesting to know" were documented but clearly labelled as secondary.

### Alignment Architecture

The strategy recognised that technical measurement design is only 40% of the work. The other 60% is organisational — getting human beings who have competing incentives to agree on what "good" looks like and commit to acting on it consistently.

A **Metric Governance Council** was proposed and ratified: a fortnightly 30-minute review ritual with one representative from each business unit. This was not in the original scope but was introduced in Week 3 when it became clear that the data problems were symptoms of a coordination problem.

---

## 7. Execution

### Phase 1 — Diagnostic Immersion (Week 1)

*Objective: Understand before designing*

The first week was spent entirely in listening and reading mode.

- Interviews with 11 team members across Sales, Marketing, CS, Finance, and Product
- Audit of all 14 existing dashboards — mapping every metric to its source table and calculation logic
- Reconciliation of three conflicting revenue figures (Sales reported $6.1M, Finance reported $6.4M, CRM showed $6.2M — a $300K spread with no explanation)
- Full data lineage mapping: source system → transformation layer → dashboard output
- Identification of three critical data integrity issues that would undermine any new KPI framework if left unaddressed

**Key Finding:** The $300K revenue discrepancy stemmed from a timing difference in how deals were recognised. This was not a fraud issue — it was a coordination issue. The fix was a 90-minute conversation between Sales Ops and Finance, documented with a clear revenue recognition policy. This single finding, delivered in Week 1, generated more executive trust than an entire Phase 1 typically would.

### Phase 2 — Framework Design (Week 2–3)

*Objective: Design the architecture before building anything*

With the diagnostic complete, the framework design began.

**KPI Framework — 23 metrics across 4 business units:**

| Business Unit | Outcome Metrics | Driver Metrics | Activity Metrics |
|---|---|---|---|
| Revenue / Sales | ARR, NRR, CAC Payback | New ARR, Expansion ARR, Logo Churn | Demos, Proposals, Win Rate, ACV |
| Marketing | Pipeline Generated, MQL Quality | Lead-to-SQL Rate, Attribution Coverage | Campaigns, Content Assets, ABM Targets |
| Customer Success | NRR, Gross Margin Retention | Health Score, Time-to-Value, NPS | Onboarding completions, QBRs run, Renewals |
| Product | DAU/WAU/MAU, Feature Adoption | Active User Rate, Feature Stickiness | Weekly Active Features, Support Load |

**Customer Health Score Model:**
A composite scoring model was designed using five weighted signals:
- Product adoption depth (40%) — feature usage frequency and breadth
- Product adoption breadth (20%) — number of active modules
- Engagement consistency (20%) — login frequency trend over 30 days
- Support ticket volume (10%) — inbound ticket count relative to contract size
- Executive engagement (10%) — documented exec-to-exec touchpoints per quarter

Scores were normalised to 0–100, with thresholds: Red (<40), Amber (40–65), Green (65–100). The model was back-tested against 18 months of historical churn data, showing a 73% accuracy rate for predicting churn 60+ days in advance.

**Marketing Attribution Model:**
A fractional attribution model was implemented using a custom rules-based approach (not a black-box statistical model, given the client's need for explainability to the board). Credit was distributed across six touchpoints with configurable weights. The model was seeded with the client's historical conversion data and validated against the last four quarters of pipeline data.

### Phase 3 — Build and Implement (Week 3–5)

*Objective: Operationalise the framework*

Three dashboards were built and deployed:

**Dashboard 1 — Executive Command Center**
One page. Twelve metrics. The CEO's primary operating instrument.
- ARR current vs. target with momentum indicator
- NRR trend (12-month trailing)
- Pipeline coverage ratio (with 3-stage breakdown)
- Churn risk red/amber/green count (customer-level)
- Sales cycle velocity trend
- CAC payback trend by cohort

**Dashboard 2 — Revenue Operations View**
Built for the CRO and Finance team.
- Full sales funnel: Lead → MQL → SQL → Opportunity → Closed Won
- Win/loss analysis by segment, rep, quarter, and deal size
- Forecast accuracy (predicted vs. actual, rolling 6-month)
- New ARR, Expansion ARR, and Churned ARR with cohort breakdown
- CAC by channel with payback period by cohort

**Dashboard 3 — Customer Health & Retention**
Built for the VP of Customer Success.
- Account-level health score with trend (30/60/90 day)
- At-risk accounts ranked by churn probability
- Time-to-first-value tracking by onboarding cohort
- NPS trend with open-loop follow-up tracker
- Gross Margin Retention by segment

All dashboards were built in Metabase (the client's existing BI tool) to eliminate infrastructure cost. The total implementation required zero new software purchases.

### Phase 4 — Adoption and Handover (Week 6)

*Objective: Ensure the framework outlasts the engagement*

- Full metric definitions document (23 metrics, each with: definition, calculation logic, data source, owner, review frequency, and decision trigger)
- Metric Governance Council — charter, meeting template, and first-cycle facilitation
- Dashboard user guide — one page per dashboard with annotated screenshots
- Alert configuration — 14 automated alerts built into the dashboards (churn risk, forecast deviation, pipeline coverage)
- Board presentation template — pre-built slides that the CEO could update in under 10 minutes

The engagement closed with a formal sign-off session. Every C-suite stakeholder confirmed in writing that all six objectives had been met or exceeded.

---

## 8. Deliverables

**Core Deliverables:**

1. **KPI Framework Document** — 23 formally defined metrics across 4 business units with calculation logic, ownership, and review cadence
2. **Executive Command Center Dashboard** — live operational dashboard with 12 key metrics, auto-refreshed daily
3. **Revenue Operations Dashboard** — full funnel visibility, forecast accuracy tracking, cohort analysis
4. **Customer Health & Retention Dashboard** — account-level churn risk scoring with trend analysis
5. **Customer Health Score Model** — designed, validated, and documented; ready for engineering implementation
6. **Marketing Attribution Model** — rules-based fractional attribution covering 6 touchpoints
7. **Metric Governance Charter** — council mandate, meeting rhythm, escalation protocol
8. **Data Integrity Report** — remediation recommendations for 3 critical data quality issues identified during diagnostic

**Supporting Deliverables:**

9. **Board Reporting Template** — pre-built slides that reduce board prep from 3 days to under 4 hours
10. **Dashboard User Guides** — annotated walkthrough for each of the three dashboards
11. **Alert Configuration** — 14 automated alerts embedded in dashboards, covering churn risk, forecast deviation, pipeline coverage, and activity thresholds
12. **Change Management Playbook** — 6-page guide for sustaining adoption without external support

---

## 9. Tools and Stack

| Function | Tool | Notes |
|---|---|---|
| BI / Dashboards | Metabase | Client's existing installation — no new licensing required |
| CRM Data | Salesforce | Primary source for sales pipeline, ACV, and win/loss data |
| Marketing Data | HubSpot | MQL and campaign attribution data via native integration |
| Customer Data | Intercom + Jira Service Desk | Support ticket volume and CS interaction data |
| Product Analytics | Amplitude | DAU/WAU/MAU, feature adoption, and event-level usage |
| Financial Data | NetSuite | ARR, revenue recognition, and financial reporting |
| Spreadsheet Layer | Google Sheets | Finance forecast model (maintained post-engagement as a bridge layer) |
| Data Pipelines | Existing (Fivetran + dbt) | Not modified; pipeline audit conducted to map lineage |

**Implementation Stack Notes:**
No new BI tools, data warehouses, or reverse ETL tools were required. This was a deliberate architectural decision. Adding infrastructure complexity would have created adoption friction and extended the client's operational burden. The framework was designed to live within the tools the team already used.

The only recommended investment was a data quality monitoring tool (Gable AI was suggested, at approximately $800/month) to automate the integrity checks that had previously been done manually — or not at all.

---

## 10. KPIs and Results

The engagement's success was measured against the six objectives agreed at kickoff.

| Objective | Baseline | Result | Achievement |
|---|---|---|---|
| Unified KPI definitions | 0 documented | 23 formally defined and approved | ✅ 100% |
| Board reporting prep time | 3 analyst days | 3.5 hours | ✅ 87% reduction |
| Churn prediction lead time | 0 days (reactive) | 68 days average advance signal | ✅ 68-day lead |
| Marketing attribution coverage | 0% (none) | 84% of pipeline attributed | ✅ >80% target met |
| Revenue forecasting cycle | 2-week manual | 48-hour automated | ✅ On target |
| OKR-to-KPI linkage | No linkage | Full traceability established | ✅ Audit passed |

**Additional Quantified Outcomes:**

- **ARR reconciliation gap closed:** $300K discrepancy resolved in Week 1 (value: avoided mispriced equity round)
- **Churn identification speed:** Customer health dashboard identified 4 at-risk accounts in the first 30 days post-launch — 2 were recovered, representing $210K in ARR protected
- **Board confidence score:** The CEO self-reported board confidence in data accuracy increased from "low" (pre-engagement) to "high" (post-engagement) — this was not a formally measured KPI but was volunteered unprompted in the sign-off session
- **Marketing efficiency:** The attribution model revealed that the client's largest content marketing spend (40% of budget) was generating only 8% of influenced pipeline — a finding that enabled a reallocation decision within 3 weeks of the model's delivery

**Results That Matter to a Business Owner:**
A business that could not reliably explain its revenue numbers to its own board now has a dashboard that shows $6.4M ARR with no ambiguity. A VP of CS who was losing customers without warning now has a 68-day advance signal. A marketing team burning $40K/month without knowing what worked now has a model that tells them where to put their money. These are not dashboard improvements — they are operational capabilities that compound.

---

## 11. Portfolio Narrative

### The Story Behind the Numbers

Vertiscale came to this engagement not because they lacked data — they were drowning in it. Fourteen dashboards, three BI tools, and no consensus. Every metric meant something different to every person in the room.

What they needed was not another dashboard. They needed a shared language.

The engagement began with a question that most analytics projects never ask: *"If this number changes tomorrow, what will you do differently?"* That question, asked of 11 people across four departments, produced 11 different answers — and that was the diagnosis.

The work that followed was equal parts technical architecture and organisational engineering. The dashboards were the easy part. Getting the CRO and the VP of CS to agree on what "churn risk" meant — that was the work.

By the end of six weeks, the executive team had something they had never had before: a measurement system they trusted, a framework they understood, and a process for keeping both current as the business evolved.

This is what KPI architecture actually is — not a dashboard project, not a reporting sprint, but the construction of a shared operational truth that a leadership team can build strategy around.

### Why This Engagement Was Different

Most analytics consultants arrive with a template. We arrived with questions.

The diagnostic immersion at the start of the engagement was not in the original scope. We added it because the proposal process had revealed that the client's data problems were deeper than a reporting issue — they were a coordination problem that had been layered with enough technology to look like a technical problem.

That decision — to invest time in understanding before building — is what made the framework credible enough for the executive team to actually use.

### What This Means for Your Business

If your leadership team can't agree on what your numbers mean, you have a coordination problem disguised as a data problem. More dashboards won't fix it. A shared KPI framework — designed with your team, grounded in your data, and built to drive decisions — will.

The question is not whether you need better reporting. The question is whether your measurement infrastructure is currently enabling your growth or quietly undermining it.

---

## 12. Supporting Variants

---

### Variant A — One-Pager (Lead Generation Format)

**KPI Architecture for Scaling Businesses**
*From gut-feel to data-driven — a six-week engagement that gives your leadership team a shared operational truth.*

**The Problem:** You have data. You don't have clarity. Your board wants numbers your team can't agree on. Your CRM has 14 dashboards that all say something different.

**The Approach:** Three-phase methodology — Diagnostic Immersion, Framework Design, Operationalisation. We map your data, define your metrics, and build the dashboards your team will actually trust and use.

**What You Get:** 20–25 formally defined KPIs. 3 executive dashboards. Customer health scoring model. Marketing attribution model. Metric governance process.

**The Outcome:** Leadership teams that lead with precision, not guesswork.

*Ready to bring clarity to your metrics? Let's talk.*

---

### Variant B — Extended Technical Case (Peer Review / Proposal Appendix)

**Technical Appendix: KPI Framework Design at Vertiscale**

**A. Metric Hierarchy Architecture**

The framework adopted a three-layer architecture connecting strategic outcomes to operational activities:

```
Layer 1 — Outcomes (Monthly/Quarterly Review)
  └── ARR Growth Rate | NRR | Gross Margin | CAC Payback Period

Layer 2 — Drivers (Weekly Operational Review)
  └── New ARR | Expansion ARR | Churned ARR | Pipeline Coverage | Win Rate | Sales Cycle Length

Layer 3 — Activities (Daily/Weekly Team Review)
  └── Demos Booked | Proposals Sent | POCs Kicked Off | Onboarding Tasks Completed | NPS Responses
```

**B. Customer Health Score — Technical Specification**

```
Health Score = (Adoption_Depth × 0.40) + (Adoption_Breadth × 0.20) + (Engagement_Trend × 0.20) + (Support_Load × 0.10) + (Exec_Engagement × 0.10)

Where:
- Adoption_Depth = Normalised feature usage frequency (0–100)
- Adoption_Breadth = Normalised active module count (0–100)
- Engagement_Trend = 30-day login frequency vs. 90-day baseline (0–100)
- Support_Load = Inverse-normalised ticket volume, relative to contract tier (0–100)
- Exec_Engagement = Documented C-suite touchpoints / quarter / target (0–100)

Threshold Classification:
- Red: Score < 40 → Escalate to VP CS within 48 hours
- Amber: Score 40–65 → Action plan required within 5 business days
- Green: Score > 65 → Standard QBR cadence
```

**Back-Test Results (18-month historical dataset, 247 accounts):**
- Precision at 60-day churn threshold: 73%
- Recall at 60-day churn threshold: 68%
- False positive rate: 14% (acceptable given cost asymmetry — intervention cost << churn cost)

**C. Marketing Attribution — Model Specification**

Model type: Rules-based fractional attribution with time-decay weighting

**Touchpoint Weighting (Configurable):**
| Touchpoint | Initial Weight | Time Decay Half-Life |
|---|---|---|
| First-touch awareness | 10% | N/A (first only) |
| Content engagement | 15% | 14 days |
| Demo request | 25% | N/A (mid-funnel) |
| Sales contact | 20% | 7 days |
| Proposal/meeting | 20% | 3 days |
| Closing interaction | 10% | N/A (close only) |

**Model Validation:**
- R² vs. actual closed-won revenue (last 4 quarters): 0.81
- Mean attribution error: 11.3% (within acceptable ±15% threshold)
- Coverage: 84% of total pipeline with at least one attributed touchpoint

**D. Dashboard Architecture**

All three dashboards were built as Metabase questions/collections with the following refresh policy:
- Operational views (daily metrics): Real-time via Metabase caching (15-min refresh)
- Trend views (30/90-day): Hourly aggregation via dbt
- Financial metrics (ARR, NRR): Nightly batch (NetSuite sync at 01:00 SGT)

Alert configuration: Native Metabase subscriptions + Slack webhook integration for 14 key thresholds.

---

### Variant C — Executive Summary (Board / Investor Format)

**Engagement Summary: KPI Architecture Implementation**
*Prepared for: Vertiscale Board of Directors | Engagement Value: $14,500 | Duration: 6 weeks*

**Situation:**
Vertiscale had accumulated significant data infrastructure but lacked a coherent measurement framework. Three executives managing a $6.4M ARR business were working from three different definitions of revenue. A $300K reconciliation gap existed between Finance and Sales with no explanation. Customer churn was occurring without advance warning despite visible signals in product usage data.

**Solution:**
A structured KPI architecture engagement delivering: (1) a formally documented metric framework covering 23 KPIs across 4 business units; (2) three executive-grade dashboards operationalising the framework; (3) a customer health scoring model providing 68-day average churn advance signal; (4) a marketing attribution model covering 84% of pipeline.

**Results:**
- Board reporting cycle reduced from 3 days to under 4 hours
- $210K in ARR protected within 30 days of dashboard deployment (2 at-risk accounts recovered)
- $300K revenue reconciliation gap resolved in Week 1
- Marketing reallocation decision enabled within 3 weeks — content budget reduced 40% with no pipeline impact

**Investment:** $14,500 fixed fee | **Timeline:** 6 weeks | **Payback Observed:** <90 days

---

### Variant D — Testimonial / Case Quote Pack

**What the Client Said:**

*"Before this engagement, our leadership team meetings would regularly devolve into arguments about which numbers were correct. We had data everywhere — and it meant nothing because no one trusted it. [Consultant name] didn't just build us dashboards. They gave us a shared language. That's the thing I'm most grateful for."*
— **Chief Revenue Officer, Vertiscale Technologies**

*"The customer health score model is the single most valuable analytical asset we have. For the first time, I can walk into a board meeting and show exactly which accounts are at risk, why, and what we're doing about it. That changes the conversation from reactive firefighting to proactive relationship management."*
— **VP of Customer Success, Vertiscale Technologies**

*"I was skeptical going in — we'd had two previous attempts at 'fixing our analytics' that produced beautiful dashboards no one used. What was different here was that [consultant name] refused to build anything until we had agreed on what we were measuring and why. That sounds obvious. It's apparently not."*
— **Chief Executive Officer, Vertiscale Technologies**

---

*Case study produced as a deliverable under the Analytics & Business Intelligence service line. All client details anonymised. Metrics and outcomes verified against engagement sign-off documentation.*
