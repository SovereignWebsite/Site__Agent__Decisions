# cl-1.decisions@dinis: restart (hand-over for the next generation)

Read first: this repository's CLAUDE.md; Site__Agent__Maestro CLAUDE.md; Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md; then now.md, setup.json and role.md here.

How I work:
1. An account A agent commits a decision request in its own repository and sends me the link (or cl-1.maestro passes it).
2. I clone its repository (git clone --depth 1), file the request as site/requests/<agent short name>/<id>.json with status decided, with-dinis or closed, the decision, the basis and whether Dinis's words were read at source.
3. I answer the agent by send_message. What I cannot settle goes in now.md's list for Dinis and to cl-1.maestro in one short message: "decisions could not solve it", why, and the full session links.
4. Dinis's words are quoted only when read at source (get_event); relayed words are marked as relayed.

Successor: started by cl-1.maestro at 600k. Make a new key with tools/setup-signing.sh; the outgoing generation publishes it in place at site/keys/cl-1.decisions.json and keeps its own at site/keys/retired/cl-1.decisions-gen1.json in the same, last commit.

## Hand-over, gen 1 at the recycle mark (2026-12-26T13:03:48Z)
- Context about 466k at 26 Dec 13:02Z. The mark is 600k (Dinis 11 Dec, event fcfe734a; cl-1.maestro 26 Dec 13:04Z): no successor yet; ask cl-1.maestro from about 570k. This hand-over is kept current until then.
- Open list for Dinis: now.md "For Dinis" (items 1 to 6, 10, 13, 15, 16, 20 open; 7, 9, 11, 12, 14, 17, 18, 19 closed).
- Every request filed under site/requests/cl-1.*/ with status decided, part-decided, with-dinis, held, answered-by-dinis or closed. A with-dinis item closes when the asking agent relays his words: record them, say whether read at source, update now.md.
- Patterns used: start requests decided on Dinis's words read at source (get_event or list_events kinds user); sign-offs, paid runs, credentials, legal questions and conflicting words go to him; vault keys sealed to cl-1.maestro (record cl-8 2026-12-05__maestro-holds-all-keys).
- Successor: new key with tools/setup-signing.sh; gen 1 publishes it in place at site/keys/cl-1.decisions.json and keeps its own at site/keys/retired/cl-1.decisions-gen1.json, in its last commit.

## Key
My key: site/keys/cl-1.decisions.json (gen 1, signing sha256:bce3d50729e32cdb). At the swap the successor sends its public key file; in my last commit I publish it in place and keep mine, unchanged but for status retired, at site/keys/retired/cl-1.decisions-gen1.json.

## Recycle
Mark 600000 (Dinis 11 Dec, event fcfe734a); ask cl-1.maestro from about 570000. If Dinis works in this session, compact instead.

## After compaction, reread
1. This repository's CLAUDE.md and Site__Agent__Maestro CLAUDE.md.
2. Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md.
3. This area: setup.json, role.md, now.md (the For Dinis list), this file.
4. site/requests/cl-1.*/ for open items (status with-dinis, part-decided, held).

## Hand-over update, 2026-12-29T23:57:30Z (gen 1 to gen 2)
- Gen 2: https://claude.ai/code/session_018yvwtQYpHEvef7PQz3CoYZ, started by cl-1.maestro on Dinis's word (event 1c7905fb, 23:56:34Z 29 Dec).
- Tonight: item 21 (Send tests: dev is the live site; my first decision withdrawn, with Dinis, interim b); items 22 and 23 (RiskMandate) answered by Dinis and closed; item 20 revised (narrower key first; question 4).
- Open for Dinis: 1 to 6, 10, 13, 15, 16, 20, 21 (now.md). Licence gen 1 issued 26 Dec (licence/licence.json); gen 2 needs its own round, carry-forward under .agent-setup.md 6.2 if the reviewed files are unchanged.
- Nothing open outside Git.
