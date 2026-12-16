# Day 05: Open House (OSINT)

| | |
|---|---|
| **Room** | [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy) |
| **Released** | 2026-12-05 |
| **Track** | 🔵 Blue (attacker reconnaissance, seen from the defender's side) |
| **Topic** | OSINT, web reconnaissance, file metadata |
| **Tools** | Firefox, `robots.txt`, `exiftool` (TryHackMe AttackBox) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules. Usernames and names that answer room questions are redacted in the screenshots.

## 1. Scenario
Every resident of Wareville received the same convincing email, and nothing had been stolen to write it. McSkidy wanted to know how the attackers knew enough to target people so precisely. The answer was sitting on the town newspaper's own website.

## 2. Objective
Retrace the attacker's **reconnaissance**: starting from a public website, find unlinked pages, extract hidden file metadata and tie a username to a real person, without any hacking.

## 3. Investigation

### Step 1: The public staff page
The Wareville Gazette's *Our Team* page lists every employee with a name, job title and work email. That reveals the **email format** (`firstname.lastname@domain`), so an attacker can guess the address of anyone in the organisation.

### Step 2: robots.txt
`robots.txt` is a public file that asks search engines not to index certain paths. It is a request, **not access control**, and it often points straight at what the owner would prefer to keep quiet.

```
http://MACHINE_IP/robots.txt
```

![robots.txt with a Disallow entry](screenshots/01-robots-txt.png)

### Step 3: The unlinked page
Browsing to the `Disallow` path loaded an internal **Contributor Archive** without any problem. It was never protected, just never linked. It listed staff **usernames ("byline handles")** next to their real names and short personal bios.

![Hidden contributor archive](screenshots/02-hidden-archive-page.png)

### Step 4: The document left on the page
The archive also offered an old annual report as a PDF. I downloaded it to the AttackBox.

![Annual report PDF](screenshots/03-annual-report-pdf.png)
![Report saved to ~/Downloads](screenshots/04-downloaded-report.png)

### Step 5: Read the metadata
Documents silently record who made them. `exiftool` shows it:

```bash
exiftool Downloads/WarevilleGazetteAnnualReport2025.pdf
```

The `Author` field did not hold a display name. It held the **login username** of the person who wrote the report, along with the creation date and the software used (Microsoft Word).

![exiftool output, author redacted](screenshots/05-exiftool-metadata.png)

### Step 6: Username to person
Searching the archive page for that username matched it to a real staff member, with their job and a personal bio. One reused handle linked a file, an account and a person.

![Username matched to a staff member, redacted](screenshots/06-username-to-person.png)

## 4. Findings
Each decision was reasonable on its own: a staff page, an old report, a username reused for years. Together they gave an attacker everything needed for a convincing, targeted phishing email: **name, role, email address, username and personal details**. Nothing was hacked or stolen.

## 5. Detection and defense
- **Log sources:** web server access logs (requests for `robots.txt` followed by the disallowed paths, and bulk downloads of documents), DLP and document management logs.
- **Detection ideas:**
  - A single IP requesting `robots.txt` and then each disallowed path → reconnaissance pattern.
  - External access to internal-only directories.
- **Prevention:**
  - Put real access control (authentication) on internal pages. `robots.txt` hides nothing.
  - **Strip metadata** before publishing documents (Word's *Inspect Document*, `exiftool -all= file.pdf`).
  - Minimise what staff pages publish, and use role-based addresses (`press@`) where possible.
  - Phishing-awareness training that explains *why* targeted emails feel so believable.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Reconnaissance | Search Victim-Owned Websites | T1594 |
| Reconnaissance | Gather Victim Identity Information: Email Addresses | T1589.002 |
| Reconnaissance | Gather Victim Org Information: Identify Roles | T1591.004 |
| Reconnaissance | Active Scanning: Wordlist Scanning (hidden paths) | T1595.003 |

## 7. Key takeaways
1. **OSINT is the attacker's first step**, and the target never sees it happen.
2. `robots.txt` is a signpost, not a lock.
3. **File metadata** leaks usernames, software and dates. Clean files before publishing them.

## 8. How this applies to SOC Tier 1 work
Recon rarely triggers a high-severity alert, but it explains the attacks that follow. When a targeted phishing campaign lands, a good analyst asks *"how did they know?"*, and the answer is often the organisation's own public footprint. This room also connects Day 3 (phishing) with how such emails are built, and gave me hands-on practice with `exiftool`, which I'll also use for forensic triage of suspicious attachments.
