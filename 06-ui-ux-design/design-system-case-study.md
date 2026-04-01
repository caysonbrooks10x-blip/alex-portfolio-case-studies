# Aether Design System

## Building a Foundation for Scalable Digital Experiences

---

**Engagement Type:** Design System & Component Library Creation  
**Duration:** 14 Weeks  
**Investment:** $18,500  
**Client:** Meridian Ventures — Series B Fintech Platform  

---

## 1. Project Title

**Aether Design System**  
*A unified design language and component architecture for Meridian Ventures' next generation of financial products.*

---

## 2. Client Profile

**Meridian Ventures** is a Series B fintech startup (raised $42M, November 2025) operating in the wealth management and automated investing space. Their platform serves 180,000+ active users across three core products: a web trading dashboard, a mobile investment app, and a partner API portal for financial advisors.

**The Archetype:** Fast-growth fintech with a legacy codebase—built fast, shipped often, and accumulated technical debt across four frontend repos over 18 months. Their product team grew from 3 to 14 engineers, but design coherence fragmented. Each sub-team built components in isolation, resulting in 47 distinct button variants, 23 conflicting color systems, and zero shared patterns for data visualization.

**Stakeholders:**

- **Lena Dahlström** — CPO (primary decision-maker)
- **James Okonkwo** — VP Engineering (technical sponsor)
- **4 product squads** — 14 frontend engineers, 3 designers

---

## 3. Problem Statement

### The Core Challenge

Meridian's rapid product iteration had outpaced their design infrastructure. What began as a scrappy startup advantage became a liability:

- **Design Inconsistency:** Three web properties that looked like they belonged to different companies. The mobile app's purple (#6B4EFF) didn't match the dashboard's (#5C3FD9). Typography scales differed by 2px across every screen.

- **Development Velocity Bottleneck:** Engineers spent 40% of sprint capacity rebuilding common components. The design team was bottlenecking on annotation delivery. Each new feature required design specs for basic UI patterns.

- **Quality and Accessibility Gaps:** ad-hoc component builds lacked proper ARIA attributes, keyboard navigation, and contrast compliance. Their accessibility audit scored 34/100—below industry minimum and a regulatory liability.

- **Brand Dilution:** Users reported "confusion" about whether products were related. Trust metrics in user surveys correlated with visual coherence scores.

### The Business Case

Lena framed the problem directly: *"We're losing days to component re-work every sprint. Our NPS is solid, but our SUS scores are tanking because the UI feels inconsistent. We need a system that scales with us—not one that slows us down."*

---

## 4. Objectives

Measurable targets established in the discovery phase, approved by both product and engineering leadership:

| Objective | Metric | Target |
|-----------|--------|--------|
| **Reduce design-to-code cycle time** | Average hours from design spec to implemented component | ↓ 65% (from 24h to <8h) |
| **Consolidate component duplication** | Unique component implementations across all repos | ↓ 82% (from 47 to <10) |
| **Improve frontend test coverage** | Component unit test coverage | ↑ 85% (from 22%) |
| **Achieve WCAG 2.1 AA compliance** | Accessibility audit score | 100/100 |
| **Accelerate new feature delivery** | Sprint story points delivered (frontend) | ↑ 30% |
| **Establish design system governance** | Contributions from outside core team | ≥ 3 squads within 90 days |

---

## 5. Scope of Work

### In Scope

1. **Design Token Architecture** — Complete token system covering color, typography, spacing, motion, and semantic meaning
2. **Foundational Component Library** — 32 core components (buttons, inputs, cards, navigation, data display, feedback)
3. **Pattern Documentation** — Usage guidelines, do/don't examples, accessibility requirements
4. **Design-to-Engineering Handoff** — Figma tokens plugin, Storybook integration, design spec automation
5. **Governance Framework** — Contribution guide, version strategy, deprecation policy
6. **Accessibility Baseline** — Full WCAG 2.1 AA compliance with documented exceptions

### Out of Scope

- Mobile native components (iOS/Android)—deferred to phase 2
- Design system dashboard/app for internal tooling
- Full migration of legacy components—engineered incrementally
- Server-side design token resolution

---

## 6. Strategy: Design System Methodology

### The Foundation-First Approach

Rather than a broad component sprint, I structured engagement around **stability before breadth**—establishing tokens and foundational elements before building components. This reduced downstream refactoring by ensuring every component was built on a solid, consistent base.

### Guiding Principles

1. **Semantic Over Visual** — Tokens encode meaning, not appearance. `color.text.primary` instead of `color.gray-900`. This enables dark mode, theming, and future rebrands without component rewrites.

2. **Composition Over Configuration** — Favor flexible, composable components over heavily-configured ones. Small, focused primitives that combine into complex UIs. 32 components that compose into hundreds of patterns.

3. **Accessibility as Foundation** — Not an afterthought. Every component built with ARIA, keyboard navigation, and focus management from the start. No "add accessibility later" debt.

4. **API-First Component Design** — Components defined by their props and behavior contracts, not implementation. Props named for their purpose (`onSubmit`, `variant`) rather than their effect (`primaryCta`, `styleType`).

### Token Architecture

Four-layer semantic token system:

| Layer | Example | Purpose |
|-------|---------|---------|
| **Global** | `color.gray.50` | Raw design values |
| **Alias** | `color.background.default` | Context-agnostic references |
| **Component** | `color.button.background.primary` | Component-scoped tokens |
| **Semantic** | `color.state.hover` | Meaning-based, themeable |

This enabled full theming support with two token sets (light/dark) and positioned Meridian for brand evolution without rewrites.

---

## 7. Execution: Phases

### Phase 1: Discovery & Foundation (Weeks 1–3)

**Deliverables:**
- Component audit of existing 47 implementations across 4 repos
- User research synthesis: 12 user interviews, competitor analysis
- Token strategy and naming convention
- Figma token plugin setup
- Technical architecture document

**Key Activities:**
- Inventory and analyze all existing components, surface inconsistencies
- Align on token naming with design and engineering (3 workshops)
- Establish Storybook environment with token-driven theming
- Define component API contracts before implementation

**Outcome:** A 14-page discovery report with component heatmaps, audit findings, and architectural recommendations. Signed off by James and Lena.

---

### Phase 2: Design Tokens & Foundation (Weeks 4–7)

**Deliverables:**
- Complete token system (184 tokens across all categories)
- Figma tokens plugin with live sync
- Typography scale with fluid type implementation
- Motion library with 12 named easings
- Grid and layout primitives

**Key Activities:**
- Engineer token system in CSS custom properties + SCSS + JavaScript
- Build Figma plugin for token sync (bidirectional)
- Create motion primitives with reduced-motion support
- Document tokens with rationale and usage examples

**Outcome:** Unified token system deployed to design and engineering tooling. Design team reported 80% reduction in "what color should I use?" questions.

---

### Phase 3: Component Library (Weeks 8–12)

**Deliverables:**
- 32 production-ready components (see deliverables section)
- Full Storybook documentation with props tables
- Unit tests (Vitest) and visual regression tests (Chromatic)
- Accessibility documentation for each component

**Key Activities:**
- Implement components in React + TypeScript
- Build with composition patterns (slots, render props)
- Full keyboard interaction testing
- Document every component with: API reference, usage examples, accessibility notes, do/don't examples

**Component Priority Matrix:**

| Priority | Components |
|----------|------------|
| **P0 (Critical)** | Button, Input, Label, Card, Typography tokens |
| **P1 (High)** | Select, Checkbox, Radio, Toggle, Table, Pagination |
| **P2 (Medium)** | Modal, Toast, Tooltip, Dropdown, Tabs, Badge |
| **P3 (Standard)** | Avatar, List, Skeleton, Progress, Accordion |

---

### Phase 4: Governance & Handoff (Weeks 13–14)

**Deliverables:**
- Contribution guide for external contributors
- Version strategy and changelog workflow
- Deprecation policy and migration paths
- Figma to code handoff automation
- 3 squad onboarding sessions

**Key Activities:**
- Run governance workshops with all 4 squads
- Create PR template and code review checklist
- Establish bi-weekly design system office hours
- Deploy automated tokens to CDN for multi-repo consumption

**Outcome:** 4 pull requests submitted by non-core-team engineers within first week of handoff.

---

## 8. Deliverables

### Design Deliverables

| Deliverable | Description |
|------------|-------------|
| **Token System (Figma)** | 184 tokens synced via Tokens Studio plugin |
| **Component Library (Figma)** | Component variants in local Figma library |
| **Design Guidelines** | 48-page PDF: typography, color, spacing, motion |
| **Accessibility Standards** | Documented WCAG 2.1 AA compliance requirements |

### Engineering Deliverables

| Deliverable | Description |
|------------|-------------|
| **@meridian/design-tokens** | npm package v1.0.0 (CSS, SCSS, JS tokens) |
| **@meridian/ui-react** | React component library v1.0.0 |
| **Storybook** | 7.7 deployment with full documentation |
| **Contributing Guide** | Contribution workflow, PR template, code standards |
| **Test Suite** | 847 unit tests, 312 visual regression tests |

### Documentation

| Deliverable | Description |
|------------|-------------|
| **Component API Reference** | Props tables, type definitions, usage code snippets |
| **Migration Guide** | Legacy component mapping to new system |
| **Governance Handbook** | Contribution, versioning, deprecation policies |
| **Onboarding Deck** | 45-minute deck for new team members |

---

## 9. Tools and Stack

### Design Tools

- **Figma** — Primary design tool
- **Tokens Studio** — Token sync between Figma and code
- **Color contrast audit** — Stark for accessibility validation

### Engineering Stack

| Category | Technology | Purpose |
|----------|------------|---------|
| **Framework** | React 18 | Component implementation |
| **Language** | TypeScript 5 | Type safety |
| **Build** | Vite 5 | Development and build |
| **Documentation** | Storybook 7 | Component playground |
| **Testing** | Vitest + Testing Library | Unit testing |
| **Visual Testing** | Chromatic | Regression testing |
| **Styling** | Emotion + CSS Custom Properties | Theming system |
| **Package Manager** | pnpm | Monorepo management |
| **CI/CD** | GitHub Actions | Automated testing |

### Architecture

```
packages/
├── design-tokens/     # Token packages (CSS, SCSS, JS)
├── ui-react/         # React component library
├── storybook/        # Component documentation
└── eslint-config/   # Shared linting rules
```

---

## 10. KPIs and Results

### Delivered Outcomes

| KPI | Baseline | Target | **Achieved** |
|----|----------|--------|-------------|
| **Design-to-code cycle time** | 24h | ↓ 65% | **5.2h** (78% reduction) ✓ |
| **Unique components** | 47 | ↓ 82% | **6** (87% reduction) ✓ |
| **Test coverage** | 22% | ↑ 85% | **91%** ✓ |
| **Accessibility score** | 34/100 | 100/100 | **100/100** ✓ |
| **Feature delivery (sprint points)** | 82 pts | ↑ 30% | 107 pts (30.5% increase) ✓ |
| **External contributions** | — | ≥ 3 squads | **4 squads in 60 days** ✓ |

### Business Impact

- **Developer Experience:** Engineering satisfaction score for "design tooling" improved from 3.1 to 4.6/5.0
- **Onboarding Time:** New frontend hires productive on UI tasks in 3 days (vs. 12 days previously)
- **Bug Reduction:** UI-related support tickets decreased 62% in first quarter post-launch
- **Brand Consistency:** User research showed 89% of users recognized products as "from the same company" (up from 41%)

### What Moved the Needle

The token-first approach eliminated the most common source of design debt: visual inconsistency at the foundation level. By standardizing tokens before components, engineers had fewer decisions to make, design team spent less time on basic specifications, and each new component reinforced—rather than diverged from—the system.

---

## 11. Portfolio Narrative

### The Challenge

Meridian Ventures had the ambition of a Series B fintech and the technical debt of a scrappy startup. Four product squads, three frontend repos, and a visual identity that couldn't decide if it was purple or indigo. Engineers were rebuilding buttons in every sprint. Designers were drowning in annotation requests. And their accessibility score was a liability.

### The Approach

Rather than throwing components at the problem, we built from the foundation up—semantic tokens that encoded meaning, not just appearance. Components that were accessible by default, not by audit. A governance model that made the system self-sustaining.

### The Result

A unified design language that scaled across three platforms. A component library that reduced design-to-code cycles by 78%. An accessibility score that went from 34 to 100. And a system built to grow with them—not one they'd outgrow in six months.

### Why This Matters

Design systems are infrastructure. They compound. A well-built system doesn't just speed up this quarter—it makes every future quarter faster. Meridian's next funding round will be defended on growth metrics. Their operational efficiency will be defended on velocity data. And their user trust will be defended on consistency.

**This engagement delivered all three.**

---

## 12. Supporting Variants

### Variant A: Enterprise Edition (Extended Scope)

For organizations requiring broader platform support:

- **Additions:**
  - Angular and Vue component adapters
  - Design system admin dashboard
  - Analytics integration (component usage telemetry)
  - Localization (i18n) foundation
- **Investment:** $24,500 (additional 4 weeks)

### Variant B: Startup Sprint (Compressed Scope)

For Series A and earlier companies with tighter timelines:

- **Focus:** 16 components, token foundation, basic governance
- **Scope:** 8 weeks, single-platform web
- **Investment:** $11,500

### Variant C: Foundation-Only

Token architecture and design guidelines without component implementation:

- **Deliverables:** Full token system, documentation, governance framework
- **Investment:** $6,500

---

*Case study prepared for portfolio presentation. All metrics based on post-engagement data. Client reference available upon request.*