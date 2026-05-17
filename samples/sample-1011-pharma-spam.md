# Sample 1011 — "Get rid of back pain — try Therapal!"

**Verdict: Spam (malicious-adjacent), not phishing.** Unsolicited bulk
product spam. Lower severity than the phishing samples — and the spam-vs-
phishing call is the whole point of this one.

| | |
|---|---|
| From | `"Stephanie C. Frisbie" <samranefahim[@]gmail[.]com>` |
| Subject | `_Get_Rid_of_Back_Pain_Easily.Try_Therapal!_` |
| Date | 2023-07-28 |
| ATT&CK | Not a clean ATT&CK fit — commodity spam, not a targeted intrusion technique |

## What it is

A product pitch for a back-pain remedy ("Therapal"). No account scare, no
brand impersonation, no attachment, no credential trap. It just wants you to
click through and look at / buy a product. This is **spam**, not phishing —
and I think it's worth being explicit about why, because triaging the
difference is a real part of the job.

## Spam vs phishing — why this is spam

Phishing is after something specific: your credentials, your money, code
execution. It impersonates someone you trust to get it. Spam is unsolicited
bulk advertising — annoying, low-quality, sometimes dodgy, but it's not trying
to steal your password or break into the network.

This email:
- doesn't pretend to be a brand you have an account with
- doesn't claim anything is locked / suspended / unauthorised
- has no attachment and no credential-harvesting page
- is just pushing a product

So it gets handled as spam: filter it, don't panic. If a user reported it
expecting a phishing verdict, the right answer is "this is spam, here's the
difference" — not inflating it into an incident.

## How I worked it

**The From is mismatched.** Display name "Stephanie C. Frisbie", address
`samranefahim@gmail.com` — name and address don't relate at all. Common in
spam; the name is random dressing.

**Auth is `spf=none`.** No SPF record in play — the message went out through
Google Groups infrastructure rather than a domain with proper mail
authentication. The headers reference `monkey56.skin` and Google Groups URLs,
which is the sending mechanism — spam blasted via a Google Groups setup.

**The links point to product/redirect destinations.** The body has Google
Groups links, a couple of `imgur` images (the product pictures), and two
TinyURL links — `tinyurl.com/2jcccaj3` and `tinyurl.com/mvejw6rf`. The
TinyURLs are shorteners hiding the real product/affiliate page. I didn't
expand them. Even though this is "just spam", the shorteners *could* lead
somewhere worse, so the honest call is: verdict is spam based on content, but
the final URLs weren't verified — if you wanted to be thorough you'd expand
them with urlscan.io to confirm they're only a product page and not something
malicious.

## IOCs (defanged)

| Type | Value |
|------|-------|
| Sender | `samranefahim[@]gmail[.]com` |
| Sending IP | `209[.]85[.]167[.]208` (Google) |
| Associated domain | `monkey56[.]skin` |
| Shortened links | `hxxps://tinyurl[.]com/2jcccaj3`, `hxxps://tinyurl[.]com/mvejw6rf` |

## What I'd do with it

- Mark as spam and let mail filtering handle it — block the sender if it keeps
  coming.
- No incident response needed; nobody's credentials or access are at risk.
- If being thorough: expand the TinyURLs via urlscan.io to confirm they're
  only a product page. If one turned out to be malicious, the verdict would
  get upgraded — but on the content as it stands, this is spam.
- If a user reported it, reply explaining it's spam not phishing, so they
  learn the difference for next time.

## What this one taught me

Not everything reported as "phishing" is phishing. Spam and phishing get
handled very differently — and over-calling spam as phishing wastes incident-
response effort, while under-calling phishing as spam is dangerous. The
deciding question is *what does the email actually want* — a product sale
(spam) or your credentials / money / access (phishing). This one only wants
a sale.

---
*Analysed from the `.eml` source. Shortened links not expanded; spam verdict
is based on content and intent, with that scope limit noted honestly.*
