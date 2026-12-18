# Personal operational security

## Accounts

**MFA strength, strongest first**
1. Passkeys / FIDO2 hardware security keys (YubiKey, Google Titan) — phishing-resistant.
2. Number-matching push approval in an authenticator app.
3. TOTP authenticator app codes (Google/Microsoft Authenticator, Aegis, 2FAS, a password manager).
4. SMS / email codes — vulnerable to SIM swap and phishing; use only if nothing else exists.

**Priorities**
- A **password manager** (Bitwarden, 1Password, Proton Pass, Apple Passwords, Google Password
  Manager) with a long unique master passphrase and its own strong MFA. Unique password everywhere.
- **Email is the root account** (it resets everything else): passkey or hardware key, recovery
  options current, no old recovery phone numbers, review connected apps and forwarding rules.
- Then: Apple ID/Google/Microsoft account, GitHub (passkey; review SSH keys, PATs with expiry,
  authorised OAuth apps), domain registrar, cloud hosting, bank, brokers/exchanges (withdrawal
  allowlist + anti-phishing code if offered), Roblox (2-step verification, account PIN), Discord,
  social media.
- **Recovery plan**: recovery codes printed or stored in the password manager; two hardware keys
  (one kept elsewhere); know each provider's recovery process before you need it.
- **SIM-swap protection**: ask the mobile carrier about a port-out/SIM-change PIN or extra
  verification; move important accounts off SMS 2FA.
- Check exposure at haveibeenpwned.com; turn on breach alerts in the password manager.

## Phishing and scams (current patterns)

- **AI-polished messages and deepfake voice/video**: urgency + secrecy + payment/credential
  request = verify through a channel you already have (call the person's known number). Agree a
  family "safe word" for emergency calls.
- **QR-code phishing ("quishing")** on parking meters, flyers, emails; **OAuth consent phishing**
  ("this app wants access to your Google Drive/GitHub") — read the permission screen; it bypasses MFA.
- **Fake login pages via ads**: search ads for popular sites sometimes lead to look-alikes; use
  bookmarks or the password manager (it won't autofill on a fake domain — a strong signal).
- **Developer-targeted**: fake recruiters/job tests asking you to clone and run a repo (malware
  in `npm install` scripts or VS Code tasks; publicly reported as the "Contagious Interview"
  campaign), malicious VS Code/browser extensions, fake package names, "urgent security
  issue in your repo" emails, fake GitHub/npm login pages.
- **Crypto-specific**: address poisoning (look-alike addresses in your history — always copy
  from the source, check full address); wallet drainers on fake airdrop/mint sites (signing a
  malicious approval); fake support on Telegram/Discord DMs (real support never DMs first or asks
  for seed phrases); pig-butchering investment scams.
- **UAE-specific patterns** reported by authorities: fake calls/SMS claiming to be police, banks,
  Emirates ID/visa or delivery services asking for card details or OTPs. Banks never ask for OTPs.

**Universal rule**: never share OTPs, recovery codes or seed phrases with anyone; no legitimate
service asks for them.

## Devices

**Windows 11 (developer machine)**
- Keep Windows and drivers updated (Windows 10 reached end of support on 14 Oct 2025 — upgrade or
  enrol in extended updates). Set active hours.
- **BitLocker** (or Device Encryption) on; save the recovery key in your Microsoft account **and**
  a second place.
- Microsoft Defender on (real-time + cloud protection + tamper protection); **Smart App Control**
  if available; reputation-based protection on.
- Daily use as a **standard user**; separate admin account for installs (UAC prompts become meaningful).
- Windows Hello (PIN/biometrics) for sign-in; screen lock after a few minutes.
- Back up (File History/OneDrive plus an offline external drive); test a restore.
- Run untrusted repos/tools in a VM, Windows Sandbox, a dev container or a cloud environment.

**Browser**: keep it updated; minimal extensions from known publishers (extensions can read every
page); separate profiles for work/personal/crypto; block third-party cookies.

**Phone**: OS updates, screen lock with a strong PIN, app installs only from official stores,
review app permissions, enable Find My / Find My Device, SIM PIN.

**Networks**: home router admin password changed, WPA3 or WPA2-AES, firmware updated, WPS off,
remote admin off. **Public Wi-Fi**: HTTPS already encrypts most traffic; a reputable VPN mainly
adds privacy from the local network/ISP — it does not make you anonymous or stop phishing/malware.
Note that VPN use is legal in the UAE but using one to commit a crime or to access blocked
content/services can be an offence — keep usage lawful.

**Crypto holdings**: long-term coins in a hardware wallet; seed phrase offline (never photographed,
typed or stored in cloud); a separate "hot" wallet with small amounts for dApps; revoke stale token
approvals (revoke.cash).
