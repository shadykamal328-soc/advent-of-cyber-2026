# Day 03: Gone Phishing (Phishing Awareness)

| | |
|---|---|
| **Room** | [Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet) |
| **Released** | 2026-12-03 |
| **Track** | 🔵 Blue |
| **Topic** | Phishing email analysis |
| **Tools** | Simulated mailbox (in-room) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
A single email persuaded almost everyone in Wareville to pack up and leave. No computer was hacked; the email simply talked its way past people. McSkidy had to work through the same inbox, separate real messages from phishing, and work out how the scam succeeded.

## 2. Objective
Classify each email as **legitimate** or **phishing** using evidence, and be able to explain the verdict, which is exactly what a SOC analyst does with a user-reported email.

## 3. Investigation

### Step 1: Why phishing works
Phishing attacks people, not software. It relies on authority, urgency, curiosity and reward ("You've won a prize!"). The room compares it to the fake-invoice fraud that cost large companies millions: no malware, just a convincing request.

### Step 2: Reading the red flags, in order
For every email I followed the same checklist:
1. **Sender:** expand it and read the **real address**, not the friendly display name. Look for lookalike domains.
2. **Link:** hover over it (or long-press on mobile) to see where it **really** goes, and compare that with the text shown.
3. **Greeting:** generic ("Dear customer") versus personal.
4. **Urgency and pressure:** deadlines, threats, "act now".
5. **The offer or request:** too good to be true, or an unusual request for money, credentials or a download.

### Step 3: The twist: not everything is a trap
Some urgent, alarming emails were **real**, and some polished emails with perfect grammar were **fake**. Tone and spelling are weak signals. The strong signals are a **mismatched sender domain** and a **mismatched link destination**. Phishing can even come from a **real, compromised mailbox**, so an unexpected request still needs checking through a second channel.

### Step 4: The verdicts
After each call, the inbox revealed the hidden red flags and explained the verdict. Passing the score threshold produced the flag (not included).

## 4. Findings
- The email that emptied the town relied on the oldest tricks: a trusted-looking sender, urgency and a link that did not go where it claimed.
- Judging the **sender and the destination**, not the mood of the message, was what reliably separated real emails from phishing.

## 5. Detection and defense
- **Log sources:** email gateway logs, SPF/DKIM/DMARC results in message headers, proxy and DNS logs for clicks, the reported-phishing mailbox.
- **Detection ideas:**
  - Lookalike sender domains (typosquatting) against the organisation's real domains.
  - DMARC failures on mail claiming to be from internal or trusted senders.
  - Many users receiving the same message → search the gateway and purge it from every mailbox.
  - Proxy hits on a newly registered domain right after delivery → someone clicked.
- **Prevention:** enforced DMARC, link rewriting and sandboxing, external-sender banners, MFA (so stolen credentials are not enough), and a one-click "Report phishing" button for users.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Execution | User Execution: Malicious Link | T1204.001 |
| Reconnaissance | Phishing for Information | T1598 |

## 7. Key takeaways
1. **Verify the source, verify the destination, then verify the request.**
2. Grammar and tone are weak signals. **Domains and URLs** are strong signals.
3. When in doubt, **report, don't click**, and confirm through a channel you already trust.

## 8. How this applies to SOC Tier 1 work
User-reported phishing is one of the highest-volume queues in any SOC. The Tier 1 workflow is: analyse the headers (sender, Return-Path, SPF/DKIM/DMARC), extract and check the URLs and attachments against threat intel, decide on a verdict, then scope it (who else received it, and did anyone click?) and contain it (purge, block the domain, reset credentials if needed). This room trains the first and most important part: reaching a correct verdict from evidence.
