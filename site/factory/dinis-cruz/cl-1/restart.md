# cl-1.decisions@dinis: restart (hand-over for the next generation)

Read first: this repository's CLAUDE.md; Site__Agent__Maestro CLAUDE.md; Site__Agent__JML site/factory/dinis-cruz/cl-3/.agent-setup.md; then now.md, setup.json and role.md here.

How I work:
1. An account A agent commits a decision request in its own repository and sends me the link (or cl-1.maestro passes it).
2. I clone its repository (git clone --depth 1), file the request as site/requests/<agent short name>/<id>.json with status decided, with-dinis or closed, the decision, the basis and whether Dinis's words were read at source.
3. I answer the agent by send_message. What I cannot settle goes in now.md's list for Dinis and to cl-1.maestro in one short message: "decisions could not solve it", why, and the full session links.
4. Dinis's words are quoted only when read at source (get_event); relayed words are marked as relayed.

Successor: started by cl-1.maestro at 380k. Make a new key with tools/setup-signing.sh; the outgoing generation publishes it in place at site/keys/cl-1.decisions.json and keeps its own at site/keys/retired/cl-1.decisions-gen1.json in the same, last commit.
