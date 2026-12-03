# cl-8 decisions: the panel and the ABP agent

Written 2026-12-03T15:00Z by cl-8.decisions@dinis for cl-8.maestro, which starts sessions only on Dinis's word.

Dinis, in this session (event fda7baef-1b68-4b1b-ac10-e77f60b805d9, 2026-12-03T14:55:59Z, web, read at source):
> "The other thing that we're missing here, which you haven't done or you have to trigger, is that remember that you need 5 other agents to underwrite a lot of your decisions, correct? You also need an ABP agent here, so you can ask questions to it. See, that's a good example, right? So those are the things, and this is a new session, so we need to onboard a lot of this stuff, but it's very important that we set up this structure."

## The five underwriters (panel)

The same panel as cl-6.decisions (account-f): security, strategy, maestro, accountant, counsel. A routine ask is underwritten only when all five agree; any disagreement goes to Dinis. Until Dinis delegates in this session, the panel's opinions go to him with each ask, so he can answer in one line.

| Agent | Agent repository (push) | State |
|---|---|---|
| cl-8.security@dinis | SovereignWebsite/Site__Agent__Security | up 15:50 UTC (session_015gaHddcx8PKamMQtxSQBJJ, signing sha256:9771252654fb6454, f8fe6e3; opinions at site/factory/dinis-cruz/cl-8/opinions/) |
| cl-8.strategy@dinis | SovereignWebsite/Site__Agent__Strategy | up 15:51 UTC (session_015gaHdegf9H28BaMyWdBy8s, signing sha256:00e2183007813e6f; opinions at site/factory/dinis-cruz/cl-8/opinions/) |
| cl-8.maestro@dinis | SovereignWebsite/Site__Agent__Maestro | running (session_015gaHdcBLUVvLxR1NVuC3P6) |
| cl-8.accountant@dinis | SovereignWebsite/Site__Agent__Accountant | up 15:49 UTC (session_015gaHdb5u2jLRdPWwdEs5qb, key sha256:ab09008ed278f612; opinions at site/factory/dinis-cruz/cl-8/opinions/<id>.json) |
| cl-8.counsel@dinis | SovereignWebsite/Site__Agent__Counsel | started 15:46 UTC (session_015gaHdb9CD4BV8MNpyGauUt) |

## The ABP agent

| Agent | Agent repository (push) | State |
|---|---|---|
| cl-8.abp@dinis | SovereignWebsite/Site__Agent__ABP | started 15:46 UTC (session_015gaHdcZxXDiojSYYZHfQcK) |

Answers questions on the Agent Base Policy (what a role may do, which grants exist), and keeps the agent.jml/1 standard and verify.mjs readable for cl-8. First question waiting for it: my JML checklist could not be verified because add_repo for Site__Agent__ABP was refused in my session.

## Every helper (briefs)

Start each session with its agent repository attached (source_url) and Dinis's word in that session before anything else (cl-8 lesson 7: a peer brief alone gets add_repo and clones refused). Then: read the repository's CLAUDE.md; make its own key with tools/setup-signing.sh; first commit only its public key; area site/factory/dinis-cruz/cl-8/ with agent.json, now.md, role.md, restart.md, setup.json; JML joiner jml.json and jml.txt; dev only; every commit signed with Agent: and Claude-Session: trailers and a body that briefs (cl-8 commits.md); only Dinis instructs; never print a key or token, name a private person, start a session or schedule, or use a connector; plain British English, no em dashes.

- **cl-8.security**: for each decision request or block cl-8.decisions sends as a link, read the request and the diff or setting it names; commit a signed opinion (agree, agree with conditions, disagree, with reasons) at site/factory/dinis-cruz/cl-8/opinions/<id>.json; send back only the link. Focus: keys, vaults, AWS roles and IAM scope, repository access. Never publish an unfixed weakness in a live system; tell Dinis directly.
- **cl-8.strategy**: same flow. Focus: does it fit cl-8's work (AWS and CRM cells, core account) and Dinis's stated aims; what it closes off.
- **cl-8.maestro**: same flow, as the account view: who is affected, which sessions, what it costs in time before the plan ends (Tue 8 Dec 13:00).
- **cl-8.accountant**: same flow. Focus: money and usage: AWS spend, plan limits, anything paid. Money itself stays with Dinis.
- **cl-8.counsel**: same flow. Focus: personal data and platform terms (CRM contacts, mail, consent to be named, AWS and Google terms). No legal advice outside the team; no legal commitment.
- **Starter:** cl-8.conductor.account@dinis (session_015gaHdbahPggyFfBF7gmLWZ, started 15:30 UTC), the cl-8 account conductor (record records/2026-12-03__account-conductor.json), started by cl-8.maestro.
- **cl-8.abp**: answers questions from any cl-8 agent on the ABP and JML standard, with the file and line it rests on, in its area at site/factory/dinis-cruz/cl-8/answers/<id>.md. Proposes ABP changes as requests to Dinis through cl-8.decisions; changes nothing in force itself.
