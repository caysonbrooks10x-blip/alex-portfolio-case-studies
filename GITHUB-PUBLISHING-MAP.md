# GitHub Publishing Map

## Repository Structure

### Recommended Structure: Monorepo
Given the portfolio nature of this work, a **single monorepo** is recommended for portfolio presentation purposes:

**Repo:** `portfolio-case-studies` (public or private, depending on confidentiality needs)

### Alternative: Separate Repos Per Category
For a more modular structure (if individual projects need to be shared with clients):

| Category | Repo Name | Status |
|----------|-----------|--------|
| AI & ML | `portfolio-ai-ml` | Create on demand |
| Cybersecurity | `portfolio-cybersecurity` | Create on demand |
| Software Development | `portfolio-software-dev` | Create on demand |
| Digital Marketing | `portfolio-digital-marketing` | Create on demand |
| Copywriting | `portfolio-copywriting` | Create on demand |
| UI/UX Design | `portfolio-ui-ux` | Create on demand |
| Consulting | `portfolio-consulting` | Create on demand |
| Data Analytics | `portfolio-data-analytics` | Create on demand |
| Video Content | `portfolio-video-content` | Create on demand |
| Operations | `portfolio-operations` | Create on demand |

---

## Current Status

| Asset | Location | Git Tracked | GitHub |
|-------|----------|-------------|--------|
| All case studies | `~/Downloads/openclaw/portfolio-case-studies/` | Local files | Not yet pushed |
| Master index | `MASTER-PORTFOLIO-INDEX.md` | Local | Not yet pushed |
| Supporting docs | Various | Local | Not yet pushed |

---

## Publishing Workflow

### Step 1: Initialize Git Repo
```bash
cd ~/Downloads/openclaw/portfolio-case-studies
git init
git add .
git commit -m "feat: initial portfolio case studies — 60 case studies across 10 categories"
```

### Step 2: Create GitHub Repo
```bash
gh repo create portfolio-case-studies --public --source=. --remote=origin
```

### Step 3: Commit Naming Convention
- `feat: add [category] case studies` — new case studies added
- `docs: finalize [project-name] portfolio package` — polished final version
- `chore: organize [category] assets` — folder restructuring
- `refactor: improve KPI realism across [category]` — quality improvements
- `design: add visual asset plans for [category] case studies` — visual planning
- `fix: correct timeline assumptions in [project]` — accuracy fixes
- `docs: update master index and navigation` — index updates

### Step 4: Push Pattern
```bash
git add .
git commit -m "[type]: [description]"
git push origin main
```

---

## Individual Project Repos (Optional)

For individual projects that need their own repos (e.g., to share with clients or embed in proposals):

```
portfolio-ai-chatbot/         → client-facing standalone version
portfolio-saas-mvp/           → for embedding in SaaS product sites
portfolio-security-audit/     → for security practice marketing
```

---

## Case Study File Naming Convention

```
[category]/
  [gig-type]-case-study.md           ← Main case study
  [gig-type]-case-study-summary.md   ← 1-page executive version
  [gig-type]-proposal-version.md      ← Proposal snippet
  [gig-type]-website-version.md       ← Website portfolio version
  [gig-type]-social-version.md        ← LinkedIn/social post
  [gig-type]-talking-points.md        ← Sales call bullets
  [gig-type]-objections.md           ← Objection handling
  [gig-type]-metrics.md              ← KPI table
  [gig-type]-visuals-plan.md         ← Mock visual asset descriptions
```

---

## Confidentiality Considerations

### What to Keep Private
- Real client names (use anonymized archetypes)
- Specific contract values (can use ranges instead)
- Internal tooling or security-specific vulnerabilities
- Anything covered by NDA

### What to Make Public
- Engagement models and methodologies
- Approximate metrics and improvement ranges
- Tool stacks (not proprietary configurations)
- Process frameworks

---

## README Template for Each Repo

```
# [Category] Portfolio

This directory contains [N] case studies demonstrating expertise in [category] services.

## Featured Case Studies
- [Case Study 1] — [1-line description] — [$XK engagement]
- [Case Study 2] — [1-line description] — [$XK engagement]
- [Case Study 3] — [1-line description] — [$XK engagement]

## Services Offered
[2-3 sentence description of service offerings in this category]

## Contact
[How to reach you for work in this category]
```

---

## Deployment Checklist

Before deploying/pushing:
- [ ] All client names anonymized (or permission obtained)
- [ ] All metrics are realistic and plausible
- [ ] No confidential tool configurations exposed
- [ ] Master index updated
- [ ] README files written
- [ ] Git commit follows convention
- [ ] GitHub repo settings configured (public/private as appropriate)
