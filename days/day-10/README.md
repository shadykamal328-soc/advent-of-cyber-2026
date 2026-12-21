# Day 10: Let Myself In (SQL Injection – login bypass)

| | |
|---|---|
| **Room** | Let Myself In (Advent of Cyber 2026) |
| **Released** | 2026-12-10 |
| **Track** | 🔴 Red (attack technique, written up from the defender's side) |
| **Topic** | SQL injection, authentication bypass, parameterised queries |
| **Tools** | Firefox (TryHackMe AttackBox) |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
The Bank of Wareville has an admin login portal. The GET Bandits walked past it without a password. The task is to reproduce that **SQL injection authentication bypass** and understand how to shut it down.

## 2. Objective
Bypass a login form with SQL injection, reach the admin dashboard, and understand why the vulnerable query allows it and how a parameterised query prevents it.

## 3. Investigation

### Step 1: How the login query is built
The portal drops the username and password straight into a SQL query:

```sql
SELECT * FROM users WHERE username = 'INPUT' AND password = 'INPUT';
```

If a row comes back, the app treats you as logged in. The portal even showed a live **query preview**, so you can watch your input land inside the quotes.

### Step 2: Break out of the quotes
Because the input is concatenated into the query, a single quote `'` closes the string early and lets the rest of the input be read as **SQL code**, not data. The classic payload:

```
' OR 1=1 --
```

turns the query into:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

- `' ` — closes the username string
- `OR 1=1` — a condition that is **always true** (a tautology), so the whole `WHERE` is true for every row
- `-- ` — a SQL comment that makes the database ignore the rest of the line, **including the password check**

The query now matches every row, the app sees results, and it lets you in.

### Step 3: Admin access
With the login bypassed, the portal opened onto the admin dashboard and the flag. No password was ever needed.

### Step 4: How it should have been built
The room shows the vulnerable query beside the fixed one. With a **parameterised query (prepared statement)**, user input is always treated as data, never as SQL, so `' OR 1=1 --` is just an unusual (and non-existent) username.

![Vulnerable concatenated query vs secure parameterised query](screenshots/01-vulnerable-vs-secure-query.png)

```python
# Vulnerable: input is concatenated into the query string
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)

# Secure: input is passed as parameters, never as code
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

## 4. Findings
The root cause is **trusting user input as code**. The database engine was handed a single string in which attacker input and query structure were indistinguishable. The fix is to separate the two: the query shape is fixed first, and the values are bound afterwards as data only.

## 5. Detection and defense
- **Log sources:** web server access logs, WAF logs, database query logs.
- **Detection ideas:**
  - Injection markers in request parameters, often URL-encoded:
    `' OR 1=1`, `'--`, `' OR '1'='1`, `%27%20OR%201%3D1`.
  - A **successful login (302 redirect) with no failed attempts before it** on an admin account, from an unusual IP.
  - `500` errors right after a parameter containing a `'` → the query is breaking, i.e. the endpoint is injectable.

  ```spl
  index=web uri="*login*" (uri="*%27*" OR uri="*'*" OR uri="*1=1*" OR uri="*--*")
  | stats count by src_ip, uri, status
  ```

- **Prevention:**
  - **Parameterised queries / prepared statements** everywhere — the real fix.
  - Input validation and least-privilege database accounts as defence in depth.
  - A WAF to catch common payloads (helpful, not a substitute for parameterisation).
  - Never show raw SQL errors to the user.

## 6. MITRE ATT&CK / OWASP

| Framework | Reference |
|-----------|-----------|
| OWASP Top 10 2021 | **A03:2021 – Injection** |
| MITRE ATT&CK | T1190 – Exploit Public-Facing Application |

## 7. Key takeaways
1. SQL injection comes from **concatenating user input into queries**.
2. `' OR 1=1 --` bypasses a login because it makes the `WHERE` always true and comments out the password check.
3. **Parameterised queries** are the fix: input is data, never code. Filtering quotes is not enough.

## 8. How this applies to SOC Tier 1 work
SQL injection is one of the most common and most serious web alerts a SOC handles. A Tier 1 analyst needs to recognise the payloads in the logs, tell a blocked attempt (WAF 403) from a successful one, and spot the quiet danger — a single clean login with no brute-force noise behind it. This room pairs with the deeper **SQL Injection** room I completed the same week, which covers using injection to extract data (UNION-based and blind), not just to bypass a login.
