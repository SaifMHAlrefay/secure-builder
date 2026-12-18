# Web application baseline

## Authentication

**Prefer not to build auth from scratch.** Use the framework's built-in auth or a reputable
provider (Auth.js/NextAuth, Lucia-style patterns, Supabase Auth, Clerk, Firebase Auth, Auth0/
Okta, Cognito, Django/Rails/Laravel built-ins). If building it, follow these rules.

**Passwords — NIST SP 800-63B-4 (final, 31 July 2025)**
- Minimum length **15 characters when the password is the only factor**; minimum 8 when used as
  part of MFA. Accept at least **64** characters. Allow all printable ASCII, spaces and Unicode.
- **No composition rules** (no "must include a symbol"); **no periodic forced changes** — change
  only on evidence of compromise.
- Check new passwords against a **blocklist** (breached passwords, dictionary words,
  context-specific words like the site name). Have I Been Pwned's k-anonymity range API works.
- Allow paste and password managers; offer show-password. No password hints or security questions.
- Rate-limit failed attempts (NIST caps at no more than 100 consecutive failures before acting;
  in practice throttle much earlier with backoff and CAPTCHA only as a later step).

**Password storage — OWASP Password Storage Cheat Sheet**
- **Argon2id**, minimum `m=19 MiB, t=2, p=1` (equivalent alternatives: m=46 MiB,t=1; m=12 MiB,t=3).
- If Argon2id isn't available: scrypt (N=2^17, r=8, p=1); PBKDF2-HMAC-SHA256 with 600,000
  iterations where FIPS is required; bcrypt only for legacy (cost ≥10, and note its 72-byte input limit).
- Unique salt per password (libraries do this); optional pepper kept in a secret store.
- Never SHA-256/MD5 a password. Never encrypt passwords (reversible).

**MFA and passkeys**
- Offer **passkeys (WebAuthn/FIDO2)** — phishing-resistant, no shared secret on the server.
  Use a maintained library (e.g. SimpleWebAuthn for JS, py_webauthn for Python).
- TOTP apps are acceptable second factors; SMS is the weakest (SIM swap) — allow only as a
  fallback. NIST 800-63B-4 requires phishing-resistant options at higher assurance levels.
- Recovery: one-time recovery codes; account recovery must not be weaker than login.

**Login flow hygiene**
- Same response and timing for "user not found" and "wrong password" (no user enumeration),
  including on sign-up and password-reset forms.
- Password-reset tokens: random ≥128 bits, single use, expire in ≤1 hour, stored hashed.
- Re-authenticate before changing email, password, MFA or payout details.

## Sessions

- Server-side sessions or short-lived tokens. Rotate the session ID on login and privilege change.
- Idle timeout (e.g. 30 min–24 h depending on risk) and absolute timeout; server-side logout
  that actually invalidates the session.
- **JWT pitfalls**: never accept `alg: none`; pin the algorithm; verify `exp`, `iss`, `aud`;
  keep access tokens short-lived (5–15 min); don't store sensitive data in the payload (it's
  only base64); storing tokens in `localStorage` exposes them to any XSS — prefer HttpOnly cookies.
- **OAuth 2.1 / OIDC**: Authorization Code + **PKCE** for all clients; exact redirect-URI
  matching; validate `state` and `nonce`; no implicit flow; no password grant.

## Cookies

```
Set-Cookie: __Host-session=<random>; Path=/; Secure; HttpOnly; SameSite=Lax
```
`__Host-` prefix forces Secure, Path=/ and no Domain (no subdomain leakage). Use
`SameSite=Strict` for admin panels; `Lax` for normal sessions; `None; Secure` only when you
truly need cross-site cookies.

## Security headers (copy, then adjust)

```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'nonce-{RANDOM}' 'strict-dynamic';
  object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self';
  img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; connect-src 'self' https://api.example.com;
  upgrade-insecure-requests
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Cross-Origin-Opener-Policy: same-origin
```
- Add HSTS `preload` only once every subdomain is HTTPS (it's hard to undo).
- Start CSP with `Content-Security-Policy-Report-Only` and a report endpoint, fix violations,
  then enforce. A nonce-based "strict CSP" beats long allowlists of domains.
- `frame-ancestors 'none'` replaces `X-Frame-Options: DENY` (send both for old browsers if needed).
- Verify: securityheaders.com, Mozilla HTTP Observatory, browser DevTools console.

## CORS and CSRF

- CORS is not a security control for your own server — it controls which *browsers* may read
  responses. Never reflect arbitrary `Origin` with `Access-Control-Allow-Credentials: true`.
  Allow-list exact origins.
- CSRF: SameSite cookies stop most cross-site form posts; for cookie-authenticated
  state-changing requests also use framework CSRF tokens or check `Origin`/`Sec-Fetch-Site`.
  Never change state on GET.

## Input, output, data

- Validate at the boundary with a schema (Zod, Pydantic, JSON Schema): type, length, range,
  allowed values. Reject unknown fields to prevent mass assignment.
- Parameterised queries / ORM bindings only; never string-concatenate SQL or shell commands.
- Encode output for its context (HTML, attribute, JS, URL); use framework auto-escaping; treat
  `dangerouslySetInnerHTML`/`innerHTML`/`v-html` as red flags; sanitise rich HTML with DOMPurify.
- SSRF: if the server fetches user-supplied URLs, allow-list hosts, block private/link-local
  ranges (169.254.169.254 cloud metadata!), and re-check after redirects/DNS resolution.

## Rate limiting and abuse

Limit by IP and by account on login, sign-up, password reset, OTP verification, contact forms,
search, purchases and any expensive endpoint (including LLM calls). Return 429 with Retry-After.
Add bot protection (Cloudflare Turnstile, hCaptcha) on public forms after rate limiting.

## File uploads

Allow-list extensions **and** check magic bytes; set a size limit; rename to random IDs; store
outside the web root or in object storage with no execute permission; serve with
`Content-Disposition: attachment` and correct `Content-Type`; re-encode images (strips
metadata/polyglots); never let SVG uploads render inline on your main origin (script inside SVG).

## TLS

Use the host's managed certificates (Let's Encrypt via your platform). Follow Mozilla's
"Intermediate" server-side TLS profile (TLS 1.2 and 1.3) unless old clients matter. Test with
SSL Labs.

## Logging and monitoring

Log: logins (success/failure), MFA changes, password resets, access-control denials, admin
actions, payment events, input-validation failures at volume. Include time (UTC), user ID, IP,
request ID. **Never log passwords, tokens, full card numbers or secrets.** Alert on spikes
(failed logins, 403s, 5xx). Keep logs long enough to investigate (e.g. 90 days).

## Error handling (OWASP A10:2025)

Catch errors at boundaries; fail closed (deny on error); generic messages to users, details in
logs; make multi-step operations atomic or idempotent (payment confirmed → item granted,
exactly once, even with retries and webhooks arriving twice).
