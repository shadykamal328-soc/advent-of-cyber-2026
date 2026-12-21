# Day 07: Home (Page) Alone (Web basics)

| | |
|---|---|
| **Room** | [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an) |
| **Released** | 2026-12-07 |
| **Track** | 🔵 Blue (understanding the web, to investigate a phishing URL) |
| **Topic** | How the web works: HTML, CSS, JavaScript, DNS, HTTP, URL anatomy |
| **Tools** | Firefox, page source (TryHackMe AttackBox) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
The email that emptied Wareville carried a link: `https://tbfc-holiday-2026.thm/confirm`. The attackers took the live page down, but a saved copy remained. The task is to take the page and its URL apart, understand how the web actually works, and get closer to who built it.

## 2. Objective
Learn the building blocks of a web page and how a browser turns a URL into a rendered page, then use that understanding to investigate the phishing site.

## 3. Investigation

### Step 1: The three pillars of a web page
A browser builds every page from three languages:

| Language | Role | Example |
|----------|------|---------|
| **HTML** | **Structure** — what each piece of content *is* | `<h1>`, `<p>`, `<img>` |
| **CSS** | **Style** — colours, fonts, sizes, layout | `h1 { color: red; }` |
| **JavaScript** | **Behaviour** — interactivity, pop-ups, sending data | form handlers, animations |

Viewing the saved page's source showed the HTML structure of the fake "confirm" form, and the CSS controlling its look (including the background colour defined as a hex value in the `<style>` block).

### Step 2: What the phishing page actually did
The page was a simple **credential/intel harvesting form**. When a victim clicked *Confirm*, everything they entered — the tools their employer uses, the security software installed, their role — was sent to the attackers. A convincing front end over a form that quietly exfiltrates what you type.

### Step 3: How the browser reaches a site
Opening a URL is not one step. For `https://tbfc-holiday-2026.thm/confirm`:

1. **DNS resolution** — the domain name `tbfc-holiday-2026.thm` is translated into an IP address (e.g. `10.10.87.42`). Machines route on IPs, not names.
2. **Connect** — the browser connects to that IP.
3. **HTTP request** — the browser asks for the `/confirm` page.
4. **HTTP response** — the server returns the HTML, CSS and JavaScript.
5. The browser **renders** it into the page you see.

### Step 4: Anatomy of a URL
Breaking the link into its parts is what turns a suspicious string into evidence:

```
https://  tbfc-holiday-2026.thm  /confirm
  │              │                   │
scheme        domain              path
```

- **Scheme** (`https`) — the protocol.
- **Domain** — the name a defender checks against known-good domains. A lookalike or newly-registered domain is a red flag.
- **Path** — the specific page requested on that server.

The domain is the key artefact: `tbfc-holiday-2026.thm` is not TBFC's real domain, which is exactly how the phishing email fooled people.

## 4. Findings
The attack needed no exploit — just a believable page on a lookalike domain and a form that sent whatever victims typed back to the attackers. Understanding HTML/CSS/JS and the DNS → HTTP request/response flow is what lets an analyst read a saved phishing page, identify the harvesting form, and extract the indicators (domain, path, destination).

## 5. Detection and defense
- **Log sources:** DNS logs, web proxy logs, email gateway logs.
- **Detection ideas:**
  - DNS requests for **newly-registered or lookalike domains** (`tbfc-holiday-2026.thm` vs the real TBFC domain).
  - Outbound POSTs from user browsers to unknown domains carrying form data.
  - Email links whose displayed text and real `href` domain differ.
- **Prevention:**
  - Email-gateway URL rewriting and reputation filtering.
  - DNS filtering to block known-bad and freshly-registered domains.
  - User training to inspect the **domain**, not just the look of a page.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Collection | Input Capture (web form) | T1056 |
| Reconnaissance | Gather Victim Host/Org Information | T1592 / T1591 |

## 7. Key takeaways
1. A web page is **HTML (structure) + CSS (style) + JS (behaviour)**.
2. A browser turns a URL into a page via **DNS → connect → HTTP request → response → render**.
3. In a phishing URL, the **domain** is the artefact that matters most.

## 8. How this applies to SOC Tier 1 work
Most phishing triage comes down to reading a URL and a page correctly. Knowing the request/response flow tells an analyst which log to check (DNS for the domain, proxy for the POST), and reading page source reveals what a form really does with the data. This day sets up the rest of the web-attack week (Days 8–10) and connects directly to the phishing analysis a SOC does daily.
