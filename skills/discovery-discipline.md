# Skill: Discovery Discipline for Elastic Metrics

**Skill area:** Discovery  
**Prerequisites:** None — start here  
**Time to complete this skill:** 30 minutes

---

## Objective

To run a structured, technically credible metrics discovery conversation that surfaces the customer's actual environment, pain, and decision criteria — before positioning Elastic Metrics.

The goal of discovery is not to find reasons to pitch. The goal is to understand whether Elastic Metrics is genuinely the right answer, and if so, for what specific problem.

---

## What Good Looks Like

A well-executed metrics discovery conversation has these qualities:

- The SE speaks for less than 30% of the time in the first 20 minutes
- The customer describes their current stack, retention policies, team ownership model, and at least one active pain point — without being prompted to do so after initial setup
- The SE can articulate, at the end of the call, the customer's top-three operational concerns with their current metrics environment
- No product features are mentioned until the SE has confirmed at least one specific, unresolved problem that Elastic can address
- The SE closes the call with a clearly stated next step — not "let me send you some information"

---

## The Metrics Discovery Framework

Use the following five areas to structure discovery. These are not scripts. They are domains to cover, in any conversational order that makes sense.

### 1. Current Architecture

Understand the topology before making any assumptions.

Questions to drive this area:
- "Walk me through how metrics are collected and stored today — from the source to the point where someone looks at a dashboard."
- "What's your primary metrics backend? Is that self-managed or SaaS?"
- "Are you running a single cluster or federated across regions or business units?"
- "How long do you retain metrics data, and is that driven by a business requirement or a cost constraint?"
- "Are you instrumenting primarily with Prometheus, OTel, or a mix?"

What you're listening for:
- Signs of metric explosion (many scrapers, uncontrolled label cardinality)
- Retention that is shorter than the team actually wants
- Multiple backends that don't share a query interface
- Federation complexity that requires significant engineering maintenance

### 2. Scale and Cardinality

Scale determines where architectural strain shows up. Cardinality determines cost behavior in most systems.

Questions to drive this area:
- "How many active time series are you storing today? Do you have visibility into that number?"
- "Has cardinality growth been a problem — either in ingestion costs or query performance?"
- "When something spikes — a new deployment, a Kubernetes label change — how does that affect your backend?"
- "Who is responsible for cardinality hygiene? Is that an automated process or a manual one?"

What you're listening for:
- High-cardinality Kubernetes or cloud labels being stored without downsampling
- No visibility into current series count (operationally blind to growth)
- Manual cardinality controls that are reactive, not preventive
- Query timeouts or dashboard degradation during high-write periods

### 3. Team and Ownership Model

Who runs the metrics platform matters. It determines the total cost of ownership conversation you can have.

Questions to drive this area:
- "Who owns the metrics infrastructure — is that a centralized platform team or distributed by application team?"
- "How much engineering time per week is going to maintenance of the metrics stack versus building with it?"
- "When the platform has an outage, how does that get escalated and resolved?"
- "If you wanted to extend retention or add a new data source, what does that process look like?"

What you're listening for:
- Engineers spending material time on infrastructure that should be undifferentiated
- No clear SLA or owner for the metrics platform
- Application teams working around platform limitations (shadow metrics, local Prometheus instances)
- Platform team unable to scale support as observability use cases grow

### 4. Query and Visualization Layer

Understand what sits on top of the storage layer, because that is often the friction point.

Questions to drive this area:
- "What are teams using for dashboards and alerting? Is that standardized or ad hoc?"
- "Are you running PromQL exclusively, or do you also need to correlate with log or trace data?"
- "When an engineer investigates an incident, what does that workflow look like across metrics, logs, and traces?"
- "Do you have a unified search or query interface, or does each data type live in a separate tool?"

What you're listening for:
- Engineers toggling between three or four tools during incident investigation
- Inability to correlate metrics with logs or traces in a single interface
- PromQL-only environments where teams want richer query capability
- Dashboard proliferation without governance (nobody knows which dashboard is authoritative)

### 5. Cost and Business Pressure

Do not lead with cost. But do get to it. Cost is almost always a factor, and surfacing it cleanly is better than having it surface as a late-stage objection.

Questions to drive this area:
- "Has your metrics observability spend been under scrutiny from finance or leadership recently?"
- "Do you have visibility into what it costs per service or per team to store and query metrics?"
- "Is your current contract or infrastructure spend tied to data volume, host count, or something else?"
- "Are there metrics workloads you've considered cutting or downsampling because of cost?"

What you're listening for:
- Metrics being cut to control cost (a forcing function for a better architecture conversation)
- Per-host or per-custom-metric pricing models that are creating friction at scale
- No cost attribution by team or service (FinOps immaturity)
- Leadership-level pressure that has not yet translated into a vendor evaluation

---

## Common Discovery Mistakes

**Pitching before discovering.** The most common failure. If you mention Elastic product features before the customer has described a specific unresolved problem, you have inverted the conversation. The customer is now evaluating a product pitch, not exploring a solution to a problem they own.

**Treating cardinality as a known concept.** Many customers outside the Prometheus ecosystem do not think in terms of time series or cardinality. Ask about it in terms they use: "data growth," "number of unique metric names," or "what happens when a new service gets deployed."

**Skipping the ownership model.** Platform team size and engineering overhead are often the most differentiating facts in the conversation. A customer running a metrics backend with two engineers has a different set of problems than one with a dedicated platform team of ten.

**Asking about budget too early.** Budget questions asked before pain is established feel transactional. Surface pain first, establish that it is costing them something (time, money, confidence), then move to budget.

**Treating "we use Prometheus" as a complete answer.** Prometheus is a collector, a query engine, and a short-term store. It is almost never the complete answer for a multi-team, multi-region production environment. The next question is always: "And how are you handling long-term retention and federation?"

---

## Practice Exercises

**Exercise 1: Architecture map**  
At the end of a 20-minute discovery conversation, draw the customer's metrics stack on a whiteboard from memory. If you cannot reconstruct it, you did not ask sufficient architecture questions.

**Exercise 2: Pain without pitch**  
Run a 15-minute discovery session with the constraint that you may not mention any Elastic product or feature. At the end, write down three customer problems you uncovered. Rate each problem: Is it real? Is it active? Is it owned by someone with budget?

**Exercise 3: Discovery question audit**  
Record a recent customer call. Timestamp every discovery question you asked. Timestamp every product statement you made. Calculate the ratio. If product statements outnumber discovery questions in the first 20 minutes, repeat Exercise 2.

**Exercise 4: The five-domain check**  
After every discovery call, score yourself: did you cover all five domains (architecture, scale/cardinality, team model, query layer, cost)? Which domains did you skip? Why?
