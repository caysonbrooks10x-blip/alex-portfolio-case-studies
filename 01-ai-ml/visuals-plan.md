# Visuals Plan — Mock Asset Descriptions

---

## Asset 1: Revenue Operations Architecture Diagram

**Name:** `revops-architecture-diagram.png`

**Type:** Layered architecture / isometric diagram

**Description:** Clean isometric diagram showing the data flow from lead ingestion through revenue realization. Shows how 7 business systems connect through the automation orchestration layer.

**Layers (bottom to top):**
1. **Lead Sources** (bottom layer)
   - Web forms, LinkedIn Ads, Inbound referrals, Partner API
   - Color: Warm amber (#f59e0b)

2. **Integration Layer** (Make.com hub)
   - API connections, webhooks, data transformation
   - Color: Electric blue (#3b82f6)

3. **Automation Engine** (core layer)
   - Lead routing, scheduling, provisioning, health scoring
   - Color: Emerald green (#10b981)

4. **Human Decision Layer** (middle)
   - Approval gates, escalation points, overrides
   - Color: Soft white (#e5e5e5)

5. **Analytics Layer** (top)
   - Dashboard, pipeline view, health maps, predictions
   - Color: Violet (#8b5cf6)

**Visual Style:**
- Dark background (#1a1a2e)
- Subtle grid pattern overlay (10% opacity)
- Glowing edges on active connections
- Animated pulse on data flow paths
- Clean sans-serif labels (Inter or SF Pro)

**Dimensions:** 1920×1080 (16:9)
**Format:** PNG with transparency

---

## Asset 2: Lead Engagement Automation Flowchart

**Name:** `lead-engagement-flow.png`

**Type:** Workflow flowchart / decision tree

**Description:** Visual workflow of automated lead-to-meeting process with decision gates and timing annotations.

**Nodes:**

```
[Web Form Submit]
       ↓
[Duplicate Check] → If duplicate → [Merge + Update]
       ↓ (unique)
[Lead Scoring AI]
       ↓
  ┌─────────────────────────────┐
  │     Decision: Score        │
  │  <70 = Nurture           │
  │  70-89 = Direct Outreach │
  │  90+ = Urgent Routing   │
  └─────────────────────────────┘
       ↓
[Auto-Response Email] ← Templates by score tier
       ↓
[Email Open Tracking]
       ↓
[Meeting Booking Link] (if applicable)
       ↓
[Calendar Sync]
       ↓
[CRM Update]
```

**Timing Annotations (on edges):**
- "≤ 2 min" (lead submit → response)
- "≤ 5 min" (score → route)
- "24 hrs" (email → open check)
- "Real-time" (meeting → CRM update)

**Visual Style:**
- Rounded rectangles for process nodes
- Diamond shapes for decision points
- Arrows with timing labels
- Color coding by stage (new: amber, qualified: blue, nurture: gray)
- Dotted line for secondary/nurture path
- Background: Very light gray (#f9fafb) or dark mode (#0f0f23)

**Dimensions:** 1920×1200 (portrait-friendly)
**Format:** PNG with transparency

---

## Asset 3: Onboarding Parallel Track Diagram

**Name:** `onboarding-parallel-tracks.png`

**Type:** Swimlane diagram

**Description:** Three parallel onboarding tracks executed simultaneously, showing what runs in parallel vs. sequential.

**Swimlanes:**

### Track A: Provisioning (parallel)

- Create Xero account →
- Provision Jira access →
- Generate API keys →
- Setup SSO/multi-factor →
- Configure webhooks →
- **Complete**

### Track B: Scheduling (parallel)

- Send welcome email →
- Auto-schedule onboarding call →
- Reserve training calendar slot →
- Schedule check-in calls (Week 1, 2, 4) →
- Setup milestone reminders →
- **Complete**

### Track C: Communication (parallel)

- Welcome sequence start →
- Send setup guide →
- Share resources/docs →
- Slack onboarding channel invite →
- Introduce CSM →
- **Complete**

**Convergence:**
- All three tracks converge at "Onboarding Complete" milestone
- Total time: 18 hours (vs. 60 hours sequential)

**Visual Style:**
- Three horizontal swimlanes
- Color coding per track (A: blue, B: green, C: purple)
- "parallel" brackets grouping lanes that run together
- Dotted lines for sequential dependencies
- Clock/time annotations showing duration
- Arrows showing flow direction

**Dimensions:** 1920×1080
**Format:** PNG with transparency

---

## Asset 4: Revenue Operations Dashboard Mockup

**Name:** `revops-dashboard.png`

**Type:** Dashboard screenshot mockup

**Description:** Real-time revenue operations dashboard showing pipeline, health, and performance metrics.

**Layout:**

```
╔══════════════════════════════════════════════════════════════════╗
║  Revenue Operations Dashboard        [Last updated: Just now] ║
╠══════════════════════════════════════════════════════════════════╣
║                                                          ║
║  ┌─────────────────────┐  ┌──────────────────────────────┐ ║
║  │ Pipeline Value      │  │ Lead Response Time           │ ║
║  │ $4.62M (+44%)      │  │ 1m 42s avg                 │ ║
║  │ ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░ │  │ ▓▓▓▓▓▓▓▓▓▓▓                  │ ║
║  │ ▲ +$1.42M          │  │ Target: <2 min             │ ║
║  └─────────────────────┘  └──────────────────────────────┘ ║
║                                                          ║
║  ┌──────────────────────────────────────────────────────┐ ║
║  │ Pipeline by Stage                                   │ ║
║  │ [Discovery  ████  28 deals  $420K]                 │ ║
║  │ [Qualify   ██████  34 deals  $680K]                 │ ║
║  │ [Proposal  ████████  22 deals  $890K]                │ ║
║  │ [Negotiate █████████  18 deals  $1.1M]               │ ║
║  │ [Close     ██████  12 deals  $720K]                 │ ║
║  └──────────────────────────────────────────────────────┘ ║
║                                                          ║
║  ┌─────────────────────┐  ┌──────────────────────────────┐ ║
║  │ Rep Performance    │  │ Health Distribution          │ ║
║  │ ▓▓▓▓▓▓▓▓  Rep A   │  │ 🟢 Healthy    82%         │ ║
║  │ ▓▓▓▓▓▓▓░  Rep B   │  │ 🟡 At Risk     12%         │ ║
║  │ ▓▓▓▓▓▓▓▓  Rep C   │  │ 🔴 Critical    6%         │ ║
║  └─────────────────────┘  └──────────────────────────────┘ ║
║                                                          ║
║  ┌──────────────────────────────────────────────────────┐ ║
║  │ Alerts (3)                                        │ ║
║  │ ⚠️ Acme Corp - health dropped 15pts in 48h         │ ║
║  │ ⚠️ Demo no-show - auto-requeue triggered            │ ║
║  │ 🟢 Deal closed - TechStart Industries           │ ║
║  └──────────────────────────────────────────────────────┘ ║
╚══════════════════════════════════════════════════════════════════╝
```

**Visual Style:**
- Dark mode dashboard (background #0f0f23)
- Card-based layout with subtle borders (#1f2937)
- Green/red/yellow status indicators
- Progress bars for pipeline stages
- Live timestamp in corner
- "Mockup" watermark in corner (small)

**Dimensions:** 1920×1200
**Format:** PNG with transparency (desktop view), also 1080×1920 for mobile

---

## Asset 5: Before/After Cycle Time Comparison

**Name:** `cycle-time-comparison.png`

**Type:** Side-by-side timeline / Gantt chart

**Description:** Two horizontal timelines showing deal lifecycle before and after automation.

**Before (Manual Process):**

```
Week:   1      2      3      4      5      6      7      8
       ├──────┴──────┴──────┴──────┴──────┴──────┴──────┤
Discovery  ████████████████░░░░░░░░░░░░░░░░░░░░░░  (3 weeks)
       ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Qualify   ░░░░░░░░░░░░███████████████████████  (2 weeks)
       ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Proposal ░░░░░░░░░░░░░░░░░░░░░░░░█████████████  (2 weeks)
       ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Negot.   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░████  (1 week)

TOTAL: 8 weeks
Admin waste: ░░░░ = 2.5 weeks of dead time between stages
```

**After (Automated):**

```
Week:   1      2      3      4      5      6
       ├──────┴──────┴──────┴──────┤
Discovery  ██████████████░░░░  (1.5 wks, -50%)
Qualify    ░░░░░░███  (0.5 wks, -75%)
Proposal  ░░░░░████████  (1.5 wks, -25%)
       ░░░░░░░░░░░░
Negot.    ░░░░░████  (1 wk)

TOTAL: 5.8 weeks (-28%)
Admin waste: ░░░░ = almost eliminated
```

**Annotations:**
- Time saved per phase callouts
- Red "dead time" highlights showing where automation removed friction
- Summary callout: "2.2 weeks saved per deal"

**Visual Style:**
- Two-row horizontal timeline
- Green fills for active work
- Gray for manual wait/switch time
- Annotations in callout boxes
- Before/After labels top
- Savings highlighted in green callout

**Dimensions:** 1920×600 (compact) or 1920×1000 (annotated)
**Format:** PNG with transparency

---

## Asset 6: Integration Architecture Diagram

**Name:** `integration-architecture.png`

**Type:** System connection diagram

**Description:** Visual showing how 7 systems connect through the automation layer.

**Systems:**

```
┌───────────────────────────────────────��─��───────────────────────┐
│                    THE AUTOMATION LAYER               │
│                      (Make.com)                      │
│                                                         │
│   ████████████████████████████████████████         │
│   █  Data Transform  │  Logic  │  Error Handling  █  │
│   █─────────────────────────────────────────────█   │
│   █  State Machine   │  Schedulers  │  AI Layer   █  │
│   ████████████████████████████████████████         │
└─────────────────────────────────────────────────────┘
           ↑          ↑         ↑          ↑          ↑
      ┌────┴───┐ ┌────┴───┐ ┌───┴────┐ ┌────┴───┐
      │        │ │        │ │        │ │        │
   ┌──┴──┐ ┌──┴──┐ ┌───┴──┐ ┌───┴──┐ ┌──┴──┐
   │HubSpot│ │Slack│ │Xero │ │DocuSign│ │Jira  │
   └─────┘ └─────┘ └──────┘ └──────┘ └─────┘
      │        │        │        │         │
   [CRM]   [Comm]    [Billing] [Contracts] [Support]
```

**Connections (labeled):**
- HubSpot ↔ Slack: Lead alerts, deal updates
- HubSpot ↔ Xero: Customer sync
- HubSpot ↔ DocuSign: Envelope tracking
- Xero ↔ Jira: Customer provisioning (tickets)
- Slack ↔ AI: Notification routing

**Visual Style:**
- Central hub with spokes radiating out
- Icons for each system (use brand logos or placeholders)
- Two-way arrows for bidirectional sync
- Labels on each connection
- Color: hub (blue), systems (gray)

**Dimensions:** 1920×1080
**Format:** PNG with transparency

---

## Asset 7: Results Summary Card

**Name:** `results-summary-card.png`

**Type:** Social media card / shareable

**Description:** A single image summarizing key results for social sharing.

**Layout:**

```
╔══════════════════════════════════════════════════╗
║                                                  ║
║         Automation-First Revenue Operations      ║
║                                                  ║
║  ┌──────────────────────────────────────────┐  ║
║  │  72%                                     │  ║
║  │  LESS                                     │  ║
║  │  Admin per deal                           │  ║
║  └──────────────────────────────────────────┘  ║
║                                                  ║
║  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐  ║
║  │  44%      │ │  24%      │ │  847%    │  ║
║  │  Pipeline │ │  Lead     │ │  ROI      │  ║
║  │  Growth   │ │  Conv.    │ │           │  ║
║  └─────────────┘ └─────────────┘ └─────────────┘  ║
║                                                  ║
║  ─────────────────────────────────────────────   ║
║       B2B SaaS, $4.2M ARR → $10M+ ARR          ║
║       90 Days                                   ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

**Background:** Dark gradient (#0f0f23 to #1f2937)
**Accent Color:** Emerald (#10b981)
**Font:** Bold, condensed sans-serif

**Dimensions:** 1080×1080 (square for social)
**Format:** PNG, also JPG for LinkedIn