# Sample 1017 — German weight-loss spam ("schneller Gewichtsverlust")

**Verdict: Spam — malicious.** Unsolicited bulk weight-loss spam, but with
fake-sender tricks that push it past harmless advertising. Confident it's
unwanted and should be blocked.

| | |
|---|---|
| From | `Magisches Schlankheitssystem <otto-newsletter[@]newsletter[.]otto[.]de>` |
| Reply-To | `reply_to[@]winner-win[.]art` |
| Return-Path | `return[@]winner-win[.]art` |
| Subject | `Individuelle Prognose für schnellen Gewichtsverlust` |
| Date | 2023-08-03 |
| ATT&CK | T1566.002 — Phishing: Spearphishing Link (link-driven; spam/scam) |

## What it is

A German-language email promising a personalised fast-weight-loss plan. The
display name is "Magisches Schlankheitssystem" ("magic slimming system"). It's
selling a weight-loss product/scheme — so commodity spam by intent — but the
headers show deliberate sender forgery, which is why I'd treat it as malicious
spam rather than a harmless newsletter, and it sits close to scam territory.

## How I worked it

**The From spoofs a real brand's domain.** This is the interesting part. The
From is `otto-newsletter@newsletter.otto.de` — Otto is a large, real German
retailer, and `newsletter.otto.de` is a plausible-looking newsletter address.
At a glance it looks legitimate. But the **Reply-To and Return-Path both point
to `winner-win[.]art`** — a completely unrelated domain. So whoever sent this
put Otto's domain in the From to look trustworthy, while the actual replies and
bounce-handling go to `winner-win.art`. The visible sender is fake.

**The headers confirm the From is forged.** Auth is `spf=softfail` — the
sending server isn't an authorised sender for `otto.de`. And the originating
host is `qktfxthukmwfnksijbkrjxkzhstbswa.whstr8` (`80.96.157.90`) — that
hostname is just a random string, the kind of throwaway infrastructure spam
operations use, nothing to do with Otto. So: real brand in the From, softfail
SPF, junk sending host, replies redirected elsewhere. The Otto address is
pure disguise.

**The links are tracker/redirect URLs.** The body has several
`bsq2.firiri[.]shop` links with long encoded paths — those long blobs are
tracking identifiers, and the `.shop` domain plus encoded path is a
redirect/landing setup, not a normal retailer link. There's also a `t.co`
(Twitter/X shortener) link. I didn't follow any of them. In a full triage
you'd expand them with urlscan.io to see the final landing page — likely a
weight-loss sales/scam page, possibly an order form that takes payment for
something that never arrives.

**The lure** leans on personalisation ("individuelle Prognose" — your personal
forecast) and a bit of greed/hope rather than fear. Emoji in the subject and
display name, which is a spam tell.

## IOCs (defanged)

| Type | Value |
|------|-------|
| From (spoofed) | `otto-newsletter[@]newsletter[.]otto[.]de` |
| Reply-To / Return-Path | `reply_to[@]winner-win[.]art`, `return[@]winner-win[.]art` |
| Real domain behind it | `winner-win[.]art` |
| Sending IP / host | `80[.]96[.]157[.]90` (`...whstr8`) |
| Redirect/landing links | `hxxp://bsq2[.]firiri[.]shop/...`, `hxxps://t[.]co/eYVtqVunRC` |

## What I'd do with it

- Block `winner-win[.]art` (the real sender), the `firiri[.]shop` redirect
  domain, and the sending IP `80[.]96[.]157[.]90`.
- Quarantine/purge from other mailboxes.
- Expand the `firiri.shop` and `t.co` links via urlscan.io and block the final
  landing domain too.
- Because the From spoofs `otto.de`, this is also worth noting to anyone
  monitoring brand abuse — real Otto customers could be fooled by it.
- No attachment, so no sandboxing — the risk is the links and the reply path.

## What this one taught me

A familiar, trusted brand in the From line means nothing on its own — check
Reply-To and Return-Path, because that's where the sender's real identity
leaks. Here Otto was in the From purely as a costume; `winner-win.art` was the
actual operator. When the From says one domain and Reply-To/Return-Path say
another, the From is the lie.

---
*Analysed from the `.eml` source. Links not followed and not expanded; verdict
is based on the forged sender headers and the spam content.*
