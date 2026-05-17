# Sample 1012 — "Global Merit Expert" loan offer

**Verdict: Malicious — advance-fee fraud (scam).** Not a credential phish and
not normal spam — it's a lead-in to a loan scam. Confident on the verdict.

| | |
|---|---|
| From | `shore[@]suksapan[.]or[.]th` |
| Reply-To | `globalmeritexperts[@]gmail[.]com` |
| Subject | `Hi` |
| Date | 2023-08-02 |
| ATT&CK | T1566.002 — Phishing (link/contact lure), advance-fee fraud |

## What it is

An unsolicited "we offer loans of all kinds" email — personal loans, mortgages,
auto, business, the lot — signed off by a "Mr Richard Owen" from "Global Merit
Expert." It wants you to reply and start a conversation. This is the classic
opening move of an advance-fee loan scam: hook you with an easy loan, then once
you're talking, ask for an upfront "processing fee" or "insurance" that you pay
and the loan never comes.

## How I worked it

The headers are what give this one away, and they tell a different story than
the body does.

**The From and Reply-To don't match — on purpose.** The email is *from*
`shore@suksapan.or.th` but the Reply-To is `globalmeritexperts@gmail.com`. So
if you hit reply, your message doesn't go back to the sender — it quietly goes
to a Gmail account instead. And notice the body says to contact that exact
Gmail address too. The `suksapan.or.th` address is just the delivery vehicle;
the Gmail is where the scammer actually wants you. A real company does not run
its loan business out of a free Gmail account.

**The sending account looks compromised, not owned.** `suksapan.or.th` is a
Thai organisation's domain — nothing to do with loans. The headers show the
mail was sent by an authenticated user (`shore@suksapan.or.th`) but the
connection came from `102.69.139.111`, which geolocates to Africa, through a
mail host in Thailand. An authenticated login to a Thai mailbox from an
African IP, sending loan spam — that reads like the `shore` mailbox was
compromised and is being used to send scam mail. The real owner probably has
no idea.

**Authentication actually failed here.** Unlike sample 1014 where everything
passed, this one is `spf=softfail`, `dkim=none`, `dmarc=none`, and Microsoft's
own `compauth=fail`. SoftFail means the sending IP isn't an approved sender for
`suksapan.or.th` — consistent with the mailbox being abused rather than the
mail being sent through the domain's proper servers.

**The lure is low-effort.** Subject is just "Hi". Generic greeting, no name,
sent to "Recipients" (a blind bulk send). No urgency, no brand — this one isn't
trying to scare you, it's trying to sound like an opportunity. Different bait,
same goal.

## IOCs (defanged)

| Type | Value |
|------|-------|
| From address | `shore[@]suksapan[.]or[.]th` (likely compromised mailbox) |
| Reply-To / scam contact | `globalmeritexperts[@]gmail[.]com` |
| Sending IP | `102[.]69[.]139[.]111` |
| Relay host | `host4[.]ns[.]co[.]th` (`202[.]129[.]206[.]234`) |
| Persona | "Mr Richard Owen", "Global Merit Expert" |

## What I'd do with it

- Block the `globalmeritexperts[@]gmail[.]com` reply address — that's the part
  that matters, it's where victims get funnelled.
- Quarantine/purge the email from any other mailboxes it hit.
- Block the sending IP `102[.]69[.]139[.]111`.
- This one's worth a courtesy heads-up: `suksapan.or.th` looks like a real org
  whose mailbox is compromised — in a job with the time for it, notifying them
  would be the decent move.
- No links or attachments, so no sandboxing needed — the "payload" here is
  simply replying to the scammer.

## What this one taught me

Check `Reply-To` against `From` every time. They're separate headers for a
reason, and when they point at different places it's almost always
deliberate — the visible sender is the disguise, the Reply-To is where they
actually want your reply to land. Also a good reminder that "malicious" isn't
only credential phishing or malware — a scam that just wants you to *reply* is
still malicious, and still gets blocked.

---
*Analysed from the `.eml` source. No links or attachments to detonate; verdict
is based on the headers and the body lure.*
