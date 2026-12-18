# Hosting, DNS, email and client sites

## Platform defaults

- **Static/edge hosts (Cloudflare Pages/Workers, Netlify, Vercel, GitHub Pages)**: smallest
  attack surface for marketing sites. Set headers via the platform config (`_headers`,
  `vercel.json`, `netlify.toml`); keep preview deployments from leaking unreleased or client
  content (password-protect previews or disable public previews); put secrets only in
  server-side env vars (anything prefixed `NEXT_PUBLIC_`/`VITE_`/`PUBLIC_` is shipped to browsers).
- **Serverless/edge functions**: validate input, rate-limit, set timeouts and spending caps.
- **Databases-as-a-service (Supabase, Firebase)**: the classic leak is a public client key plus
  missing **Row Level Security** (Supabase) or open **Security Rules** (Firebase). Enable RLS on
  every table and write policies; test as an anonymous user.
- **Object storage (S3, R2, GCS)**: block public access by default; use signed URLs.
- **VPS**: SSH keys only (no passwords), disable root login, firewall (ufw) allowing only
  22/80/443, unattended security updates, fail2ban or CrowdSec, separate non-root service users,
  reverse proxy (Caddy auto-HTTPS is simplest), off-server backups.
- **Spending caps and budget alerts** on every cloud account — leaked keys are often used for
  crypto-mining or LLM abuse that runs up bills.

## DNS and domains

- Registrar account: unique password + passkey/hardware MFA; enable **registrar lock** and
  (where offered) registry lock for important domains; auto-renew on; domain in the **client's**
  name and account.
- **DNSSEC** if the registrar and DNS host support it.
- Remove dangling records (a CNAME pointing to a deleted Heroku/GitHub Pages/S3 resource enables
  **subdomain takeover**).
- **CAA** record to restrict which CAs can issue certificates.

## Email authentication (stops people spoofing the domain)

```
SPF:   example.com.  TXT  "v=spf1 include:_spf.google.com include:<other senders> -all"
DKIM:  enable signing in the mail provider; publish the selector TXT/CNAME it gives you
DMARC: _dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```
Start DMARC at `p=none` to collect reports, fix every legitimate sender, then move to
`p=quarantine` and `p=reject`. Google and Yahoo have required SPF/DKIM and DMARC for bulk senders
since February 2024. For domains that never send email: `v=spf1 -all` and `p=reject`. Check with
MXToolbox or the provider's checker.

## Backups

3-2-1: three copies, two different media/locations, one off-site (and ideally one offline or
immutable). **Test restores** — an untested backup is a hope. Back up databases, uploads, CMS,
and the configuration needed to rebuild (infrastructure as code or written notes).

## WordPress (client sites)

- Managed WordPress host with automatic core updates, daily backups, WAF and malware scanning.
- Minimal, reputable plugins only (most WordPress compromises come from vulnerable plugins);
  remove unused plugins and themes; auto-update minor versions; monitor with Wordfence/Patchstack
  or the host's scanner.
- Unique admin username, strong password, **2FA for all admins**, limit login attempts, disable
  XML-RPC if unused, disable file editing in the dashboard (`DISALLOW_FILE_EDIT`).
- Least-privilege roles for client staff (Editor, not Administrator).

## Handing a site to a client

- Every account (domain, DNS, hosting, CMS, analytics, Search Console, Google Business Profile,
  payment gateway) in the **client's** name, with you added as a user you can be removed from.
- Credentials shared via a password manager share, never email/WhatsApp in plain text.
- Handover document: where everything is, how backups work, how to restore, who to call,
  renewal dates, and which security updates are covered by the maintenance plan.
- Remove your access when the engagement ends, and say so in writing.
