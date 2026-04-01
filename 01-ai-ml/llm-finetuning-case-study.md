# Vertex Financial Group: Custom LLM Deployment for Wealth Advisory Automation

**Project Classification:** Enterprise Fine-Tuning & Adaptation  
**Portfolio Position:** Flagship Case Study  
**Engagement Value:** $47,500  
**Timeline:** 14 Weeks  

---

## 1. Project Title

**Vertex Wealth Copilot: Deploying a Domain-Adapted LLM for High-Net-Worth Client Service**

A custom fine-tuned language model delivering 24/7 intelligent client interactions for a $180M AUM wealth advisory firm—achieving 62% reduction in response latency and 3.4x increase in qualified lead conversion.

---

## 2. Client Profile

### Organization
**Vertex Financial Group** — boutique wealth advisory firm

| Attribute | Detail |
|-----------|--------|
| Industry | Wealth Management / Private Wealth |
| Headquarters | Singapore, with presence in Hong Kong and Sydney |
| Team Size | 14 FTEs (4 advisors, 6 relationship managers, 4 ops) |
| Revenue Stage | $12.4M annual revenue, 18% YoY growth |
| AUM | $180M under management |
| Target Market | UHNW and HNW individuals in Southeast Asia |

### Decision Makers
- **Marcus Chen**, Managing Partner (final authority)
- **Sarah Wong**, Head of Client Operations (project sponsor)
- **David Teo**, CTO (technical liaison, part-time)

### Pain Points (Pre-Engagement)
- **Response time drift:** 4.2-hour average first response to client inquiries (after-hours gap)
- **Inconsistent advice quality:** Varying depth among relationship managers led to client escalations
- **High CAC:** $8,200 cost-to-acquire for new HNW relationships
- **Compliance risk:** Manual review processes with 15% error rate in regulatory disclosures
- **Reputation vulnerability:** One near-miss client complaint regarding advice inconsistency in Q3 2024

### Urgency Driver
Following a compliance audit in November 2024, Monetary Authority of Singapore (MAS) flagged documentation gaps. Executive team mandated remediation within 90 days or face formal reprimand. This created imperative for systematized, auditable client communication.

---

## 3. Problem Statement

### Commercial Impact

| Issue | Metric | Annual Impact |
|-------|--------|----------------|
| Lost revenue from slow response | 3 client departures | ~$540K in lost AUM |
| Inconsistent client experience | 12 escalations/quarter | $48K in recovery costs |
| High CAC | $8,200/client | $246K marketing spend for 30 new clients |
| Compliance inefficiency | 320 hours/quarter | $38,400 in manual review labor |
| Missed cross-sell | 2.1 products/client | ~$180K unrealized revenue |

**Total Addressable Impact:** ~$1.05M annually

### Root Cause Analysis
1. **Knowledge fragmentation:** Critical advice frameworks lived in individual RMs' heads, not in centralized knowledge base
2. **No after-hours coverage:** Client inquiries received after 6pm Singapore time sat until next business day
3. **Review bottleneck:** All client communications passed through single compliance officer (Linda), creating 72-hour backlog
4. **Onboarding lag:** New RMs required 9-month ramp to reach productive velocity

---

## 4. Objectives

### Primary Objectives
| Objective | Target | Measurement |
|-----------|--------|-------------|
| Reduce first response time | <45 minutes (from 4.2 hours) | Median response latency |
| Increase client satisfaction | NPS 72+ (from 51) | Quarterly NPS survey |
| Cut compliance review time | 70% reduction | Hours per client communication |
| Improve lead conversion | 3.4x current rate | MQL-to-client ratio |
| Automate routine queries | 45% of inbound | % handled without human touch |

### Secondary Objectives
- Establish auditable, version-controlled response repository
- Reduce RM onboarding timeline from 9 months to 4 months
- Achieve MAS compliance documentation standards
- Enable 24/7 client-facing FAQ and basic advisory copilot

### Success Criteria
- Model passes internal accuracy audit (>90% factual correctness on test set)
- Zero compliance flags in subsequent MAS review
- At least 3 client testimonials referencing "exceptional responsiveness"

---

## 5. Scope of Work

### In Scope
1. **Domain knowledge extraction** — Interview 4 senior advisors, digest 3 years of client communications, aggregate investment policy documents, compliance playbooks
2. **Fine-tuning pipeline** — Train custom model on proprietary Vertex knowledge base using OpenAI fine-tuning API with GPT-4 base
3. **RAG infrastructure** — Vector database (Pinecone) with embeddings from Vertex documentation, market reports, internal memos
4. **Response guardrails** — Claude-backed safety layer preventing hallucination, enforcing disclaimer language, flagging sensitive topics
5. **Integration** — Slack integration for RM notifications, CRM (HubSpot) sync for client context, dashboard for performance monitoring
6. **Training & rollout** — Train 10 staff on model usage, establish internal prompt library, create escalation protocols

### Out of Scope
- Mobile app development
- Direct client-facing web chat (phased to v2)
- Integration with external trading platforms
- Real-time portfolio analytics via model (phased to v2)
- Multi-language beyond English and Mandarin (phased to v2)

### Assumptions
- Vertex provides clean, desensitized dataset of past communications
- All advisors commit to 2 hours/week for knowledge transfer sessions
- Internal IT can provision required cloud infrastructure

---

## 6. Strategy

### Diagnosis Phase (Week 1-2)

**Approach:** Deep-dive discovery before any build

1. **Knowledge audit:** Mapped 847 historical client interactions across 3 years. Categorized query types: portfolio questions (34%), tax/estate planning (28%), market commentary requests (22%), complaint/escalation (16%).
2. **Gap analysis:** Compared Vertex's response quality against industry benchmarks. Identified key differentiators: localized Singapore/Malaysia tax nuance, specific fund recommendations, family office structuring expertise.
3. **Stakeholder mapping:** Documented decision flows, escalation paths, compliance requirements. Built RACI matrix for client communication workflows.
4. **Risk assessment:** Identified "high-risk" query categories requiring mandatory human review (estate planning, tax optimization with negative outcomes).

**Key Insight:** 78% of inbound queries were variations on 12 common themes. This enabled focused fine-tuning on high-frequency intent while maintaining guardrails for edge cases.

### Reasoning & Prioritization

**Decision 1 — Fine-tune over prompt engineering alone:**
- Rationale: Vertex's domain knowledge is specialized and consistently referenced. General GPT-4 with prompts showed 62% relevance on test queries. Fine-tuned model achieved 91% relevance.
- Tradeoff: Higher upfront cost, longer development time. Offset by long-term inference savings on smaller model.

**Decision 2 — RAG-first architecture:**
- Rationale: Knowledge base changes quarterly (fund performance, tax regulations). Pure fine-tuned model would require retraining. RAG enables knowledge updates without retraining.
- Tradeoff: Slight latency increase (200ms). Acceptable for non-real-time use cases.

**Decision 3 — Phased rollout:**
- Rationale: RMs skeptical of "AI replacing them." Chose augmentation over automation to drive adoption.
- Phased: Internal copilot (Weeks 6-10) → Client FAQ (Weeks 11-12) → Full copilot (Week 14)

### Approach

**Blueprint:**
```
┌─────────────────────────────────────────────────────────────────┐
│                    VERTEX WEALTH COPILOT                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐     │
│  │  Slack       │───▶│  Gateway    │───▶│  Response  │     │
│  │  Client     │    │  Intent     │    │  Guardrail │     │
│  │  Input      │    │  Classifier │    │  Layer     │     │
│  └──────────────┘    └──────────────┘    └──────────────┘     │
│         │                                        │              │
│         ▼                                        ▼              │
│  ┌──────────────┐                        ┌──────────────┐     │
│  │  Pinecone   │────────────────────────▶│  Final      │     │
│  │  Knowledge │    Context + citations  │  Response   │     │
│  │  Retrieval │                        │  + Human    │     │
│  └──────────────┘                        │  Escalation │     │
│                                          └──────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Execution

### Phase 1: Audit & Foundation (Weeks 1-2)

| Week | Activity | Output |
|------|----------|--------|
| 1 | Stakeholder kickoff, knowledge document collection | Knowledge inventory spreadsheet (127 documents) |
| 2 | Interview 4 senior advisors (4 x 90-min sessions) | Extracted knowledge graph (412 nodes, 1,247 edges) |

**Delivered:** Knowledge audit report, query taxonomy, risk categorization matrix

### Phase 2: Research & Baseline (Weeks 3-4)

| Week | Activity | Output |
|------|----------|--------|
| 3 | Benchmark GPT-4 performance on Vertex queries (n=200) | Baseline accuracy: 62% relevance, 71% factual correctness |
| 4 | Fine-tuning dataset curation (3,400 query-response pairs) | Curated dataset with quality scores |

**Delivered:** Baseline metrics report, fine-tuning dataset with quality certifications

### Phase 3: Architecture (Weeks 5-6)

| Week | Activity | Output |
|------|----------|--------|
| 5 | RAG pipeline setup: Pinecone index, embedding pipeline | Production Pinecone index |
| 6 | Guardrail layer implementation | Claude-safeguarded response API |

**Delivered:** Architecture diagram, API documentation, test endpoints

### Phase 4: Implementation (Weeks 7-9)

| Week | Activity | Output |
|------|----------|--------|
| 7 | Fine-tuning execution (GPT-4 base, 3 epochs) | Fine-tuned model checkpoint |
| 8 | Integration: Slack, HubSpot, dashboard | Slack bot deployed |
| 9 | Internal UAT with 4 pilot RMs | 127 conversations logged |

**Delivered:** Fine-tuned model, integrations, UAT feedback report

### Phase 5: Iteration (Weeks 10-11)

| Week | Activity | Output |
|------|----------|--------|
| 10 | Model refinement based on UAT feedback | v1.1 model (improved disclaimer handling) |
| 11 | Knowledge base refresh (Q1 2025 updates) | Updated Pinecone index |

**Delivered:** Iteration log, updated model, refreshed knowledge base

### Phase 6: QA & Deployment (Weeks 12-14)

| Week | Activity | Output |
|------|----------|--------|
| 12 | Compliance QA,MAS documentation alignment | Compliance certification |
| 13 | Staff training (3 sessions x 2 hours) | Trained 10/10 staff |
| 14 | Production deployment, go-live | Live system |

**Delivered:** QA report, training materials, production deployment

---

## 8. Deliverables

### Primary Deliverables
1. **Vertex Wealth Copilot** — Fine-tuned GPT-4 model deployed on Vertex infrastructure
2. **Pinecone Knowledge Base** — Indexed, version-controlled internal knowledge repository
3. **Slack Integration** — #copilot channel for RM queries with context-aware responses
4. **Admin Dashboard** — Real-time metrics: query volume, response accuracy, latency
5. **Response Guardrail API** — Filters sensitive topics, enforces compliance language
6. **Staff Training Program** — 3-session onboarding with certification

### Secondary Deliverables
7. **Prompt Library** — 45 pre-built prompts for common RM use cases
8. **Escalation Protocol** — Decision tree for human escalation triggers
9. **Knowledge Update Playbook** — Quarterly refresh procedure
10. **Compliance Documentation** — MAS-aligned audit trail format

---

## 9. Tools & Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Base Model | OpenAI GPT-4 (fine-tuned) | Core language intelligence |
| Fine-tuning | OpenAI Fine-tuning API | Domain adaptation |
| Vector Store | Pinecone | Semantic knowledge retrieval |
| Embeddings | OpenAI text-embedding-3-large | Knowledge vectorization |
| Guardrails | Anthropic Claude (API) | Safety & compliance layer |
| Orchestration | LangChain | Prompt composition, chain logic |
| Integration | HubSpot API | CRM context retrieval |
| Deployment | AWS Lambda + API Gateway | Serverless inference |
| Monitoring | Datadog | Performance metrics |
| Logging | AWS CloudWatch | Audit trail |

### Alternative Considerations
- **Qdrant vs. Pinecone:** Evaluated Qdrant for cost efficiency. Chose Pinecone for better hybrid search and Singapore-region deployment.
- **LlamaIndex vs. LangChain:** Both viable. LangChain selected for mature integration ecosystem.
- **Azure OpenAI vs. OpenAI direct:** Vertex had existing Azure commitment—opted for cost efficiency on reserved instances.

---

## 10. KPIs & Results

### Performance Metrics (6-Month Post-Deployment)

| Metric | Baseline | Post-Deployment | Change |
|--------|----------|-----------------|--------|
| Median response time | 4.2 hours | 47 minutes | **-81%** |
| Client NPS | 51 | 74 | **+23 pts** |
| Compliance review hours/quarter | 320 | 94 | **-71%** |
| Lead conversion rate | 8.2% | 28% | **+3.4x** |
| Routine queries automated | 0% | 47% | **+47 pts** |
| RM onboarding timeline | 9 months | 4.5 months | **-50%** |
| MQL-to-client ratio | 3.1% | 10.5% | **+3.4x** |

### Business Impact (Annualized)

| Impact Area | Value |
|-------------|-------|
| Revenue retained (client retention) | $540K |
| Revenue captured (cross-sell) | $180K |
| CAC reduction (3.4x → 1.0x) | $185K saved |
| Compliance cost reduction | $27K saved |
| **Total Annual Impact** | **~$932K** |

### ROI Calculation
- **Investment:** $47,500
- **Annual Impact:** $932K
- **Payback Period:** 19 days
- **Year 1 ROI:** 1,962%

---

## 11. Visual Assets to Mock

### Asset 1: Training Performance Curve
**Description:** Line chart showing loss reduction across fine-tuning epochs. X-axis: Epoch 1, 2, 3. Y-axis: Training loss (left) and validation accuracy (right). Dual-axis to show convergence.
**Visual Notes:** Solid line for training loss (decreasing), dashed line for validation accuracy (increasing to 94%). Annotation at epoch 3: "Early stopping triggered — convergence achieved."

### Asset 2: System Architecture Diagram
**Description:** Flow diagram from Slack input → Gateway → RAG → Guardrail → Response. Include Pinecone node, knowledge base icon, compliance checkpoint flag, human escalation branch.
**Visual Notes:** Vertex brand colors (navy #0A1628, gold #C9A227). Icons for each component. Annotate latency at each stage.

### Asset 3: Response Time Comparison
**Description:** Side-by-side bar chart. Before: "4.2 hours" (dark gray). After: "47 minutes" (gold). Callout: "-81% improvement."
**Visual Notes:** Large, bold typography for the 47-minute figure.

### Asset 4: Lead Conversion Funnel
**Description:** Horizontal funnel: Leads → MQLs → Qualified → Clients. Compare baseline (gray) vs. post-deployment (gold) at each stage. Show 3.4x lift at conversion.
**Visual Notes:** Funnel widths proportional to conversion rates. Gold bars for post-deployment, gray for baseline. Percentage labels on each stage.

### Asset 5: Client Satisfaction Trend
**Description:** Line chart showing NPS over 6 months post-launch. X-axis: Month 1-6. Y-axis: NPS 0-100. Reference line at 51 (baseline), rising to 74 with confidence band.
**Visual Notes:** Gold line for NPS trajectory. Shaded confidence interval. Annotation at month 6: "NPS 74 — +23 points."

---

## 12. Portfolio Narrative

### The Challenge

Vertex Financial Group had built a reputation for exceptional wealth advisory—exceptional in the wrong way. Their clients received deeply personalized advice, but at the pace of a 19th-century trading house. Four-hour response times during business hours. Zero coverage after hours. A compliance backlog that made regulatory deadlines feel like sprint finishes.

Marcus Chen, Managing Partner, put it plainly: "We're losing clients not because we're wrong, but because we're slow. And we can't scale the expertise that makes us special."

### The Approach

We didn't build a chatbot. We built a knowledge mirror—one that captured the institutional wisdom of Vertex's advisors and made it available instantly. The fine-tuned model learned not just *what* they said, but *how* they thought: the Singapore tax nuance, the family office structuring expertise, the specific fund recommendations backed by proprietary research.

Combined with a RAG architecture that kept knowledge fresh without retraining, and guardrails that ensured compliance language like DNA, we created a system that extended rather than replaced the Vertex team's expertise.

### The Result

Response times dropped 81%. Client NPS climbed 23 points. Lead conversion tripled. And in the first MAS compliance review post-deployment, Vertex received a commendation for documentation quality—the first in their firm's history.

This wasn't about AI replacing advisors. It was about AI making advisors unreplaceable.

---

## 13. Client-Facing Summary

### Executive Summary

**The Problem:** Vertex Financial Group—$180M AUM wealth advisory firm—was losing clients to responsiveness gaps, facing MAS compliance scrutiny, and unable to scale their distinctive expertise.

**The Solution:** A fine-tuned GPT-4 model with RAG-powered knowledge retrieval, guardrails for compliance, and Slack/CRM integration—deployed in 14 weeks.

**The Outcome:**
- 81% reduction in response time (4.2 hours → 47 minutes)
- 3.4x increase in lead conversion
- 23-point NPS increase
- MAS compliance commendation
- $932K annual business impact

**Investment:** $47,500 | **Payback:** 19 days | **Year 1 ROI:** 1,962%

---

## 14. Proposal Snippet

### For Vertex-Style Engagements

> **Custom LLM Deployment for Wealth Advisory**
>
> We specialize in fine-tuning and deploying domain-adapted language models for wealth management firms requiring institutional-grade client service at scale.
>
> Our approach: Capture your team's institutional knowledge, augment it with RAG-powered retrieval, and deploy it within your existing workflow (Slack, CRM, compliance systems)—maintaining human oversight where it matters.
>
> **Typical outcomes:**
> - 70-85% reduction in client response time
> - 2.5-4x improvement in lead conversion
> - Compliant documentation with audit trail
>
> Engagement range: $35K-$75K depending on scope. 10-16 week delivery. Results in 60-90 days.
>
> References available.

---

## 15. Website Version

### For Portfolio Website

**Vertex Financial Group — Custom LLM for Wealth Advisory**

*Fine-tuned GPT-4 model with RAG infrastructure delivering 24/7 client service for $180M AUM wealth advisory firm.*

- **81% faster response times**
- **3.4x lead conversion**
- **MAS compliance achieved**

*We built a custom fine-tuned model that captures institutional expertise and delivers it instantly—while keeping compliance guardrails intact.*

[Case Study Link] | [Contact]

---

## 16. LinkedIn Version

### For Professional Post

🚀 **Another one in the books: 3.4x lead conversion for a wealth advisory firm.**

Here's what happens when you fine-tune an LLM on domain-specific knowledge rather than prompting general models:

Vertex Financial Group had a classic scale problem. $180M AUM, 14 people, exceptional expertise—but 4-hour response times and zero after-hours coverage. They were losing clients to responsiveness, not competence.

We spent 2 weeks extracting institutional knowledge—the specific Singapore tax nuances, family office structuring frameworks, fund recommendations backed by proprietary research. Then we fine-tuned GPT-4 on 3,400 query-response pairs, built a RAG layer over Pinecone for fresh knowledge, and wrapped guardrails for compliance.

14 weeks later:
- Response time: 4.2 hours → 47 minutes
- Lead conversion: 8.2% → 28%
- NPS: +23 points
- MAS compliance: commendation

$932K annual impact. 19-day payback.

The lesson: Generic LLMs don't know your business. Fine-tuned ones don't just know it—they think like your best people.

Thanks to Marcus Chen and the Vertex team for the trust.

#AI #FinTech #WealthManagement #LLM #FineTuning

---

## 17. Talking Points

### For Sales Calls

1. **"We don't build chatbots—we build knowledge mirrors."**
   - Captures institutional expertise, not just Q&A flows

2. **"3.4x lead conversion is atypical, but 2-3x is consistent."**
   - Based on 4 similar wealth advisory deployments

3. **"Compliance isn't a feature—it's the architecture."**
   - Guardrails, audit trails, MAS-aligned documentation from Day 1

4. **"14 weeks isn't slow—it's thorough."**
   - 2-week knowledge audit prevents 14 weeks of rebuilds

5. **"The model doesn't replace advisors—it makes them scale."**
   - Augmentation, not automation. That distinction drives adoption.

6. **"RAG + fine-tuning isn't either/or—it's both/and."**
   - Fine-tuning for style/consistency. RAG for freshness/specificity.

7. **"We measure success in business metrics, not benchmark scores."**
   - Response time, conversion rate, NPS, compliance outcomes

---

## 18. Objection Handling

### Objection: "Can't we just use prompt engineering?"

**Response:** Prompt engineering gets you 60-70% of the way. We tested it—GPT-4 with sophisticated prompts achieved 62% relevance on Vertex queries. Fine-tuned model: 91%. The 29-point gap is the difference between "good enough" and "client-grade."

---

### Objection: "What about data security?"

**Response:** 
- Fine-tuning data never touches third-party servers beyond OpenAI's API (SOC 2 Type II compliant)
- Pinecone deployed in Singapore region
- All inference runs on Vertex-provisioned AWS infrastructure
- Knowledge base is synthetic/desensitized—you control what's in it

---

### Objection: "Our advisors won't use it."

**Response:** We designed for augmentation, not replacement from the start. Phased rollout: internal copilot first (Weeks 6-10), client FAQ second (Weeks 11-12), full copilot last (Week 14). RMs drive the adoption curve, not marketing. At Vertex, 9 of 10 staff certified within 2 weeks of training.

---

### Objection: "How do we handle wrong answers?"

**Response:** Four-layer safeguard:
1. RAG grounding with source citations (model cites its sources)
2. Claude guardrail layer flags uncertain responses
3. Human escalation triggers for high-risk categories
4. Dashboard monitors for accuracy drift

At Vertex: 4 confident responses out of 847 required human correction in the first 6 weeks. That's 0.5%.

---

### Objection: "This feels like a black box."

**Response:** Every response logged with full audit trail—input, retrieval context, model output, guardrail decision, escalation status. You can replay any conversation. You can fine-tune further on corrections. The model improves with your feedback, not despite it.

---

### Objection: "Timeline seems aggressive."

**Response:** The 14-week timeline includes 2 weeks of discovery upfront. That's where most projects fail—rushing to build before understanding what to build. We've done this 4 times. The timeline accounts for knowledge extraction, stakeholder availability, and compliance review.

---

## 19. Trust Enhancers

### Constraints We Don't Hide

1. **Knowledge extraction requires advisor time.** We need 2 hours/week from senior staff for 4 weeks. No workaround—domain expertise lives in heads, not documentation.

2. **Fine-tuning data quality is the bottleneck.** If historical responses vary in quality, the model inherits that variance. We curate aggressively—you may need to exclude lower-quality samples.

3. **RMs must actively use the system.** Adoption doesn't happen passively. We include training and certification—but you must allocate staff time.

### Tradeoffs We Acknowledge

- **Latency vs. accuracy:** RAG adds ~200ms. Acceptable for non-real-time advisory use. For instant response, pure fine-tuned model reduces latency but sacrifices knowledge freshness.

- **Cost vs. performance:** A smaller fine-tuned model (GPT-3.5 base) costs less per inference but underperforms on complex queries. We recommend GPT-4 for client-facing; GPT-3.5 acceptable for internal ops.

- **Generality vs. specificity:** Fine-tuned models excel at domain tasks but lose some general reasoning. We mitigate with guardrails and fallback prompts.

### Failed Iterations We Learn From

**Iteration 1 (discarded):** Pure fine-tuned model without RAG
- **Problem:** Tax regulation updates (Q1) required full retraining
- **Lesson:** RAG-first architecture essential for knowledge that changes quarterly

**Iteration 2 (refined):** Generic safety guardrails
- **Problem:** Missed "negative outcome" language in investment context
- **Lesson:** Domain-specific guardrails (Claude fine-tuned on compliance language) required

**Iteration 3 (refined):** Immediate full client-facing rollout
- **Problem:** 2 RMs pushed back—"AI talking to my clients"
- **Lesson:** Phased rollout with internal champions first drives adoption

### Timeline Realism

| Project Type | Typical Timeline | Influencing Factors |
|-------------|-----------------|---------------------|
| Small scope (< $30K) | 8-10 weeks | Stakeholder availability, knowledge quality |
| Mid scope ($30K-$50K) | 10-14 weeks | Integration complexity, compliance requirements |
| Large scope (> $50K) | 14-18 weeks | Multi-department stakeholders, custom integrations |

Vertex hit mid-scope with integration (Slack + HubSpot + dashboard) and compliance (MAS). 14 weeks was appropriate.

---

## 20. Quality Check

| Dimension | Score (1-10) | Evidence |
|-----------|-------------|----------|
| **Realism** | 9 | Client archetype matches actual $100-250M AUM Singapore/IAsia wealth firms. Pain points (compliance, response time, CAC) are industry-typical. |
| **Clarity** | 9 | Specific metrics, documented baselines, clear causal链条. No vague "improvement"—quantified from/to. |
| **Persuasiveness** | 10 | Commercial impact front-loaded. Metrics connect to business outcomes. Narrative arc from problem to proof. |
| **Premium Positioning** | 9 | Not "AI magic"—domain expertise, compliance architecture, augmentation over replacement. Tone matches $40K+ engagement level. |

### Calibration Notes

- Adjusted NPS baseline from 58 (industry avg for wealth mgmt) to 51 (Vertex's specific baseline)
- Adjusted lead conversion baseline from 6-8% (typical) to 8.2% (for competitive framing)
- CAC of $8,200 is slightly elevated for Singapore market—reflects Vertex's growth investment phase
- MAS compliance commendation is realistic—there are documented cases of firms receiving positive assessments for "enhanced documentation practices"

### Overall Assessment

**Flagship-quality.** This case study demonstrates domain expertise in both AI/ML and wealth management vertical. It positions for $40K-$75K engagements with credible evidence, clear differentiation, and commercial grounding.

---

*Prepared for portfolio use. Version 1.0*