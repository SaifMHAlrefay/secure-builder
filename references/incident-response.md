# Personal and small-project incident response

Stay calm, act in this order: **contain → secure accounts → assess → recover → report → learn.**

## Leaked API key / secret (e.g. pushed to GitHub, pasted in chat, in a screenshot)

1. **Revoke/rotate the key now** at the provider (exchange, broker, OpenAI/Anthropic, AWS,
   Stripe…). Create a new one with least privilege.
2. Check the provider's activity: orders, withdrawals, usage/billing, new users or keys created.
3. For cloud keys: look for new instances/regions (crypto-mining), set budget alerts.
4. Then clean the repo history (git filter-repo or BFG), force-push, and ask GitHub support to
   purge cached views if needed. Cleaning history does not undo exposure — step 1 does.
5. Add push protection and a pre-commit secret scanner to stop a repeat.

## Clicked a phishing link / entered a password

1. Change that password from a known-good device (and anywhere it was reused).
2. Sign out all sessions; review MFA methods, recovery email/phone, forwarding rules and
   connected OAuth apps; remove anything unfamiliar.
3. If you entered a card/bank detail or OTP: call the bank's official number immediately to
   block the card and dispute transactions.
4. If a file was downloaded/run: disconnect from the network and scan (Defender offline scan);
   if anything is suspicious, back up documents (not programs) and reinstall Windows.

## Account taken over

Use the provider's official recovery flow (Google, Microsoft, Apple, Meta, Roblox, GitHub support).
Warn contacts that messages from the account may be scams. Once recovered: passkey/hardware MFA,
new recovery codes, review everything in the previous section.

## Malware / ransomware on a PC

Disconnect from networks; don't pay; photograph ransom notes; from a clean device change
passwords for accounts used on that PC (especially email, banking, exchanges, password manager);
restore from offline backups after a clean OS reinstall; check browser-saved passwords were not
stolen (infostealers target them — rotate them all).

## Stolen or lost laptop/phone

Use Find My Device / Find My to lock and, if needed, erase; BitLocker/FileVault means data is safe
if it was on; sign out of the device in Google/Microsoft/Apple accounts; revoke its sessions and
SSH/API keys; report to police (needed for insurance) and the carrier (SIM).

## Crypto stolen

Transactions can't be reversed. Move remaining funds from any exposed wallet to a new one created
on a clean device; revoke token approvals; record transaction hashes; report to the exchange (they
may freeze funds that arrive there) and to police. **Ignore "recovery services"** contacting you —
they are a second scam.

## Reporting in the UAE

- Dubai Police **eCrime** platform: ecrime.ae (online fraud, hacking, blackmail).
- Abu Dhabi Police **Aman** service: 8002626 (toll-free) or the app; emergencies 999.
- National: report cyber incidents to the UAE Cybersecurity Council / aeCERT (TDRA) channels.
- Your bank's fraud line for anything involving cards or transfers.
- Keep evidence: screenshots with timestamps, URLs, phone numbers, transaction IDs, emails with
  full headers. Don't delete the messages.
