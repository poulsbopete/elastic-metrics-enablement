# Skill: Using the Elastic Metrics Simulators

**Skill area:** Practice methodology  
**Prerequisites:** Complete `discovery-discipline.md` and `architecture-differentiation.md` first  
**Time to complete this skill:** 20 minutes

---

## Objective

To know how to run simulator sessions effectively — whether with a peer, a manager, or an AI assistant — so that practice sessions produce measurable improvement rather than repetition of existing habits.

---

## What the Simulators Are

Each simulator file defines a structured role-play scenario with:

- **Persona definition** — role, company profile, technical context, emotional state
- **Hidden pains** — information the persona knows but will not volunteer; must be uncovered through questioning
- **Objection patterns** — the objections this persona is likely to raise, in approximate order
- **Scoring rubric** — observable behaviors the evaluator scores, on a 1–4 scale per dimension
- **Short-form prompt** — a condensed version of the persona suitable for pasting into AI Studio

The simulators are not scripts. The persona player should improvise within the defined constraints. The point is to practice real conversation skills, not to rehearse a fixed exchange.

---

## What Good Simulator Practice Looks Like

A high-quality simulation session has these characteristics:

**Before the session:**
- The evaluator has read the full simulator file, including hidden pains
- The Elastic SE has read the relevant skill files but has NOT read the hidden pains section
- A time limit is agreed: 25–30 minutes for the simulation, 15 minutes for debrief

**During the simulation:**
- The Elastic SE leads with questions, not product features
- The persona player stays in character and only reveals hidden pains when the SE asks questions that would naturally surface them
- The evaluator takes notes against the scoring rubric in real time — do not wait until after

**During debrief:**
- Walk through the rubric scores out loud
- Identify one thing the SE did well (specific, not generic)
- Identify one thing the SE should change in the next session (specific, behavioral, actionable)
- Do not attempt to debrief every moment — focus on the highest-leverage point of failure

---

## Common Mistakes When Using Simulators

**Turning the simulation into a product demo.** The simulator is a discovery and positioning exercise, not a demo drill. If the SE is screen-sharing or narrating product features before understanding the customer's environment, the session has gone off track.

**The persona revealing hidden pains without being asked.** Hidden pains are called hidden for a reason. If the persona volunteers all context upfront, the SE is not practicing discovery — they are practicing pitch delivery.

**Skipping debrief or making it generic.** "Good job" is not a debrief. "You asked three questions in a row before pausing to listen, which put the persona on the defensive" is a debrief.

**Practicing with content you already know.** If you only run the Datadog simulator because you came from Datadog, you are avoiding the harder work. Run the simulator for the scenario you are least confident in.

**Running the same session twice without changing behavior.** If a second pass produces the same score on the rubric, the practice methodology is broken. Change one specific behavior before the next pass.

---

## Running Simulations with AI Studio

AI Studio can play the persona role for self-practice sessions. This is useful when no peer or manager is available, or for repeated individual practice before a live session.

To use AI Studio:

1. Open the relevant simulator file
2. Copy the **Short-form prompt** section at the bottom of the file
3. Paste it into AI Studio as the system prompt or first user message
4. Begin the conversation as you would in a real discovery call
5. After the session, manually score yourself against the rubric

Limitations of AI Studio practice:
- AI will not enforce hidden pains as strictly as a trained human persona player
- AI debrief quality depends on how specifically you ask for feedback
- AI cannot score you on non-verbal behaviors or pacing

See `AI_STUDIO_LINKS.md` for how to pre-load simulator prompts using deep links.

---

## Practice Exercises

**Exercise 1: Cold read**  
Give the simulator file to a peer (or AI Studio) without reading it yourself. Run a 20-minute discovery session. After the session, read the hidden pains section. Count how many hidden pains you uncovered through questioning versus how many you missed.

**Exercise 2: Objection gauntlet**  
Ask the persona player to raise every objection in the objection patterns section within the first 10 minutes, in rapid succession. Practice responding to each without becoming defensive or reverting to feature listing.

**Exercise 3: 5-question limit**  
Constrain yourself to five discovery questions total. This forces prioritization. After the session, evaluate whether your five questions were the highest-leverage questions available.

**Exercise 4: Reverse role**  
Play the persona yourself. This builds empathy for what the customer is experiencing and surfaces assumptions you did not know you were making.

---

## Session Logistics Reference

| Format | Participants | Recommended Duration | Debrief |
|--------|-------------|---------------------|---------|
| Peer practice | 2 SEs | 25 min sim + 15 min debrief | Peer self-scores |
| Manager coaching | SE + Manager | 25 min sim + 20 min debrief | Manager scores |
| AI Studio solo | 1 SE | 20 min sim + 10 min self-score | Self-assessment only |
| Team calibration | Full team observes 1 SE | 25 min sim + 30 min group debrief | Manager leads |
