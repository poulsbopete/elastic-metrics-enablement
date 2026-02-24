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

## Generating Links for All Three Simulators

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

Datadog Enterprise: [open in AI Studio](<datadog link here>)
OSS Prometheus Defender: [open in AI Studio](<oss-prometheus link here>)
FinOps Pressure: [open in AI Studio](<finops link here>)

How to use: Open the link, read the persona card in simulators/<file>.md (skip hidden pains), then send your opening statement.
```

---

## Updating Prompts

When simulator content is updated (new objection patterns, revised persona details, additional hidden pains), the deep links must be regenerated. Deep links are static — they embed the prompt text at the time of generation. A link generated before an update will use the old prompt text.

Assign link regeneration as part of the update process whenever simulator files are modified.
