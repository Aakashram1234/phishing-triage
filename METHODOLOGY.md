# Phishing Email Triage — Methodology

The repeatable process used to triage every reported email in this portfolio.
A reported email is worked through these stages in order; the output is a
verdict and a set of recommended actions.

## Safe-handling rules (apply at all times)

Reported emails are treated as **live malicious samples** until proven otherwise.

- **Never click links.** Resolve and inspect URLs with tooling, not a browser.
- **Never open attachments** on a normal workstation. Hash them and submit the
  hash; detonate only in an isolated sandbox/VM if needed.
- **Defang all indicators** in any writeup — `hxxp://`, `evil[.]com`,
  `198[.]51[.]100[.]23` — so a reader cannot click them by accident.
- Analyse emails as **plain text** (`.eml` source). Do not render the HTML body
  in a mail client — rendering can trigger remote-content beacons.

## Stage 1 — Triage intake

Record the basics: who reported it, the `From` display name and address, the
`Subject`, the `Date`, and the apparent theme. Form an initial hypothesis
(credential phish / BEC / malware delivery / commodity spam).

## Stage 2 — Header analysis

The headers are the hardest part of an email to fake convincingly.

- **Authentication results** — read `Authentication-Results` /
  `Received-SPF`: do `SPF`, `DKIM`, and `DMARC` pass or fail? Record each.
- **Critical nuance:** SPF/DKIM/DMARC passing only proves the message was
  *genuinely sent by the sending domain* — it does **not** mean the email is
  safe. Attackers send from domains they legitimately control. Auth `pass` on
  an attacker-owned or throwaway domain is expected, not reassuring.
- **Address consistency** — compare `From`, `Return-Path`, and `Reply-To`. A
  `Reply-To` pointing somewhere unrelated to `From` is a classic redirect used
  in BEC and advance-fee fraud.
- **Display-name spoofing** — does the display name claim a brand
  (`Amazon`, `Coinbase`) while the address is an unrelated domain? Note any
  obfuscation of the display name (spacing, Unicode look-alikes).
- **Received chain** — trace the originating server / IP. Note the true
  sending infrastructure and whether it matches the claimed brand.

## Stage 3 — Content & social-engineering analysis

- Identify the **lure / pretext** (security alert, locked account, invoice,
  delivery, prize).
- Identify the **psychological levers**: urgency ("within 24 hours"),
  authority (impersonated brand/executive), fear (account locked, legal
  threat), greed (prize/refund).
- Note **brand impersonation** and **language tells** (grammar, odd phrasing,
  generic greeting).
- Note **evasion techniques** — Unicode obfuscation of brand names, text
  rendered as images, near-empty HTML bodies, content pushed into an
  attachment to dodge body-text scanners.

## Stage 4 — URL & link analysis

- Extract every URL from the raw source.
- **Defang** before recording.
- Identify the **real destination** — look-alike / typosquatted domains,
  redirect chains, URL shorteners, raw IP addresses, credential-harvesting
  paths.
- Check reputation: urlscan.io, VirusTotal, URLhaus.

## Stage 5 — Attachment analysis

- Identify the file by **type and real content**, not by its name — a
  `.pdf` filename can wrap anything; check the actual file signature.
- Compute the **SHA-256** hash. Submit the *hash* to VirusTotal first.
- For documents: check for embedded URLs, scripts, or macros.
- Detonate only in an isolated sandbox if hash lookups are inconclusive.
- A claimed "statement" or "invoice" attachment is a common way to move the
  malicious payload (a link or script) out of the email body, where content
  filters look, and into a file the user must open.

## Stage 6 — IOC extraction

Consolidate every indicator into one table — sender addresses, `Reply-To`,
originating IPs, domains, URLs, file names, file hashes — all defanged.
These are what gets actioned and shared.

## Stage 7 — Verdict & recommended actions

Assign a verdict with a confidence level:

- **Malicious** — confirmed phishing / malware delivery.
- **Suspicious** — strong indicators, not fully confirmed.
- **Spam** — unsolicited bulk/commercial mail, not a targeted credential or
  malware threat. (Distinguishing spam from true phishing is a real triage
  decision and is recorded explicitly.)
- **Benign** — legitimate.

Then recommend the response actions a SOC would take, which may include:
block the sender address / domain, sinkhole or block the URLs and domains,
quarantine and purge the message from all mailboxes, notify recipients,
hunt for other recipients or for clicks, and — if a user interacted —
escalate to incident response.

## Stage 8 — ATT&CK mapping

Map to MITRE ATT&CK — `T1566.001` (attachment), `T1566.002` (link),
`T1566.003` (via service) — plus any follow-on techniques the lure implies
(e.g. `T1078` Valid Accounts for a successful credential phish).
