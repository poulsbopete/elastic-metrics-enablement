# Skill: Executive 30-Second Pitch

**Skill area:** Executive communication  
**Prerequisites:** All other skills  
**Time to complete this skill:** 20 minutes

---

## Objective

To deliver a crisp, technically grounded, outcome-oriented summary of Elastic Metrics in 30 seconds or less — in the context of an executive who has not asked for a product pitch and will not tolerate one.

The 30-second pitch is not a demo. It is not an overview. It is a single, precisely delivered statement that gives an executive enough to decide whether to engage further, redirect to their team, or disengage — in under half a minute.

---

## What Good Looks Like

A strong executive pitch:

- Opens with a business outcome, not a product capability
- Names the specific problem in terms the executive recognizes as theirs
- Differentiates without referencing competitors by name (unless asked)
- Ends with a clear question or statement that invites the executive's perspective
- Is 30 seconds or less when delivered at a normal speaking pace (approximately 75–90 words)

A strong pitch does not:

- Open with "Elastic is a company that..."
- Use the phrase "end-to-end" or "single pane of glass"
- Include product version numbers or feature names
- Sound like it is being read from memory

---

## The Pitch Structure

The pitch has three components, each exactly one sentence.

**Sentence 1: The problem they recognize**  
Name the operational or business problem that Elastic Metrics solves. Make it specific enough to be real, general enough to land across personas.

**Sentence 2: The architectural reason this is different**  
State what Elastic does differently, in terms of system behavior rather than feature names.

**Sentence 3: The invitation**  
Ask a question or make a statement that opens a door for the executive to engage without creating obligation.

---

## Pitch Variants by Persona

### VP of Engineering / CTO

"Observability costs in modern cloud-native environments tend to grow faster than the infrastructure they monitor — custom metrics pricing, engineering overhead for self-hosted backends, and the friction of correlating three separate tools during an incident. Elastic stores metrics, logs, and traces in a single platform with a unified query layer, which changes both the operational model and the cost structure. Is that a problem you're experiencing right now, or is your team ahead of it?"

**Why this works:** It frames the problem in business terms (cost, operational model), uses architectural language rather than product features, and ends with a non-pressuring question that surfaces whether the problem is live.

---

### VP of Infrastructure / Platform Engineering

"Most teams running metrics at scale end up managing a system to manage their system — Thanos on top of Prometheus, or a Datadog contract that requires constant cardinality discipline. Elastic's TSDB storage model handles high-cardinality metrics natively and supports downsampling and long-term tiered retention without a separate pipeline. Has cardinality or retention been a constraint in your environment, or is that under control?"

**Why this works:** It speaks to the operational burden these teams know (running a system to manage a system), references the specific architectural mechanism (TSDB), and closes with a diagnostic question.

---

### CFO / VP of Finance (FinOps context)

"Observability is one of the fastest-growing line items in cloud-native infrastructure budgets, and the pricing models of most metrics tools are designed to grow with data volume in ways that are hard to predict or control. Elastic's infrastructure-based pricing doesn't scale with cardinality or data volume, which makes cost more predictable as environments grow. Are you seeing observability spend as a controlled line item or is it becoming a variable that's harder to forecast?"

**Why this works:** It anchors immediately on what a CFO cares about (cost predictability, budget control), distinguishes Elastic's model without naming competitors, and invites a diagnostic response.

---

### CISO / VP of Security (unified platform angle)

"Security teams increasingly need to correlate infrastructure metrics with security signals — anomalous CPU spikes alongside unusual outbound traffic, for example — and most observability platforms are not designed to support that kind of cross-signal query. Elastic stores security, operations, and infrastructure data in the same platform with a unified query layer, which means security investigations can pull metrics alongside log and alert data in a single query. Is cross-signal correlation something your team has been trying to solve?"

**Why this works:** It grounds the pitch in a security-specific workflow rather than a product capability, and ends with a question that qualifies interest without presupposing a need.

---

## Delivery Notes

**Pace.** 30 seconds at normal pace is approximately 75–90 words. Practice until you can deliver it without rushing. If you are rushing, you are either over-length or under-rehearsed.

**The pause.** After the final question, stop talking. Silence is not a failure. An executive who responds with silence is processing. An executive who responds immediately has an opinion you should hear.

**Name-dropping.** Do not name competitors in an executive pitch unless the executive names them first. If the executive says "we use Datadog," you may respond directly to that context. Opening with competitor names is adversarial and positions you as a sales pitch, not a peer.

**Context adaptation.** These are templates, not scripts. Adapt the specific problem statement to what you know about the executive's company, industry, or recent public statements. A pitch that references their actual scale or recent funding environment lands materially better than a generic one.

**Handoff.** The pitch is not designed to close the conversation — it is designed to open it. After the executive's response, shift to discovery mode. The pitch is the entry point.

---

## Common Mistakes

**Reading it.** An executive can tell when a pitch is being recited. If you cannot deliver the pitch from memory, you have not practiced enough.

**Adding qualifications.** "Elastic is kind of like a unified platform where you can kind of store metrics and also logs..." Qualifications signal uncertainty. State the position clearly and be prepared to defend it.

**Feature-listing.** If your 30 seconds contains more than one product capability name, it has become a feature tour. Strip it back to one architectural statement.

**Not listening after the pitch.** The pitch generates a response. The response contains information. Take notes mentally. Your next statement should address what the executive just said.

**Delivering it when it is not appropriate.** If you are in the middle of a technical deep-dive with an engineering team, launching into an executive pitch is tone-deaf. Know when to deploy it.

---

## Practice Exercises

**Exercise 1: Timed delivery**  
Record yourself delivering all four pitch variants. Review the recordings. Identify where you rush, qualify unnecessarily, or lose eye contact (if video). Repeat until all four come in under 30 seconds and sound natural.

**Exercise 2: The interruption**  
Practice delivering the pitch with a peer who interrupts after sentence one with a question or objection. Practice responding and returning to the pitch structure without losing the thread.

**Exercise 3: The cold elevator**  
Without any context, a peer says "Tell me about Elastic Metrics." Deliver the appropriate pitch variant based on the peer's stated role (given to you five seconds before the exercise). This practices rapid persona identification and variant selection.

**Exercise 4: Personalization**  
Pick a real company in your territory. Research one public statement about their infrastructure, observability, or cost management. Adapt the relevant pitch variant to reference that specific context. Deliver it to a peer. Assess whether the personalization made it land differently.
