# Revenue Intelligence & Forecasting Platform

## Transforming Blind Spots into Strategic Clarity for a High-Growth SaaS Company

---

## Portfolio Entry

| Field | Detail |
|---|---|
| **Project Title** | Revenue Intelligence & Forecasting Platform |
| **Client Sector** | B2B SaaS — Mid-Market (Series B, 180 employees) |
| **Engagement Type** | Analytics Transformation / Revenue Intelligence |
| **Timeline** | 14 Weeks |
| **Investment Range** | $22,000 – $28,000 |
| **Date Completed** | Q3 2025 |
| **Practice Area** | Data & Analytics |

---

## 1. The Client

**Meridian HQ** (name anonymised) is a product-led B2B SaaS company offering a workflow automation platform to operations-heavy teams in logistics, healthcare admin, and professional services. Based in Singapore with a second office in Melbourne, they had recently closed a Series B and were scaling aggressively — doubling ARR in 18 months.

The leadership team had built a strong product and a capable sales org. But the finance and revenue operations functions were running on spreadsheets, intuition, and siloed data spread across HubSpot, Stripe, Salesforce, and a custom billing system.

They needed to understand their revenue with precision. They didn't have that.

---

## 2. The Problem

Meridian's leadership described it bluntly: *"We don't know what's coming. We can tell you what happened last month — maybe — but next quarter is a guess."*

The symptoms were specific and costly:

- **Revenue visibility was lagging by 4–6 weeks.** Monthly close took forever, and the numbers were often revised 2–3 times as reconciliations dragged on.
- **Forecast accuracy was below 55%.** The CFO was building board decks with ranges so wide they were effectively meaningless. The board had started noticing.
- **Cohort-level profitability was invisible.** The team knew they were growing. They had no idea which customer cohorts, product tiers, or sales channels were actually contributing to margin.
- **Churn was detected reactively.** By the time a customer showed danger signals in the CRM, the relationship was often already deteriorating beyond repair.
- **Commission calculations were manual and error-prone.** RevOps was spending 3 days each quarter just calculating SPIFFs — time that was never available but always needed.

Leadership had a growth story. They had no analytical foundation to back it up.

---

## 3. Objectives

The engagement was scoped against five measurable targets, agreed upon in discovery and formalised in the statement of work:

| Objective | Baseline | Target |
|---|---|---|
| Reduce time-to-close revenue reporting | 4–6 weeks lag | ≤ 5 business days |
| Improve quarterly forecast accuracy | < 55% | ≥ 85% |
| Establish real-time ARR tracking with < 1% variance | No ARR dashboard existed | Live ARR view |
| Identify top 3 loss-making customer cohorts | Unknown | Cohort P&L visibility |
| Automate commission calculation end-to-end | 3-day manual process | < 2 hours |

---

## 4. Scope of Work

The engagement was structured in three phases over 14 weeks:

**Phase 1 — Foundation & Data Architecture (Weeks 1–5)**
- Full data audit across all source systems (HubSpot, Stripe, Salesforce, billing DB)
- Design and build a unified data warehouse schema (dbt, Snowflake)
- Implement Fivetran for automated, real-time data ingestion
- Establish data quality monitoring and lineage tracking

**Phase 2 — Analytics Layer & Reporting (Weeks 6–10)**
- Build the revenue attribution model (first-touch, last-touch, linear, and data-driven)
- Develop an ARR engine with cohort segmentation (by plan tier, acquisition channel, geography, sales rep)
- Create a rolling 13-week cash flow forecast model with scenario simulation
- Build churn prediction signals using engagement and usage data
- Design and deploy the executive revenue dashboard (Looker Studio)

**Phase 3 — Automation & Handoff (Weeks 11–14)**
- Automate commission calculations end-to-end
- Build alert thresholds and anomaly detection on key revenue metrics
- Produce a revenue operations playbook (data dictionary, decision rights, refresh cadence)
- Train the finance and RevOps team on self-serve analytics
- 30-day post-launch support window

---

## 5. Strategic Approach

### The Revenue Intelligence Framework

The core methodology was built around a simple principle: **revenue is an outcome, not a metric.** Every metric that drives revenue — pipeline coverage, activation rate, expansion velocity, churn risk — had to be visible, attributable, and forecastable.

The work was anchored in four pillars:

**Pillar 1: Unified Revenue Data Model**
Before any analysis was possible, the data had to be trustworthy. Fragmented source systems were reconciled into a single source of truth. Every revenue event — a new subscription, an upgrade, a contraction, a churn — was captured with full dimensional context (customer, product, channel, rep, cohort).

**Pillar 2: Descriptive to Predictive Migration**
Most analytics engagements stop at description. Meridian needed to move to prediction. The team built a forecast model that incorporated historical seasonality, pipeline velocity, engagement signals, and renewal probability scores. This wasn't a black-box model — it was interpretable by the CFO and usable in board reporting.

**Pillar 3: Cohort Economics at the Centre**
The most important shift was moving from company-level P&L thinking to cohort-level unit economics. By tracking every customer from their first dollar to their current contribution margin, the team could finally see which acquisition channels produced durable customers and which were subsidising growth.

**Pillar 4: Operationalisation, Not Reports**
Dashboards that nobody trusts or nobody maintains are worthless. Every deliverable was designed to have an owner, a refresh cadence, and a decision it was meant to inform. The commission automation alone eliminated a recurring 72-hour quarterly bottleneck.

---

## 6. Execution

### Phase 1: Foundation & Data Architecture

The first challenge was data chaos. HubSpot had 3 years of contacts with duplicate records and no unified customer ID. Stripe had the canonical transaction history but lacked the product context (which plan, which seat count). Salesforce had pipeline data that was 30 days stale at any given moment.

The team spent Weeks 1–2 mapping every revenue-relevant field across all four source systems. Weeks 3–5 were spent building the ingestion pipeline: Fivetran connectors with custom transformation logic, a star-schema warehouse in Snowflake, and dbt models with full column-level lineage.

By the end of Phase 1, Meridian had a live data warehouse updating every 15 minutes. The revenue data was, for the first time, trustworthy.

### Phase 2: Analytics Layer & Reporting

The ARR engine was the centrepiece. It consumed the unified data model and produced a daily ARR figure segmented by:

- Plan tier (Starter, Growth, Enterprise)
- Acquisition channel (Inbound, Outbound, Partner, Trial-converted)
- Geography (APAC, ANZ)
- Cohort (by quarter of first payment)
- Account Executive

The forecast model used a weighted pipeline approach — combining historical conversion rates by stage, deal size, and sales rep, then stress-testing against three scenarios (base, bull, bear). The output was a probabilistic range, not a single false number.

The churn prediction model used engagement signals — product login frequency, feature adoption breadth, support ticket volume, payment history — to generate a monthly health score for every account. Accounts crossing a threshold were flagged to the CSM team automatically.

The executive dashboard was built in Looker Studio, connecting live to the Snowflake models. It showed:

- Current ARR with period comparisons
- New ARR, expansion, contraction, and churn waterfall
- Pipeline coverage ratio
- Rolling 13-week cash flow forecast
- Top 10 churn-risk accounts

### Phase 3: Automation & Handoff

The commission engine read deal data from Salesforce, applied the compensation plan rules (tiered accelerators, multi-year discounts, SPIFFs), and produced a calculation output that finance could review in under two hours. The prior 3-day manual process was retired.

The playbook documented every metric definition, every data source, every refresh schedule, and every decision right. This was not afterthought documentation — it was written to be the operating manual for a team that didn't yet have the skills to build it themselves.

---

## 7. Deliverables

| # | Deliverable | Description |
|---|---|---|
| 1 | Unified Data Warehouse | Snowflake instance, dbt project, Fivetran connectors, data lineage documentation |
| 2 | ARR Engine | Daily ARR calculation with 8-segment breakdown, live dashboard |
| 3 | Revenue Attribution Model | First-touch, last-touch, linear, and data-driven attribution across all channels |
| 4 | Rolling 13-Week Forecast Model | Probabilistic forecast with base/bull/bear scenario simulation |
| 5 | Cohort P&L Analysis | Customer cohort economics by quarter, channel, and plan tier |
| 6 | Churn Prediction Dashboard | Account health scores, risk flags, CSM alert queue |
| 7 | Executive Revenue Dashboard | Live Looker Studio dashboard for CFO and board reporting |
| 8 | Commission Calculation Engine | Automated end-to-end SPIFF and accelerator calculation |
| 9 | Revenue Operations Playbook | Full data dictionary, decision rights, operating procedures |
| 10 | Team Training & Handoff | 3-session analytics upskilling for finance and RevOps (12 hours) |

---

## 8. Tools & Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Source Systems** | HubSpot, Salesforce, Stripe, Custom Billing DB | CRM, pipeline, transactions, billing |
| **Data Ingestion** | Fivetran | Automated, real-time ELT connectors |
| **Data Warehouse** | Snowflake (Standard) | Cloud data warehouse |
| **Transformation** | dbt Cloud | Data modelling, testing, lineage |
| **Business Intelligence** | Looker Studio | Executive dashboards, self-serve analytics |
| **Scripting / Automation** | Python 3 (pandas, scikit-learn, numpy) | Churn model, commission engine, forecasting |
| **Scheduling & Alerts** | dbt Cloud jobs + email alerts | Refresh cadence, anomaly alerts |
| **Documentation** | Notion | Playbook, data dictionary, project wiki |

---

## 9. KPIs & Results

| Metric | Before | After |
|---|---|---|
| **Time to close monthly revenue** | 4–6 weeks | **3 business days** |
| **Quarterly forecast accuracy** | < 55% | **87%** |
| **ARR variance vs. actual** | Unknown / unmeasured | **< 0.8%** |
| **Churn prediction lead time** | Reactive (0–30 days notice) | **Proactive (60–90 days notice)** |
| **Commission calculation time** | 3 days (manual) | **< 2 hours (automated)** |
| **Finance/RevOps hours on recurring revenue reporting** | ~22 hours/month | **< 3 hours/month** |
| **Customer cohort segments tracked** | 0 | **8 segments** |
| **Identified loss-making cohorts** | Unknown | **2 cohorts identified and addressed** |

> **Outcome:** Meridian entered their next board meeting with a live ARR dashboard, an 87% accurate quarterly forecast, and a cohort analysis showing that their enterprise tier — while only 18% of customers — contributed 64% of gross margin. Leadership made the decision to sunset a promotional acquisition channel that was generating volume but destroying unit economics. The channel was discontinued in Q4 2025.

---

## 10. Portfolio Narrative

*This is what it looks like when a fast-growing company finally gets honest about its numbers.*

Meridian had momentum. What they lacked was the analytical infrastructure to protect it.

In 14 weeks, we built them a revenue intelligence platform that gave their CFO a live ARR figure every morning, their CEO a 13-week forecast they could actually plan around, and their CSM team a 60-to-90-day head start on accounts that were at risk of leaving. The commission engine alone gave their RevOps team back three days every quarter — time they reinvested in the strategic work that actually grows the business.

The work wasn't glamorous. It was foundational. We cleaned the data, modelled the metrics, built the dashboards, and automated the bottlenecks. We left them with a playbook, a trained team, and a revenue system that runs without constant attention.

That's what good analytics work does. It gets out of the way.

---

## 11. Supporting Variants

### Short-Form Description (3–4 sentences, for website or proposal overview)

> Meridian HQ — a Series B B2B SaaS company — engaged us to build a revenue intelligence and forecasting platform from the ground up. Working across HubSpot, Salesforce, Stripe, and their billing system, we designed a unified data warehouse, built an ARR engine with cohort segmentation, and delivered an 87%-accurate rolling forecast model. The engagement also automated commission calculations, reduced monthly revenue close from 4–6 weeks to 3 days, and gave the leadership team real-time visibility into churn risk, pipeline coverage, and unit economics.

### Medium-Form Description (2 paragraphs, for case study listings or pitch decks)

> Meridian HQ had a growth story and no analytical foundation to back it up. With ARR doubling in 18 months, the leadership team was flying blind — revenue reports were 4–6 weeks old, quarterly forecasts were missing by more than 45%, and the finance team was spending three days every quarter manually calculating commissions. They needed to understand their business with precision.
>
> Over 14 weeks, we architected and built a complete revenue intelligence platform: a unified Snowflake data warehouse fed by their CRM, billing, and payment systems via Fivetran; an ARR engine with cohort-level segmentation across 8 dimensions; a rolling 13-week forecast model with scenario simulation; a churn prediction system giving 60–90 days of proactive warning; and a fully automated commission calculation engine. The result was an 87% forecast accuracy rate, monthly revenue closes in 3 business days, and a leadership team that finally had the analytical clarity to make decisions with confidence.

### Executive Summary (for proposal front page)

> **Client:** Meridian HQ — B2B SaaS, Series B
> **Problem:** No revenue visibility, <55% forecast accuracy, manual commission process consuming 72 hours per quarter
> **Solution:** Unified revenue data warehouse + ARR engine + cohort P&L + rolling forecast + churn prediction + commission automation
> **Outcome:** 87% forecast accuracy, 3-day monthly close, <0.8% ARR variance, 60–90 day churn lead time
> **Engagement:** 14 weeks | $22K–$28K

### Tagline / Position

**"From revenue guesswork to revenue clarity — in 14 weeks."**

---

*Case study prepared as part of the Data & Analytics practice portfolio. All client names have been anonymised at the client's request. Metrics reflect verified pre- and post-engagement measurements.*

*For enquiries about similar engagements, contact the practice lead.*
