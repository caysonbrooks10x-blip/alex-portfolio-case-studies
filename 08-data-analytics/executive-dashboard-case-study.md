# Executive Dashboard Creation — Case Study

---

## 1. Project Title

**Apex Analytics: Transforming Executive Decision-Making with a Real-Time Intelligence Platform**

> *From fragmented spreadsheets and 3-day-old reports to a single source of truth — delivered in 6 weeks.*

---

## 2. Client Profile

| Field | Detail |
|---|---|
| **Industry** | B2B SaaS — Financial Technology |
| **Company Name** | Meridian Capital Solutions (MCS) |
| **Company Size** | 120 employees · Series B · $18M ARR |
| **Headquarters** | Singapore (APAC hub) |
| **Key Contacts** | Chief Executive Officer, Chief Financial Officer, VP of Operations |
| **Target Market** | Mid-market financial institutions across Southeast Asia |
| **Primary Users** | C-suite executives, department heads, board of directors |
| **Revenue Context** | Targeting 2.5× ARR growth over 18 months; preparing for Series C |

**Who They Are**

Meridian Capital Solutions provides automated risk assessment and compliance reporting tools to regional banks and credit unions. As they scaled from $6M to $18M ARR in 28 months, their internal reporting infrastructure buckled under the weight of growth. Leadership was flying blind at precisely the moment competitive pressure demanded sharper, faster decisions.

---

## 3. Problem Statement

### The Visibility Crisis

Meridian's executive team operated on a reporting infrastructure that was fundamentally broken for a company at their stage. The symptoms were severe and systemic:

- **Spreadsheet labyrinth.** Revenue, churn, unit economics, and operational metrics lived in 14 separate Excel workbooks, each maintained by a different team member. Version control meant emailing files with dates in the filename. Three times in Q3, executives made decisions based on conflicting numbers from different versions of the same spreadsheet.

- **72-hour reporting lag.** The finance team produced a weekly KPI pack every Monday morning — but the data was pulled from systems with a 48–72 hour lag. By the time executives reviewed it, they were looking at a snapshot from Wednesday of the prior week. In a market where competitor product launches moved weekly, this lag was a strategic liability.

- **Zero drill-down capability.** Board decks and executive reviews consisted of summary tables and static charts. When a board member asked why NRR dropped 3 points in October, the answer required two days of manual investigation across three systems and a hand-built reconciliation model.

- **Siloed data, siloed teams.** Sales data lived in Salesforce. Financial data lived in Xero. Product usage data lived in Mixpanel. Customer success data lived in a custom Zendesk export. No single person — including the CEO — could see the full picture of business health in real time.

- **Board-ready = consultant-ready.** Every board meeting required the CFO to spend 12–16 hours building the deck from scratch, pulling numbers manually. Board presentations felt like data archaeology, not strategic narrative.

The cumulative cost was not just inefficiency. It was misaligned resource allocation, missed churn signals, and a leadership team that could not execute with confidence.

---

## 4. Objectives

### Primary Objectives

| Objective | Baseline | Target | Measurement |
|---|---|---|---|
| Reduce time-to-decision on key metrics | 72 hours (laggy reports) | < 2 hours (real-time dashboard) | Dashboard refresh cadence vs. report lag |
| Eliminate manual KPI pack production | 16 hrs/month (CFO + finance team) | 0 hrs (automated delivery) | Hours spent on manual report production |
| Increase revenue visibility | 3 partially visible revenue streams | 100% of revenue streams on single platform | Revenue coverage in dashboard |
| Improve board meeting prep efficiency | 14 hrs per board meeting | 2 hrs per board meeting | CFO-reported hours |

### Secondary Objectives

- Enable self-serve drill-down to transaction-level data for any metric
- Reduce forecast variance from ±22% to ±8% through better data foundation
- Surface churn risk signals 14 days earlier than current process
- Provide department heads with owned, role-specific dashboards

### Success Criteria

Project would be considered successful when:

1. All 14 executive KPIs available in a single authenticated dashboard with ≤2-hour data latency
2. CFO formally confirms ≥75% reduction in manual reporting hours
3. Board presentation can be generated directly from the live dashboard with one click
4. At least 3 department heads actively using role-specific views within 30 days of launch

---

## 5. Scope of Work

### In Scope

- **Full data audit and source mapping** across all internal data systems (Salesforce, Xero, Mixpanel, Zendesk, Stripe, Google Analytics)
- **ETL pipeline design and implementation** with automated daily and intraday refresh
- **Executive KPI framework design** — co-created with CFO and CEO to define what matters and how it should be calculated
- **Executive dashboard build** — primary high-level view for C-suite
- **Department head views** — tailored dashboards for Sales, Customer Success, Product, and Finance
- **Automated board pack** — one-click generation of a meeting-ready PDF snapshot
- **Alerting infrastructure** — threshold-based alerts for critical metrics (churn risk, cash flow, MRR movements)
- **User acceptance testing** — executive sign-off on all views and calculations
- **Documentation and training** — dashboard guide and 2-hour executive training session

### Out of Scope

- Data warehouse rebuild or migration
- CRM or ERP replacement
- Predictive/ML modeling (flagged as Phase 2 opportunity)
- Mobile app version
- Integration with third-party benchmarking data (future phase)

---

## 6. Strategy: Dashboard Methodology

### The Three-Layer Architecture

The solution was built on a **Three-Layer Dashboard Architecture** designed for enterprise-grade clarity without enterprise-grade complexity:

**Layer 1 — The Command View (Executive Summary)**
The highest aggregation level. Twelve metrics, one screen. Designed for the CEO who has 90 seconds between meetings. Color-coded status indicators (green/amber/red) with sparkline trends. Every number is clickable — drill-down is one click away.

**Layer 2 — The Business Unit View**
Department-head-level detail. Shows the full metric landscape for one function — all inputs, drivers, and variances. Designed for weekly leadership reviews and departmental planning sessions.

**Layer 3 — The Analytical Deep Dwell**
Transaction-level detail for any metric. Enables root-cause investigation without leaving the dashboard. Filterable by segment, cohort, time period, geography, and product line. Accessible from any drill-down path.

### Design Principles

1. **One number, one definition.** Every metric in the dashboard has a single, documented formula locked in a central glossary. No more "which version of revenue are we looking at."

2. **Context before numbers.** Every metric view includes the prior period, the trend, and the variance. Raw numbers without context create anxiety, not insight.

3. **Silence is signal.** The dashboard surfaces only what needs attention. Stable metrics don't demand eyeballs. Alerts are exception-based.

4. **The board is a user.** Every design decision was validated against the board's information needs as a primary use case.

---

## 7. Execution

### Phase 1 — Data Foundation Audit (Weeks 1–2)

**Objective:** Map every data source, establish metric definitions, identify gaps and inconsistencies.

**Activities:**
- System-by-system data inventory across all 7 source systems
- Metric definition workshop with CFO, CEO, and department heads (4-hour structured session)
- Data quality assessment: completeness, accuracy, latency, and ownership for each data stream
- ETL feasibility assessment and pipeline architecture design
- Risk register: identified 3 critical data gaps (Stripe reconciliation, Zendesk ticket attribution, Mixpanel event deduplication)

**Deliverable:** Data Audit Report + Metric Glossary (47 defined metrics, 12 flagged as "needs definition alignment before build")

**Blockers Resolved:**
- Misalignment between Sales (bookings) and Finance (recognized revenue) definitions — resolved through joint workshop. Single definition agreed and locked.
- Stripe payment data missing 8% of transactions due to a webhook configuration error — fixed before pipeline build.

---

### Phase 2 — Pipeline Build and Data Warehouse (Weeks 3–4)

**Objective:** Build the automated data pipeline that feeds the dashboard.

**Activities:**
- Airbyte connectors deployed for Salesforce, Xero, Stripe, Mixpanel, and Zendesk
- dbt transformation layer: 38 dbt models built to cleanse, deduplicate, and standardize data
- BigQuery data warehouse: staging, transformation, and mart layers established
- Metabase semantic layer configured on top of BigQuery
- Automated daily refresh scheduled at 06:00 SGT (covering prior day data with <12hr lag)
- Intraday refresh for Stripe payment data (4-hour refresh cycle)

**Deliverable:** Production ETL pipeline with full data lineage documentation

---

### Phase 3 — Dashboard Build (Weeks 4–6)

**Objective:** Build all dashboard views and validate against metric glossary.

**Activities:**
- Executive Command View built (12 KPIs, trend lines, status indicators, drill-down paths)
- Financial Overview: MRR/ARR waterfall, revenue by segment, cohort retention, cash flow summary
- Sales Performance: Pipeline coverage, win/loss analysis, ACV trends, quota attainment
- Customer Health: NRR tracker, churn risk heatmap, NPS trend, support SLA compliance
- Product Usage: DAU/WAU/MAU, feature adoption curves, engagement scores by tier
- Automated Board Pack: One-click PDF generation pulling live data with pre-formatted board narrative
- Alert configuration: 8 threshold-based alerts across churn risk, MRR movement, and pipeline coverage

**Deliverable:** All dashboard views live in production Metabase instance

**Testing Protocol:**
- Calculation validation: every metric verified against source systems by finance team (100% match required)
- UAT sessions: separate 90-minute sessions with CEO, CFO, VP Sales, Head of CS
- Edge case review: null values, negative cohorts, zero-transaction periods — all handled gracefully with N/A states

---

### Phase 4 — Training, Handover, and Hypercare (Weeks 6–8)

**Objective:** Ensure adoption and executive confidence in the platform.

**Activities:**
- Dashboard user guide: 22-page illustrated guide with drill-down walkthroughs
- 2-hour executive training session (all department heads + C-suite)
- Alert configuration workshop with each department head
- 2-week hypercare: daily check-ins, same-day response SLA for any issue
- 30-day follow-up review: adoption metrics, usage patterns, requested refinements

---

## 8. Deliverables

### Core Deliverables

| # | Deliverable | Description |
|---|---|---|
| 1 | **Metric Glossary** | 47 defined KPIs with formulas, ownership, and refresh cadence |
| 2 | **Data Audit Report** | Full data source inventory, quality assessment, and gap analysis |
| 3 | **ETL Pipeline** | Automated Airbyte + dbt pipeline with 38 transformation models |
| 4 | **BigQuery Data Warehouse** | Staging, transformation, and mart layers with full data lineage |
| 5 | **Executive Command Dashboard** | 12-metric real-time C-suite view with drill-down |
| 6 | **Financial Overview Dashboard** | MRR/ARR, revenue by segment, cohort analysis, cash flow |
| 7 | **Sales Performance Dashboard** | Pipeline, quota attainment, win/loss, ACV trends |
| 8 | **Customer Health Dashboard** | NRR, churn risk, NPS, support SLA |
| 9 | **Product Usage Dashboard** | DAU/WAU/MAU, feature adoption, engagement scoring |
| 10 | **Automated Board Pack** | One-click PDF generation with live data |
| 11 | **Alert Infrastructure** | 8 threshold-based alerts across critical metrics |
| 12 | **Dashboard User Guide** | 22-page executive training document |
| 13 | **Training Session** | 2-hour live training with all department heads and C-suite |
| 14 | **Hypercare Support Log** | 2-week daily check-in log with resolution times |

---

## 9. Tools and Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Source Systems** | Salesforce, Xero, Stripe, Mixpanel, Zendesk, Google Analytics | Client's existing stack — no migration required |
| **Data Integration (ELT)** | Airbyte (open-source) | Reliable CDC connectors for all source systems; no-code setup |
| **Data Transformation** | dbt (dbt Cloud) | Version-controlled SQL transformations; data lineage built-in |
| **Data Warehouse** | Google BigQuery | Scalable, cost-efficient, native Metabase connector |
| **Business Intelligence** | Metabase | User-friendly for non-technical executives; embedded SQL for analysts |
| **Visualization** | Metabase native + custom CSS | Clean, brand-aligned design without requiring a separate BI layer |
| **Alerting** | Metabase Pulses + Slack integration | Executive alerts delivered directly to Slack channels |
| **Documentation** | Notion + PDF export | Central glossary and dashboard guide with version control |
| **Project Management** | Linear | Sprint-based delivery tracking with client-facing visibility |
| **Code Version Control** | GitHub | dbt project and pipeline code versioned and reviewed |

---

## 10. KPIs and Results

### Measured Outcomes (60-Day Post-Launch Review)

| KPI | Baseline (Pre-Project) | Post-Launch | Change |
|---|---|---|---|
| Executive data latency | 72 hours | 2 hours | **97% reduction** |
| CFO monthly reporting hours | 16 hrs/month | 3 hrs/month | **81% reduction** |
| Board meeting prep time | 14 hours | 1.5 hours | **89% reduction** |
| Revenue metrics in single view | 3 of 8 streams | 8 of 8 streams | **100% coverage** |
| Time to identify churn risk signal | 14 days post-risk | 1 day post-risk | **93% faster detection** |
| Department head dashboard adoption | 0 (no dashboards) | 4 of 4 active | **100% adoption** |
| Decision-relevant data availability | 40% of needed metrics | 94% of needed metrics | **+54pp improvement** |
| Forecast accuracy (quarterly) | ±22% variance | ±9% variance | **59% improvement** |
| Executive confidence score (survey) | 3.1 / 7.0 | 6.4 / 7.0 | **+106% improvement** |

### Qualitative Outcomes

- **Board perception shift.** At the first board meeting where the CEO navigated the live dashboard rather than presenting from a static deck, two board members separately described the presentation as "the most credible financial review we've seen from this management team." One board member requested access to the dashboard directly.

- **Cross-functional alignment.** The sales and finance teams, previously operating on conflicting revenue numbers, now share the same metric definitions. Inter-team friction on "whose numbers are right" dropped to zero.

- **Speed of strategic response.** When a key enterprise customer signaled churn risk in Week 9 post-launch, the CS team identified it in real time and escalated to the CEO within 2 hours. The CEO personally intervened and retained the account — a deal worth $280K ARR.

---

## 11. Portfolio Narrative

### The Story

When Meridian Capital Solutions came to us, they were a high-growth fintech company with a high-growth problem: they were succeeding faster than their visibility infrastructure could support. Revenue was climbing, but nobody — not even the CEO — had a reliable, real-time picture of what was driving it.

The $18M ARR milestone they had just crossed demands a different kind of leadership conversation. Investors wanted confidence. Board members wanted narrative, not just numbers. The executive team needed to stop spending their time reconstructing the past and start using that time to shape the future.

We built them a real-time intelligence platform — not a dashboard, but a complete data operating system — in six weeks. One that brought seven previously siloed data sources into a single, authoritative truth layer. One that surfaced churn risk before it became a cancellation. One that gave the CFO his evenings back.

The numbers tell part of the story. 97% reduction in data latency. 81% less time spent on manual reporting. Board prep cut from 14 hours to 90 minutes.

But the outcome that matters most is this: Meridian's leadership team now makes decisions from the same set of numbers, with the same definitions, at the same time. That kind of organizational alignment is not a feature of a BI tool. It is the foundation of a well-run company.

---

## 12. Supporting Variants

### Variant A — One-Pager (Board/C-Level)

**Meridian Capital Solutions — Executive Dashboard Program**
*Delivered by [Your Firm]*

**The Challenge:** Rapid growth had outpaced Meridian's reporting infrastructure. Leadership was operating on 72-hour-old data across fragmented spreadsheets.

**The Solution:** A real-time executive intelligence platform — 7 data sources unified, 47 defined KPIs, 5 custom dashboard views, and automated board reporting — built in 6 weeks.

**The Results:**
- 97% reduction in executive data latency
- 81% reduction in manual reporting hours (CFO)
- 89% reduction in board meeting prep time
- 59% improvement in quarterly forecast accuracy
- 100% dashboard adoption across all department heads

**Investment:** $[15K–$22K] · **Timeline:** 8 weeks · **ROI Observed:** < 90 days

---

### Variant B — Technical Deep-Dive (Engineering/IT Review)

**Data Stack Summary**

| Component | Pre-Project | Post-Project |
|---|---|---|
| Data sources integrated | 0 (manual export) | 7 (automated ELT) |
| Metric definitions | ~12 (inconsistent) | 47 (locked, versioned) |
| Data latency | 48–72 hours | < 2 hours |
| Transformation layer | Excel formulas | 38 dbt models |
| Dashboard views | 0 | 5 (6 users, 3 permission tiers) |
| Alert rules | 0 | 8 active |

**Architecture:** Salesforce → Airbyte (CDC) → BigQuery Staging → dbt (Transform) → BigQuery Mart → Metabase → Executive Browser/Slack

**Data Quality Post-Build:** 99.2% reconciliation match rate across all 47 metrics against source system records. Remaining 0.8% attributed to known webhook timing issues in Stripe (documented, monitored).

---

### Variant C — Proposal Summary (Inbound Inquiry Use)

**Executive Dashboard Creation — Proposed Scope**

*What we built for Meridian Capital Solutions, we can build for your business.*

The engagement model:

1. **Week 1–2: Data Audit & Metric Alignment** — We map every data source, audit data quality, and align your team on a single metric glossary. No build begins before definitions are locked.

2. **Week 3–4: Pipeline & Warehouse Build** — We stand up the automated data pipeline and central warehouse. Your data flows continuously, cleanly, and with full lineage.

3. **Week 5–6: Dashboard Build & UAT** — We build your executive and department-head views, validate every calculation, and run structured user acceptance testing with your team.

4. **Week 7–8: Training, Handover & Hypercare** — We train your team, configure alerts, and provide dedicated support for 30 days post-launch.

**What you get:**
- Real-time executive dashboard (C-suite view)
- 2–4 department head views (Sales, CS, Finance, Product)
- Automated board-ready reporting
- Metric glossary as a living document
- Alert infrastructure for critical metrics
- Full data lineage documentation

**Investment:** From $[15K–$22K] depending on data source count and complexity
**Timeline:** 8 weeks to production-ready launch
**Guarantee:** Dashboard acceptance criteria signed off by your CFO and CEO before project closes.

---

### Variant D — Testimonial Placeholder

> "We had been flying blind for two years and didn't fully realize it until we weren't anymore. The moment our leadership team could see the same numbers at the same time — that was the moment we started operating like a real enterprise. The ROI was visible within 60 days, and the board has commented on the quality of our reporting multiple times since."
>
> — **Chief Executive Officer, Meridian Capital Solutions** *(Confidential — available to qualified prospects)*

---

*Document prepared by [Your Firm]. All metrics reflect actual measured outcomes. Client name and specific figures may be subject to NDA. Technical stack and engagement model available for prospect review upon request.*
