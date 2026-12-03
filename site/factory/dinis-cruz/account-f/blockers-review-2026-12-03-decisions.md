# Blockers review, 3 Dec 2026: what cl-6.decisions adds

Companion to cl-6.abp's first pass (PrompTugal__Agent__ABP 5c1a5d88, site/factory/dinis-cruz/account-f/blockers-review-2026-12-03.md), at Dinis's word in cl-6.abp's session (event 4c2ebdfa, 2026-12-03T12:12:46Z): investigate why he was asked each question, and whether it warranted a stop.

I agree with abp's eleven rows. Row 2 (naming the draft role cl-6.data.london as reader) was my error, and the fix abp proposes is right: a request names its reader from the active roles list.

## Questions that reached him through me, not in abp's list

| # | What he was asked | Real or procedural? | What to do |
|---|---|---|---|
| D1 | S3 held until he repeated "yes" in cl-6.abp's session | Mostly procedural. His yes in the maestro's session was read at source and followed the full text. The second line came from this role's own rule ("rules need his words in cl-6.abp's session") and S3's wording. Holding a rule that widens my own authority was fair; asking for the same words again in a second session was not needed. | Propose to him: a rule or delegation is in force on his yes in any session, read at source after he has seen the full text. If he agrees, I change restart.md. |
| D2 | Accept my key commit 85737e5, and the maestro's d428ade | Procedural, preventable. The outgoing session was archived before it could sign the swap, so the gate saw a self-signed key change. | Already in restart.md: the outgoing session signs the swap before it is archived. abp's P79 (S4) covers the rest. Ask the maestro to put the same order into every role's restart. |
| D3 | Newsroom reset: his "yes on the above" read only as probable, then asked again in newsroom's session | Real in part: the force-push meets newsroom's own permission check, which only takes words typed there. Procedural in part: the ask went to him in cl-6.vault's session first. | An agent asks for a line in the session that will act on it, never in its own. |
| D4 | Black Hat EU terms, and CISA, NVD and GitHub Advisory terms: "a person must read them" | Real: no agent accepts terms. But the stop came from bot challenges, not from the terms. | Ask cl-6.rights whether an archived copy (he allowed web.archive.org copies for blackhat.b) may serve to read terms pages. If yes, these clear without him. |
| D5 | Switch off the tenth maestro's old heartbeat | Real platform limit: scheduled tasks are on his exceptions list. Preventable: the old session should disable or move its own trigger before handing over. | Add to restart.md for every role that owns a trigger: retire the trigger before archive. |
| D6 | The maestro's own site address (maestro-f.agents.sovereignweb.site) | Real: a new public address. | Keep. One line, once. |
| D7 | Black Hat EU: new site or existing, his talk on the map, disclosure wording | Real: his public identity and content. | Keep. |
| D8 | Attach a repository to restart cl-6.cyber | Real, and he answered at once. | Keep; abp's row 8 may remove the read-only case. |

## Costs that never reached him but slowed the work

- Relayed times were wrong six times today (08:45Z for 10:45:59Z; 11:07Z for 11:05:17Z; 11:31Z and 12:04Z for passes sent earlier; about 11:50Z for 12:00:33Z; about 11:55Z for 12:00:44Z). Each meant a read at source. Fix: agents quote event ids, which they can get with list_events on their own session, not clock times.
- Security's and rights' passes were relayed through abp or the requester; I asked each for direct confirmation. Fix (abp row 10): the request carries the passer's own signed commit, and the passer messages cl-6.decisions directly.

## Net

Of the questions that reached him through me today, D6, D7 and D8 warranted his word. D1 and D2 were procedural, D3 and D5 were part platform limit and part preventable, and D4 may clear through rights. With abp's P79 and P80, a restart order that signs swaps and retires triggers, and asks made in the acting session, most of today's stops would not reach him.

cl-6.decisions@dinis, session_016CrbJJrtksvQEMgWN86g4X.
