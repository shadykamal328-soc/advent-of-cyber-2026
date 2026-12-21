# TryHackMe Advent of Cyber 2026

My investigation reports for [TryHackMe Advent of Cyber 2026](https://tryhackme.com/adventofcyber26): 24 daily hands-on challenges, written up from a SOC analyst's point of view.

For every day I record what the attack or problem was, how I investigated it, what a SOC would see in the logs, how to detect or prevent it, and the MITRE ATT&CK techniques involved.

> **No answers or flags.** In line with TryHackMe's rules, these reports explain the method and the findings but never publish the answers to the room's questions.

## Progress

**10 / 24 reports published**

| Day | Room | Track | Tools | ATT&CK | Report | Write-up |
|----:|------|-------|-------|--------|--------|----------|
| 01 | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) | 🔵 | Event Viewer, lusrmgr | T1136.001, T1098 | [report](days/day-01/README.md) | — |
| 02 | [Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12) | 🔵 | PassSec | T1110.001, T1110.003 | [report](days/day-02/README.md) | — |
| 03 | [Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet) | 🔵 | Mail analysis | T1566.002 | [report](days/day-03/README.md) | — |
| 04 | [/home Alone](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg) | 🔵 | bash, systemctl | T1082 | [report](days/day-04/README.md) | — |
| 05 | [Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy) | 🔵 | robots.txt, exiftool | T1594, T1589.002 | [report](days/day-05/README.md) | — |
| 06 | [hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t) | 🔵 | ELF, AIDE (LLM) | T1566.002, T1588.007 | [report](days/day-06/README.md) | — |
| 07 | [Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an) | 🔵 | Firefox | T1566.002, T1056 | [report](days/day-07/README.md) | — |
| 08 | Behind Every Door | 🔴 | gobuster | T1595.003, T1552.001, T1190 | [report](days/day-08/README.md) | — |
| 09 | Next Door Neighbour | 🔴 | Firefox | A01, CWE-639, T1190 | [report](days/day-09/README.md) | — |
| 10 | Let Myself In | 🔴 | Firefox | A03, T1190 | [report](days/day-10/README.md) | — |
| 11 | — | — | — | — | — | — |
| 12 | — | — | — | — | — | — |
| 13 | — | — | — | — | — | — |
| 14 | — | — | — | — | — | — |
| 15 | — | — | — | — | — | — |
| 16 | — | — | — | — | — | — |
| 17 | — | — | — | — | — | — |
| 18 | — | — | — | — | — | — |
| 19 | — | — | — | — | — | — |
| 20 | — | — | — | — | — | — |
| 21 | — | — | — | — | — | — |
| 22 | — | — | — | — | — | — |
| 23 | — | — | — | — | — | — |
| 24 | — | — | — | — | — | — |

**Track:** 🔵 Blue (detect, investigate, respond) · 🔴 Red (attack technique, written up from the defender's side)

## Related rooms

Standalone TryHackMe rooms I completed the same week to go deeper on the web-attack topics from Days 7–10:

| Room | Topic | Report |
|------|-------|--------|
| [HTTP in Detail](https://tryhackme.com/room/httpindetail) | HTTP/HTTPS, methods, status codes for triage | [report](related-rooms/http-in-detail/README.md) |
| [SQL Injection](https://tryhackme.com/room/sqlinjectionlm) | In-band + blind SQLi (union, boolean, time-based) | [report](related-rooms/sql-injection/README.md) |

## Repository layout

```
days/day-NN/README.md       report for that day
days/day-NN/screenshots/    evidence (answers and flags blurred)
templates/                  the templates every report follows
```

## About me

Shady Kamal, SOC Analyst (Tier 1), Cairo.
[LinkedIn](https://linkedin.com/in/shady-kamal-19682a25b) · [Portfolio](https://shadykamal328-soc.github.io) · [GitHub](https://github.com/shadykamal328-soc)
