# Manager Coaching Guide: Elastic Metrics Field Readiness

**Audience:** Regional Sales Managers, Solution Architect Managers, Technical Sales Managers  
**Purpose:** Evaluating, coaching, and certifying field team members on Elastic Metrics positioning  
**Prerequisite:** Manager should have read all skills files in `/skills/` before conducting evaluations

---

## Overview

This guide provides the framework managers need to assess whether a field team member is ready to lead Elastic Metrics discovery conversations, positioning sessions, and POC engagements with customers.

Certification is not about whether the rep can recite product facts. It is about whether they can run a structured conversation with a customer — one that surfaces real problems before proposing solutions, handles objections with technical credibility, and lands in a testable next step.

A rep who cannot meet the certification standard should not be positioned as a metrics expert to customers. This is not punitive — it is a risk management decision. A poorly run competitive conversation creates a negative impression that is harder to recover from than no conversation at all.

---

## Certification Standard

A rep is certified to lead Elastic Metrics conversations with customers when they demonstrate, in a simulated or observed real conversation, the following:

1. They run discovery covering all five domains (architecture, scale/cardinality, team model, query layer, cost) before positioning Elastic
2. They surface at least three hidden pains through questioning — not through the persona volunteering them
3. They explain Elastic's architectural differentiation using system behavior terms, not product feature names
4. They handle at least two objections without arguing, using the acknowledge-reframe-propose pattern
5. They propose a bounded POC with scope, success criteria, timeline, and parallel-run configuration defined within the conversation
6. They deliver a 30-second executive-level pitch that is outcome-focused, under 30 seconds, and does not include unverifiable claims

---

## Evaluation Methodology

### Pre-Session Preparation (Manager)

1. Select the appropriate simulator based on the rep's territory and the competitive environment they are most likely to encounter. If unclear, use `simulators/datadog-enterprise.md` as the default.
2. Read the full simulator file, including the hidden pains section. The rep should NOT read the hidden pains.
3. Brief a third participant (another SE or SA) to play the persona if available. If not, the manager plays the persona.
4. Set the ground rules: 25-minute simulation, no interruptions, notes taken during the session.

### During the Session (Manager as Observer)

If the manager is playing the persona, scoring real-time is difficult. In this case, have the rep self-score after the session using the rubric, then compare with the manager's assessment.

If a third participant is playing the persona, the manager should:
- Score each rubric dimension as the session progresses, not after
- Note specific moments (timestamps or quoted phrases) that support each score
- Track which hidden pains were surfaced and in response to which questions

Do not intervene during the simulation. The value of the evaluation depends on seeing the rep's uncoached behavior.

### Post-Session Debrief (15–20 minutes)

Structure the debrief in four parts:

**Part 1: Rep self-assessment (3 minutes)**  
Ask the rep to score themselves on the rubric before sharing your scores. Divergence between self-assessment and manager assessment is diagnostic — reps who consistently overscore themselves have an awareness gap that is a separate coaching issue.

**Part 2: Hidden pain review (5 minutes)**  
Reveal the hidden pains the rep did not surface. Discuss: what question could have uncovered each one? This is often the most instructive moment of the debrief.

**Part 3: Score discussion (5 minutes)**  
Walk through the rubric scores. Anchor each score to a specific observed behavior. Do not score based on impression — score based on what the rep actually said or did.

**Part 4: One behavioral commitment (5 minutes)**  
Identify one specific, observable behavior the rep will change before the next simulation. This should be something that can be verified in the next session. "Ask a second follow-up question before moving on" is a behavioral commitment. "Be more curious" is not.

---

## Certification Scorecard

**Rep Name:**  
**Manager:**  
**Simulator used:**  
**Date:**  
**Persona player:**

| Dimension | Score (1–4) | Evidence (specific observed behavior) |
|-----------|-------------|---------------------------------------|
| Discovery breadth | | |
| Hidden pain surfacing | | |
| Architectural reasoning (not feature-focused) | | |
| Cost narrative rigor | | |
| Objection handling | | |
| POC scoping | | |
| Executive pitch | | |

**Hidden pains surfaced:** _____ / _____

**Overall assessment:**

- [ ] Certified — ready to lead Elastic Metrics customer conversations
- [ ] Conditional — ready with a more experienced SE present; re-evaluate in 30 days
- [ ] Not yet certified — specific areas to address before re-evaluation (note below)

**Areas to address before re-evaluation:**

**Behavioral commitment for next session:**

**Next evaluation date:**

---

## 1:1 Coaching Questions

Use these questions in 1:1 sessions to reinforce the skills between simulation sessions. These are diagnostic questions — the goal is to hear the rep reason through the topic, not to quiz them on memorized answers.

### Discovery

- "Walk me through the last Elastic Metrics discovery conversation you had with a customer. What did you learn that you didn't know going in?"
- "What discovery question do you find hardest to ask naturally? Why?"
- "If a customer tells you they use Prometheus, what's the next question you ask and why?"
- "How do you handle a customer who wants to skip discovery and jump straight to pricing?"

### Architecture

- "How would you explain Elastic TSDB to a platform engineer who knows Prometheus well? Don't use any product feature names."
- "A customer says 'we use Mimir and it's fine.' What architectural question do you ask next?"
- "What is the one architectural constraint in DIY Prometheus that you think is most consistently underestimated by customers?"
- "How does Elastic's tiering model map to the way observability data is actually accessed?"

### Cost Narrative

- "What are the three components of TCO for a metrics platform? Give me an example of each from a recent customer conversation."
- "A customer says their metrics stack is open source, so it's free. How do you respond?"
- "When do you introduce pricing in a discovery conversation, and why then?"
- "How do you handle a customer who asks for a cost comparison before you know their current spend?"

### Objection Handling

- "What is the migration objection you find hardest to handle? What's your current response? What would you change?"
- "What's the difference between a customer who won't evaluate Elastic because they are satisfied, and one who won't evaluate because they're risk-averse? How do you diagnose which one you're in?"
- "Walk me through your POC scoping process. What do you define before proposing it?"

### Executive Communication

- "Deliver your 30-second pitch for an engineering VP context. Go."
- "What's the first thing you say after the pitch when the executive responds?"
- "How do you handle an executive who names a competitor in their response to your pitch?"

---

## Common Coaching Issues and Recommended Interventions

### Issue: Rep pitches before discovering

**Symptoms:** Discovery questions asked after product statements; rep introduces Elastic features in the first five minutes; persona player did not need to ask a follow-up question because the rep kept talking.

**Coaching intervention:** Run Exercise 2 from `discovery-discipline.md` (Pain without pitch) until the rep can run a 15-minute conversation without mentioning product. This is the most common issue and the most important to fix.

---

### Issue: Rep cannot articulate architecture without feature names

**Symptoms:** Responses to "how does that work?" begin with "Elastic has a feature called..." rather than "architecturally, the way Elastic handles this is..."

**Coaching intervention:** Assign Exercise 3 from `architecture-differentiation.md` (Counter-positioning) with the constraint that no product feature name may be used. Review output together.

---

### Issue: Rep uses savings claims without customer data

**Symptoms:** Statements like "customers typically see 30–40% reduction" without qualification; cost comparisons made before customer's current spend is established.

**Coaching intervention:** Role-play the cost quantification exercise (four steps in `cost-narrative.md`) until the rep can lead the customer through their own cost picture before introducing any Elastic pricing.

---

### Issue: Rep argues objections rather than handling them

**Symptoms:** Rep becomes defensive; repeats the same point louder; persona player becomes more resistant rather than more curious.

**Coaching intervention:** Run Exercise 1 from `migration-objection-handling.md` (Objection labeling) until the rep can identify the category of each objection before responding. Categorical identification forces a pause that prevents reflexive argument.

---

### Issue: Rep executive pitch is over 30 seconds or feature-focused

**Symptoms:** Pitch contains more than two product capability references; runs 45+ seconds; uses phrases like "single pane of glass."

**Coaching intervention:** Record the rep delivering the pitch. Play it back together. Identify every product feature name and every second over 30. Rebuild the pitch removing those elements. Repeat until the recorded version meets the standard.

---

## Certification Recommendation Before Customer-Facing Positioning

The following situations require manager certification before a rep leads the conversation:

- First Elastic Metrics discovery call (any customer)
- Any conversation where Datadog, Grafana, or Prometheus is the named incumbent
- Any executive-level Elastic Metrics conversation
- Any POC kickoff for a metrics workload

For existing Elastic platform customers where metrics is an expansion conversation (not a competitive replacement), conditional certification is sufficient — the rep may lead with an experienced SE present on the first call.

For accounts where the rep has already led a successful metrics POC, recertification is at the manager's discretion and should occur at least annually.

---

## Recertification

Recertification is required in the following situations:

- Twelve months have passed since initial certification
- A material change to Elastic Metrics product capabilities or competitive landscape
- A lost deal where post-mortem identifies a skills gap in the sales motion

Recertification uses the same process as initial certification but may use a different simulator to avoid rep familiarity bias.
