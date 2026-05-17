# Sample 1016 — "MetaMask: your wallet has been Blocked"

**Verdict: Malicious — phishing.** Credential/seed-phrase phish impersonating
MetaMask. Confident on the verdict.

| | |
|---|---|
| From | `"MetaMask" <info[@]kommunal[.]se>` |
| Reply-To | `info[@]kommunal[.]se` |
| Subject | `[IMPORTANT] Your wallet has been Blocked` |
| Date | 2023-07-27 |
| ATT&CK | T1566.002 — Phishing: Spearphishing Link |

## What it is

A fake MetaMask email claiming your wallet has been "blocked" and you need to
act to restore it. MetaMask is a crypto wallet, so the goal here is almost
certainly to get you onto a fake page asking you to "verify" or "import" your
wallet by entering your **seed phrase** (recovery phrase). Anyone who has your
seed phrase has your wallet — there's no reset, no support line, the funds are
just gone. That makes this a high-severity one.

## How I worked it

**The sender isn't MetaMask.** Display name is "MetaMask", actual address is
`info@kommunal[.]se` — a `.se` (Sweden) domain that has nothing to do with
MetaMask. MetaMask wouldn't email from a random Swedish domain. Same display-
name spoofing pattern as the Amazon and Coinbase samples.

**SPF passed — sent through a bulk-mail provider.** Auth is `spf=pass`, and the
originating server is `rs-158.mta.anpdm.com` (`91.227.208.158`) — Anpdm is a
bulk email marketing platform. Same story as the Coinbase sample: the mail
passes SPF because the sender set up their account on a legit mailing platform,
not because it's really from MetaMask. The `kommunal.se` mailbox may itself be
compromised and hooked up to the mailing tool — either way, the From domain vs.
the claimed brand is the giveaway.

**The link is a redirector.** I pulled the URLs from the body. Most are
harmless cosmetic stuff — Google Fonts, a CloudFront image host, Anpdm's own
image server — that's just how the HTML email is built. The one that matters
is `one-lnk[.]com/x1exEpKh4Q1i...`. `one-lnk.com` is a link-shortener /
click-tracking redirector — the real phishing destination is hidden behind it.
That's deliberate: the visible link looks neutral, and the redirector also lets
the attacker swap the final destination later. I did **not** click it — in a
full triage you'd expand it safely with urlscan.io or a URL unshortener to see
where it really lands before blocking.

**The lure** is short and fear-based — "wallet blocked", "[IMPORTANT]" — push
you to act before you think. No personalisation, generic send.

## IOCs (defanged)

| Type | Value |
|------|-------|
| Sender / Reply-To | `info[@]kommunal[.]se` |
| Sender domain | `kommunal[.]se` |
| Sending infra | `rs-158[.]mta[.]anpdm[.]com` — `91[.]227[.]208[.]158` |
| Phishing redirect | `hxxps://one-lnk[.]com/x1exEpKh4Q1i491fEvFn7cpmv_Y...` |

## What I'd do with it

- Block the sender `info[@]kommunal[.]se` and the `one-lnk[.]com` redirect URL.
- Expand the `one-lnk[.]com` link safely (urlscan.io), then block the final
  phishing domain it resolves to as well.
- Quarantine/purge from other mailboxes.
- Report the campaign to Anpdm abuse so they can shut the sending account.
- This one needs a sharper user warning than most — if anyone entered a wallet
  **seed phrase**, their crypto is likely already gone. Escalate immediately;
  the only real mitigation is moving funds to a new wallet faster than the
  attacker, so speed matters.

## What this one taught me

Shortened / redirector links (`one-lnk.com` here) are a normal part of phishing
— the neutral-looking link hides the real destination and can be repointed
later. You can't judge a link by the text shown; you expand it with tooling,
without clicking, before deciding. And crypto-wallet phishing is worth treating
as higher severity — there's no "reset password" once a seed phrase is gone.

---
*Analysed from the `.eml` source. The redirect link was not followed and the
HTML body not rendered; verdict rests on the sender and impersonation.*
