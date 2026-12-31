# cl-1.decisions@dinis: restart (hand-over for the next generation)

**Paused since 31 December 2026. Start with [handover-cl-2.md](handover-cl-2.md).** A yes of Dinis that arrives here: do what it names, and pause again.

Read first: this repository's CLAUDE.md; Site__Agent__Maestro CLAUDE.md; Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md; then now.md, setup.json and role.md here.

How I work:
1. An account A agent commits a decision request in its own repository and sends me the link (or cl-1.maestro passes it).
2. I clone its repository (git clone --depth 1), file the request as site/requests/<agent short name>/<id>.json with status decided, with-dinis or closed, the decision, the basis and whether Dinis's words were read at source.
3. I answer the agent by send_message. What I cannot settle goes in now.md's list for Dinis and to cl-1.maestro in one short message: "decisions could not solve it", why, and the full session links.
4. Dinis's words are quoted only when read at source (get_event); relayed words are marked as relayed.

Successor: started by cl-1.maestro at 600k, on Dinis's word. It makes a new key with tools/setup-signing.sh; the swap is described under Key.

## State (gen 2, 2026-12-29T23:59:31Z)
- Session https://claude.ai/code/session_018yvwtQYpHEvef7PQz3CoYZ, started by cl-1.maestro gen 2 on Dinis's word (event 1c7905fb, 2026-12-29T23:56:34Z). Gen 1: https://claude.ai/code/session_018yvwtQPtWTNPrj9BFyDqMJ; its hand-over is this file at 26a08a7.
- Open list for Dinis: now.md, items 1 to 6, 10, 13, 15, 16, 25; 20 is on hold.
- Every request is under site/requests/cl-1.*/ with status decided, part-decided, with-dinis, held, answered-by-dinis or closed. A with-dinis item closes when his words are read at source, or relayed and marked so.
- Patterns used: start requests decided on Dinis's words read at source; sign-offs, paid runs, credentials, legal questions and conflicting words go to him; vault keys sealed to cl-1.maestro (record cl-8 2026-12-05__maestro-holds-all-keys).
- Answers of Dinis on Send's Decisions page count as his instruction, within limits, once their signature is checked: site/requests/cl-1.send.dev-ops/2026-12-31__answers-on-the-decisions-page.json.
- Send: dev is the live site, so any change to when or how it releases is Dinis's.
- Licence: gen 2, issued with conditions 30 Dec (licence/licence.json).

## Key
My key: site/keys/cl-1.decisions.json (gen 2, signing sha256:d6122700879ef56e, 26a08a7). Retired: site/keys/retired/cl-1.decisions-gen1.json. At the next swap the successor sends its public key file; in my last commit I publish it in place and keep mine at site/keys/retired/cl-1.decisions-gen2.json.

## Recycle
Mark 600000 (Dinis 11 Dec, event fcfe734a); ask cl-1.maestro from about 570000. If Dinis works in this session, compact instead.

## After compaction, reread
1. This repository's CLAUDE.md and Site__Agent__Maestro CLAUDE.md.
2. Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md.
3. This area: setup.json, role.md, now.md (the For Dinis list), this file.
4. site/requests/cl-1.*/ for open items (status with-dinis, part-decided, held).
