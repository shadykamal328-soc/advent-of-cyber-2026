# Day 09: Next Door Neighbour (IDOR)

| | |
|---|---|
| **Room** | Next Door Neighbour (Advent of Cyber 2026) |
| **Released** | 2026-12-09 |
| **Track** | 🔴 Red (attack technique, written up from the defender's side) |
| **Topic** | IDOR, Broken Access Control, authorization vs authentication |
| **Tools** | Firefox (TryHackMe AttackBox) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
The Wareville Gazette runs a subscriber portal. After logging in to your own account, you notice the account page is addressed by a number in the URL. The task is to see whether that number can be changed to read **other people's** accounts.

## 2. Objective
Exploit an **Insecure Direct Object Reference (IDOR)** to access accounts that are not yours, and understand why this is a Broken Access Control failure rather than a login problem.

## 3. Investigation

### Step 1: Spot the object reference
After logging in, the account page loads from a URL like:

```
http://MACHINE_IP/account.php?user_id=54
```

The `user_id=54` is a **direct reference** to a database record. The page shows that subscriber's name, email, delivery address and private notes.

![Own account page addressed by user_id](screenshots/01-idor-account-user54.png)

### Step 2: Change the reference
Changing `user_id` to another number loads a **different subscriber's** account — full personal details — even though I only ever logged in as myself. The application checked **who I am** (authentication) but never checked **whether this record is mine** (authorization).

### Step 3: Enumerate
Because the IDs are sequential numbers, an attacker can simply count down — `53`, `52`, `51` … — and harvest every account. Walking the IDs down to `user_id=1` reaches the first registered account (the highest-value target), which holds the room's flag.

## 4. Findings
This is a textbook **IDOR**. The data was exposed not by breaking in, but by the server trusting a value the user fully controls. Two "fixes" that are often tried do **not** solve it:

| Attempted "fix" | Why it fails |
|---|---|
| **Encode the ID** (e.g. Base64 `NTQ=`) | Encoding is not encryption. `base64 -d` or CyberChef reverses it instantly, then the attacker re-encodes the next ID. |
| **Use long random IDs** (UUIDs) | Makes guessing harder, but it is **not** access control. If an attacker ever obtains a valid ID (a shared link, a referrer header, a leak), the server still hands over the record. |

**The only real fix:** on every request, the server must check that the requested record **belongs to the logged-in user** before returning anything.

> Encoding ≠ Encryption ≠ Authorization.

## 5. Detection and defense
- **Log sources:** web server access logs, application logs.
- **Detection ideas:**
  - One authenticated session requesting **many distinct object IDs** in a short time → enumeration.

  ```spl
  index=web uri="*account.php?user_id=*"
  | rex field=uri "user_id=(?<uid>\d+)"
  | stats dc(uid) as accounts_viewed by src_ip, user
  | where accounts_viewed > 5
  ```

  - Sequential or rapidly incrementing/decrementing IDs from one source.
  - A normal user does not open dozens of other customers' records.
- **Prevention:**
  - **Server-side authorization check** on every object access (does this record belong to this user?).
  - Scope queries to the session's user (`WHERE user_id = :session_user`), never to a value from the URL.
  - Log and alert on access to records outside the caller's own scope.

## 6. MITRE ATT&CK / OWASP

| Framework | Reference |
|-----------|-----------|
| OWASP Top 10 2021 | **A01:2021 – Broken Access Control** |
| CWE | **CWE-639** – Authorization Bypass Through User-Controlled Key |
| MITRE ATT&CK | T1190 – Exploit Public-Facing Application |

## 7. Key takeaways
1. **Authentication is "who are you"; authorization is "are you allowed".** IDOR is a missing authorization check.
2. Hiding or encoding an ID is **not** access control.
3. Sequential IDs make the whole dataset enumerable with a loop.

## 8. How this applies to SOC Tier 1 work
IDOR rarely throws a classic alert, because every request is a valid, authenticated one. The signal is in **behaviour**: a single account pulling many other users' records. Knowing the authentication-vs-authorization distinction lets a Tier 1 analyst explain *why* a burst of "successful" requests is actually data theft, and write the escalation clearly.
