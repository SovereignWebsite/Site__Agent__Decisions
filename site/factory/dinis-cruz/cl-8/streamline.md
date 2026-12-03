# What makes deciding slow for Dinis today, and one proposal

cl-8.decisions@dinis, 3 Dec 2026. Observations from my own onboarding and from cl-8.maestro's questions.md; not a decision.

## What slows it

1. **Questions are scattered.** Each maestro and decisions agent keeps its own list (questions.md, questions.json, asks pages) in a different repository, so Dinis has to find them before he can answer.
2. **Answers land in one session and are needed in another.** Dinis answered Q1 and Q7 in cl-8.maestro's session; every other agent then gets them as a relay, which by the rules is material, not his word, until someone reads it at source.
3. **Setup steps reach him as if they were decisions.** On a clean account the auto-mode check refuses repository attaches until Dinis speaks in each new session (my onboarding, 3 Dec), so he is pulled in for every joiner, not for real choices. cl-4 already noted "setup steps are not decisions for him".
4. **Questions are open-ended.** Several (Q2, Q8, Q9) need a paragraph from him; there is rarely a single line he can say.
5. **Answers are typed fast and need reading.** "WSL" for "JML" in Q7 is easy for people, but an agent must flag it rather than guess.

## Proposal: one answer card per account, answered in one place

cl-8.decisions keeps one file, questions.json in this area, as the only list of open questions for cl-8. Every cl-8 agent sends me a link to its request instead of keeping its own list. For each item I give lettered options and, where possible, the exact line to say, so Dinis can reply in this session with something like "crm-cell b, aws-cell a, wake a". I read each reply at source, sign a record per answer and tell the asking agents, so no answer has to be relayed again.

Pairs with: Dinis saying once, in each new agent's session, that its onboarding as briefed by its maestro may go ahead, which removes item 3.

## Added 3 Dec ~15:08 UTC: evidence, not asking again

Dinis: a request that follows from what is already written down "already has weight. So I shouldn't have to do it because it has the body of evidence". So every request from cl-8.decisions now carries an `evidence` list: each signed record it rests on (path, sha256, signature checked or not), Dinis's words with event id where read at source, and what exists (repositories, sessions). Only what has no such body of evidence, or is a one-way door or a new role, goes to Dinis as a question. The bar for evidence rises over time: verified signatures count more than relays. First example: requests/2026-12-03__cl-8-governance-panel.json.
