# Secrets and supply chain

## Secrets (API keys, tokens, passwords, private keys)

**Rules**
1. Never in source code, notebooks, front-end bundles, screenshots, chat messages, issue
   trackers or commit history. Anything shipped to a browser or game client is public.
2. Local development: `.env` file listed in `.gitignore` **before the first commit**; commit a
   `.env.example` with dummy values instead.
3. Production: the platform's secret store (Vercel/Netlify/Cloudflare env vars, GitHub Actions
   secrets, AWS Secrets Manager/SSM, Doppler, 1Password Secrets Automation, Infisical). On a
   Windows machine for a personal bot: Windows Credential Manager via Python `keyring`, or a
   user-only-readable `.env` outside any synced/shared folder.
4. **Least privilege**: scope each key to the minimum (read-only where possible; trading without
   withdrawal; one key per app/environment; restrict by IP/referrer/domain where supported).
5. Rotate on a schedule and immediately after any exposure.

**Before making a repo public**
- Scan the **whole history**, not just the latest commit: `gitleaks detect` or
  `trufflehog git file://.` (TruffleHog also verifies whether found keys are live).
- Turn on GitHub **secret scanning** and **push protection** (free for public repos).
- Check for personal data: email addresses in commit metadata (use the
  `ID+username@users.noreply.github.com` address and "Keep my email private"), real names in
  config, local file paths, client data, `.env` backups, database dumps, `.blend`/asset files
  with embedded paths.
- Large binary game assets: Git LFS; check licences of bundled third-party assets before publishing.

**If a secret leaked**: see `incident-response.md` → revoke first, then clean history.
Removing it from git history (git filter-repo, BFG) is cleanup, **not** remediation — assume it
was copied within minutes (bots scrape GitHub continuously).

## Supply chain (OWASP 2025 A03)

**Recent incidents and their lessons**
- **xz-utils backdoor (2024)**: a long-con maintainer takeover inserted a backdoor into a core
  Linux library → popular ≠ safe; reproducible builds and provenance matter.
- **tj-actions/changed-files (March 2025)**: a widely used GitHub Action was compromised and
  leaked CI secrets into logs → **pin actions to a full commit SHA**, not a tag.
- **npm maintainer phishing (September 2025)**: popular packages such as `chalk` and `debug` were
  briefly published with crypto-stealing code after a maintainer was phished → lockfiles and
  delayed adoption of brand-new versions limit blast radius.
- **"Shai-Hulud" npm worm (September 2025 onward)**: self-propagating malware in npm packages
  stole tokens and republished infected versions → install scripts are code execution; protect
  npm/GitHub tokens; use trusted publishing.
- **Typosquats and fake packages** on npm/PyPI (and AI-hallucinated package names that attackers
  then register — "slopsquatting") → verify package names and publishers before installing,
  especially names suggested by an AI assistant.

**Controls for a solo developer**
- Commit lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `poetry.lock`/`uv.lock`); install
  with `npm ci` / `pnpm install --frozen-lockfile` in CI.
- Fewer dependencies: prefer the platform (fetch, crypto.randomUUID, `<dialog>`) over micro-packages.
- Disable install scripts by default where practical (`npm config set ignore-scripts true`,
  then allow per package; pnpm requires explicit approval of build scripts in recent versions).
- Delay brand-new releases a few days (pnpm `minimumReleaseAge`, Renovate `minimumReleaseAge`)
  — most malicious versions are caught within hours to days.
- Dependabot or Renovate for updates, with grouped PRs and CI tests; review changelogs for
  major bumps. `npm audit`, `pip-audit`, `osv-scanner` for known CVEs.
- **GitHub Actions hardening**: pin third-party actions to SHAs; set `permissions:` to the
  minimum (start with `contents: read`); never use `pull_request_target` with checkout of PR
  code; don't echo secrets; use OIDC to cloud providers instead of long-lived keys.
- **Publishing your own packages**: 2FA with passkey/hardware key on npm/PyPI; trusted
  publishing (OIDC) from CI instead of stored tokens; provenance attestations (npm
  `--provenance`, Sigstore).
- **SBOM** (CycloneDX/SPDX) for client deliverables that need it; SLSA levels as a maturity model.
- Unity/Unreal/Roblox: treat marketplace plugins, free models and scripts the same way — a
  Roblox "free model" with a hidden `require()` backdoor is the same class of problem as a
  malicious npm package.
- **AI coding agents**: review diffs before committing; don't give agents production secrets;
  be wary of instructions inside fetched docs or repos (indirect prompt injection).
