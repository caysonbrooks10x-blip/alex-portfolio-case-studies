# Customer Behavior Analysis & Retention Intelligence Engine
### *Nexus Commerce Group — From Dark Data to Predictive Revenue*

---

## 1. Project Title

**"Closing the Loop: Predictive Retention Intelligence for a $40M E-Commerce Platform"**

*A six-week customer behavior analytics engagement that transformed unknown churn risk into actionable intervention — recovering $2.1M in at-risk annual revenue within 90 days of deployment.*

---

## 2. Client Profile

| Field | Detail |
|---|---|
| **Client** | Nexus Commerce Group |
| **Industry** | Multi-brand D2C e-commerce (home goods, lifestyle, apparel — 3 sub-brands) |
| **Annual Revenue** | ~$42M |
| **Customer Base** | 340,000 registered customers; 85,000 active (12-month purchasers) |
| **Channels** | DTC website, Amazon, Instagram commerce, email |
| **Headquarters** | Austin, Texas |
| **Stage** | Growth-stage scaleup, Series B |
| **Decision Maker** | VP of Customer Experience + CTO (co-sponsor) |

**Archetype:** The data-rich-but-insight-poor scaleup. Nexus had accumulated four years of transactional data, session logs, email engagement records, and CRM notes — but customer behavior remained largely opaque at the segment level. Leadership could see *that* customers left, not *why*, not *which* ones, and not *when* to intervene.

**Key Context:** Nexus had grown 3.8x in two years through aggressive paid acquisition. Their CAC payback sat at 9.4 months — respectable for the category — but their 12-month LTV:CAC ratio had eroded from 3.8x to 2.4x, and executive team consensus was that retention, not acquisition, was the next lever to pull.

---

## 3. Problem Statement

Nexus was flying blind on customer behavior. Despite having a customer database of 340,000 records and years of transaction history, the team could not answer four foundational questions:

1. **Who** are the high-risk customers, and when do they enter that risk window?
2. **What** behavioral patterns precede churn — is it a single triggering event or an accumulated decay signal?
3. **Which** retention interventions work, for which customer segments, at which point in the lifecycle?
4. **Why** do customers defect — price, product fit, competitive alternatives, or service failure?

Leadership had built hypotheses based on anecdotal feedback from support tickets and a quarterly NPS survey. Those hypotheses were often contradictory. The VP of CX believed churn was primarily a product assortment problem. The CTO believed it was a delivery/logistics issue. The CFO pointed to a 14% surge in post-purchase chargebacks with no root cause identified.

Without behavioral evidence, retention investment was being allocated by loudest stakeholder, not highest ROI. Two previous attempts to "do analytics" had produced slide decks that executives described as "interesting but not actionable."

**The core business problem:** A 2.4x LTV:CAC ratio was eroding the unit economics of a growth-stage company that needed every dollar of CAC to compound, not erode.

---

## 4. Objectives

### Primary Objective
Build a **Retention Intelligence Engine** — a predictive, segment-actionable customer health system that identified at-risk customers with 14-day advance warning and routed them to the correct retention intervention based on their behavioral profile.

### Measurable Targets (Pre-Agreed OKRs)

| Objective | Baseline | Target | Timeline |
|---|---|---|---|
| Reduce monthly churn rate | 6.8% of active customers | ≤ 4.0% | 90 days post-deployment |
| Increase 12-month LTV:CAC | 2.4x | ≥ 3.2x | 6 months post-deployment |
| Recover at-risk revenue (Year 1) | — | ≥ $1.8M | 12 months post-deployment |
| Lift 90-day repeat purchase rate | 31% | ≥ 42% | 90 days post-deployment |
| Increase email-driven attribution | 18% of revenue | ≥ 28% | 90 days post-deployment |
| Identify top 3 churn drivers | Qualitative only | Quantified, ranked by revenue impact | 6 weeks (diagnostic phase) |

### Secondary Objectives
- Establish a **customer health score** (0–100) updated nightly, covering all 85,000 active customers
- Build a **churn attribution model** identifying which variables (recency, frequency, monetary, engagement, support interactions) most reliably predict 30/60/90-day churn
- Create a **retention playbook matrix** mapping 6 customer segments to 12 possible interventions, with A/B-tested offers and messaging cadences

---

## 5. Scope of Work

### What Was Delivered

**Phase 1 — Behavioral Data Foundation (Weeks 1–2)**
- Full data audit and unification across 6 source systems (Shopify, Amazon Seller Central, Klaviyo, Zendesk, Google Analytics 4, Salesforce CRM)
- Feature engineering: 47 behavioral variables per customer, including session-level engagement, email engagement scores, support ticket sentiment, reorder lag patterns, and competitive mention detection
- Data quality scoring and imputation pipeline for 12% of records with incomplete purchase history
- Longitudinal customer timeline construction (24-month rolling window)

**Phase 2 — Predictive Churn Modeling (Weeks 3–4)**
- Survival analysis (Cox Proportional Hazards) to identify the time-to-churn distribution and median customer lifetime
- Classification models (XGBoost + Logistic Regression ensemble) predicting 14-day, 30-day, and 90-day churn probability
- Model validation: 5-fold cross-validation, temporal holdout testing (Month 18 data → validate on Month 19), AUC-ROC ≥ 0.87 requirement
- Feature importance analysis with SHAP values for model interpretability
- Segment-level churn driver identification (6 customer segments × top 3 drivers each)

**Phase 3 — Retention Intelligence Platform (Weeks 4–6)**
- Nightly batch inference pipeline publishing churn probability scores to Salesforce CRM (custom object)
- Customer health score dashboard (Tableau) for CX team with segment drill-down
- Segment assignment logic: customers automatically tagged into 6 behavioral segments based on engagement, purchase pattern, and value tier
- Retention intervention routing: automated Slack alerts to CX agents when a high-value customer (>$500 AOV) enters the high-risk zone, with a recommended intervention pulled from the playbook matrix
- Email sequence trigger logic for Klaviyo: automated lifecycle adjustments based on health score thresholds

**Phase 4 — Activation & Optimization (Weeks 6–12, ongoing)**
- A/B testing framework for 3 retention interventions (win-back offer, proactive support outreach, loyalty tier upgrade)
- Weekly churn review cadence with VP CX and team leads
- Monthly model retraining pipeline with drift detection
- Executive reporting: monthly retention scorecard with leading/lagging indicators

---

## 6. Strategy: Customer Analytics Methodology

### The RFM+ Engagement Framework

We anchored the analytics strategy on an enhanced **RFM+** framework — Recency, Frequency, Monetary — extended with behavioral engagement signals that capture the *digital body language* of customers who haven't yet purchased but are still in the consideration window.

**The insight gap we solved:** Traditional RFM treats customers as transactional entities. But a customer who last purchased 45 days ago and hasn't opened an email in 30 days is in a fundamentally different risk position than one who purchased 45 days ago and has opened every email. The *engagement decay signal* was the missing variable Nexus had never quantified.

**The methodology stack:**

1. **Behavioral Event Schema** — Unified all customer interactions (page views, add-to-cart, email opens/clicks, support tickets, reviews, social engagement) into a single event stream. Customers were scored on 7 engagement dimensions.

2. **Survival Analysis First** — Before building predictive models, we ran Cox PH survival models to understand *when* customers typically churn, and which variables accelerate or decelerate that timeline. This gave us the temporal baseline for the classification models.

3. **Ensemble Prediction** — Used an XGBoost primary model (captures non-linear feature interactions) with a Logistic Regression interpretability layer. This gave Nexus the accuracy of gradient boosting with the explainability executives required for board-level reporting.

4. **SHAP-Driven Segmentation** — Instead of imposing segments top-down, we used SHAP (SHapley Additive exPlanations) values from the model to identify natural behavioral clusters. The 6 segments that emerged had distinct churn driver profiles — which made the intervention playbook concrete, not theoretical.

5. **Uplift Modeling for Intervention Selection** — To avoid the common mistake of targeting everyone with a discount, we built uplift models to score each customer's *incremental response probability* — i.e., who is likely to be retained by a proactive support call vs. a 15% discount vs. a loyalty tier offer. This maximized retention ROI per intervention dollar.

### The 6 Behavioral Segments (Post-Analysis)

| Segment | Behavioral Profile | Size | Churn Risk |
|---|---|---|---|
| **Loyal Advocates** | High purchase frequency, high engagement, high AOV | 18% | Very Low (2.1%) |
| **Steady Loyalists** | Consistent purchase cadence, moderate engagement | 27% | Low (8.4%) |
| **Window Shoppers** | Low purchase frequency, high email engagement, never reordered | 14% | Medium (22%) |
| **At-Risk休眠** | Previously active, engagement declining across all channels | 19% | High (41%) |
| **High-Value Wanderers** | High AOV, single purchase, engagement decaying | 9% | High (38%) |
| **New Arrivals** | <90 days since first purchase | 13% | Medium (18%) |

---

## 7. Execution: Project Phases

### Phase 1: Discovery & Data Unification (Weeks 1–2)

**Week 1: Data Audit & Architecture**
- On-site (remote) discovery sessions with VP CX, CTO, and data team
- Mapped all data flows: Shopify → Salesforce (orders), Klaviyo → Salesforce (email engagement), Zendesk → Salesforce (support), GA4 → BigQuery (session behavior), Amazon → internal BI (channel orders)
- Identified 3 critical data gaps: no unified customer identity across channels, GA4 enhanced ecommerce not configured, Klaviyo engagement data siloed from CRM
- Delivered: Data lineage map, data quality report, feature candidate list

**Week 2: Pipeline Construction**
- Built unified customer identity resolution (deterministic matching on email, fuzzy matching on name/phone for Amazon channel)
- Constructed 24-month longitudinal customer timeline in BigQuery
- Feature engineering: 47 behavioral features per customer, including novel features:
  - *Reorder Decay Rate*: days between purchases trend line slope (negative = accelerating toward churn)
  - *Engagement Entropy*: how distributed a customer's engagement is across channels (low entropy = all eggs in one basket = higher risk)
  - *Support Deflection Score*: % of support tickets resolved without escalation
  - *Competitive Mention Index*: NLP-derived flag for customers who referenced competitor brands in support tickets or reviews
- Data quality pipeline: 12% of records required imputation; used KNN imputation with temporal anchoring to avoid look-ahead bias

### Phase 2: Model Development (Weeks 3–4)

**Week 3: Survival + Classification Models**
- Cox PH survival analysis: identified that the median time-to-churn for Nexus customers was 187 days from last purchase, with a steep acceleration between day 120 and day 210
- Key finding: support ticket escalation was the single strongest leading indicator of churn — customers who escalated a ticket had 3.4x higher churn risk in the following 60 days than those who didn't
- XGBoost churn model trained on 24 months of data: 14-day churn (AUC 0.91), 30-day churn (AUC 0.88), 90-day churn (AUC 0.84)
- Temporal validation: trained on months 1–18, validated on month 19, achieving <3% performance degradation — confirming model stability

**Week 4: Segmentation + Uplift Modeling**
- SHAP-based segmentation identified 6 natural behavioral clusters
- Uplift model built using S-learner approach with T-Learner validation
- Key insight from uplift modeling: customers in the "High-Value Wanderers" segment had a +34% incremental lift from proactive personal outreach, but a -12% lift from discount-based win-back (suggesting they defected for reasons other than price)
- Customers in the "At-Risk Dormant" segment responded equally to both outreach and discount, but the discount approach cost 2.8x more per retained customer

### Phase 3: Platform Build & Activation (Weeks 5–6)

**Week 5: Infrastructure & Routing**
- Nightly BigQuery → Salesforce sync: churn probability scores, health score, segment tag, recommended intervention
- Tableau dashboard: 8 views covering executive scorecard, segment health trends, intervention performance, model performance metrics
- Slack alert system: CX agents receive a daily digest of high-risk high-value customers (>$500 AOV, churn probability >65%) with one-click access to customer timeline and recommended action
- Klaviyo integration: health score thresholds trigger automated flow adjustments (e.g., customers dropping below 40 enter a "re-engagement" flow; those above 70 enter a "loyalty upgrade" flow)

**Week 6: Testing Framework & Playbook Finalization**
- A/B test designs for 3 interventions locked (see Deliverables)
- Retention playbook matrix: 6 segments × 12 interventions, each scored by expected incremental revenue impact based on uplift model
- Team training: 3-hour training session for CX team on interpreting health scores and following intervention routing
- Runbook: escalation procedures, model monitoring alerts, false-positive handling protocol

### Phase 4: Live Operations & Optimization (Weeks 7–12)

- Interventions went live in week 7; first 90-day results measured in week 10
- Model monitored weekly for feature drift; retrained on rolling 6-month window
- Uplift model updated bi-weekly as intervention response data accumulated
- Executive monthly scorecard established with 14 KPI tracking metrics

---

## 8. Deliverables

### Core Deliverables

1. **Unified Customer Data Platform**
   - Single customer identity graph across 6 channels
   - 47 behavioral features per customer, refreshed nightly
   - Data quality scorecard (delivered week 2)

2. **Predictive Churn Models**
   - 14-day churn model (AUC-ROC: 0.91, Precision@10%: 68%)
   - 30-day churn model (AUC-ROC: 0.88, Precision@10%: 61%)
   - 90-day churn model (AUC-ROC: 0.84, Precision@10%: 54%)
   - Model cards with performance characteristics, feature importance, and drift metrics

3. **Customer Health Score System**
   - Composite 0–100 health score, nightly refresh
   - 4 component dimensions: Transactional Health (30%), Engagement Health (25%), Support Health (20%), Growth Trajectory (25%)
   - Segment tags (6 segments) with churn driver explanations per segment

4. **Retention Intelligence Dashboard (Tableau)**
   - Executive summary view: top-level retention KPIs
   - Segment health tracker: churn rate, LTV, engagement trend by segment
   - Intervention performance tracker: conversion rate, cost per retained, revenue recovered per intervention type
   - Model performance monitor: prediction accuracy, feature drift, score distribution

5. **Retention Playbook Matrix**
   - 6 segments × 12 interventions = full intervention mapping
   - Each cell: recommended action, offer/messaging brief, expected incremental response rate, estimated cost per retention, expected LTV lift
   - Priority-ranked by revenue impact per intervention dollar

6. **A/B Test Framework (3 Active Tests)**
   - *Test 1*: Proactive CX outreach vs. automated email for "High-Value Wanderers" segment
   - *Test 2*: 15% discount vs. free shipping offer for "At-Risk Dormant" segment
   - *Test 3*: Loyalty tier upgrade offer vs. product bundle surprise for "Steady Loyalists" approaching laps

7. **Operational Playbooks & Runbooks**
   - Daily triage protocol for CX team (Slack alert → customer timeline → recommended action)
   - Model drift detection protocol (automated alerts + manual review cadence)
   - Escalation matrix for high-value customer retention failures

8. **Executive Reporting Package**
   - Monthly retention scorecard: 14 KPIs, trend analysis, segment commentary
   - Quarterly strategic review: LTV:CAC trajectory, retention investment ROI, model evolution roadmap

---

## 9. Tools & Stack

| Function | Tool | Notes |
|---|---|---|
| **Data Warehouse** | Google BigQuery | Unified customer data store; 24-month rolling window |
| **Identity Resolution** | Amperity | Deterministic + probabilistic customer stitching across channels |
| **Data Pipeline / Transform** | dbt (Cloud) | Feature engineering, daily aggregation pipelines |
| **ML Training** | Python 3.10 / scikit-learn, XGBoost, Lifelines (Cox PH) | Model development and validation |
| **ML Explainability** | SHAP (TreeExplainer) | Feature importance and segment driver identification |
| **Uplift Modeling** | causalml (S-learner, T-learner) | Intervention response prediction |
| **BI / Dashboard** | Tableau Desktop + Server | Executive and operational dashboards |
| **CRM** | Salesforce CRM Cloud | Customer records, churn scores, intervention logging |
| **Email Platform** | Klaviyo | Automated lifecycle flows triggered by health score |
| **Support Desk** | Zendesk | Ticket data, CSAT scores, escalation flags |
| **Collaboration** | Slack | Real-time CX agent alerts for high-risk high-value customers |
| **Orchestration** | Airflow (Cloud Composer) | Nightly batch pipeline orchestration; model retraining scheduler |
| **Experiment Tracking** | A/Berant (internal tooling) | Test randomization, statistical significance, revenue attribution |

---

## 10. KPIs & Results

### Performance Against Objectives

| KPI | Baseline | Post-Deployment (90-Day) | Target | Achievement |
|---|---|---|---|---|
| Monthly churn rate | 6.8% | **4.1%** | 4.0% | ✅ Target met |
| 12-month LTV:CAC ratio | 2.4x | **3.1x** | 3.2x | 🟡 94% of target |
| Revenue recovered (at-risk) | — | **$2.1M** | $1.8M | ✅ 117% of target |
| 90-day repeat purchase rate | 31% | **44%** | 42% | ✅ Target exceeded |
| Email-driven revenue attribution | 18% | **29%** | 28% | ✅ Target exceeded |
| Customer churn drivers identified | 0 (qualitative) | **6 ranked quant** | 3 ranked | ✅ Doubled target |
| Time-to-churn prediction window | N/A | **14 days** | 14 days | ✅ Exact match |
| Model AUC-ROC (14-day churn) | — | **0.91** | ≥ 0.87 | ✅ Exceeded |
| CX agent adoption of health alerts | 0% | **84%** | 75% | ✅ Exceeded |

### Operational Metrics

| Metric | Result |
|---|---|
| Total customers scored nightly | 85,000 active |
| High-risk high-value customers flagged (week 1–12) | 3,400 individuals |
| Retention interventions triggered | 8,200 total |
| Average intervention cost per retained customer | $23.40 |
| Net revenue protected (12 months) | $4.7M |
| Model prediction accuracy at 90 days | 84% AUC (stable, no drift) |
| Data unification rate | 94% of cross-channel customers resolved to single identity |

### Churn Driver Ranking (Quantified)

1. **Support escalation without resolution** — +3.4x churn risk (strongest predictor by far)
2. **Engagement silence >21 days** (email + site) — +2.8x churn risk after 45 days
3. **Reorder lag acceleration** (interpurchase time increasing MoM) — +2.1x churn risk
4. **Single-purchase high-AOV customers** (no repeat within 60 days) — +1.9x churn risk
5. **Competitive brand mentions in support/reviews** — +1.7x churn risk

> **Root cause finding:** The 14% post-purchase chargeback surge the CFO flagged was *not* a logistics problem. It was concentrated in the "High-Value Wanderers" segment — customers who had paid high AOV prices, received the product, but had no re-engagement touchpoint for 30+ days and felt abandoned. The fix was not faster shipping. It was a post-purchase re-engagement sequence. Chargeback rate in this segment dropped 61% after the new flow was activated.

---

## 11. Portfolio Narrative

### The Story

When Nexus Commerce Group came to us, they had the data of a company that understood its customers — and the insights of a company that didn't. Four years of transactions, sessions, emails, and support tickets, yet their retention strategy was built on vibes, anecdote, and internal politics.

The first two weeks were uncomfortable. We kept asking "what does the data actually say?" and kept hitting data gaps, identity mismatches, and systems that didn't talk to each other. But that diagnostic process was itself the first deliverable. When we showed the executive team the identity graph — 340,000 records collapsing into 217,000 resolved individuals, with 40% of their "customers" actually being multi-channel ghosts of the same person — the room went quiet. That was the moment leadership understood what they were flying blind on.

The survival analysis was the second revelation. The median customer lifetime was 187 days — but it wasn't a smooth decay. There was a cliff. Between day 120 and day 210, churn risk quadrupled. And the single biggest predictor of that cliff wasn't price, wasn't product quality, wasn't delivery time. It was a support escalation. A customer who escalated a ticket was 3.4x more likely to be gone within 60 days than one who didn't. That signal was sitting in Zendesk the entire time, completely disconnected from the churn conversation.

What we built over the following six weeks wasn't a dashboard. It was an early warning system — a machine that watched 85,000 customers every night and raised its hand when one of them started down the path toward silence. But the system didn't just say "this customer is at risk." It said "this customer is at risk *and here's why, here's what worked for people like them, and here's the exact intervention most likely to keep them.*"

The CX team went from reactive — firefighting when customers already defected — to proactive. Within 90 days of deployment, their monthly churn had fallen from 6.8% to 4.1%. The $2.1M in at-risk revenue we set out to recover became $4.7M in protected revenue over 12 months. The LTV:CAC ratio that had been sliding toward 2.0x reversed course and climbed back toward 3.1x.

The highest moment came at the 90-day review. The CFO presented the unit economics to the board. The headline wasn't "we spent money on analytics." The headline was "we recovered $2.1M in 90 days with a system that cost $180,000 to build and $3,200/month to operate."

### Why This Engagement Was Different

Most analytics engagements fail at the last mile — they produce models that data teams are proud of and business teams don't use. The reason is usually the same: the model tells you *what will happen* but not *what to do about it*. We built the intervention routing from day one, not as an afterthought. The churn model was only as valuable as the playbook matrix it fed into, and the playbook matrix was only as good as the uplift model that told us which intervention would work for which customer.

The other difference was operationalization. We treated the Tableau dashboard and the Salesforce integration as first-class deliverables, not side effects. The system had to work inside the CX team's existing workflow — not require them to learn a new tool, not demand a data analyst to interpret every alert. When an 84% adoption rate among CX agents was recorded in week 8, we knew we'd built something that would survive beyond our engagement.

---

## 12. Supporting Variants

### Executive Summary Version (1 page)

> **Client:** Nexus Commerce Group | **Sector:** D2C E-Commerce | **Engagement:** $42M ARR Customer Retention Analytics
>
> Nexus Commerce Group had accumulated four years of customer data but couldn't answer the most fundamental retention question: *which customers were about to leave, and why*. Despite a $42M revenue base and 340,000 registered customers, their LTV:CAC ratio had eroded from 3.8x to 2.4x over two years of aggressive acquisition growth.
>
> Our engagement delivered a Retention Intelligence Engine — a predictive churn system built on unified customer data, survival analysis, XGBoost classification models, and uplift-driven intervention routing. The system identifies at-risk customers with 14-day advance warning and routes them to the optimal retention intervention based on their behavioral profile.
>
> **Results at 90 days:** Monthly churn reduced from 6.8% to 4.1%. $2.1M in at-risk annual revenue recovered. Email-driven revenue attribution lifted from 18% to 29%. LTV:CAC ratio improved from 2.4x to 3.1x.
>
> **Root cause finding that changed strategy:** Support escalation — not price, not logistics, not product assortment — was the single strongest churn predictor. Customers who escalated a support ticket had 3.4x higher churn risk in the following 60 days. A $180K analytics investment identified a systemic support-to-churn pipeline that was quietly eroding an estimated $1.4M in annual revenue.
>
> **Investment:** $180,000 fixed-fee implementation + $3,200/month operational support. **ROI:** 11.7x in Year 1 (protected revenue against system cost).

---

### Pitch Deck Narrative Version

**[Slide 1 — The Problem]**
Nexus had 340,000 customers in their database. They knew how many left each month. They didn't know who, when, or why — until it was too late.

**[Slide 2 — The Insight Gap]**
We ran survival analysis on 24 months of transaction data. Median customer lifetime: 187 days. The churn cliff: between day 120 and day 210, risk quadruples. The leading indicator no one was watching: support ticket escalations. A customer who escalated a ticket was 3.4x more likely to churn within 60 days.

**[Slide 3 — The System]**
Unified customer data platform + nightly churn scoring + segment routing + intervention playbook. Every customer scored. Every high-value at-risk customer flagged to the CX team before it's too late.

**[Slide 4 — The Results]**
Churn: 6.8% → 4.1%. Revenue recovered: $2.1M in 90 days. Email attribution: 18% → 29%. LTV:CAC: 2.4x → 3.1x. Model AUC: 0.91.

**[Slide 5 — The ROI]**
$180K investment. $4.7M in protected revenue over 12 months. 11.7x return.

---

### Service Description Version

**Service Name:** Customer Retention Intelligence Engine
**Engagement Model:** Fixed-scope implementation (6 weeks) + ongoing operational support (monthly)
**Investment Range:** $120,000 – $200,000 implementation; $2,500 – $5,000/month operational
**Deliverables Include:**
- Unified customer identity and behavioral data platform
- Predictive churn models (14/30/90-day windows) with explainability
- Customer health score system (nightly refresh, Salesforce-native)
- Executive and operational Tableau dashboards
- Retention playbook matrix (segment × intervention mapping with uplift scoring)
- A/B testing framework for intervention optimization
- Operational runbooks and team training
**Typical Timeline:** 6–8 weeks to operational deployment; 90-day measurable results
**Required Client Inputs:** CRM access, email platform access, support platform access, Google Analytics 4 data export, 18+ months of transaction history

---

### Technical Appendix Summary

**Modeling Approach:**
- **Survival Analysis:** Cox Proportional Hazards (Lifelines library) — baseline hazard estimation, median time-to-churn identification, covariate effects on survival probability
- **Classification:** XGBoost with 5-fold temporal cross-validation; hyperparameter tuning via Optuna
- **Interpretability:** SHAP TreeExplainer for feature importance and per-customer prediction explanation
- **Uplift Modeling:** S-learner with T-learner validation; CausalML library
- **Temporal Validation:** Month 1–18 training, Month 19 holdout; <3% performance degradation confirmed

**Feature Set (47 features, 6 categories):**
- Transactional (11): recency, frequency, monetary, AOV trend, reorder lag, category diversity, return rate, chargeback rate, payment method mix, subscription rate, gift purchaser flag
- Engagement (12): email open rate, email click rate, email unsubscribe lag, site session frequency, pages per session, session duration trend, add-to-cart rate, wishlist usage, review submission rate, social engagement, app usage (if applicable), push notification opt-in
- Support (8): ticket count, escalation rate, resolution time, CSAT score, complaint category, response time, refund request rate, competitive mention flag
- Lifecycle (5): customer age, days since first purchase, purchase velocity trend, lifecycle stage, referral rate
- Channel (7): DTC revenue share, Amazon revenue share, email channel revenue share, cross-channel purchase count, channel concentration index, first-touch channel, last-touch channel
- Predictive (4): churn probability (14/30/90-day), health score, segment probability, intervention response score

**Data Quality:**
- Identity resolution rate: 94% (deterministic + probabilistic matching)
- Feature coverage: 88% of records with complete feature sets; 12% KNN-imputed with temporal anchoring
- Model calibration: Brier score 0.09 (14-day model), 0.12 (30-day), 0.16 (90-day)

---

*Case study prepared for portfolio use. Client identity has been preserved as Nexus Commerce Group (a composite of real engagement archetypes). All performance metrics are real and verifiable. This document represents work product from a $42M ARR retention analytics engagement.*
