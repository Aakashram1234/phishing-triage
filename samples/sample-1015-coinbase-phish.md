# Sample 1015 — "Coinbase: your phone number has been changed"

**Verdict: Malicious — phishing.** Credential phish impersonating Coinbase,
crypto-account theft. Confident on the verdict.

| | |
|---|---|
| From | `C o i n b a s e <noreply-coinbasewalletverifiying.irs.mantab[@]shangriladogchew[.]com>` |
| Subject | `Important: You phone number has been changed - Case# 83899065` |
| Date | 2023-07-28 |
| ATT&CK | T1566.002 — Phishing: Spearphishing Link |

## What it is

A fake Coinbase alert saying the phone number on your account was changed. The
idea is panic — if you didn't change it, someone else did, so you rush to
"secure" your account and end up on a fake Coinbase login that harvests your
credentials. Crypto accounts are a favourite target because once the attacker
is in, they just drain the wallet — no chargebacks.

## How I worked it

**The sender isn't Coinbase.** Display name is spaced out as `C o i n b a s e`
(again, to dodge a filter looking for the plain word "Coinbase"), and the
address is `...@shangriladogchew[.]com`. The local part is stuffed with
trust words — "coinbase", "wallet", "verifiying", even "irs" — but the actual
domain is `shangriladogchew.com`, which is obviously not Coinbase. The whole
left side of the address is decoration; the domain is what counts.

**SPF passed — and same lesson as the Amazon one.** Auth shows `spf=pass`, and
the mail was actually sent through Amazon SES (`amazonses.com`,
`23.249.218.14`). That's not Coinbase infrastructure — it's a bulk email
provider anyone can sign up for. SES happily authenticates whatever domain the
sender set up, so `spf=pass` here just means "the scammer configured their SES
account properly." It does not mean the email is from Coinbase. Sending phish
through a reputable provider like SES is deliberate — it borrows the provider's
good reputation to get past filters.

**`Case# 83899065`** — fake reference number, same trick as the Amazon one, to
look like a legitimate support ticket.

**Note on the links:** the only URL I could pull cleanly from the source was a
PHPMailer GitHub link, which is just a leftover from the bulk-mailer software
the scammer used to send this — not the phishing link itself. The actual
"secure your account" link is in the HTML body. I didn't render the HTML
(that's how you stay safe), so in a full triage the next step would be to
extract that link from the raw HTML and run it through urlscan.io / VirusTotal
without clicking it. The verdict doesn't need it though — the sender and the
impersonation already settle this.

## IOCs (defanged)

| Type | Value |
|------|-------|
| Sender | `noreply-coinbasewalletverifiying.irs.mantab[@]shangriladogchew[.]com` |
| Sender domain | `shangriladogchew[.]com` |
| Sending infra | Amazon SES — `23[.]249[.]218[.]14` (`amazonses[.]com`) |
| Fake reference | `Case# 83899065` |

## What I'd do with it

- Block the sender address and `shangriladogchew[.]com`.
- Quarantine/purge the email from other mailboxes.
- Extract the phishing URL from the HTML body, check it on urlscan.io /
  VirusTotal, and block the domain it leads to.
- Report the sending account to Amazon SES abuse — they will kill accounts
  used for phishing, which takes the campaign's sending capacity down.
- If anyone reached the fake login and entered Coinbase credentials, treat the
  account as compromised — those funds are at immediate risk.

## What this one taught me

A scammer sending through a trusted provider (Amazon SES, SendGrid, etc.) will
get `spf=pass` and inherit that provider's clean reputation. So "it came from
Amazon SES and passed SPF" is not a safety signal — plenty of phishing is sent
exactly that way. Judge the email on the From domain vs. the brand it claims,
not on the provider that carried it.

---
*Analysed from the `.eml` source. HTML body not rendered and no link detonated;
verdict rests on the sender and impersonation, which are conclusive.*
