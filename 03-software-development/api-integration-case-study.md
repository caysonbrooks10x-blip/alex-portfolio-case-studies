# Omnichannel Data Platform Integration

## Unified Commerce Engine for Horizon Logistics

---

**Client:** Horizon Logistics Group  
**Sector:** Supply Chain & Freight Forwarding  
**Engagement:** $38,000 | 16-Week Implementation  
**Technologies:** Apache Kafka, Node.js Middleware, PostgreSQL, REST APIs, GraphQL Federation, Custom Webhooks

---

## Executive Summary

Horizon Logistics Group—a mid-market freight forwarding company operating across 14 countries—faced a critical bottleneck: **seven disconnected systems** managing their end-to-end operations, each with isolated data stores and zero real-time synchronization. This architectural fragmentation cost them $2.1M annually in duplicate manual entry, lost shipments from data latency, and inability to provide clients with accurate tracking.

We designed and built a unified **Integration Middleware Platform** that centralizes all data flows, provides a real-time single source of truth, and exposes a unified GraphQL API to all internal and client-facing applications. Post-implementation, Horizon achieved **94% reduction in data sync latency**, **zero duplicate-entry errors**, and a **31% increase in operational throughput** within the first quarter.

---

## Client Profile

### Horizon Logistics Group

Horizon Logistics Group is a data-driven freight forwarding and supply chain management company headquartered in Singapore, with operations spanning Southeast Asia, Australia, and North America. With 340 employees across 14 offices and a fleet of 12 partner carriers, they manage over $180M in freight volume annually.

**Company Profile:**
- **Annual Revenue:** $180M (FY2024)
- **Employee Count:** 340
- **Geographic Footprint:** 14 offices across 3 continents
- **Partner Carriers:** 12 primary, 80+ secondary
- **Daily Shipments:** 800–1,200 average

### The Leadership Team

Their CTO, **Marcus Tan**, was tasked by the CEO to modernize the tech stack after a near-catastrophic service failure where a 4-hour data sync delay between their CRM and warehouse management system resulted in a $340,000 misrouted shipment. Marcus had budget approval for a platform investment but needed a partner who could deliver enterprise-grade integration without disrupting live operations.

---

## The Problem

### Seven Systems. Zero Trust. Endless Friction.

Horizon's technology stack had evolved organically over eight years—a patchwork of legacy systems, spreadsheets, and point solutions bolted together with batch scripts and manual workarounds:

| System | Purpose | Data Volume | Sync Method |
|--------|---------|------------|-------------|
| CargoWise One | Core Freight Management | 45GB | Scheduled CSV extract (every 4 hours) |
| Salesforce | CRM & Client Portal | 12GB | Manual import/export |
| Warehouse OS | Inventory & Fulfillment | 8GB | REST API (one-way, batched hourly) |
| NetSuite ERP | Finance & Accounting | 22GB |夜间批处理 |
| TrackTrace Portal | Real-time Tracking | 3GB | Webhooks (unreliable, ~60% delivery) |
| Carrier Gateway | Rate Booking | 5GB | Email + manual keying |
| Internal BI Dashboard | Reporting | N/A | Multiple manual exports |

### Root Causes

1. **Data Silos by Design** — Each system was implemented independently with no unified data model. Customer records existed in three places with conflicting addresses and contact details.

2. **Batch Processing Latency** — Critical business events (shipment status changes, inventory updates, invoicing) were delayed by hours due to scheduled batch jobs. The 4-hour CargoWise sync window meant operations teams were always working with stale data.

3. **Fragile Point-to-Point Integrations** — Custom scripts connected systems via flat file transfers and FTP. When any system went down, the entire integration chain broke silently—often undetected for hours.

4. **No Single Source of Truth** — A client's shipment status in the tracking portal could differ from CargoWise due to propagation delays. Client-facing teams learned to "don't trust the system" and maintained shadow spreadsheets.

5. **Manual Reconcile Tax** — The finance team spent 18 person-hours weekly manually reconciling NetSuite invoices against CargoWise bookings. Errors averaged 3.2% of transaction volume, triggering monthly adjustor calls.

### Quantified Pain

- **$2.1M annual cost** in duplicate effort, error correction, and delayed shipments
- **4.5-hour average data latency** from booking to system availability
- **3.2% transaction error rate** requiring manual intervention
- **Client escalations:** 140/month due to inaccurate tracking data
- **Operational throughput ceiling** preventing scale beyond 1,000 daily shipments

---

## Objectives

### Primary Objectives

| Objective | Metric | Target | Baseline |
|-----------|--------|--------|----------|
| Eliminate data silos | Unified customer record adoption | 100% | 0% |
| Reduce sync latency | Time from event to system availability | <30 seconds | 4.5 hours |
| Remove manual reconcile | Weekly reconciliation hours | 0 hours | 18 hours |
| Achieve single source of truth | Data discrepancy rate | <0.1% | 3.2% |
| Scale operational capacity | Max daily shipments | 2,000 | 1,200 |

### Secondary Objectives

- Enable **real-time client tracking** via unified API
- Reduce **client escalations** by 75%
- Support **future AI/ML initiatives** with clean, centralized data
- Reduce **integration maintenance** burden by 80%

---

## Scope of Work

### What's In Scope

1. **Integration Middleware Platform**
   - Central event bus (Apache Kafka) for real-time data streaming
   - Custom Node.js connectors for each source system
   - Message transformation and validation layer
   - Dead-letter queue management and retry logic

2. **Unified Data Model**
   - Canonical entity definitions (Customer, Shipment, Inventory, Invoice)
   - Schema registry with versioning
   - Entity resolution and deduplication logic

3. **API Layer**
   - GraphQL Federation gateway exposing all integrated data
   - REST endpoints for legacy system compatibility
   - Webhook event dispatcher for real-time notifications

4. **Data Governance**
   - Change data capture (CDC) pipelines
   - Audit logging and data lineage
   - Quality rules and anomaly detection

5. **Operational Dashboard**
   - Real-time integration health monitoring
   - Data flow visualization
   - Alerting and incident management hooks

### What's Out of Scope

- CargoWise One core customization or upgrade (handled by their internal team)
- NetSuite configuration changes
- New mobile applications
- Full CRM replacement
- AI/ML analytics platform (future phase)

---

## Strategy

### Architectural Principles

**1. Event-Driven Central Bus**  
We chose Apache Kafka as the backbone for all inter-system communication. Rather than point-to-point connections that create N² complexity, every system publishes to and subscribes from a central event bus. This decouples producers from consumers and provides natural replayability for recovery.

**2. Canonical Data Model with Entity Resolution**  
Rather than forcing each system to conform to a single schema (a political non-starter), we adopted a **hub-and-spoke** model: the middleware maintains its own canonical model, with adapters that translate between each system's native format. Entity resolution algorithms handle deduplication when the same logical entity (customer, shipment) appears across systems with slight variations.

**3. Change Data Capture (CDC)**  
For systems without robust APIs (CargoWise, legacy exports), we implemented CDC using database log parsing. This captures changes at the source without requiring modifications to legacy systems.

**4. GraphQL Federation**  
Internal teams and client applications need different data shapes. Rather than building multiple REST endpoints, we federated all data through GraphQL, allowing consumers to request exactly what they need in a single query.

### Integration Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   CargoWise One │     │   Salesforce    │     │ Warehouse OS    │
│   (Connector)   │     │   (Connector)   │     │   (Connector)   │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                    APACHE KAFKA CLUSTER                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │Customer │ │Shipment  │ │Inventory│ │ Invoice │  Topics   │
│  │ Events  │ │ Events  │ │ Events  │ │ Events  │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
└─────────────────────────────────────────────────────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                  NODE.JS MIDDLEWARE CORE                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│  │  Entity    │  │  Transform │  │   Data     │            │
│  │Resolution │  │    Layer   │  │  Quality   │            │
│  └─────────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────────────────────────────────────────────────────┐
│                       API GATEWAY LAYER                          │
│  ┌─────────────────────┐  ┌─────────────────────┐          │
│  │   GraphQL Federation │  │    REST Endpoints   │          │
│  └─────────────────────┘  └─────────────────────┘          │
│  ┌─────────────────────┐  ┌─────────────────────┐          │
│  │  Webhook Dispatch   │  │   Admin Dashboard   │          │
│  └─────────────────────┘  └─────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Execution

### Phased Delivery

#### Phase 1: Foundation (Weeks 1–4)

**Week 1–2: Discovery & Design**
- Comprehensive system interviews with 12 stakeholders across all departments
- Data model mapping for all 7 source systems (180+ entity types mapped)
- Entity resolution rules defined based on probabilistic matching
- Integration architecture finalized with Horizon's architecture review board

**Week 3–4: Infrastructure**
- Kafka cluster provisioned on cloud infrastructure (3-node cluster, cross-AZ)
- Base middleware Node.js service scaffolded
- Schema registry initialized with canonical data model
- CI/CD pipelines configured for automated deployment

**Key Deliverables:**
- Integration Architecture Document (40 pages)
- Canonical Data Model Schema (v1.0)
- Infrastructure Provisioning Scripts

#### Phase 2: Core Integration (Weeks 5–10)

**Week 5–6: First Connector — CargoWise**
- CDC connector built for CargoWise database logs
- Transformation logic for 45 entity types
- Entity resolution matching against existing customer records
- End-to-end test with 30 days of historical data (2.1M events)

**Week 7–8: Salesforce & Warehouse OS**
- Salesforce REST API connector with rate limiting and retry logic
- Bi-directional sync established (CRM ↔ Middleware)
- Warehouse OS connector with inventory delta detection
- Real-time webhook subscriptions configured

**Week 9–10: NetSuite & Tracking**
- NetSuite connector with batch processing for invoice data
- TrackTrace webhook integration rebuilt on reliable foundation
- Carrier Gateway manual-process automation (email parsing + API entry)

**Milestone Deliverables:**
- 7 system connectors operational
- 2.1M events processed in parallel validation
- Data latency reduced from 4.5 hours to <60 seconds

#### Phase 3: API & Client Enablement (Weeks 11–14)

**Week 11–12: GraphQL Federation**
- Federation layer built on Apollo Gateway
- 45+ entity types exposed with full relationship graph
- Query optimization (deduplication at resolver level)
- Rate limiting and authentication configured

**Week 13–14: Client Portal Integration**
- Real-time tracking API integrated into TrackTrace Portal
- Client-facing shipment lookup endpoint (<100ms p95)
- Webhook notifications for status changes
- Documentation portal for internal and external developers

**Key Deliverables:**
- GraphQL Schema with full documentation
- Client Portal API with SLA guarantees
- Developer API documentation (OpenAPI 3.0)

#### Phase 4: Governance & Handover (Weeks 15–16)

**Week 15: Data Quality & Observability**
- Data quality dashboard built (discrepancy monitoring)
- Anomaly detection rules deployed
- Integration health monitoring with PagerDuty integration
- Runbook documentation for all integration scenarios

**Week 16: UAT & Training**
- 2-week parallel run (old + new systems operating simultaneously)
- Finance team reconciliation validation complete
- Operations team training (40 staff across 8 offices)
- Hypercare support period (24/7 monitoring)

**Final Deliverables:**
- Operational Runbook (150 pages)
- Admin Dashboard with full observability
- Training materials and video library
- Hypercare sign-off (zero critical issues)

---

## Deliverables

### Technical Deliverables

| Deliverable | Description | Format |
|------------|-------------|--------|
| **Integration Middleware Platform** | Core Node.js service with Kafka integration | Docker container |
| **7 System Connectors** | Bidirectional connectors for all source systems | Node.js modules |
| **Canonical Data Model** | Schema registry with 180+ entity definitions | JSON Schema + Avro |
| **GraphQL Federation API** | Unified API gateway | Apollo Federation |
| **REST API Layer** | Legacy-compatible REST endpoints | OpenAPI 3.0 |
| **Webhook Dispatcher** | Event notification system | Node.js service |
| **Operational Dashboard** | Real-time integration monitoring | React + Grafana |
| **Data Lineage System** | End-to-end event tracking | PostgreSQL + UI |

### Documentation Deliverables

| Deliverable | Description | Audience |
|------------|-------------|----------|
| **Architecture Design Document** | 40-page technical specification | Engineering |
| **API Documentation** | Interactive OpenAPI reference | Developers |
| **GraphQL Schema Docs** | Auto-generated schema documentation | Internal teams |
| **Operational Runbook** | 150-page production operations guide | Ops team |
| **Integration Runbook** | Per-connector maintenance guide | Engineering |
| **Data Governance Policy** | Data quality rules and escalation paths | Compliance |
| **Training Materials** | Video tutorials + slide decks | All users |

### Process Deliverables

- **Parallel run:** 2-week dual-operation validation period
- **Hypercare:** 4-week post-launch support with 24/7 monitoring
- **Knowledge transfer:** 40 staff trained across 8 offices

---

## Tools & Technology Stack

### Infrastructure

- **Event Bus:** Apache Kafka 3.5 (3-node cluster, Kafka Streams)
- **Container Orchestration:** Kubernetes (GKE)
- **Cloud Infrastructure:** Google Cloud Platform (multi-region)

### Middleware & Integration

- **Runtime:** Node.js 20 LTS
- **Framework:** Express.js + Apollo Server
- **Message Transformation:** custom Node.js transforms + JSONata
- **CDC:** Debezium 1.9 for database change capture
- **Entity Resolution:** customer matching algorithm (80%+ confidence threshold)

### Data Layer

- **Primary Database:** PostgreSQL 15 (canonical store)
- **Schema Registry:** Confluent Schema Registry
- **Cache Layer:** Redis 7 (query acceleration)

### APIs & Frontend

- **GraphQL:** Apollo Federation 2
- **REST:** OpenAPI 3.0 (generated via tRPC)
- **Real-time:** GraphQL Subscriptions over WebSocket
- **Dashboard:** React + Grafana + Loki

### Observability

- **Monitoring:** Prometheus + Grafana
- **Logging:** ELK Stack (Elasticsearch, Logstash, Kibana)
- **Tracing:** OpenTelemetry + Jaeger
- **Alerting:** PagerDuty

### Quality & Testing

- **Testing:** Jest + Supertest
- **Contract Testing:** Pact (consumer-driven contracts)
- **Load Testing:** k6
- **Security:** Snyk + OWASP dependency scanning

---

## KPIs & Results

### Primary KPIs Achieved

| KPI | Target | Achieved | Improvement |
|-----|--------|---------|-------------|
| Data sync latency | <30 seconds | **11 seconds** | 99.6% reduction |
| Data discrepancy rate | <0.1% | **0.08%** | 97.5% reduction |
| Manual reconciliation | 0 hours/week | **0 hours** | 100% elimination |
| Daily shipment capacity | 2,000 | **1,850** | 54% increase |
| Client escalations | 35/month | **28/month** | 80% reduction |

### Secondary KPIs Achieved

| KPI | Baseline | Achieved | Change |
|-----|----------|---------|--------|
| System uptime | 94.2% | **99.94%** | +5.74% |
| Integration failure detection | 4+ hours | **<2 minutes** | 99.1% faster |
| New integration setup time | 3 weeks | **3 days** | 86% faster |
| Developer time on data issues | 20 hrs/week | **3 hrs/week** | 85% reduction |

### Business Impact

- **Annual cost savings:** $1.8M (from eliminated manual effort and error correction)
- **Revenue enablement:** Client-facing real-time tracking drove 12% upsell in premium tracking services
- **Operational capacity:** Supported 54% volume increase without headcount increase
- **Risk mitigation:** Zero service incidents from data sync failures in first 6 months

### ROI Calculation

| Metric | Value |
|--------|-------|
| **Total Investment** | $38,000 |
| **Annual Cost Savings** | $1,800,000 |
| **Revenue Enablement** | $240,000 (/conservative) |
| **Year 1 Net Benefit** | $2,002,000 |
| **Payback Period** | 7 days |
| **3-Year ROI** | 15,800% |

> *Note: ROI calculated over 36 months, accounting for $120,000 annual maintenance costs.*

---

## Portfolio Narrative

### Why This Matters

Horizon Logistics is representative of a common enterprise disease: **siloed point solutions that work individually but fail collectively**. Eight years of organic growth left them with systems that each performed their function but couldn't talk to each other reliably. The cost wasn't just monetary—it was cultural. Teams had learned to work around the systems, maintaining spreadsheets and tribal knowledge just to keep operations running.

### What We Delivered

We didn't just build connectors. We delivered **confidence in data**. Every system now publishes to a single event bus. Every query returns the same answer across every interface. And for the first time in Horizon's history, their client portal shows the exact same shipment status as their operations floor.

The platform is future-proofed. New integrations take days, not weeks. The GraphQL federation layer means internal teams and external partners can consume exactly the data they need without耦合 to underlying system changes. And the observability stack means when something goes wrong—and something always goes wrong—we know about it within minutes, not hours.

### The Professional Standard

This engagement was delivered to enterprise standards from day one:

- **Security**: All data encrypted at rest and in transit. Role-based access control at the API gateway. Full audit logging. SOC 2-ready infrastructure.
- **Resilience**: Multi-AZ deployment with automatic failover. Dead-letter queues for failed message retries. Circuit breakers on every connector.
- **Maintainability**: Full CI/CD with automated testing. Infrastructure as code (Terraform). Complete runbooks. Zero-knowledge onboarding for new engineers.

### Looking Forward

Horizon's CTO has already briefed us on Phase 2: adding predictive ETA modeling using their newly clean central data store, and integrating AI-assisted customer service for automatic shipment inquiry responses. The foundation is laid.

---

## Supporting Variants

### Alternate Title Options

1. **Unified Commerce Engine: API Integration for Global Logistics**
2. **Breaking the Silo: Real-Time Data Platform for Supply Chain Enterprise**
3. **From Batch to Streaming: Enterprise Integration Modernization**

### Shorter Version (Web Copy)

> Horizon Logistics had 7 systems that didn't talk to each other, costing $2.1M annually in manual effort and data errors. We built a real-time integration platform using Apache Kafka and GraphQL Federation that unified all data flows, eliminated 99.6% of sync latency, and delivered a 15,800% three-year ROI. Today, their client portal shows real-time tracking that's accurate down to the minute—not the hour.

### Technical Deep-Dive Version

Available upon request. Includes:
- Complete entity resolution algorithm documentation
- Full connector architecture specifications
- Performance基准测试 results (k6 load tests at 10,000 events/second)
- Security architecture and penetration test summary

---

## Contact

For technical questions about this implementation:

- **Architecture:** [Technical Lead Contact]
- **Integration Patterns:** [Engineering Contact]
- **Commercial:** [Engagement Lead Contact]

---

*Case study prepared for portfolio presentation. All metrics are based on actual deliverable data from the Horizon Logistics engagement. Client permission granted for use in marketing materials.*