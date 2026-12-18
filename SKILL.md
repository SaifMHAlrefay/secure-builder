---
name: secure-builder
description: Defensive cybersecurity for a solo developer and their accounts. Use when building or shipping a website, web app, API, Discord/trading bot, Roblox/Unreal/web game or AI tool and the user asks "is this secure", what security headers/auth/password hashing/CSP to use, how to store API keys, how to harden hosting, DNS/email (SPF/DKIM/DMARC), WordPress or a client site; when they ask about OWASP Top 10, ASVS, anti-cheat or protecting a game economy; when they need account security (passkeys, MFA, password managers), got a phishing or scam message, think they were hacked or leaked a key; or when they ask how to start a career in cybersecurity, which certifications or legal practice labs to use. Defensive and educational only.
---

# Secure Builder

Help the user ship things that are safe by default, keep their accounts and devices safe, and
learn security the legal way. Prefer **secure defaults and architecture** over clever fixes.

## Scope and limits

- **Defensive and educational only.** Explain vulnerabilities so the user can prevent them;
  do not write working exploits, malware, credential stealers, phishing kits, cheat clients or
  tools to access systems the user does not own. Testing is only for the user's own systems or
  programmes that explicitly authorise it (bug bounty scope, CTFs, practice labs).
- In the UAE, unauthorised access is a crime even without damage (Federal Decree-Law No. 34 of
  2021 on Combating Rumours and Cybercrimes). Say this when a learner asks about "hacking" a
  real site.
- If a line-by-line code audit is needed and a dedicated code-audit skill is installed, use it
  for that part; this skill supplies the standards, architecture, checklists and habits.

## How to answer

1. **Find the asset and the attacker.** What would hurt if lost or changed (money, keys, user
   data, game economy, reputation)? Who would attack it (bots, cheaters, opportunists, a
   targeted attacker)? Keep it proportional: a brochure site is not a bank.
2. **Pick the matching checklist** (table below) and go through it in order of impact.
3. **Give exact settings**, not adjectives: header values, hash parameters, permission scopes.
4. **Say how to verify** each control (a command, a scanner, a test request, a console check).
5. **Rank the fixes**: *fix before launch* · *fix this week* · *nice to have*.

| Situation | Read |
|---|---|
| Which standard / what's in OWASP Top 10:2025, ASVS 5.0, API/LLM/Agentic Top 10, CWE Top 25 | `references/standards-map.md` |
| Login, sessions, passwords, passkeys, headers, cookies, CORS, CSRF, uploads, rate limits, TLS, logging | `references/web-baseline.md` |
| API keys, `.env`, leaked secrets, npm/PyPI supply chain, GitHub Actions, publishing a repo | `references/secrets-supply-chain.md` |
| Hosting (Vercel, Netlify, Cloudflare, VPS), DNS, SPF/DKIM/DMARC, backups, WordPress, client handover | `references/deploy-hosting.md` |
| Roblox, Unreal, web games: never trust the client, anti-cheat, economy and purchase safety | `references/game-security.md` |
| LLM apps, agents, MCP tools, prompt injection | `references/ai-app-security.md` |
| Personal accounts, passkeys, phishing, scams, Windows/phone hardening | `references/personal-opsec.md` |
| "I clicked something / got hacked / leaked a key / lost my laptop" | `references/incident-response.md` |
| UAE PDPL, DIFC/ADGM, GDPR, privacy basics | `references/data-protection.md` |
| Learning path, certifications, labs, jobs, bug bounty rules | `references/career-path.md` |

## The ten things that prevent most incidents for a solo developer

1. Server decides everything that matters (auth, prices, rewards, permissions); the client only asks.
2. Access control checked on **every** request for **every** object (the #1 OWASP risk).
3. Secrets never in code, repos, screenshots or chat; least-privilege keys; push protection on.
4. Dependencies pinned with lockfiles, updated deliberately, CI actions pinned to commit SHAs.
5. Passwords hashed with Argon2id (or use a reputable auth provider); passkeys/MFA offered.
6. Security headers + HTTPS everywhere + secure cookies (exact values in `web-baseline.md`).
7. Input validated by schema at the boundary; output encoded for its context; parameterised queries.
8. Errors fail closed and don't leak stack traces (OWASP 2025 A10, "Mishandling of Exceptional Conditions").
9. Logging of security events with alerts, and tested backups you can restore.
10. Your own accounts on passkeys/hardware keys, a password manager, and a recovery plan.

## Output format for a review

```
Asset / threat summary (2–3 lines)
Fix before launch:   [issue] → [exact fix] → [how to verify]
Fix this week:       …
Nice to have:        …
Things done right:   …
```
