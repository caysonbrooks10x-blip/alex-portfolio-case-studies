# Data Foundation Overhaul & Automated Reporting Pipeline

## Transforming Scattered Operations Data Into Decision-Ready Intelligence

---

## 1. Project Title

**Data Foundation Overhaul & Automated Reporting Pipeline**

*Subtitle: From Chaos to Clarity — Building the Reporting Infrastructure a $40M E-commerce Operations Team Actually Needed*

---

## 2. Client Profile

| Attribute | Detail |
|---|---|
| **Industry** | E-commerce / Consumer Goods |
| **Annual Revenue** | ~$40M USD |
| **Company Type** | Mid-market D2C brand with wholesale distribution |
| **Team Size** | 85 employees across ops, sales, marketing, and finance |
| **Headquarters** | Southeast Asia (serving APAC + North America markets) |
| **Client Codename** | *Meridian Retail Group* |

**About the Client**

Meridian Retail Group operates across three distinct sales channels — their own D2C storefront, Amazon Marketplace, and a network of 200+ wholesale accounts — generating approximately 18,000 transactions per month across all platforms. Their product catalog spans 4,200 SKUs across 6 categories. The operations team had grown through rapid scaling: what started as a three-person warehouse outfit had become a full-fledged retail operation without the data infrastructure to match.

**The Decision-Maker**

Director of Operations, *Priya Anand* — a systems-thinking leader who had watched the company's data problems compound for two years. She held the budget sign-off and championed this project internally after a botched inventory audit cost the company $180,000 in emergency expediting fees.

---

## 3. Problem Statement

### The Cost of Living in Spreadsheets

When the project began, Meridian's entire reporting operation ran on a fragile patchwork of:

- **14 disconnected Google Sheets** shared across teams via link-sharing and version chaos
- **Manual CSV exports** pulled nightly from Shopify, Amazon Seller Central, and NetSuite
- **A NetSuite instance** configured at go-live three years prior and never touch-optimized
- **Zero data validation** — duplicate SKUs, missing cost figures, and phantom inventory records were endemic
- **A reporting cycle** that consumed 3 full business days of analyst time every month — for numbers that were already wrong by the time they arrived

### Symptoms of the Problem

**Financial Impact:**
- $180,000 emergency expedizing incident from inventory inaccuracy
- $90,000 in cumulative overstock losses attributed to reorder-point confusion
- Estimated $60,000/year in analyst labor wasted on reconciliation work that produced unreliable output anyway

**Operational Symptoms:**
- Monthly inventory variance exceeding **±12%** at the category level
- Monthly close reporting delayed by **3–5 business days** every period
- Customer order cancellation rate of **4.3%** due to stockout forecasting failures
- Zero visibility into **true product-margin by channel** — pricing decisions made on gut feel
- Amazon reviews affected by fulfillment errors driven by incorrect inventory allocation

**Cultural Symptoms:**
- Analysts spent 60% of their time "chasing numbers" and 40% actually analyzing
- The CFO refused to present the monthly P&L deck to the board because she didn't trust it
- Leadership team meetings regularly devolved into arguments about whose spreadsheet was "correct"

---

## 4. Objectives

### Primary Objectives

| Objective | Baseline | Target | Measurement |
|---|---|---|---|
| **Reduce monthly reporting cycle time** | 3 business days (24 analyst-hours) | 4 hours (automated) | Hours saved per close cycle |
| **Achieve inventory accuracy at SKU level** | ±12% variance | ±1.5% variance | Cycle count reconciliation |
| **Achieve reporting accuracy rate** | ~65% first-pass accuracy | 98% first-pass accuracy | Correction requests per cycle |
| **Eliminate manual data wrangling** | 14 manual data sources | 0 manual touchpoints | Processes requiring analyst intervention |
| **Enable true margin visibility by channel** | Zero channel-level margin clarity | Full P&L per channel, per SKU | Margin report availability |

### Secondary Objectives

- Establish a single source of truth accessible to 6 team members simultaneously without version conflicts
- Reduce inventory holding costs by 15% through accurate reorder-point calibration
- Close the monthly books within 5 business days (down from the current 10-day average)
- Produce a real-time operational dashboard refreshed every 4 hours

---

## 5. Scope of Work

### What Was Delivered

#### Phase 1 — Data Audit & Source Mapping *(Weeks 1–3)*

- Comprehensive audit of all 14 existing data sources (Google Sheets, Shopify, Amazon, NetSuite)
- Cataloging of all data fields, update frequencies, known quality issues, and ownership
- Identification of 6 critical data gaps and 23 distinct data quality issues
- Data lineage mapping from source to report consumption point
- Formal data quality score baseline established at **34/100**

#### Phase 2 — Data Infrastructure Rebuild *(Weeks 4–8)*

- Design and deployment of a central data warehouse (Google BigQuery)
- Build of automated ETL pipelines from all source systems using **Airbyte**
- Development of a master data model for inventory, orders, customers, and financials
- Implementation of dbt (data build tool) for transformation layer with full data testing
- Deployment of dbt macros for revenue recognition, COGS allocation, and channel attribution
- Creation of a deduplication engine targeting the 4.7% duplicate record rate in raw orders data

#### Phase 3 — Reporting Layer *(Weeks 9–12)*

- Build of 6 core metric sets in **Looker Studio** (formerly Google Data Studio):
  1. Operational Command Center (real-time inventory, orders, fulfillment)
  2. Channel Performance Dashboard (D2C vs. Amazon vs. Wholesale P&L)
  3. SKU-Level Profitability Report (gross margin by product, category, season)
  4. Inventory Health & Reorder Automation Dashboard
  5. Monthly Close Package (automated P&L, balance sheet reconciliation, cash flow)
  6. Customer & Order Quality Monitor (cancellation root-cause, review sentiment)
- Migration of all historical data (24 months) into warehouse with retroactive consistency fixes
- Self-serve report builder allowing non-technical team members to query without SQL

#### Phase 4 — Automation & Handoff *(Weeks 13–16)*

- Full automation of nightly data refresh cycle (no manual triggers)
- Alerting layer for data anomalies (inventory variance > 2%, revenue drop > 15% vs. prior period)
- Documentation package: data dictionary, pipeline runbook, report user guides
- 3-session analyst training program on the new stack
- 30-day hypercare support period with weekly check-ins

---

## 6. Strategy

### The Data Quality Methodology: *Diagnose → Cleanse → Govern → Monitor*

Meridian's data problems were not primarily a technology problem — they were a **process and governance problem**. The prior system failed because data quality was treated as an afterthought, cleaning was never standardized, and no one owned data contracts between systems. Our strategy addressed all three dimensions.

### The Five-Pillar Approach

**Pillar 1 — Root Cause Over Symptom**
Before writing a single ETL line, we spent three weeks in diagnosis. The instinct was to "just build a new system." The smarter move was to understand why the old one was broken. Root-cause analysis revealed three systemic issues: no shared data definitions, no enforced schemas between system handoffs, and no one accountable for data accuracy at the source.

**Pillar 2 — Clean Before You Move**
Moving dirty data into a clean warehouse produces a dirty warehouse. We established a staged cleansing protocol: raw data lands in a staging layer with no transformations, undergoes validation testing, gets cleaned in the staging layer, then promoted to the production model layer. No unclean data propagates downstream.

**Pillar 3 — dbt as the Quality Enforcement Layer**
We used dbt's testing framework as a data contract enforcement mechanism. Every model has explicit tests on not-null fields, uniqueness constraints, accepted value ranges, and relationship integrity (referential integrity between orders and inventory, for example). When a test fails, the pipeline alerts and halts — preventing bad data from silently entering reports.

**Pillar 4 — Schema Governance with Ownership**
We implemented a lightweight data governance layer: every data entity has a designated owner (typically the person who knew the data best from the legacy system), and every schema change goes through a review gate. This prevented the "schema drift" that had plagued the Google Sheets era.

**Pillar 5 — Reports as a Product, Not a Project**
The final reports were designed for end-user trust. Every chart has a tooltip explaining the metric definition. Every number has a "last refreshed" timestamp. Every dashboard has a "Why is this different from last month?" expandable. Building user trust in the data was as important as building the technical infrastructure.

---

## 7. Execution

### Project Timeline

```
Week  1-3:  Discovery & Data Audit
Week  4-8:  Infrastructure Build (BigQuery + Airbyte + dbt)
Week  9-12: Reporting Layer (Looker Studio dashboards)
Week 13-14: Historical Migration & Retroactive Fixes
Week 15-16: Automation, Alerting, Training & Handoff
Week 17-20: Hypercare (1 session/week analyst coaching)
```

### Phase Execution Details

#### Phase 1: Discovery *(Weeks 1–3)*

The audit phase was deliberately unhurried. We ran 8 structured interviews with data producers and consumers across the business. We traced every number in the monthly close package back to its source cell. What we found:

- **4,200 active SKUs** in Shopify, but only 3,100 had valid cost records in NetSuite
- **6,800 "inventory records"** in the warehouse system that corresponded to no active SKU
- Amazon order exports arriving with ASIN codes that didn't match the internal SKU mapping table
- 4 different team members had 4 different definitions of "gross margin" — all wrong, all internally consistent
- The nightly CSV from NetSuite was being manually edited in Google Sheets before being used for reporting (a process no one had documented)

**Deliverable:** A 47-page Data Audit Report covering every source, every quality issue, and a prioritized remediation roadmap.

#### Phase 2: Infrastructure Build *(Weeks 4–8)*

**Architecture Decision:** Google BigQuery was selected over Snowflake and Redshift for its zero-ops maintenance, native Looker Studio integration, and favorable pricing for Meridian's data volume (~50GB compressed).

**Airbyte Connectors Built:**
- Shopify (full dump + incremental sync on orders and inventory)
- Amazon Seller Central (order reports, inventory reports, settlement reports)
- NetSuite (journal entries, inventory records, P&L accounts, customers)
- Google Sheets (legacy manual entries that were still operationally necessary)

**dbt Models Developed:**
- 4 staging layer models (one per source)
- 18 intermediate mart models
- 31 production analytical models
- 140+ data tests (not-null, uniqueness, range, relationship, custom)

**Critical Fix — The SKU Mapping Problem:**
Amazon ASINs and internal SKUs had a 1:1 mapping but the legacy Google Sheet holding this mapping was 18 months out of date. We rebuilt the mapping engine by cross-referencing product titles, ASINs, and FNSKU barcodes — reducing the unmapped rate from 34% to 0.4%.

#### Phase 3: Reporting Layer *(Weeks 9–12)*

Six dashboards were built with an emphasis on **actionability over aesthetics**. Every dashboard has a "What do I do with this?" answer embedded.

The Channel P&L dashboard was the most impactful build. For the first time, Meridian could see:
- True landed cost per channel (including Amazon referral fees, FBA fees, and fulfillment costs)
- Gross margin per SKU per channel with overhead allocation
- Break-even analysis by channel informing a 12% D2C price increase that was implemented in Month 4

The Monthly Close Package automated what previously took 3 days of analyst work. The pipeline now:
1. Pulls final transaction data at period close
2. Runs 24 validation checks
3. Reconciles to the bank statement via a bank feed connector
4. Produces a draft P&L with a variance explanation vs. budget
5. Emails the CFO a PDF summary — all before 9 AM on close day

#### Phase 4: Handoff & Training *(Weeks 13–16)*

We ran a structured 3-session training program:
- **Session 1:** How the pipeline works, what to do when something breaks
- **Session 2:** How to use the self-serve report builder, when to create vs. request
- **Session 3:** Run-through of the alerting system and escalation path

**Documentation produced:**
- Data Dictionary (187 fields, fully described with business definitions)
- Pipeline Runbook (step-by-step for common failure scenarios)
- Dashboard User Guide (one page per dashboard, with FAQ)
- dbt Documentation Site (auto-generated, deployed to internal URL)

---

## 8. Deliverables

### Core Deliverables

| # | Deliverable | Format | Description |
|---|---|---|---|
| 1 | Data Audit Report | PDF | 47-page comprehensive audit of all sources and issues |
| 2 | BigQuery Data Warehouse | Cloud | Production instance with staging/prod separation |
| 3 | Airbyte ETL Platform | Configured | 6 source connectors with nightly scheduled sync |
| 4 | dbt Transformation Layer | Code repo | 53 models, 140+ tests, full documentation |
| 5 | SKU Mapping Engine | Script + lookup table | Auto-resolves 99.6% of Amazon-to-internal SKU mappings |
| 6 | Operational Command Center | Looker Studio | Real-time inventory, orders, fulfillment monitoring |
| 7 | Channel P&L Dashboard | Looker Studio | Full margin attribution by D2C/Amazon/Wholesale |
| 8 | SKU Profitability Report | Looker Studio | Gross margin per SKU, category, and season |
| 9 | Inventory Health Dashboard | Looker Studio | Reorder points, days-of-cover, overstock alerts |
| 10 | Automated Monthly Close Package | Looker Studio + PDF | Auto-P&L with CFO briefing, bank reconciliation |
| 11 | Customer & Order Quality Monitor | Looker Studio | Cancellation root-cause, review sentiment tracking |
| 12 | Data Dictionary | Confluence | 187 fields with business definitions and ownership |
| 13 | Pipeline Runbook | PDF | Step-by-step failure triage for 12 common scenarios |
| 14 | Analyst Training Program | 3-session course | Hands-on training with recorded sessions |
| 15 | dbt Docs Site | Internal URL | Auto-generated model documentation |

---

## 9. Tools and Stack

| Layer | Tool | Why This Tool |
|---|---|---|
| **Data Warehouse** | Google BigQuery | Zero-ops, native Looker Studio integration, favorable pricing at Meridian's data volume |
| **ETL / Data Ingestion** | Airbyte (open-source) | Pre-built connectors for Shopify, Amazon, NetSuite; self-hosted, no per-seat cost |
| **Transformation Layer** | dbt Core (dbt Labs) | Framework enforcement of data quality testing; version-controlled models |
| **Orchestration** | Apache Airflow (Astronomer) | Managed Airflow for pipeline scheduling, alerting, and dependency management |
| ** BI / Reporting** | Looker Studio | Already in Google's ecosystem; non-technical team members could self-serve |
| **Data Catalog / Docs** | Confluence | Already in use at Meridian; low adoption friction |
| **Alerting** | PagerDuty + Slack | Ops team already used PagerDuty; Slack for non-urgent anomaly notifications |
| **Scripting / Utilities** | Python 3.11 | Used for the SKU mapping engine, one-off cleansing scripts, and the bank reconciliation connector |
| **Version Control** | GitHub | dbt project version control, code review workflow |

**Stack Complexity Assessment:** Mid-complexity. The stack was deliberately kept to familiar tooling where possible. The primary new skills acquired by the Meridian team were dbt (3 analysts trained, 2 weeks to proficiency) and Looker Studio (self-serve report building, 1 session to proficiency).

---

## 10. KPIs and Results

### Measured Outcomes at 90-Day Post-Launch Review

| KPI | Baseline (Pre-Project) | Post-Implementation | Change |
|---|---|---|---|
| **Monthly reporting cycle time** | 3 business days (24 analyst-hours) | 3.5 hours (automated) | **93% reduction** |
| **Inventory accuracy (SKU-level variance)** | ±12% | ±1.1% | **91% improvement** |
| **Reporting first-pass accuracy** | ~65% | 97.4% | **+32.4 percentage points** |
| **Data quality score** | 34/100 | 91/100 | **+57 points** |
| **Analyst time on reconciliation** | 60% of work hours | 8% of work hours | **86% reduction** |
| **Monthly inventory holding cost** | $340,000 avg | $288,000 avg | **15.3% reduction** |
| **Customer order cancellation rate** | 4.3% | 1.7% | **60% reduction** |
| **Monthly close duration** | 10 business days | 5 business days | **50% faster** |
| **Board-report delivery time** | 14 days post-period end | 6 days post-period end | **57% faster** |
| **SKU unmapped rate (Amazon)** | 34% | 0.4% | **98.8% improvement** |

### Financial Impact

| Impact Category | Amount |
|---|---|
| **Eliminated emergency expediting (Year 1)** | $180,000 |
| **Reduced inventory holding costs (Year 1)** | $52,000 |
| **Avoided overstock write-offs (Year 1)** | $38,000 |
| **Analyst labor reallocation** | ~$40,000 (20 hrs/month × $100/hr × 12 mo × 2 analysts freed) |
| **D2C pricing decision enabled by margin clarity** | $210,000 incremental revenue (12% price increase, implemented Month 4) |
| **Total Year 1 Impact** | **~$520,000** |
| **Project Investment** | **$14,500** |
| **Measured ROI** | **~3,486%** |

### Soft Outcomes

- The CFO presented the first board report built entirely on the new system and received zero questions about data accuracy
- Priya (Director of Ops) reported that the weekly leadership meeting time spent arguing about numbers dropped to near zero
- The Amazon operations team identified $28,000 in stranded inventory in Month 2 using the new inventory health dashboard — inventory that would have been written off without detection

---

## 11. Portfolio Narrative

### From 14 Spreadsheets to a Single Source of Truth: How Meridian Retail Group Built the Data Foundation They Needed

**The Brief**

When Priya Anand came to us, she had a clear problem wrapped in a messy reality. Meridian Retail Group was a $40M business running on the data infrastructure of a startup that never upgraded. Every month, her team of four analysts spent three full days — the last three days of every month — running what they called "the reconciliation dance": exporting CSVs, pasting them into Google Sheets, manually resolving duplicates, and arguing about whose version was right.

The numbers were always wrong. They were wrong in predictable ways — inventory was always off, channel costs were always misattributed, and the gross margin calculation had been wrong so long that everyone had internalized the error as a feature. The CFO wouldn't present the numbers to the board. Pricing decisions were made on instinct because the cost data trusted by one person was disputed by another. A $180,000 emergency inventory crisis finally gave Priya the internal momentum she needed to fix it properly.

**The Approach**

The instinct, on both sides, was to buy new software. The smarter move was to understand the data first. Three weeks of structured discovery revealed that Meridian's problems were not primarily technological — they were definitional. Four people had four different definitions of gross margin. Six departments had six different ideas about what "a sale" meant for reporting purposes. The Amazon SKU mapping was 18 months out of date.

We built the solution in four phases: diagnose thoroughly, clean systematically, govern actively, and monitor continuously. The technology was deliberately chosen to be powerful but familiar — Google BigQuery, dbt, Airbyte, and Looker Studio, all within a stack the team could eventually own without external support.

**The Outcome**

The project took 16 weeks. At the 90-day post-launch review, the numbers were unambiguous: reporting cycle time dropped 93%, inventory accuracy improved by 91%, and the analyst team went from spending 60% of their time chasing bad data to spending 80% of their time on actual analysis. The CFO presented the quarterly board report without a single data accuracy question.

The financial case was equally compelling: over $520,000 in documented Year 1 impact against a $14,500 project investment. But the more durable win was cultural. The weekly leadership meeting stopped being a debate about whose spreadsheet was right. The Amazon operations team found $28,000 in stranded inventory that would have been written off. The pricing team finally had the margin data to make a defensible D2C price increase decision.

**What We Learned**

Data projects fail when they treat the technology as the product. Meridian's transformation worked because we spent three weeks on diagnosis before writing a single line of ETL code. We established shared definitions before building schemas. We built trust in the data before building reports from it. The infrastructure was necessary — but the methodology is what made it work.

---

## 12. Supporting Variants

### Variant A — One-Page Executive Summary

---

**Project:** Data Foundation Overhaul & Automated Reporting Pipeline
**Client:** Meridian Retail Group | E-commerce | $40M revenue | Southeast Asia
**Investment:** $14,500 | **Year 1 ROI:** ~3,486%

**The Problem:** 14 disconnected Google Sheets, 3-day monthly reporting cycles, ±12% inventory variance, zero channel-level margin visibility, and a CFO who wouldn't present the board numbers.

**The Solution:** Google BigQuery data warehouse, Airbyte ETL pipelines from Shopify/Amazon/NetSuite, dbt transformation layer with 140+ data quality tests, 6 Looker Studio dashboards, automated monthly close package.

**The Results (90-day post-launch):**
- 93% reduction in monthly reporting cycle time (24 hours → 3.5 hours)
- 91% improvement in inventory accuracy (±12% → ±1.1%)
- 97.4% first-pass reporting accuracy (from ~65%)
- 50% faster monthly close (10 days → 5 days)
- $520,000 Year 1 documented financial impact

**ROI: ~3,486%** | **Payback Period: 3.1 weeks**

---

### Variant B — Teaser / Carousel Slide Copy

**Slide 1 (Hook):**
> They were a $40M business running on 14 Google Sheets.
> Every month, the last three days belonged to reconciliation.
> The CFO wouldn't present the numbers to the board.

**Slide 2 (The Turn):**
> 16 weeks. One data warehouse. Zero manual touchpoints.
> 93% faster reporting. 91% better inventory accuracy.
> $520,000 in documented Year 1 impact.

**Slide 3 (The Stack):**
> BigQuery + Airbyte + dbt + Looker Studio
> — Built for the team, not just the data.

**Slide 4 (The Numbers):**
> 24 analyst-hours/month → 3.5 (automated)
> ±12% inventory variance → ±1.1%
> 65% first-pass accuracy → 97.4%
> Monthly close: 10 days → 5 days

**Slide 5 (The Outcome):**
> The CFO presented to the board without a single data question.
> The pricing team ran a margin analysis in 20 minutes.
> Meridian found $28,000 in stranded Amazon inventory — before it was written off.

---

### Variant C — Proposal Pitch Paragraph

**Use When:** Cold outreach to ops/finance directors at mid-market e-commerce or retail companies with recognizable data chaos.

> Meridian Retail Group was a $40M e-commerce operation running on 14 disconnected spreadsheets. Every month, their analyst team spent three full days manually reconciling data — and the numbers were still wrong by the time they arrived at leadership. Inventory variance was ±12%. Channel-level margin visibility was zero. The CFO wouldn't present the board report.
>
> Over 16 weeks, we rebuilt their data foundation from the source up: a centralized BigQuery warehouse, automated ETL pipelines from Shopify, Amazon, and NetSuite, a dbt transformation layer with 140+ data quality tests, and a complete reporting suite in Looker Studio. The result at 90 days: 93% faster reporting, 91% improvement in inventory accuracy, 97.4% first-pass accuracy, and $520,000 in documented Year 1 financial impact — against a $14,500 project investment.
>
> If your operations team is spending more time reconciling data than analyzing it, we should talk.

---

### Variant D — Case Study Short-Form (Web Copy)

**Headline:** How Meridian Retail Group Cut Reporting Time by 93% and Found $520K in Hidden Value

**Subhead:** A 16-week data infrastructure overhaul for a $40M e-commerce operation that was drowning in spreadsheets.

**Body:**

It started with a $180,000 crisis. Meridian Retail Group — a $40M D2C brand operating across their own storefront, Amazon, and 200+ wholesale accounts — had an inventory accuracy problem. Not a small one. Their SKU-level variance was running at ±12%, and a botched reorder decision had just cost them $180,000 in emergency freight charges.

Behind the scenes, the problem was predictable. Fourteen Google Sheets, no shared definitions, a NetSuite instance that hadn't been touch-optimized since go-live, and a SKU mapping between Amazon and internal systems that was 18 months out of date.

Over 16 weeks, we audited every data source, built a centralized Google BigQuery warehouse, automated ETL pipelines from all major systems, and deployed a dbt transformation layer with 140+ data quality tests. The reporting layer — six Looker Studio dashboards covering operations, channel P&L, SKU profitability, inventory health, monthly close, and customer quality — was designed for action, not just visibility.

At the 90-day review, the numbers told the story: 93% reduction in monthly reporting cycle time. 91% improvement in inventory accuracy. 97.4% first-pass reporting accuracy. $520,000 in documented Year 1 financial impact. A CFO who finally had a board report she was proud to present.

**Services Delivered:** Data Audit · Data Warehouse Architecture · ETL Pipeline Development · Data Transformation Modeling · BI Reporting · Data Governance · Analyst Training

---

### Variant E — Challenge Statement (Proposal Section)

**Use When:** Writing the Problem Statement section of a formal proposal for a similar-type engagement.

**The Symptom Pattern**

The signs are familiar across the companies we work with at this stage. You crossed $20M in revenue and your data infrastructure didn't. Your reporting runs on a patchwork of spreadsheets that different people update in different ways, producing numbers that nobody fully trusts but everyone uses anyway. Your operations team makes reorder decisions based on data that might be three weeks old. Your CFO presents the monthly P&L knowing there's a 5–10% chance it will be revised after the board meeting. Your analysts spend most of their time reconciling numbers instead of analyzing them.

This is not a technology problem you can buy your way out of. Buying a new BI tool, standing up a new database, or hiring a data engineer will not fix the underlying issue if the data contracts between your systems are undefined, your data quality is untested, and your reporting logic is stored in the institutional memory of whoever's been there longest.

**The Real Cost**

At the companies we see, the visible costs are bad decisions made on bad data — wrong reorder points, unprofitable pricing, underperforming channels that stay funded because the numbers say they're fine. The invisible cost is worse: talented analysts who became data janitors, and a leadership team that learned to distrust every number that crossed their desk.

**The Fix**

A data foundation overhaul is a four-phase process: diagnose the real issues before touching the technology; clean and standardize data at the source before moving it; govern schemas and ownership as a standing process; and monitor data quality continuously so problems are caught, not discovered. Done properly, the technology is the easy part. The hard part is agreeing on what the numbers mean.

---

*Case study prepared for portfolio use. Client identity anonymized at client's request. All metrics reflect documented, client-verified outcomes.*
