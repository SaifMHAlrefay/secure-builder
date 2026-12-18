# Secure Builder

**Defensive cybersecurity for solo developers: OWASP Top 10:2025 and ASVS 5.0 in practice, exact header/auth/password settings, secrets and supply chain, hosting and email security, game and AI-app security, personal opsec, incident response and a security career path.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Cybersecurity). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Defensive and educational only: no exploits, malware or attacks on systems you don't own.

## What's inside

```
secure-builder/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/ai-app-security.md` | AI / LLM application security |
| `references/career-path.md` | Security career path |
| `references/data-protection.md` | Data protection obligations (orientation, not legal advice) |
| `references/deploy-hosting.md` | Hosting, DNS, email and client sites |
| `references/game-security.md` | Game security |
| `references/incident-response.md` | Personal and small-project incident response |
| `references/personal-opsec.md` | Personal operational security |
| `references/secrets-supply-chain.md` | Secrets and supply chain |
| `references/sources.md` | Sources |
| `references/standards-map.md` | Standards map (current as of December 2026) |
| `references/web-baseline.md` | Web application baseline |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/secure-builder ~/.claude/skills/secure-builder
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/secure-builder .claude/skills/secure-builder
```

**Claude.ai / Claude desktop app**: download [`dist/secure-builder.skill`](dist/secure-builder.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Is my Next.js app ready to launch? What headers and auth settings should I use?

> I accidentally pushed an API key to GitHub — what now?

> How do I stop exploiters in my Roblox game's shop?

> Harden my Windows PC and accounts.

> How do I start a career in cybersecurity, and which certs matter?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
