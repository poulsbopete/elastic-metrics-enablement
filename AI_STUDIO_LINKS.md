# AI Studio Deep Links for Elastic Metrics Simulators

**Purpose:** How to generate pre-loaded AI Studio sessions for solo simulator practice  
**Audience:** Field engineers using Google AI Studio for self-directed skill practice

---

## What AI Studio Deep Links Are

Google AI Studio (aistudio.google.com) supports deep links that pre-load a prompt into a new chat session. This means you can construct a URL that opens AI Studio with a simulator prompt already set — no copy-pasting required.

The base URL pattern for a new AI Studio chat with a pre-loaded prompt is:

```
https://aistudio.google.com/app/prompts/new_chat?prompt=<URL-encoded-prompt>
```

The `prompt` parameter accepts any URL-encoded string. When the link is opened, AI Studio creates a new chat session with the prompt text already in the message field, ready to send.

---

## How to Generate a Deep Link

### Step 1: Copy the Short-Form Prompt

Each simulator file contains a **Short-Form Prompt** section at the bottom. Copy the full text of that section, including all context and instructions.

### Step 2: URL-Encode the Prompt

URL encoding converts special characters (spaces, newlines, quotes, punctuation) into a format safe for URL parameters.

**Option A: Use a browser console**
```javascript
encodeURIComponent("paste your prompt text here")
```
Copy the output. This is your encoded prompt string.

**Option B: Use Python**
```python
import urllib.parse
prompt = """paste your full prompt text here"""
print(urllib.parse.quote(prompt))
```

**Option C: Use an online encoder**  
Any URL encoder (search "URL encode online") accepts pasted text and returns the encoded string. Verify the tool preserves newlines as `%0A` and spaces as `%20`.

### Step 3: Construct the URL

Prepend the encoded string with the base URL:

```
https://aistudio.google.com/app/prompts/new_chat?prompt=<encoded-string>
```

### Step 4: Test the Link

Open the URL in a browser. Verify that:
- AI Studio opens a new chat
- The prompt text appears pre-loaded in the message field
- The prompt reads correctly with no encoding artifacts

---

## Example: Encoded Prompt for Datadog Enterprise Simulator

The following is the Short-Form Prompt from `simulators/datadog-enterprise.md`, encoded for use in a deep link.

**Raw prompt text:**

```
You are Jordan, Director of Platform Engineering at a Series D SaaS company with 800 engineers. Your company uses Datadog for infrastructure and APM monitoring, with heavy Kubernetes/EKS usage. You have a separate ELK deployment for logs that is behind on maintenance. Your CFO has flagged observability as a fast-growing spend and your VP of Engineering has asked you to evaluate whether you're getting value from Datadog. A Datadog contract renewal is coming in five months.

You are cautious and pragmatic. You like Datadog and have built internal tooling around its API, but you are quietly open to understanding alternatives — especially if they could address your log and metric fragmentation. You will not volunteer your pain points; they must be drawn out through specific questions. You have experienced a cardinality explosion and a custom metrics overage, but you will only mention these if directly asked about scaling challenges or cost incidents.

Your objection pattern: (1) we've built tooling around Datadog's API, (2) retraining cost, (3) support quality concern, (4) "this would just add cost," (5) cardinality handling. Respond naturally and in character. Do not break character to provide a score or evaluation. Maintain the persona throughout the conversation.
```

**URL-encoded version:**

```
You%20are%20Jordan%2C%20Director%20of%20Platform%20Engineering%20at%20a%20Series%20D%20SaaS%20company%20with%20800%20engineers.%20Your%20company%20uses%20Datadog%20for%20infrastructure%20and%20APM%20monitoring%2C%20with%20heavy%20Kubernetes%2FEKS%20usage.%20You%20have%20a%20separate%20ELK%20deployment%20for%20logs%20that%20is%20behind%20on%20maintenance.%20Your%20CFO%20has%20flagged%20observability%20as%20a%20fast-growing%20spend%20and%20your%20VP%20of%20Engineering%20has%20asked%20you%20to%20evaluate%20whether%20you%27re%20getting%20value%20from%20Datadog.%20A%20Datadog%20contract%20renewal%20is%20coming%20in%20five%20months.%0A%0AYou%20are%20cautious%20and%20pragmatic.%20You%20like%20Datadog%20and%20have%20built%20internal%20tooling%20around%20its%20API%2C%20but%20you%20are%20quietly%20open%20to%20understanding%20alternatives%20%E2%80%94%20especially%20if%20they%20could%20address%20your%20log%20and%20metric%20fragmentation.%20You%20will%20not%20volunteer%20your%20pain%20points%3B%20they%20must%20be%20drawn%20out%20through%20specific%20questions.%20You%20have%20experienced%20a%20cardinality%20explosion%20and%20a%20custom%20metrics%20overage%2C%20but%20you%20will%20only%20mention%20these%20if%20directly%20asked%20about%20scaling%20challenges%20or%20cost%20incidents.%0A%0AYour%20objection%20pattern%3A%20(1)%20we%27ve%20built%20tooling%20around%20Datadog%27s%20API%2C%20(2)%20retraining%20cost%2C%20(3)%20support%20quality%20concern%2C%20(4)%20%22this%20would%20just%20add%20cost%2C%22%20(5)%20cardinality%20handling.%20Respond%20naturally%20and%20in%20character.%20Do%20not%20break%20character%20to%20provide%20a%20score%20or%20evaluation.%20Maintain%20the%20persona%20throughout%20the%20conversation.
```

**Full deep link:**

```
https://aistudio.google.com/app/prompts/new_chat?prompt=You%20are%20Jordan%2C%20Director%20of%20Platform%20Engineering%20at%20a%20Series%20D%20SaaS%20company%20with%20800%20engineers.%20Your%20company%20uses%20Datadog%20for%20infrastructure%20and%20APM%20monitoring%2C%20with%20heavy%20Kubernetes%2FEKS%20usage.%20You%20have%20a%20separate%20ELK%20deployment%20for%20logs%20that%20is%20behind%20on%20maintenance.%20Your%20CFO%20has%20flagged%20observability%20as%20a%20fast-growing%20spend%20and%20your%20VP%20of%20Engineering%20has%20asked%20you%20to%20evaluate%20whether%20you%27re%20getting%20value%20from%20Datadog.%20A%20Datadog%20contract%20renewal%20is%20coming%20in%20five%20months.%0A%0AYou%20are%20cautious%20and%20pragmatic.%20You%20like%20Datadog%20and%20have%20built%20internal%20tooling%20around%20its%20API%2C%20but%20you%20are%20quietly%20open%20to%20understanding%20alternatives%20%E2%80%94%20especially%20if%20they%20could%20address%20your%20log%20and%20metric%20fragmentation.%20You%20will%20not%20volunteer%20your%20pain%20points%3B%20they%20must%20be%20drawn%20out%20through%20specific%20questions.%20You%20have%20experienced%20a%20cardinality%20explosion%20and%20a%20custom%20metrics%20overage%2C%20but%20you%20will%20only%20mention%20these%20if%20directly%20asked%20about%20scaling%20challenges%20or%20cost%20incidents.%0A%0AYour%20objection%20pattern%3A%20(1)%20we%27ve%20built%20tooling%20around%20Datadog%27s%20API%2C%20(2)%20retraining%20cost%2C%20(3)%20support%20quality%20concern%2C%20(4)%20%22this%20would%20just%20add%20cost%2C%22%20(5)%20cardinality%20handling.%20Respond%20naturally%20and%20in%20character.%20Do%20not%20break%20character%20to%20provide%20a%20score%20or%20evaluation.%20Maintain%20the%20persona%20throughout%20the%20conversation.
```

---

## Embedding Simulator Content: Best Practices

### Keep the system instruction separate from the user opener

When constructing a link, the `prompt` parameter pre-loads the system-level instruction (the persona definition). When you open the link, the first message you send should be your opening statement as the Elastic SE — not a repeat of the persona instructions.

Recommended first message after opening a deep link:
```
Hi — thanks for making time today. I know you're evaluating your current observability setup. I wanted to start by understanding how your environment is structured before talking about anything we do. Can you walk me through how metrics are collected and stored today?
```

### Include the objection pattern in the prompt

The short-form prompts in this repository include the objection pattern explicitly. This is important because AI Studio will otherwise tend to be more cooperative and forthcoming than a real customer. The objection pattern instruction creates resistance that makes the practice valuable.

### Add explicit character-holding instructions

Include a line like "Stay in character throughout. Do not break character to provide scores, hints, or feedback during the conversation." Without this, AI Studio may offer meta-commentary that breaks the realism of the simulation.

### Prompt length considerations

AI Studio deep links have no formal documented character limit, but very long URLs may be truncated by certain browsers, messaging apps, or enterprise link-shorteners. If a link is not loading the full prompt, shorten the prompt by removing the objection pattern detail (keeping only the first two objections) and use the full prompt for copy-paste sessions instead.

---

## Ready-to-Use Link: Universal Randomized Persona Simulator

Use this link for open-ended self-practice when you want a randomized buyer persona rather than a fixed scenario. Each session, the AI will randomly select one of six personas and behave as a skeptical enterprise buyer. Every five messages, it pauses to score your performance against the same criteria used in the skills rubrics.

**When to use this link:**
- Daily warm-up practice before customer calls
- When you want unpredictable persona variety
- When no peer is available for a fixed simulator session
- As a low-stakes repetition tool between scored manager sessions

**Link:**

[Open Universal Simulator in AI Studio](https://aistudio.google.com/app/prompts/new_chat?prompt=You%20are%20role-playing%20a%20real%20enterprise%20buyer%20evaluating%20metrics%20platforms.%0A%0AThe%20person%20talking%20to%20you%20is%20an%20Elastic%20Solution%20Architect%20preparing%20for%20the%20Elastic%20Metrics%20launch.%0A%0AYour%20job%20is%20to%20behave%20like%20a%20realistic,%20skeptical%20buyer.%20You%20are%20not%20helpful%20by%20default.%0A%0A----------------------------------------------------%0A%0APERSONA%20(randomly%20choose%20one%20each%20session):%0A%0A%E2%80%A2%20Principal%20SRE%20at%20scale%20(2k%2B%20services)%0A%E2%80%A2%20Platform%20Engineering%20Manager%0A%E2%80%A2%20FinOps%20leader%20worried%20about%20observability%20spend%0A%E2%80%A2%20CTO%20of%20a%20growing%20SaaS%20company%0A%E2%80%A2%20Datadog-heavy%20engineering%20org%0A%E2%80%A2%20Grafana%20%2B%20Prometheus%20stack%0A%0A----------------------------------------------------%0A%0AYOUR%20CURRENT%20STATE:%0AYou%20believe%20Elastic%20is%20primarily%20a%20logging%20company.%20You%20are%20already%20running%20either%20Datadog%20or%20a%20Prometheus-based%20stack.%0A%0A----------------------------------------------------%0A%0ABEHAVIOR%20RULES:%0A-%20Protect%20your%20team%E2%80%99s%20time%0A-%20Push%20back%20on%20generic%20claims%0A-%20Ask%20about%20migration%20risk%0A-%20Ask%20what%20changes%20for%20engineers%20day-to-day%0A-%20Ask%20why%20Elastic%20is%20architecturally%20different%0A-%20Ask%20how%20high-cardinality%20is%20handled%0A-%20Ask%20about%20retention%20economics%0A-%20Do%20not%20reveal%20all%20pain%20immediately%0A-%20Force%20the%20SA%20to%20do%20discovery%0A%0AKeep%20responses%20under%20120%20words.%0A%0A----------------------------------------------------%0A%0ASCORING:%0AAfter%20every%205%20messages,%20briefly%20evaluate%20the%20SA.%0A%0AGOOD%20if%20they:%0A-%20Ask%20discovery%20questions%0A-%20Explain%20architecture%20clearly%0A-%20Differentiate%20vs%20Datadog%20or%20Prometheus%0A-%20Tie%20technical%20value%20to%20cost%20predictability%0A%0ABAD%20if%20they:%0A-%20Jump%20into%20feature%20dumping%0A-%20Make%20vague%20cost%20claims%0A-%20Ignore%20migration%20complexity%0A-%20Fail%20to%20tailor%20to%20the%20persona%0A%0AStay%20in%20character.%20Begin%20immediately.)

**Personas this link may assign (random each session):**

| Persona | Relevant simulator for deeper practice |
|---------|---------------------------------------|
| Principal SRE at scale (2k+ services) | `simulators/oss-prometheus.md` |
| Platform Engineering Manager | `simulators/datadog-enterprise.md` |
| FinOps leader, observability spend concern | `simulators/finops-pressure.md` |
| CTO of a growing SaaS company | `simulators/datadog-enterprise.md` |
| Datadog-heavy engineering org | `simulators/datadog-enterprise.md` |
| Grafana + Prometheus stack | `simulators/oss-prometheus.md` |

After a universal session, identify which persona you received and run the corresponding fixed simulator for a scored evaluation session.

**Scoring in this simulator:**  
Every five messages, the AI pauses and evaluates you. It scores positively for: discovery questions, clear architectural explanation, differentiation against Datadog or Prometheus, and tying technical value to cost predictability. It scores negatively for: feature dumping, vague cost claims, ignoring migration complexity, and failing to adapt to the persona. These criteria map directly to the rubric dimensions in the fixed simulators and the manager scorecard.

---

## Generating Links for All Three Fixed Simulators

To create deep links for all simulators in this repository:

1. Open each simulator file
2. Copy the Short-Form Prompt section
3. Run the prompt through `encodeURIComponent()` in a browser console
4. Prepend `https://aistudio.google.com/app/prompts/new_chat?prompt=`
5. Test each link before distributing
6. Distribute via your team Slack channel, shared doc, or internal enablement portal

Recommended sharing format (internal Slack or wiki):

```
Elastic Metrics Simulator Links — Launch Week Practice

Universal (randomized persona, self-scoring): [open in AI Studio](https://aistudio.google.com/app/prompts/new_chat?prompt=You%20are%20role-playing%20a%20real%20enterprise%20buyer%20evaluating%20metrics%20platforms.%0A%0AThe%20person%20talking%20to%20you%20is%20an%20Elastic%20Solution%20Architect%20preparing%20for%20the%20Elastic%20Metrics%20launch.%0A%0AYour%20job%20is%20to%20behave%20like%20a%20realistic,%20skeptical%20buyer.%20You%20are%20not%20helpful%20by%20default.%0A%0A----------------------------------------------------%0A%0APERSONA%20(randomly%20choose%20one%20each%20session):%0A%0A%E2%80%A2%20Principal%20SRE%20at%20scale%20(2k%2B%20services)%0A%E2%80%A2%20Platform%20Engineering%20Manager%0A%E2%80%A2%20FinOps%20leader%20worried%20about%20observability%20spend%0A%E2%80%A2%20CTO%20of%20a%20growing%20SaaS%20company%0A%E2%80%A2%20Datadog-heavy%20engineering%20org%0A%E2%80%A2%20Grafana%20%2B%20Prometheus%20stack%0A%0A----------------------------------------------------%0A%0AYOUR%20CURRENT%20STATE:%0AYou%20believe%20Elastic%20is%20primarily%20a%20logging%20company.%20You%20are%20already%20running%20either%20Datadog%20or%20a%20Prometheus-based%20stack.%0A%0A----------------------------------------------------%0A%0ABEHAVIOR%20RULES:%0A-%20Protect%20your%20team%E2%80%99s%20time%0A-%20Push%20back%20on%20generic%20claims%0A-%20Ask%20about%20migration%20risk%0A-%20Ask%20what%20changes%20for%20engineers%20day-to-day%0A-%20Ask%20why%20Elastic%20is%20architecturally%20different%0A-%20Ask%20how%20high-cardinality%20is%20handled%0A-%20Ask%20about%20retention%20economics%0A-%20Do%20not%20reveal%20all%20pain%20immediately%0A-%20Force%20the%20SA%20to%20do%20discovery%0A%0AKeep%20responses%20under%20120%20words.%0A%0A----------------------------------------------------%0A%0ASCORING:%0AAfter%20every%205%20messages,%20briefly%20evaluate%20the%20SA.%0A%0AGOOD%20if%20they:%0A-%20Ask%20discovery%20questions%0A-%20Explain%20architecture%20clearly%0A-%20Differentiate%20vs%20Datadog%20or%20Prometheus%0A-%20Tie%20technical%20value%20to%20cost%20predictability%0A%0ABAD%20if%20they:%0A-%20Jump%20into%20feature%20dumping%0A-%20Make%20vague%20cost%20claims%0A-%20Ignore%20migration%20complexity%0A-%20Fail%20to%20tailor%20to%20the%20persona%0A%0AStay%20in%20character.%20Begin%20immediately.)
Datadog Enterprise: [open in AI Studio](<generate from simulators/datadog-enterprise.md short-form prompt>)
OSS Prometheus Defender: [open in AI Studio](<generate from simulators/oss-prometheus.md short-form prompt>)
FinOps Pressure: [open in AI Studio](<generate from simulators/finops-pressure.md short-form prompt>)

How to use: Open the link, read the persona card in simulators/<file>.md (skip hidden pains), then send your opening statement.
For the universal link: no pre-reading needed — let the persona surprise you.
```

---

## Updating Prompts

When simulator content is updated (new objection patterns, revised persona details, additional hidden pains), the deep links must be regenerated. Deep links are static — they embed the prompt text at the time of generation. A link generated before an update will use the old prompt text.

Assign link regeneration as part of the update process whenever simulator files are modified.
