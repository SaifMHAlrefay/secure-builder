# Standards map (current as of December 2026)

## OWASP Top 10:2025 (8th edition; announced Nov 2025, final write-up early 2026)

| # | Category | Change vs 2021 | What it means for a solo dev |
|---|---|---|---|
| A01 | Broken Access Control | Still #1; now **includes SSRF** | Check ownership/role on every object and action; deny by default; block server-side requests to internal addresses |
| A02 | Security Misconfiguration | Up from #5 | Default creds, debug on, open buckets, verbose errors, missing headers, permissive CORS |
| A03 | Software Supply Chain Failures | **New** (expands "Vulnerable and Outdated Components"); highest incidence in the data | Lockfiles, pinned CI actions, provenance, fewer dependencies, watch install scripts |
| A04 | Cryptographic Failures | Down from #2 | TLS everywhere, Argon2id for passwords, no home-made crypto, keys in a secret store |
| A05 | Injection (incl. XSS) | Down from #3 | Parameterised queries, contextual output encoding, CSP |
| A06 | Insecure Design | Down from #4 | Threat-model features (rate limits on purchases, abuse cases) before coding |
| A07 | Authentication Failures | Renamed | Rate-limit login, MFA/passkeys, session rotation, no user enumeration |
| A08 | Software or Data Integrity Failures | — | Verify updates and artefacts; don't deserialise untrusted data; signed releases |
| A09 | Security Logging & Alerting Failures | Renamed ("alerting") | Log auth, access-control failures, admin actions; alert on them |
| A10 | Mishandling of Exceptional Conditions | **New** | Fail closed, handle errors explicitly, never leave a half-completed state (e.g. payment taken, item not granted) |

The Top 10 is an **awareness** list, not a test standard. For "what exactly must my app do",
use ASVS.

## OWASP ASVS 5.0.0 (May 2025)

Application Security Verification Standard — the checklist to build and test against. 17
chapters (V1 Encoding & Sanitisation … V17 WebRTC), revised levels:
- **L1**: baseline every internet-facing app should meet (reduced, easier entry than v4's 131 items).
- **L2**: apps handling sensitive data, payments, accounts — the sensible target for client work.
- **L3**: high-assurance (finance, health, critical).
Download as PDF/CSV/JSON from github.com/OWASP/ASVS; filter the CSV to L1 for a launch checklist.

## Other OWASP lists

- **API Security Top 10 (2023)**: API1 Broken Object Level Authorization (BOLA) is the big one —
  `/api/orders/123` must check the order belongs to the caller. Also broken authentication,
  broken object property level authorisation (mass assignment / over-exposure), unrestricted
  resource consumption (no rate/size limits), broken function level authorisation, unrestricted
  access to sensitive business flows (bots buying stock/claiming rewards), SSRF,
  misconfiguration, improper inventory, unsafe consumption of third-party APIs.
- **Top 10 for LLM Applications (2025)**: LLM01 Prompt Injection, LLM02 Sensitive Information
  Disclosure, LLM03 Supply Chain, LLM04 Data and Model Poisoning, LLM05 Improper Output
  Handling, LLM06 Excessive Agency, LLM07 System Prompt Leakage, LLM08 Vector and Embedding
  Weaknesses, LLM09 Misinformation, LLM10 Unbounded Consumption.
- **Top 10 for Agentic Applications (2026 edition, released 9 Dec 2025)** by the OWASP GenAI
  Security Project — risks specific to autonomous agents (goal hijacking, tool misuse, identity
  and privilege abuse, memory poisoning, cascading failures, rogue agents and similar). Use it
  when an app lets a model take actions. See `ai-app-security.md`.
- **Cheat Sheet Series** (cheatsheetseries.owasp.org): the most practical how-to reference
  (Password Storage, Session Management, CSRF, Content Security Policy, Secrets Management,
  File Upload, Logging, etc.).

## CWE Top 25 (2025, MITRE/CISA, released 11 Dec 2025)

Built from 39,080 CVEs (June 2024–June 2025). #1 Cross-site Scripting (CWE-79), then SQL
injection and CSRF; **Missing Authorization (CWE-862) rose to #4**; out-of-bounds write #5; path
traversal, out-of-bounds read and OS command injection also in the top 10; classic, stack and
heap buffer overflows and improper access control entered the list. For web/JS/Python
developers, the practical message is the same as OWASP: encoding, parameterisation,
authorisation checks.

## Frameworks

- **NIST SSDF (SP 800-218)**: secure software development practices — prepare, protect the
  software, produce well-secured software, respond to vulnerabilities. Good for a personal
  "definition of done".
- **CISA Secure by Design**: vendors own security outcomes; memory-safe languages, secure
  defaults, MFA by default, no default passwords, publish a vulnerability disclosure policy.
- **NIST SP 800-63B-4** (final, July 2025): authentication rules (see `web-baseline.md`).
- **MITRE ATT&CK** (adversary behaviours) — useful for career learning and detection, less for
  building a small app.
