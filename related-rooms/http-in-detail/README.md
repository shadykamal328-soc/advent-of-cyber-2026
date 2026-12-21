# HTTP in Detail

| | |
|---|---|
| **Room** | [HTTP in Detail](https://tryhackme.com/room/httpindetail) |
| **Topic** | HTTP/HTTPS, requests and responses, methods, status codes |
| **Tools** | Firefox (TryHackMe) |
| **Difficulty** | Easy |

> Completed alongside the Advent of Cyber web-attack week to make the request/response layer solid. No answers or flags.

## 1. Why this room
Every web attack in the AoC week — directory brute-forcing, IDOR, SQL injection — is read in **HTTP logs**. Knowing exactly what a request, a method and a status code mean is the foundation of web triage.

## 2. HTTP and HTTPS
- **HTTP** — the application-layer protocol browsers and servers use to exchange web content. Request/response based, **stateless**, plain text, port **80**.
- **HTTPS** — HTTP over **TLS**. It adds three things:
  - **Encryption** — nobody in the middle can read the traffic.
  - **Integrity** — nobody can silently alter it.
  - **Authentication** — the certificate proves you are talking to the real server.
  - Port **443**.

> HTTPS does **not** mean a site is safe — most phishing sites now have valid certificates. It protects the channel, not the intent.

## 3. Requests and responses
A request has a **method**, a **path**, headers and sometimes a body. A response has a **status code**, headers and a body.

### Methods
| Method | Purpose |
|--------|---------|
| GET | retrieve a resource |
| POST | send data (e.g. a login form) |
| PUT | create/replace a resource |
| DELETE | remove a resource |

### Status codes — the first digit tells the story
| Class | Meaning |
|------|---------|
| **2xx** | success |
| **3xx** | redirect ("look elsewhere") |
| **4xx** | client error ("you did something wrong") |
| **5xx** | server error ("the server broke") |

Key codes for triage:

| Code | Meaning | What it tells an analyst |
|------|---------|--------------------------|
| 200 OK | success | a **200 on a malicious payload** = the attack likely worked → escalate |
| 201 Created | resource created | many 201s from one IP = bulk/fake account creation |
| 301 / 302 | permanent / temporary redirect | a **302 after a POST to /login** usually = successful login |
| 400 Bad Request | malformed request | fuzzing / broken payloads |
| 401 Unauthorized | authentication required | many 401s = brute force in progress |
| 403 Forbidden | authenticated but not allowed / **blocked** | often the WAF blocking an attack (TP, but stopped) |
| 404 Not Found | resource missing | a **flood of 404s** = directory brute-forcing |
| 405 Method Not Allowed | wrong method | probing / recon |
| 500 Internal Server Error | server-side failure | a `'` in a parameter causing 500 = SQLi-injectable endpoint |
| 503 Service Unavailable | overloaded / down | with high traffic = possible DoS |

## 4. Reading patterns, not single lines
The code alone is rarely the whole story — the **pattern** is:

| Pattern | Likely meaning |
|---|---|
| hundreds of 404s from one IP | directory brute-forcing |
| many 401s then a 200/302 | brute force **succeeded** |
| 500s after parameters with `'` | SQL injection probing |
| 403 on attack payloads | WAF blocked it |
| 200 on an attack payload | attack **succeeded** → escalate |

## 5. How this applies to SOC Tier 1 work
Web alerts are a large share of Tier 1 work, and they are judged on HTTP evidence. This room makes the difference between *"an attack was attempted"* (403/blocked) and *"an attack succeeded"* (200 on a malicious request) second-nature — which is exactly the call that decides whether an alert is closed or escalated.

## 6. Interview-ready line
> "HTTP is the stateless request/response protocol of the web on port 80; HTTPS is HTTP over TLS on 443, adding encryption, integrity and authentication. In SOC work I use status codes to judge impact: a 403 usually means an attack was blocked, a 200 on a malicious payload means it probably succeeded, a spike of 404s means directory brute-forcing, and many 401s followed by a 200 means a brute-force login succeeded."
