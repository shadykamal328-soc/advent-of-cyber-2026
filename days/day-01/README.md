# Day 01: Who's Home? (User Accounts)

| | |
|---|---|
| **Room** | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) |
| **Released** | 2026-12-01 |
| **Track** | 🔵 Blue |
| **Topic** | Windows user accounts, groups, Security event logs |
| **Tools** | Local Users and Groups (lusrmgr), Event Viewer |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
Wareville emptied overnight, but somebody was still using the town's shared workstation. McSkidy logged in to her admin account the next morning and needed to find out which account did not belong there, then lock it out without breaking anything for legitimate users.

## 2. Objective
Answer the four questions a SOC analyst asks about any suspicious host:
1. Who has an account on this machine?
2. Which of those accounts are administrators?
3. Which accounts were created recently, and by whom?
4. Which accounts logged in outside normal hours?

Then contain the rogue account.

## 3. Investigation

### Step 1: Inventory the accounts
Opened **Local Users and Groups → Users** and wrote down every account on the machine, including the built-in `Administrator` and `Guest`. Built-in accounts are normally unused or disabled, so activity on them is a red flag on its own.

### Step 2: Check who holds admin rights
**Groups → Administrators** lists every member of the local admin group. Membership of this group, not the account name, is what decides who can install software, change settings and manage other accounts. Any member I could not explain went on the suspect list.

### Step 3: Find newly created accounts
In **Event Viewer → Windows Logs → Security** I used *Filter Current Log* on Event ID **4720** (*A user account was created*). For each event, the details pane shows both the **new account** and the **subject account that created it**, which tells you not just *what* appeared but *who* made it.

```
Event Viewer → Security → Filter Current Log → Event IDs: 4720
```

### Step 4: Find logins during the quiet window
Re-filtered on Event ID **4624** (*An account was successfully logged on*) and kept only events between 18:00 on 30 Nov (when the town emptied) and 08:00 on 1 Dec (McSkidy's own login). One detail that matters: the lab shows dates as **day/month**, so `01/12/2026` is 1 December, not 12 January. Misreading the date format is a classic way to clear the wrong suspect.

```
Event Viewer → Security → Filter Current Log → Event IDs: 4624
```

### Step 5: Check alibis against business context
Every account from Steps 3 and 4 became a suspect. I compared each one with the **Notice Board** and **Mail** on the desktop. Accounts with a documented, legitimate reason to exist or be active were cleared. One account had no explanation at all.

### Step 6: Contain
In **Local Users and Groups**, opened the rogue account → **General** → ticked **Account is disabled** → **Apply**. Disabling (instead of deleting) stops the account immediately but keeps its profile, files and SID for the investigation.

## 4. Findings
- One account was created during the incident window and used to log in overnight, with no business justification anywhere on the workstation.
- It had been granted administrator rights, which is how it could act freely on the machine.
- The room hints that the root cause is a **weak password** on the account that was used to gain admin access in the first place, which leads into Day 2.

## 5. Detection and defense
- **Log sources:** Windows Security log, Event IDs 4720 (account created), 4732 (member added to a security-enabled local group, e.g. Administrators), 4624 (successful logon, check the logon type) and 4625 (failed logon).
- **Detection ideas:**
  - Alert on any 4720 outside change windows, or created by an account that is not an approved admin.
  - Alert on 4732 where the target group is `Administrators`, always.
  - Alert on 4624 for accounts with no logon history, or outside working hours.
- **Prevention:** least privilege, a periodic review of admin group membership, disabling or removing stale and built-in accounts, and strong passwords plus MFA for admin accounts.

## 6. MITRE ATT&CK

| Tactic | Technique | ID |
|--------|-----------|----|
| Persistence | Create Account: Local Account | T1136.001 |
| Privilege Escalation / Persistence | Account Manipulation | T1098 |
| Initial Access / Persistence | Valid Accounts: Local Accounts | T1078.003 |

## 7. Key takeaways
1. **4720 + 4732 + 4624** tell the whole story of a rogue account: created, made admin, used.
2. Always check **who created** an account, not just that it exists.
3. **Disable first, delete later.** Containment should preserve evidence.

## 8. How this applies to SOC Tier 1 work
"New local admin account" is one of the most common alerts a Tier 1 analyst triages. The workflow here is the real one: confirm the event, identify the creator, check whether a ticket or change request explains it, review the account's logons, and if nothing justifies it, disable the account and escalate with a timeline. In my home lab, the same events (4720, 4732, 4624) feed custom Wazuh rules.
