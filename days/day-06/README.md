# Day 06: hLLM Alone (LLM fundamentals for security)

| | |
|---|---|
| **Room** | [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t) |
| **Released** | 2026-12-06 |
| **Track** | 🔵 Blue (using AI to support SOC work) |
| **Topic** | How LLMs generate text, hallucination, LLM-assisted phishing analysis and research |
| **Tools** | ELF and AIDE (the room's AI assistants) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
One phishing campaign emptied Wareville in a morning: hundreds of emails, each personalised with the employee's name, role and manager. No person writes hundreds of tailored emails at once. A **large language model** does. The task is to understand how that machine works, then turn the same technology around and use it for defence.

## 2. Objective
Understand how LLMs produce text and where they fail, then use an AI assistant for two everyday SOC tasks: **analysing a phishing email** and **researching an unfamiliar target to protect**.

## 3. Investigation

### Step 1: How an LLM writes
An LLM does not think or look facts up. It **predicts**. Given everything written so far, it picks the most probable next piece of text (a *token*, roughly a word), appends it, re-reads the whole message and repeats until the output is complete. That is *next-token prediction*.

It sounds like a real HR team because real HR emails are what it learned from. Fed a name and a job title, it produced a personalised, believable email, at scale.

### Step 2: The transformer and attention
Modern LLMs use the **transformer** architecture. Unlike older models that read left to right, a transformer considers every word in relation to every other word at once (**attention**). That is why each phishing email stayed consistent from greeting to sign-off: the right name, role and manager throughout.

### Step 3: The catch, hallucination
Because the model predicts *probable* text rather than retrieving facts, it can produce a confident answer that is wrong: a phone number that does not exist, a policy never written, a statistic from nowhere. This is a side effect of how the technology works, not a bug that will be patched. **Fluent is not the same as accurate.**

### Step 4: LLM for email analysis
Using AIDE (the SOC's AI assistant), I gave a clear instruction first, then the email:

```
I will send you an email. Analyse whether it is phishing and explain why.
```

AIDE flagged the classic indicators:
- A **lookalike sender domain**, one letter off the real town domain, so it looks trusted at a glance.
- **Too-good-to-be-true bait** (a fully paid month off plus a gift).
- **Urgency** ("before this Friday").
- A **link to an external confirmation page** (the site investigated on Day 7).

### Step 5: LLM for security research (multi-stage prompting)
To protect Wareville Harbour, a target McSkidy had never defended, I asked in stages rather than one big question:

1. *What is Wareville Harbour?* (how it operates)
2. *What services are most critical to protect there?* (priorities)
3. *How can attackers exploit each of these services?* (what to prepare for)

Building understanding step by step makes it possible to **spot hallucinations** and steer the model, instead of blindly trusting an answer on a topic you don't know. AIDE answered from Wareville's internal documentation it was connected to, the same way real assistants use connectors to Drive, email or Teams.

## 4. Findings
The same technology that mass-produced the phishing campaign is a strong defensive tool: it triages emails in seconds and speeds up research. Its weakness is the same in both directions: it generates plausible text, so every output has to be **verified** by someone who understands the topic.

## 5. Detection and defense
- **AI-written phishing removes the old tells.** Spelling mistakes and clumsy grammar are no longer reliable signals. Analysts should lean on what an LLM cannot fake as easily:
  - **Sender domain and authentication** (SPF, DKIM, DMARC results; lookalike domains).
  - **Link and landing-page analysis** (real `href` vs displayed text, domain age, reputation).
  - **Context** (an unusual request, urgency, a reward that bypasses normal process).
- **Using LLMs safely in a SOC:**
  - Treat output as a **lead, not a verdict**; confirm indicators in the logs and tools.
  - Never paste sensitive data (credentials, customer data, internal IOCs under NDA) into public AI tools.
  - Use multi-stage prompting and ask for sources when possible.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Resource Development | Obtain Capabilities: Artificial Intelligence | T1588.007 |
| Reconnaissance | Gather Victim Identity Information | T1589 |

## 7. Key takeaways
1. An LLM **predicts the next token**; it does not understand or verify.
2. **Hallucination** is built into how LLMs work; confident output still needs checking.
3. AI makes phishing fluent and personalised, so **domain, authentication and link analysis** matter more than spelling.
4. LLMs are a force multiplier for analysts when used with **clear, staged prompts** and verification.

## 8. How this applies to SOC Tier 1 work
SOC teams already use LLMs to summarise alerts, explain unfamiliar scripts and triage phishing at volume. A Tier 1 analyst who knows how these models work can use them to move faster, while knowing exactly where not to trust them, and can recognise that a perfectly written email is no longer evidence of a legitimate one.
