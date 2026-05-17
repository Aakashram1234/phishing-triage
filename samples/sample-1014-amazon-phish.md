# Sample 1014 — "Your Amazon account has been locked"

**Verdict: Malicious — phishing.** Fake Amazon security alert, credential
theft. Confident on this one.

| | |
|---|---|
| From | "Amazon Service" `<cs-noreplygrusakgrusuk0384911323[@]arulnotes[.]com>` |
| Subject | `[Important] Unauthorized access; Your A̜m̜a̜z̜o̜n account has been locked...` |
| Date | 2023-07-26 |
| ATT&CK | T1566.001 — Phishing: Spearphishing Attachment |

## What it is

Classic "your account is locked, verify now" email pretending to be Amazon.
Fake case number in the subject to make it feel like a real support ticket,
and the usual pressure to act fast before you stop and think.

## How I worked it

First thing I do is ignore the display name and look at the actual sending
address. Display name says "Amazon Service" — address is `arulnotes[.]com`.
That's it, really. Amazon doesn't send from `arulnotes.com`. Once the From
domain has nothing to do with the brand it's claiming, I'm basically done —
everything after this is just confirming it.

Next I looked at the subject properly. It's written `A̜m̜a̜z̜o̜n` — there's a
weird invisible character stuck after every letter. You still read it as
"Amazon" but it's not the plain word "Amazon" anymore. That's done on purpose
so a filter looking for the text "Amazon" walks straight past it. A real
company would never mangle its own name like that.

Then the headers. This is the part that surprised me a bit the first time —
SPF, DKIM and DMARC **all passed**:

```
spf=pass ... dkim=pass ... dmarc=pass  (all on arulnotes.com)
```

I had to think about what that actually means. Those checks aren't saying
"this email is safe" — they're only saying "this really was sent by
arulnotes.com." And of course it passes: the attacker *owns* arulnotes.com, so
their own mail authenticates fine. So the auth result is a bit of a trap. It
looks reassuring and it isn't. The thing that matters is still the same
mismatch — it says Amazon, it came from arulnotes.com.

Last thing — the body. I decoded the email body and it's basically empty, just
one blank character, no text and no link. That seemed odd until I saw the
attachment: a PDF called `StatementAmazon#CASE-3987187467.pdf`. So the actual
payload isn't in the email at all, it's in the PDF. Makes sense — scanners read
the email body, they don't easily read inside an attachment, so moving the bad
link into a PDF gets it past them. I checked the file is a genuine PDF (it
starts with `%PDF-1.7`, not a renamed .exe). I did **not** open it — going off
the `.eml` only — but a phishing PDF like this usually has a "verify your
account" button going to a fake Amazon login page.

## IOCs (defanged)

| Type | Value |
|------|-------|
| Sender | `cs-noreplygrusakgrusuk0384911323[@]arulnotes[.]com` |
| Domain | `arulnotes[.]com` |
| Origin IP | `209[.]85[.]221[.]193` (sent via a Google relay) |
| Attachment | `StatementAmazon#CASE-3987187467.pdf` |

## What I'd do with it

- Block `arulnotes[.]com` and the sender at the gateway.
- Pull the email from any other inboxes that got it.
- Get the PDF hashed and run through VirusTotal / a sandbox, then block
  whatever URL it's hiding.
- Check if anyone actually opened the attachment. If someone got as far as
  typing their Amazon password into the fake page, that's now a compromised
  account — reset it and escalate.

## What this one taught me

A passing SPF/DKIM/DMARC result does **not** mean an email is safe. It only
tells you which domain sent it. Attackers send from their own domains, so their
phishing authenticates just fine. I'll be checking the From domain against the
brand it claims, not trusting a green "auth passed."

---
*Analysed from the `.eml` source. PDF attachment was not detonated — verdict
is based on the headers and impersonation, which are conclusive on their own.*
