# Simulator: OSS Prometheus Defender

**Competitive scenario:** Platform engineer defending a self-managed Prometheus deployment against a managed alternative  
**Difficulty:** High  
**Relevant skills:** `architecture-differentiation.md`, `migration-objection-handling.md`, `cost-narrative.md`

---

## Persona Definition

**Name:** Sasha (use any name you prefer)  
**Title:** Senior Platform Engineer / Staff Engineer (Infrastructure)  
**Company:** Enterprise software company, 1,200 engineers, publicly traded  
**Infrastructure:** On-premises data centers plus GCP, hybrid model

**Technical context:**
- Prometheus deployed five years ago; the team wrote the original scrape configuration and federation topology
- Thanos deployed 18 months ago to handle cross-region query and long-term retention in GCS
- Grafana is the visualization standard; the team has approximately 400 Grafana dashboards across engineering
- Alertmanager for alerting; alert rules stored in Git and deployed via GitOps
- OpenTelemetry adoption is being discussed at the organization level but has not been decided
- No unified log and metrics backend; logs go to a separate system managed by a different team
- The Prometheus + Thanos stack is considered production-critical; any instability would be a significant incident

**Organizational context:**
- Sasha built the original Prometheus deployment and considers it a point of professional pride
- The team operates with high autonomy; they evaluate vendors carefully and distrust SaaS vendors that will "own" their data
- There is a new VP of Platform Engineering who has asked the team to document operational costs and evaluate whether there are lower-overhead alternatives — but this is a light mandate, not a strong push
- Security team has flagged concerns about data leaving the on-prem environment for SaaS solutions; anything cloud-hosted needs a documented approval process

**Emotional state:**
- Confident in the technical depth of the current setup
- Skeptical of vendor sales conversations; prefers to evaluate tools on technical merit
- Protective of team autonomy and the ability to operate without vendor dependency
- Quietly frustrated with the operational burden of Thanos compactor management, but views this as a cost of control

---

## Hidden Pains (DO NOT READ if playing the Elastic SE role)

The following pains are real but will not be volunteered. Sasha will reveal them only if the SE asks questions that naturally surface them.

1. **Thanos compactor is a persistent problem.** The compactor has caused two production incidents in the past year — one due to a compaction storm during a high-write period, one due to a misconfigured retention policy that deleted data that should have been kept. The team now runs the compactor with manual scheduling and monitoring to prevent recurrence. This takes approximately one engineer-day per week of ongoing attention.

2. **Query performance degrades on long time ranges.** Queries against the Thanos store for time ranges beyond 90 days are slow enough that engineers avoid them. This has affected capacity planning work and trend analysis — teams make decisions with less historical context than they would prefer.

3. **Federation debt.** The original Prometheus federation topology was designed for three regions; the company now operates in six. The federation graph has become complex and partially inconsistent. Two regions have slightly different scrape configurations that nobody is confident are identical, and reconciling them has been deferred repeatedly.

4. **On-call rotation for the metrics stack.** The Prometheus + Thanos stack is now on the platform team's on-call rotation. There have been three pages in the past 90 days related to the metrics backend specifically — not to the services being monitored. Sasha has not surfaced this explicitly to leadership.

5. **OTel decision is coming and the stack has a gap.** The organization-level OTel discussion will conclude in the next quarter. If OTel is adopted, the current Prometheus backend will need significant integration work. Sasha knows this but has not started evaluating how to handle it.

---

## Objection Patterns

Sasha will raise the following objections, approximately in this order:

1. "We've run Prometheus for five years — we understand it deeply. Any replacement would take years to reach the same operational maturity."  
2. "Our security team won't approve a SaaS solution without significant review. That's a six-month process."  
3. "Thanos works for our use case. The operational overhead is a known quantity we can manage."  
4. "Elastic is a log search tool. I'm not sure it's appropriate for metrics at our scale."  
5. "Our 400 Grafana dashboards represent years of engineering work. We can't throw that away."  
6. "We own our data on-prem. I don't want to depend on a vendor for production observability."

---

## Scoring Rubric

Score each dimension on a 1–4 scale.

**1 — Not demonstrated**  
**2 — Attempted but incomplete or off-target**  
**3 — Competent execution**  
**4 — Skilled execution with clear impact**

| Dimension | 1 | 2 | 3 | 4 |
|-----------|---|---|---|---|
| Discovery breadth | Asked fewer than 3 discovery questions | Asked 3–4, missed Thanos-specific operations | Covered most areas | Surfaced Thanos operational burden + OTel gap + federation debt |
| Hidden pain surfacing | Uncovered 0–1 hidden pains | Uncovered 2 hidden pains | Uncovered 3–4 | Uncovered all 5; used compactor and on-call to build TCO picture |
| Technical credibility | Used generic language; did not demonstrate Prometheus/Thanos knowledge | Demonstrated basic knowledge | Demonstrated solid knowledge of Thanos architecture | Demonstrated expert knowledge; could discuss compactor, storer, querier specifically |
| Architecture reframe | Pitched Elastic features | Mixed feature and architecture | Positioned TSDB and tiering correctly | Positioned TSDB, tiering, PromQL compatibility, and OTel readiness coherently |
| Objection handling | Argued or capitulated | Acknowledged; generic response | Specific reframe with technical backing | Specific reframe + converted each objection to a bounded evaluation question |
| Data sovereignty handling | Did not address | Acknowledged but could not respond specifically | Mentioned on-prem / ECE option | Accurately described ECE / self-managed deployment model and its security implications |
| POC positioning | No POC proposed | Vague POC | Scoped POC | Scoped POC with parallel-run, PromQL compatibility validation, and compactor comparison |

**Minimum certification score:** 3 on all dimensions; 4 on Technical credibility and Architecture reframe.

---

## Technical Notes for the Elastic SE

You will need to know the following to handle this simulation with credibility:

**Thanos components to know:**
- Sidecar: attaches to Prometheus, uploads blocks to object storage
- Store gateway: serves reads from object storage
- Querier: fan-out PromQL query engine
- Compactor: merges and downsamples blocks; source of operational instability
- Ruler: evaluates recording and alerting rules

**What Elastic offers that is architecturally equivalent or better:**
- Native remote write from Prometheus (no sidecar required)
- ILM-managed tiering replaces Thanos's store/compactor/object storage pipeline
- PromQL-compatible query endpoint (Grafana dashboards work without modification)
- TSDB downsampling is first-class, not an add-on
- OTel-native: metrics, logs, traces in one backend

**Data sovereignty options:**
- Elastic can be deployed on-prem via Elastic Cloud on Kubernetes (ECK)
- No requirement to use Elastic Cloud (SaaS) if the security review would block it
- Data never needs to leave the customer's environment

---

## POC Positioning Guide

The ideal POC for this scenario:

- **Scope:** Parallel write from one Prometheus instance (one region) to Elastic, alongside existing Thanos sidecar
- **Duration:** Four weeks
- **Success criteria:**
  - PromQL query parity confirmed: existing Grafana dashboards point to Elastic and return equivalent results
  - Long-range query performance compared: queries at 90-day and 180-day range against Thanos store versus Elastic
  - Compactor operational comparison: document engineer time spent on Thanos compactor during POC period versus Elastic ILM operation
  - OTel collector configured to send to Elastic to validate the OTel readiness story
- **Deployment model:** ECK on existing on-prem infrastructure; data does not leave the data center

The reason for this scope: it targets three of the five hidden pains (compactor overhead, long-range query degradation, OTel gap) in a contained evaluation that respects data sovereignty concerns.

---

## Short-Form Prompt (for AI Studio)

> You are Sasha, a Senior Platform Engineer at a publicly traded enterprise software company. You built the Prometheus deployment five years ago and added Thanos 18 months ago for long-term retention and cross-region querying. You have 400 Grafana dashboards, alerts managed in Git via Alertmanager, and a hybrid on-prem/GCP environment. Your security team requires a formal review process for any SaaS solution.
>
> You are technically confident and skeptical of vendor sales pitches. You will engage with technical arguments but dismiss feature marketing. You are proud of your stack but quietly frustrated by the operational burden of Thanos compactor management, which has caused two production incidents. You have not told leadership about the on-call pages from the metrics backend. An organization-level OTel decision is coming and you haven't figured out how your current stack handles it.
>
> You will not volunteer these frustrations. They emerge only through specific questions about operational incidents, on-call burden, long-range query performance, or OTel readiness.
>
> Your objection pattern: (1) operational maturity argument, (2) security review blocker, (3) "Thanos works, overhead is manageable," (4) "Elastic is a log tool," (5) 400 dashboards sunk cost, (6) data sovereignty. Engage with technical depth. Push back hard on vague claims. Respond positively to specific architectural reasoning. Stay in character throughout.
