# Day 02: Key Under the Mat (Password Security)

| | |
|---|---|
| **Room** | [Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) |
| **Released** | 2026-12-02 |
| **Track** | 🔵 Blue (attacker techniques seen from the defender's side) |
| **Topic** | Password strength, password attacks, password managers, MFA |
| **Tools** | PassSec (browser-based challenge game) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
Day 1 ended with a hint: the rogue admin got in because of a weak password. Elf Robin built **PassSec**, a game that walks through how attackers break weak passwords and how defenders stop them, and the elves' passwords needed fixing.

## 2. Objective
Understand why people pick weak passwords, how attackers exploit those habits, and which controls actually stop them.

## 3. Investigation

### Step 1: What makes a password weak
Weak passwords come from normal human habits: short, familiar words, predictable patterns (`Name2026!`), the same password reused across sites, and personal details that anyone can find online. Those habits are exactly what password lists and guessing rules are built on.

### Step 2: What makes a password strong
Length beats complexity. A long passphrase of unrelated words is far harder to guess than a short string of symbols, and it is easier to remember. Every account should have a **unique** password, so that one breach does not open everything.

### Step 3: Managing and protecting passwords
- A **password manager** generates and stores a unique, random password for every site, so people stop reusing passwords.
- **MFA** means a stolen or guessed password alone is not enough to log in.

### Step 4: The PassSec challenges
I worked through three challenges, each showing one attacker technique and the defence against it:

| Challenge | Attacker technique | Defence |
|-----------|--------------------|---------|
| **The Break-In** | Guessing a weak password with common words and patterns (brute force / dictionary) | Long unique passphrases, account lockout, rate limiting |
| **The Stalker's Notebook** | Building guesses from personal information found online (names, pets, dates) | Never base passwords on personal details; limit what you share publicly |
| **The Spare Key** | A password stored somewhere it should not be, or reused | Password manager, no reuse, no passwords in notes or files |

Each challenge gave a flag on completion. The flags are not included here.

## 4. Findings
- Every one of the elves' failures was a habit, not a technical flaw: guessable words, personal details and a "spare key" left in reach.
- One control alone is not enough. Strong unique passwords, a password manager and MFA together close the gaps the challenges showed.

## 5. Detection and defense
- **Log sources:** Windows Security 4625 (failed logon), 4740 (account locked out), 4771/4776 (Kerberos/NTLM authentication failures); VPN, web app and IdP sign-in logs.
- **Detection ideas:**
  - Many 4625 events for **one account** in a short time → brute force.
  - 4625 events for **many accounts** from one source with one or two attempts each → password spraying.
  - A 4624 success right after a burst of 4625 failures from the same source → a likely successful guess. This needs to be escalated immediately.
- **Prevention:** a minimum length policy (14+ characters), a banned-password list, lockout thresholds, MFA everywhere, a password manager rolled out to staff.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Credential Access | Brute Force: Password Guessing | T1110.001 |
| Credential Access | Brute Force: Password Spraying | T1110.003 |
| Credential Access | Unsecured Credentials | T1552 |
| Reconnaissance | Gather Victim Identity Information | T1589 |

## 7. Key takeaways
1. **Length and uniqueness** matter more than symbols.
2. Attackers guess from **habits and public information**, not at random.
3. **MFA** turns a stolen password from a breach into a failed login.

## 8. How this applies to SOC Tier 1 work
Brute-force and password-spraying alerts are daily Tier 1 work. The key skill is telling them apart: one account and many tries is brute force, many accounts and few tries is spraying. Then check whether any attempt **succeeded** (4625 followed by 4624). My home lab has Wazuh rules for exactly this pattern, tested with a password spray from Kali against Active Directory.
