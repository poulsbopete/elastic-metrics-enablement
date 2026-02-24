# Elastic Metrics Enablement

**Audience:** Solution Architects, Sales Engineers, Technical Account Managers  
**Purpose:** Field-ready skills and simulators for positioning Elastic Metrics against Datadog, Grafana-stack observability, and DIY Prometheus deployments  
**Maintained by:** Elastic Field Enablement

---

## What This Repository Is

This repository is the internal practice environment for the Elastic Metrics GTM motion. It is not a sales deck. It is not a product brief. It is a structured set of skills, objection-handling guides, and role-play simulators designed to accelerate field competency on a specific and competitive topic: **metrics observability**.

The competitive set this repository focuses on:

- **Datadog** — enterprise SaaS, high-cardinality metering concerns, custom metrics pricing model
- **Grafana + Mimir / Thanos / Cortex** — open source or managed metrics backends, operational complexity, scaling limits
- **DIY Prometheus** — self-managed Prometheus, engineering overhead, retention trade-offs, federation complexity

The assumption is that you already understand Elastic broadly. This repository teaches you how to *position metrics specifically* at depth.

---

## Repository Structure

```
/README.md                                  This file
/skills/
  elastic-metrics-simulator.md             How to use the simulators in this repo
  discovery-discipline.md                  How to run a metrics discovery conversation
  architecture-differentiation.md          How to explain Elastic Metrics architecture vs. competitors
  cost-narrative.md                        How to build a cost narrative without fabricating numbers
  migration-objection-handling.md          How to handle "we already have X" objections
  executive-30-second-pitch.md             How to land the executive narrative in under 30 seconds
/simulators/
  datadog-enterprise.md                    Role-play: Champion at a Datadog enterprise account
  oss-prometheus.md                        Role-play: Platform engineer defending DIY Prometheus
  finops-pressure.md                       Role-play: FinOps buyer focused on metrics cost reduction
/manager-guide/
  manager-coaching-guide.md               How managers evaluate and certify reps on Metrics
/AI_STUDIO_LINKS.md                        How to generate AI Studio deep links for simulator practice
```

---

## How to Use This Repository

### Step 1: Read the Skills

Start with the skills in order. Each file contains objectives, what good looks like, common mistakes, and practice exercises. Do not skip to simulators before reading the skills — the simulators require the vocabulary and frameworks in the skills to be useful.

Recommended reading order:

1. `skills/discovery-discipline.md`
2. `skills/architecture-differentiation.md`
3. `skills/cost-narrative.md`
4. `skills/migration-objection-handling.md`
5. `skills/executive-30-second-pitch.md`
6. `skills/elastic-metrics-simulator.md`

### Step 2: Run the Simulators

Each simulator in `/simulators/` defines a persona, hidden pains, likely objection patterns, and a scoring rubric. Simulators can be run:

- **With a peer** — one person plays the persona, one plays the Elastic SE
- **With a manager** — used in 1:1 coaching sessions
- **With AI Studio** — paste the short-form prompt into AI Studio for self-practice

See `skills/elastic-metrics-simulator.md` for detailed simulator instructions, and `AI_STUDIO_LINKS.md` for how to generate deep links that pre-load simulator prompts.

### Step 3: Get Evaluated

After running simulators, use the scorecard in `manager-guide/manager-coaching-guide.md` to rate performance. Managers should use this before clearing a rep for customer-facing positioning on Elastic Metrics.

---

## Launch Week Practice Plan

Use this plan during the first week of the Elastic Metrics launch to ensure field readiness.

| Day | Activity | Duration | Tool |
|-----|----------|----------|------|
| Monday | Read all skills files | 90 min | This repo |
| Monday | Self-assess against discovery rubric | 30 min | `discovery-discipline.md` |
| Tuesday | Run Datadog simulator with a peer | 45 min | `simulators/datadog-enterprise.md` |
| Tuesday | Debrief with scoring rubric | 15 min | `manager-guide/manager-coaching-guide.md` |
| Wednesday | Run OSS Prometheus simulator with manager | 45 min | `simulators/oss-prometheus.md` |
| Wednesday | Architecture whiteboard practice | 30 min | `architecture-differentiation.md` |
| Thursday | Run FinOps pressure simulator | 45 min | `simulators/finops-pressure.md` |
| Thursday | Practice executive pitch (timed, 30 seconds) | 30 min | `executive-30-second-pitch.md` |
| Friday | Manager certification check | 60 min | `manager-coaching-guide.md` |
| Friday | Generate AI Studio links for async practice | 15 min | `AI_STUDIO_LINKS.md` |

Completing this plan is the prerequisite for being cleared to lead Elastic Metrics discovery conversations with customers.

---

## Contribution Guidelines

If you identify an objection pattern not covered, a new persona worth simulating, or a discovery question that consistently unlocks deals, submit a pull request with a clear description of the scenario and the field context that surfaced it.

All content must meet the following bar:
- Technically accurate
- Competitively defensible
- Free of unverifiable performance or cost claims
- Written in field-ready tone (not marketing copy)

---

*For questions, contact the Field Enablement team.*
