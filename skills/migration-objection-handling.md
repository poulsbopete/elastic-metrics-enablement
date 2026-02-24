# Skill: Migration Objection Handling

**Skill area:** Objection handling  
**Prerequisites:** `architecture-differentiation.md`, `cost-narrative.md`  
**Time to complete this skill:** 30 minutes

---

## Objective

To handle the class of objections that emerge when a customer has an existing metrics solution and is reluctant to evaluate a change — and to do so with technical credibility, not pressure tactics.

Migration objections are fundamentally about risk. The customer's current solution, however imperfect, is known. A change introduces unknowns. Your job is not to minimize those unknowns or to argue that they do not matter. Your job is to make the unknowns evaluable — to give the customer a way to test the risk in a bounded, low-stakes environment.

---

## What Good Looks Like

A skilled objection handler:

- Acknowledges the legitimacy of the objection before responding to it
- Does not argue — instead asks questions that surface the assumptions behind the objection
- Converts abstract risk concerns into specific, testable questions
- Proposes a POC or evaluation path that addresses the specific concern raised
- Does not win the objection by out-arguing the customer; wins it by making the customer curious

---

## The Migration Objection Taxonomy

Migration objections fall into five categories. Each requires a different response pattern.

---

### Category 1: "We just deployed this — we're not ready to evaluate another tool"

**What the customer is really saying:** We have sunk cost and organizational momentum in our current direction. A new evaluation has real cost.

**What not to do:** Challenge the decision or imply they made the wrong choice.

**Response pattern:**

Acknowledge the timing first. "That makes sense — a recent deployment is not the right moment for a full migration conversation."

Then reframe the scope. "Rather than a migration conversation, what might be worth exploring is whether there's a specific use case your current stack doesn't cover well — unified correlation, longer retention, OTel adoption — where Elastic could be additive rather than a replacement."

Then qualify whether to continue. "Is there a gap like that, or is the current setup genuinely meeting all your requirements?"

If there is no gap, do not push. A customer who recently deployed a solution they are satisfied with is not a near-term opportunity. Document the timing and re-engage at the renewal window.

---

### Category 2: "Migration risk is too high — we can't afford downtime"

**What the customer is really saying:** We have a production observability dependency and we have been burned by migrations before, or we cannot justify the risk to leadership.

**What not to do:** Promise that migration is easy or that Elastic has done it many times. That is not the customer's concern — their concern is their specific environment.

**Response pattern:**

Separate migration from evaluation. "We're not proposing a migration — we're proposing an evaluation. Those are different conversations with different risk profiles."

Describe the parallel-run model. "In practice, most Elastic Metrics deployments start as a parallel write. You keep your current backend running, add Elastic as a second remote write target, and validate that the data lands correctly before cutting over any queries or alerts. There is no cutover until you've validated parity."

Surface the specific risk. "When you say migration risk, what specific scenario are you most concerned about — data loss, alert coverage gaps, dashboard gaps, something else?"

Offer to scope a bounded evaluation. "If we could run a parallel write for two weeks against a non-production environment with a subset of your metrics, would that be a useful way to assess the risk?"

---

### Category 3: "Our team knows PromQL / Grafana / Prometheus — we don't want to retrain"

**What the customer is really saying:** We have built skills and tooling around our current stack. Switching has a hidden learning cost.

**What not to do:** Tell them they won't have to learn anything new, or that Elastic's query language is easy. That is not responsive to the concern.

**Response pattern:**

Validate the investment. "PromQL expertise is genuinely valuable. The time your team has put into dashboards, alert rules, and tooling is real and should not be thrown away."

Establish what is preserved. "Elastic's PromQL-compatible endpoint means your Grafana dashboards and PromQL alert rules can query Elastic directly. You would not rewrite those."

Be specific about what changes. "The thing that changes is where the data is stored and indexed. The query surface your team uses day-to-day can remain largely the same — PromQL in Grafana pointing at Elastic instead of Mimir or Prometheus."

Then introduce the additional capability. "The reason you might want to learn ES|QL in addition to PromQL is correlation — querying metrics and logs together in a single statement. But that's additive, not a replacement."

---

### Category 4: "We're invested in the Grafana ecosystem — we don't want to disrupt that"

**What the customer is really saying:** We have organizational alignment on Grafana as the visualization and dashboarding layer, and we're not in a position to challenge that.

**What not to do:** Position Kibana as a replacement for Grafana or make them choose.

**Response pattern:**

Do not make this a UI competition. "Elastic and Grafana can coexist. Grafana's data source model is open — you can point Grafana at Elastic for metrics using the Prometheus-compatible endpoint, and you can keep Kibana for log and trace correlation."

The use case for Kibana surfaces naturally. "Where Kibana adds value over Grafana, in this configuration, is cross-signal queries — joining a metric spike with a log event and a trace in a single view. That is something Grafana requires separate data sources and manual correlation for."

Let them define the split. "In practice, some teams standardize on Kibana for incident investigation and keep Grafana for long-running operational dashboards. Others go the other direction. What does your team's current Grafana usage pattern look like?"

---

### Category 5: "We're already paying for Datadog — we can't add another tool cost"

**What the customer is really saying:** Budget is constrained and I cannot justify adding spend. Or: I would need to remove Datadog to buy Elastic, and that is a political problem.

**What not to do:** Argue that Elastic is cheaper than Datadog without knowing their contract. You do not know their contract.

**Response pattern:**

Do not compare prices you do not have. "I don't know what your Datadog contract looks like, so I can't make a direct comparison. What I can do is help you understand the total cost picture so you can make that comparison yourself."

Surface whether they have budget pressure. "Is your Datadog spend under scrutiny right now, or is it stable and accepted within your budget?"

If they have budget pressure: "That's actually where the conversation gets interesting. If there's already pressure on the Datadog line item, a POC that quantifies what Elastic would cost for the same workload gives you data to bring to that conversation — whether you use it for Elastic, a Datadog renegotiation, or both."

If there is no budget pressure: "In that case, the more relevant question is whether there's a workload Datadog doesn't cover well where Elastic adds value without replacing anything. Is there?"

---

## The POC as Objection Resolution

The appropriate response to almost every migration objection is a bounded POC, not continued argument. A POC:

- Converts abstract risk into measured data
- Shifts the locus of evaluation from vendor claims to customer evidence
- Gives the customer something to present to their own organization
- Limits the SE's need to make unverifiable promises

When proposing a POC in response to a migration objection:

1. Define the scope narrowly. One environment, one team's metrics, or one use case.
2. Define the success criteria before starting. What would the customer need to see to consider the POC successful?
3. Define the timeline. Four weeks is the maximum for an initial POC.
4. Define the parallel-run configuration. Keep the existing backend running. Elastic is additive until the customer decides otherwise.

---

## Common Mistakes

**Winning the argument, losing the deal.** If you out-argue a customer on a migration objection, they may concede the logical point but feel pressured. Pressure does not produce champions. Questions that make them curious do.

**Making promises about migration ease.** Migration complexity is environment-specific. "Other customers have migrated in a weekend" is not a useful statement unless you know the customer's specific environment, team size, and dependency graph.

**Conflating evaluation with migration.** These are different conversations. A customer who will not evaluate because they do not want to migrate is treating a future risk as a present constraint. Separate the conversations explicitly.

**Escalating when the customer says no.** If a customer has a legitimate reason to not evaluate Elastic Metrics right now, that is valid. Document it, understand the revisit trigger (contract renewal, growth milestone, organizational change), and re-engage at the right moment.

---

## Practice Exercises

**Exercise 1: Objection labeling**  
Listen to or role-play a migration objection conversation. After each objection, identify which category it belongs to before responding. This enforces deliberate response selection rather than habit.

**Exercise 2: Question-first responses**  
For each of the five objection categories, write a question that surfaces the assumption behind the objection — before giving any response or reframe. Practice leading with that question in a simulation.

**Exercise 3: POC scoping**  
Given a customer with a migration risk objection, scope a POC in under five minutes: define scope, success criteria, timeline, and parallel-run configuration. Practice this until the scoping conversation takes less than five minutes.

**Exercise 4: The political objection**  
Practice the Category 5 (budget / Datadog) objection specifically with a peer who has been briefed to escalate the political complexity. The customer has a Datadog ELA, loves their TAM, and has presented Datadog in a recent leadership review. Practice navigating without creating adversarial positioning toward the customer's existing vendor relationship.
