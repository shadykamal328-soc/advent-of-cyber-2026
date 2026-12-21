# Day 08: Behind Every Door (Directory brute-forcing)

| | |
|---|---|
| **Room** | Behind Every Door (Advent of Cyber 2026) |
| **Released** | 2026-12-08 |
| **Track** | 🔴 Red (attack technique, written up from the defender's side) |
| **Topic** | Web content discovery, directory brute-forcing, exposed files |
| **Tools** | `gobuster`, Firefox (TryHackMe AttackBox) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules. The captured flag and the exposed password are blacked out in the screenshots.

## 1. Scenario
A web server for the Wareville Gazette is online, but the interesting parts are not linked from the home page. The task is to find the pages and files the developers never meant the public to reach, and show how an attacker turns one exposed file into full admin access.

## 2. Objective
Enumerate hidden directories and files on the web server, find an unprotected admin area, and understand what a SOC would see while this is happening.

## 3. Investigation

### Step 1: Brute-force directories and files
A web server only shows you what it links to. **Directory brute-forcing** throws a wordlist of common names at the server and keeps the ones that exist, judged by the HTTP status code it returns.

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt -x env
```

- `dir` — directory/file enumeration mode
- `-w` — the wordlist of names to try
- `-x env` — also try each name with a `.env` extension (config files)

![gobuster enumerating directories and files](screenshots/01-gobuster-enumeration.png)

### Step 2: Read the status codes
The status code is the whole game here:

| Code | Meaning | What it tells the attacker |
|------|---------|----------------------------|
| **200** | OK | The page/file exists and is readable |
| **301 / 302** | Redirect | The path exists and sends you elsewhere (e.g. `/admin` → `/admin/`) |
| **403** | Forbidden | The path exists but access is blocked |
| **404** | Not Found | Nothing there (gobuster hides these) |

In the output, `/admin` returned **301** (it exists) and `/config.env` returned **200** (it exists and is readable). Both are things the public was never meant to see.

### Step 3: The exposed config file
Opening `/config.env` in the browser returned the application's configuration in plain text, including the CMS **username and password**. A `.env` file holds secrets and must never be reachable over the web.

![Exposed config.env, password blacked out](screenshots/02-config-env-exposed-redacted.png)

### Step 4: Straight into the admin panel
Browsing to `/admin` loaded the CMS login. The credentials from `config.env` logged straight into the **Staff Dashboard** — full control of the site's articles, staff and settings.

![Admin dashboard reached, flag blacked out](screenshots/03-admin-access-redacted.png)

## 4. Findings
Two mistakes chained into a full compromise: an **admin area that relied on being unlinked** instead of being access-controlled, and a **secrets file served over the web**. Content discovery found the first; the exposed file handed over the keys for the second. No exploit was needed — just enumeration and reading.

## 5. Detection and defense
- **Log sources:** web server access logs (Apache/Nginx), WAF logs.
- **Detection ideas:**
  - A **flood of 404s** from one IP in a short window → directory brute-forcing. A human does not request hundreds of paths a minute.
  - Requests for `.env`, `.git`, `.bak`, `/admin`, `/backup` from external IPs.
  - A `User-Agent` of `gobuster`, `feroxbuster`, `dirb` or `ffuf` (attackers can change it, but defaults show up a lot).
  - Any **200 on a secrets file** (`config.env`, `.env`) is an incident on its own.

  Splunk-style search for the brute-force pattern:
  ```spl
  index=web sourcetype=access_combined status=404
  | stats count by src_ip
  | where count > 50
  ```

- **Prevention:**
  - Put **authentication** on admin areas. "Not linked" is not protection.
  - Keep `.env` and other secrets **outside the web root**, and block dotfiles at the server.
  - Return the same response for forbidden and missing paths so enumeration leaks less.
  - Rate-limit and alert on bursts of 404s; a WAF can block known scanner signatures.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Reconnaissance | Active Scanning: Wordlist Scanning | T1595.003 |
| Discovery | — content discovery of hidden web paths | — |
| Credential Access | Unsecured Credentials: Credentials In Files | T1552.001 |
| Initial Access | Exploit Public-Facing Application | T1190 |

## 7. Key takeaways
1. **Obscurity is not security.** An unlinked page is still one request away.
2. **Status codes are the signal** in content discovery: 200/301/403 all confirm something exists.
3. A single **exposed `.env`** can hand over the whole application.

## 8. How this applies to SOC Tier 1 work
Directory brute-forcing is one of the most common things you will see hitting a public web server. The tell is volume: a spike of 404s, or requests for sensitive filenames, from a single source. Recognising that pattern early — and knowing that a 200 on a secrets file is an immediate escalation, not a curiosity — is exactly the triage a Tier 1 analyst does on web alerts every day.
