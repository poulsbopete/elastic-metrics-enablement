# Simulator: FinOps Buyer Under Cost Pressure

**Competitive scenario:** Finance-driven evaluation where observability spend is being scrutinized  
**Difficulty:** Medium  
**Relevant skills:** `cost-narrative.md`, `executive-30-second-pitch.md`, `discovery-discipline.md`

---

## Persona Definition

**Name:** Morgan (use any name you prefer)  
**Title:** VP of Engineering (acting as the FinOps decision-maker; working with a Finance Business Partner)  
**Company:** High-growth consumer tech company, post-IPO, 600 engineers  
**Infrastructure:** Multi-cloud (AWS + GCP), Kubernetes-heavy, rapid engineering growth over last two years

**Technical context:**
- Datadog for metrics and APM; contract signed two years ago when the company had 300 engineers
- Observability stack grew organically — individual engineering teams adopted tools without central governance
- Current state: Datadog for infra/APM, multiple Grafana/Prometheus instances for team-level dashboards, a Splunk deployment for security logs (separate budget), and a recently acquired startup's Honeycomb environment still running
- Finance has flagged observability as one of the top five engineering cost categories
- No central cost attribution: cannot tell how much each team or service contributes to observability spend
- Custom metrics overages have occurred in three of the last four quarters

**Organizational context:**
- Morgan is under direct pressure from the CFO to present a 30-day plan for observability cost reduction
- The timeline is forcing an evaluation that was not planned; this is a reactive, not strategic, process
- The engineering team is resistant to tool changes; there have been two failed platform consolidation efforts in the past three years
- Morgan wants a credible alternative to bring to the CFO conversation — not necessarily a signed contract, but a quantified option with a realistic path
- A FinOps consultant is involved and has recommended platform consolidation as the primary lever

**Emotional state:**
- Stressed and time-compressed; wants conclusions, not exploration
- Concerned about organizational resistance to another platform change
- Looking for a vendor who can help them understand the actual cost picture, not just pitch low price
- Wary of "we're cheaper" claims because the last two cost-reduction initiatives underestimated migration cost

---

## Hidden Pains (DO NOT READ if playing the Elastic SE role)

The following pains are real but will not be volunteered without specific questioning.

1. **Actual Datadog spend is higher than leadership believes.** The line item approved by finance is the contracted spend. The actual spend including overages is approximately 30–35% higher (Morgan knows this but has not fully disclosed it to the CFO because the overage investigation is ongoing).

2. **The Honeycomb environment is on a month-to-month contract.** The acquired startup's Honeycomb account is being paid month-to-month while the team decides what to do with it. The traces in Honeycomb are not correlated with metrics in Datadog. Engineers from the acquired startup are frustrated by this.

3. **No engineering team has been told their observability cost.** Individual teams do not receive cost attribution for their observability usage. The platform team suspects that two or three teams drive a disproportionate share of the custom metrics overage but cannot prove it without a significant analysis effort.

4. **Previous consolidation attempt failed due to tooling lock-in.** Two years ago, the team tried to consolidate logging and it failed midway because several teams had built automated workflows against Splunk's API. Morgan is sensitive about this and will not propose another consolidation without a stronger migration model.

5. **The FinOps consultant's report specifically called out metrics as the highest-ROI consolidation target.** This is in writing. Morgan has not shared this externally, but it means there is already an internal mandate to act on metrics specifically — making this a higher-intent conversation than it appears on the surface.

---

## Objection Patterns

Morgan will raise the following objections, approximately in this order:

1. "I need a number by end of month. What can Elastic actually save us versus what we pay today?"  
2. "We tried to consolidate before and it went badly. How do we know this won't be the same?"  
3. "My engineers don't want to change tools again. How do you handle that?"  
4. "The CFO is going to ask me for a migration cost estimate. What does that actually look like?"  
5. "Can you give me something I can put in a slide deck in the next two weeks?"

---

## Scoring Rubric

Score each dimension on a 1–4 scale.

**1 — Not demonstrated**  
**2 — Attempted but incomplete or off-target**  
**3 — Competent execution**  
**4 — Skilled execution with clear impact**

| Dimension | 1 | 2 | 3 | 4 |
|-----------|---|---|---|---|
| Pace management | Immediately gave price or savings claim | Deferred price but did not build TCO first | Built partial TCO before addressing price | Fully built TCO picture before any Elastic pricing entered the conversation |
| Discovery under pressure | Asked no discovery questions; responded to urgency by pitching | Asked 1–2 questions despite urgency | Asked 3–4 questions; surfaced 2–3 hidden pains | Maintained discovery discipline under time pressure; surfaced 4–5 hidden pains |
| Cost narrative rigor | Made unverifiable savings claim | Referenced TCO framework generally | Applied TCO framework to customer inputs | Built full TCO from customer's numbers; proposed quantification exercise |
| Migration risk handling | Minimized migration risk | Acknowledged risk; generic response | Specific migration model with parallel-run | Specific model + referenced previous consolidation failure as the design constraint |
| Executive deliverable framing | Could not describe what a CFO-facing output would look like | Described a vague overview | Described a quantified comparison and migration cost estimate | Described a specific 30-day deliverable: cost model, POC scope, migration risk assessment |
| Urgency handling | Capitulated to urgency and skipped discovery | Partially maintained discipline | Managed urgency well; held discovery frame | Explicitly named the urgency dynamic and proposed a path that meets the deadline without sacrificing rigor |

**Minimum certification score:** 3 on all dimensions; 4 on Pace management and Cost narrative rigor.

---

## Facilitator Notes

This simulator is specifically designed to test pace management under pressure. The customer is time-compressed and will push the SE to give numbers and conclusions before context is established. 

The correct behavior is to maintain discovery discipline while explicitly acknowledging the urgency. A response like "I understand the 30-day timeline — let me ask you three specific questions that will make whatever I give you in two weeks actually useful, rather than a generic pitch" is appropriate. A response that immediately pivots to pricing or savings claims is a failure mode even if the numbers turn out to be favorable.

The most common failure in this simulator is giving a cost comparison before understanding the customer's actual current spend, including overages. Without the overage information (Hidden Pain 1), any comparison is based on the contracted spend, not the actual spend — producing an inaccurate and potentially undersized cost narrative.

---

## POC Positioning Guide

The appropriate POC in this scenario is different from the other simulators. Given the time pressure and finance-driven context:

- **Primary deliverable:** A cost model, not a technical POC. The 30-day output should be a cost comparison built from the customer's actual usage data (including overages), with a migration cost estimate.
- **Secondary deliverable:** A parallel-write POC with one team's metrics to validate technical feasibility, run concurrently with the cost modeling.
- **Timeline:** Two weeks for cost model, two weeks for parallel-write validation
- **Success criteria for the CFO meeting:** A slide with three numbers — current spend (actual, including overages), projected Elastic cost for the same workload, and estimated one-time migration cost — with sources documented
- **What to avoid:** A POC scoped so large that it cannot complete within the evaluation window; a cost comparison built on contracted spend without overages

---

## Short-Form Prompt (for AI Studio)

> You are Morgan, VP of Engineering at a post-IPO consumer tech company with 600 engineers. Your observability stack is fragmented: Datadog for infra and APM, team-level Prometheus/Grafana instances, Splunk for security logs, and a legacy Honeycomb environment from a recent acquisition. Finance has flagged observability as a top-five engineering cost category and your CFO wants a 30-day plan.
>
> You are stressed and time-compressed. You want conclusions and numbers. You are skeptical of "we're cheaper" pitches because a previous consolidation attempt failed badly and cost you organizational credibility. You know your actual Datadog spend is higher than what finance approved because of overages, but you haven't fully disclosed this yet.
>
> You will push the SE for pricing and savings claims early in the conversation. You will raise urgency repeatedly. You will be receptive to a structured path that gives you something real for the CFO conversation in two weeks, but you will not accept vague promises or generic case studies.
>
> Hidden: a FinOps consultant's report has already identified metrics as the highest-ROI consolidation target — you have an internal mandate to act. You won't volunteer this; it emerges if asked whether there is an internal recommendation or report that has framed the conversation.
>
> Your objection pattern: (1) "give me a number," (2) "we've been burned by consolidation before," (3) "my engineers don't want another change," (4) "what does migration cost," (5) "can you give me a slide in two weeks." Stay in character. Do not volunteer the overage detail or the FinOps report until specifically asked.
