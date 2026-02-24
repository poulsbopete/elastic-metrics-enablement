# Skill: Cost Narrative for Elastic Metrics

**Skill area:** Economic positioning  
**Prerequisites:** `discovery-discipline.md`, `architecture-differentiation.md`  
**Time to complete this skill:** 30 minutes

---

## Objective

To build a credible, defensible cost narrative for Elastic Metrics that is grounded in the customer's actual environment — without fabricating numbers, making unverifiable savings claims, or reducing the conversation to a price comparison.

Cost positioning done poorly either overpromises or sounds defensive. Cost positioning done well reframes the question from "how much does Elastic cost" to "what is the actual cost structure of your current approach, and what does a different architecture change."

---

## What Good Looks Like

A strong cost narrative:

- Is built from the customer's own numbers, not Elastic's estimates
- Identifies total cost of ownership (TCO), not just licensing cost
- Uses architecture as the explanatory framework for why costs differ
- Avoids claiming specific savings percentages without customer-specific data
- Ends with a quantification exercise the customer can run, not a number you hand them

---

## The TCO Framework for Metrics

Cost in metrics environments has three components. Customers often only see one.

### Component 1: Infrastructure and Licensing Cost

This is the visible cost: what the team pays for the platform (SaaS contract, cloud compute, storage).

Questions to surface this component:
- "Do you know your current annual spend on your metrics stack — including infrastructure if self-hosted?"
- "Is your metrics spend tied to data volume, host count, active series, or something else?"
- "Do you have visibility into cost by team, service, or workload?"

What to listen for:
- Datadog customers on per-host + custom metrics pricing who have not modeled what happens as their environment grows
- Self-hosted customers whose compute and storage cost is invisible because it is pooled with other infrastructure
- Customers who do not have per-team cost attribution and therefore cannot apply FinOps discipline to observability

### Component 2: Engineering and Operational Labor

This is the hidden cost: the engineering time spent maintaining, operating, and troubleshooting the metrics platform itself.

Questions to surface this component:
- "How many engineers are dedicated to running your metrics infrastructure, or is this shared responsibility?"
- "When you have a cardinality explosion or a scraper failure, how long does it take to diagnose and resolve?"
- "How much time does your platform team spend on capacity planning for the metrics backend?"
- "Are there tasks your engineers want to do — higher-resolution retention, new integrations — that they cannot do because of the overhead of managing the current system?"

What to listen for:
- Platform teams of two or three engineers whose time is dominated by metrics infrastructure rather than metrics value
- Cardinality incidents that cause engineering disruption (OOM Prometheus, query timeouts, alert storms)
- Roadmap items that have been deferred because the current platform cannot support them without significant rework

### Component 3: Opportunity Cost

This is the strategic cost: the things the team cannot do because the current platform limits them.

Questions to surface this component:
- "Are there observability use cases your team has wanted to pursue that the current stack cannot support?"
- "If you could retain metrics at higher resolution for longer, what would that enable for your SRE or development teams?"
- "Have you wanted unified metrics and log correlation but could not implement it with your current tools?"

What to listen for:
- Desires to adopt OpenTelemetry that are blocked by the current backend
- Incident investigation friction that is accepted as normal but is slowing down engineering
- Compliance or audit requirements that cannot be met within the current retention window

---

## Framing Cost Conversations by Competitor

### Datadog

Datadog's pricing model is based on hosts (for infrastructure monitoring) plus custom metrics above a base allowance per host. In modern cloud-native environments, cardinality growth is structural — Kubernetes labels, ephemeral containers, microservice proliferation all drive custom metric counts up.

The framing for Datadog accounts:
- Do not claim Elastic is cheaper. Pricing is account-specific and you do not have visibility into their contract.
- Instead: "Datadog's pricing model is sensitive to custom metric count and host count. In Kubernetes-heavy environments, both of those tend to grow. What does your trajectory look like, and is the pricing model scaling linearly with your growth, or faster?"
- Surface whether they have hit custom metric overages or have artificially constrained their instrumentation to control cost.
- If they have constrained instrumentation: "That is an interesting decision — you're reducing observability coverage to manage cost. What is the risk of that trade-off?"

### Grafana Stack (Mimir / Thanos / Cortex)

The cost issue here is not licensing (Mimir is open source) but operational engineering cost. The engineering overhead of operating Mimir, Thanos, or Cortex at scale is significant and frequently underestimated.

The framing:
- "Open source is free to use but not free to operate. What is the loaded cost of the engineers who maintain your Mimir / Thanos / Cortex deployment?"
- Surface the compactor, storer, querier, ingester architecture and ask who sizes and tunes each component.
- Ask about upgrade cadence: "When Mimir releases a new version, how long does it take to test and deploy that? Who owns that process?"
- The goal is not to make them feel bad about their choice but to surface the actual cost that often is not in a line item.

### DIY Prometheus

The cost issue is retention limits and engineering overhead. Prometheus is not designed for long-term storage. The workarounds (Thanos, Cortex, remote write to object storage) all add operational complexity.

The framing:
- "Prometheus handles the recent window well. What's your strategy for data older than two weeks?"
- If they are using Thanos or Cortex: "You've essentially built a distributed system on top of Prometheus. Who operates that, and what's the incident rate?"
- If they are not retaining long-term: "Are there use cases — capacity planning, trend analysis, compliance — where longer retention would be valuable?"

---

## The Cost Quantification Exercise

Before proposing any pricing, lead the customer through a quantification of their current costs. This exercise repositions Elastic from "an additional cost" to "a comparison."

Step 1: Infrastructure cost
Ask them to estimate what they currently spend annually on their metrics platform — compute, storage, SaaS licensing. If they do not know, that itself is a finding.

Step 2: Engineering time
Ask them to estimate engineer-weeks per year spent on metrics platform operations. Multiply by a fully loaded engineer cost (use their number, not yours). If they are a 100-person engineering organization and two engineers spend 50% of their time on metrics infrastructure, that is a material cost.

Step 3: Constrained value
Ask them to identify one or two observability use cases they have deferred due to platform limitations. These do not need a dollar figure — they need to be recognized as having business value.

Step 4: Total picture
"When you add infrastructure cost, engineering labor cost, and the opportunity cost of deferred use cases — what does your current metrics approach actually cost the organization?"

At this point, the conversation is about total cost of ownership versus what Elastic costs. That is a different and more favorable framing than "Elastic costs X."

---

## Common Mistakes

**Giving a price before establishing value.** If you discuss Elastic pricing before the customer has articulated the cost of their current approach, price becomes the anchor. Establish their current cost first.

**Using internal case study numbers as if they are universal.** Customer A saved 40% on their metrics bill. Customer B might save 10% or none. Do not apply another customer's outcome to a prospect's situation without qualification.

**Ignoring engineering labor cost.** This is consistently the most undervalued component of TCO. When a customer says "we use open source, so it's free," the right response is to surface engineering cost — not to contradict them.

**Getting into a per-unit price war.** If the conversation becomes "your price per time series versus their price per time series," you have lost the TCO frame. Return to the full picture.

**Promising specific cost reductions.** Do not say "Elastic will reduce your metrics cost by X%." Say "based on the architecture differences we've discussed, here is what we would expect to see in a POC — and here is how we would measure cost during that POC."

---

## Practice Exercises

**Exercise 1: TCO decomposition**  
Given a simulated customer profile (e.g., 500 engineers, self-hosted Thanos, three platform engineers), walk through all three TCO components and estimate what each might contribute to total cost. Use the customer's inputs, not Elastic-provided estimates.

**Exercise 2: Reframe the free objection**  
A customer says: "We use Mimir and it's open source, so our metrics cost is just compute." Practice articulating the hidden engineering cost and opportunity cost components without making the customer feel criticized.

**Exercise 3: Price anchor prevention**  
Practice a five-minute cost discovery conversation in which you elicit the customer's current costs without mentioning Elastic pricing at all. The goal is to establish their cost baseline before any Elastic number enters the conversation.

**Exercise 4: Build the quantification exercise live**  
With a peer playing a Datadog customer, walk through the four-step quantification exercise in real time. At the end, assess: did the customer's view of their current cost change? Did Elastic pricing enter the conversation in a different context than it would have otherwise?
