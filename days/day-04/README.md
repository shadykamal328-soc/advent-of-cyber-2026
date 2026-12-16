# Day 04: /home Alone (Linux Command Line)

| | |
|---|---|
| **Room** | [/home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) |
| **Released** | 2026-12-04 |
| **Track** | 🔵 Blue |
| **Topic** | Linux CLI, host triage, services |
| **Tools** | bash: `pwd`, `ls`, `whoami`, `hostname`, `uptime`, `cat`, `lsb_release`, `free`, `df`, `systemctl` |
| **Difficulty** | Easy |

> Answers and flags are intentionally left out, in line with TryHackMe's rules.

## 1. Scenario
During a routine inventory, McSkidy found an old Linux server that had been running unattended for over a year. She logged in with her old credentials and had to work out what the machine was, what was on it and what it was still running.

## 2. Objective
Perform a quick **host triage** on an unfamiliar Linux machine: identity, uptime, contents, OS, resources and running services. This is the first five minutes of any Linux investigation.

## 3. Investigation

### Step 1: Orientation
```bash
pwd          # where am I?
ls           # what's here?
ls -la       # including hidden files, with permissions and dates
```
The home directory contained one file worth reading.

### Step 2: Identity of the user and the machine
```bash
whoami       # which account am I using?
hostname     # what is this machine called?
```
The hostname turned out to be the first clue: McSkidy recognised the name of a forgotten project.

### Step 3: How long has it been running?
```bash
uptime -p
```
The machine had been up, unpatched and unattended, for well over a year. That alone is a finding.

### Step 4: Read the notes
```bash
cat notes.txt
```
The timestamped notes showed it was McSkidy's own side project, left running before last year's holidays with a "TODO: add guardrails" that was never done.

### Step 5: System health
```bash
lsb_release -a   # distribution and version
free -h          # memory
df -h            # disk usage
```
The `-h` flag makes sizes human-readable. The disk was close to full because nobody had set up **log rotation**.

### Step 6: What is it running?
```bash
systemctl status            # overall state; showed "degraded" with a failed unit
systemctl status apache2    # a specific service
```
A web server had been running the whole time, exposed and forgotten. Press `q` to leave the pager.

## 4. Findings
- A forgotten, unmonitored server had been online for more than a year, still running a web service.
- The system was in a **degraded** state with a failed unit, and the disk was nearly full.
- No one owned it. In a real company, this is a classic "shadow IT" or orphaned asset.

## 5. Detection and defense
- **Log sources:** `/var/log/auth.log` (SSH logins), `journalctl`, Apache access and error logs, asset inventory and vulnerability scanner results.
- **Detection ideas:**
  - An asset in the network with no owner in the CMDB.
  - SSH logins to rarely used hosts, or with old credentials.
  - Long uptime means missed kernel patches. Flag hosts with uptime over 90 days.
- **Prevention:** an asset inventory with owners, decommissioning procedures, patch management, log rotation (`logrotate`), and removing stale accounts and credentials.

## 6. MITRE ATT&CK
This room is about defensive triage rather than an attack. The forgotten asset relates to:

| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Exploit Public-Facing Application (the risk of an unpatched exposed service) | T1190 |
| Initial Access / Persistence | Valid Accounts (old credentials that still work) | T1078 |
| Discovery | System Information Discovery (the same commands an attacker runs) | T1082 |

## 7. Key takeaways
1. `whoami`, `hostname`, `uptime`, `lsb_release`, `free`, `df` and `systemctl` give a full host picture in under a minute.
2. Attackers use **the same discovery commands**, so seeing them in a shell history or EDR telemetry from an unexpected user is a signal.
3. Forgotten servers are a real risk: unpatched, unmonitored and often still holding old credentials.

## 8. How this applies to SOC Tier 1 work
When an alert fires on a Linux host, the analyst's first move is exactly this triage: confirm the host and user, check uptime and running services, read recent logs and spot what doesn't belong. Knowing these commands, and what their output should look like on a healthy system, is the baseline for investigating Linux alerts in Wazuh or any EDR.
