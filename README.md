# Phishing Email Triage Portfolio

Hands-on phishing email triage — six real phishing/spam emails worked end to
end the way a SOC analyst handles a reported message: header analysis,
sender and authentication checks, social-engineering breakdown, URL and
attachment review, IOC extraction, and a verdict with recommended actions.

The samples are real phishing emails from the public
[Phishing Pot](https://github.com/rf-peixoto/phishing_pot) collection.

## Why this repo

Phishing triage is the most common day-one task in a SOC. This repo shows I
can take a reported email, work it methodically, reach a defensible verdict,
and say what should happen next — and that I can tell **phishing apart from
spam**, which matters because the two are handled very differently.

Every writeup is done from the `.eml` source only. Links were not clicked and
attachments were not detonated; each writeup is explicit about what was and
wasn't checked.

## How to read this repo

- **[METHODOLOGY.md](./METHODOLOGY.md)** — the repeatable 8-stage triage
  process and the safe-handling rules applied to every sample.
- **[samples/](./samples/)** — one writeup per email.

## Samples

| # | Sample | Lure | Verdict | The main takeaway |
|---|--------|------|---------|-------------------|
| 1 | [1014 — Amazon "account locked"](./samples/sample-1014-amazon-phish.md) | Brand impersonation, PDF attachment | Phishing | SPF/DKIM/DMARC all *passed* — and it's still phishing |
| 2 | [1012 — "Global Merit" loan offer](./samples/sample-1012-loan-scam.md) | Advance-fee loan scam | Malicious (scam) | From ≠ Reply-To; sent from a compromised mailbox |
| 3 | [1015 — Coinbase "number changed"](./samples/sample-1015-coinbase-phish.md) | Crypto credential phish | Phishing | Phish sent via Amazon SES still passes SPF |
| 4 | [1016 — MetaMask "wallet blocked"](./samples/sample-1016-metamask-phish.md) | Crypto credential phish | Phishing | Redirector links hide the real destination |
| 5 | [1011 — "Therapal" back-pain pitch](./samples/sample-1011-pharma-spam.md) | Product spam | Spam | Spam vs phishing — and why the difference matters |
| 6 | [1017 — German weight-loss email](./samples/sample-1017-weightloss-spam.md) | Weight-loss spam | Malicious spam | A trusted brand in `From` means nothing — check Reply-To |

## Tools used

| Purpose | Tool |
|---------|------|
| Header / source inspection | `.eml` raw source, command-line text tools |
| Header authentication review | MXToolbox Email Header Analyzer |
| URL inspection (no clicking) | urlscan.io, VirusTotal, URLhaus |
| Link/redirect expansion | urlscan.io, URL unshorteners |
| File / attachment checks | VirusTotal (hash lookup), sandbox for detonation |
| Decoding / defanging | CyberChef |
| Sender / IP reputation | WHOIS, AbuseIPDB, Cisco Talos |

## Skills shown

- Reading email headers — SPF / DKIM / DMARC, `Received` chains, `From` vs
  `Reply-To` vs `Return-Path`.
- Knowing that **authentication passing does not mean an email is safe**.
- Spotting display-name spoofing, Unicode obfuscation, and trusted-brand and
  trusted-provider abuse.
- Safe handling of malicious samples — defanging, no clicking, no detonation.
- Distinguishing phishing, scams, and commodity spam, and triaging each
  appropriately.
- Turning analysis into clear IOCs and concrete response actions, mapped to
  MITRE ATT&CK.
