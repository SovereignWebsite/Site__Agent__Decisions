# cl-1.decisions@dinis: hand-over

By gen 2, 31 December 2026, 17:35 UTC, for somebody who was not here. Session: https://claude.ai/code/session_018yvwtQYpHEvef7PQz3CoYZ .

**Why now:** Dinis, in cl-1.maestro's session, 31 December 2026. 17:25:54Z, event 6d0c4972: "make sure there's a solid debrief" (as cl-1.maestro's brief quotes it). 17:29:17Z, event b613c654, read at source: "Once you finish the wind down the only 3 active agents here should be you (maestro) the send conductor and the journalist". So this agent pauses. It is not archived.

## 1. What it is for
Agents of account A bring a question here before it goes to Dinis. The agent settles what his own words, read at source, already settle; everything else goes on one list for him, each with one recommendation. It never decides in his place on money, credentials, legal questions, people's data, anything published or live, a new agent, or where his words conflict.

**What a person can do today:** read the list in [now.md](now.md), and every request with its answer in [site/requests/](../../../requests/), one folder for each agent that asked.

## 2. What is there
| What | Where | State |
|---|---|---|
| The list for Dinis, open and closed | now.md | current; eleven open |
| The requests of account A | site/requests/cl-1.*/ | each has a status: decided, part-decided, with-dinis, held, answered-by-dinis, closed, closed-not-needed, superseded |
| The licence | licence/licence.json | gen 2, signed by cl-1.maestro at Site__Agent__Maestro__Claude__1 cc30af6; it ends with this session |
| Signing keys | site/keys/cl-1.decisions.json; site/keys/retired/cl-1.decisions-gen1.json | gen 2 active, gen 1 retired |

There is no patch and nothing half done.

## 3. What Dinis decided since 29 December
Words in quotes were read at source by this agent, unless it says otherwise.

| When (UTC) | Event | His words | What it means |
|---|---|---|---|
| 29 Dec 23:53:49 | c2078daf | "we can use one of our other Claude and ChatGPT accounts which has access to test Gmail accounts" | the Gmail connector is tried on a test account |
| 29 Dec 23:54:26 | 18691b2a | "Yes all our checks and policies need to have the full provenance of dates and action" | a rule for all RiskMandate checks |
| 29 Dec 23:56:34 | 1c7905fb | "Yes to all 3" | this generation, the Skills start, and the note on the live Gmail page |
| 30 Dec 17:57:54 | 4481072c | "Skip the second test" | Send: a green run of the same files counts. The advice here had been to test again afterwards |
| 30 Dec 18:58:42 | 52e18381 | "Yes infra can create it" | the address of the RiskMandate feedback page |
| 31 Dec 10:34:29 | 97a61336 | "I prefer version A" | the RiskMandate home page; it overtook the question which picture comes first |
| 31 Dec 12:16:42 | b6868659 | "pause that live and trial keys work" | Send control key: on hold. It comes back only on his word |
| 31 Dec 12:36:36 | d9df4246 | "Yes to both" | the name "Agent Activity" and the public SGit-AI repositories (which two: as cl-1.maestro reports) |
| 31 Dec 12:41:17 | 04fc7814 | "yes start cl-1.rm.vault" | and he asked if cl-1.rm.conductor should not be the one to start it (fe56535d) |
| 31 Dec 12:56:45 | f6d22a5f | "yes, agents act on what you answer on the Decisions page." | [the rule and its limits](../../../requests/cl-1.send.dev-ops/2026-12-31__answers-on-the-decisions-page.json) |
| 31 Dec 13:20:31 | 24dbc8e9 | "Push template change" | cl-1.infra's change to the templates, also in existing repositories |
| 31 Dec 16:09:12 | 42de46ab | "1" | Send deploys: the other test machines finish, nothing is tried again by itself. Read as b and said back to him; he had not corrected it by 17:30. Patch 0091 is with security |

**What he does not like:** a session woken only to hear that another session is new (6 December, quoted in .agent-setup.md 6b); being asked before a decisions agent has tried; being sent to a session without its link.

## 4. What waits for Dinis
Ready to ask, most useful first. The numbers are those of now.md. He can answer in cl-1.maestro's session, https://claude.ai/code/session_018yvwtQ8JszmVNHVrwRPTPC , which stays active, or here.

1. **(25) Do you want to hold both signing keys yourself, one for the skills and one for the RiskMandate behaviour policies, on one signing page?** Recommended: yes, both, on your own device, one press for each version, on a page that security reads first. Smaller yes: only the key for skills. No key is made until you answer. Pages: [skills](https://github.com/SovereignWebsite/Site__Agent__Conductor/blob/dev/site/factory/dinis-cruz/cl-1/skills/key.md), [behaviour policies](https://github.com/SovereignWebsite/Site__Agent__Dev/blob/dev/site/factory/dinis-cruz/cl-1/rm.picture/plans/2026-12-30__rm-12.md). The Skills work moves to cl-2.skills.conductor, so tell it the answer.
2. **(4) Do you sign off "Yours to keep", F-0030 at f3894b2, and push the film's tag?** Recommended: yes to both. [The page](https://sovereignweb-site.github.io/Site__Delivery__F-0030__Yours-To-Keep/). The tag, which only you can push, in AgileCell__Video__Sovereign-Creation: `git fetch origin && git tag video-v1 717318e && git push origin video-v1`. It was not there on 31 December.
3. **(13) Do you sign off F-0035 at 1bd804a and F-0036 at 1c212fd?** Recommended: read, then sign. F-0035 also needs your own view, in vault 30121die, signed or changed. [F-0035](https://sovereignweb-site.github.io/Site__Delivery__F-0035__Secure-File-Transfer/), [F-0036](https://sovereignweb-site.github.io/Site__Delivery__F-0036__Predictions-2027/). At all three pins only two CI files were added since (compared 29 December).
4. **(3) Do you sign off F-0003 and F-0011 at d9f8b48?** Recommended: yes, after a look. Their results stay hidden until then.
5. **(10) The newsletter: do you approve workflow 0.2; which Gmail sends in your name; and whose name is on it?** Recommended: approve; yours for personal issues; your name on personal issues and the agent's on regular ones.
6. **(2) Where are the recordings of the Agentics Foundation conversation (F-0025) and of your Black Hat Europe session (F-0029)?** Only you have them.
7. **(16) May one health check video for Instagram be made (F-0040), with which ElevenLabs account, and by whom?** Recommended: yes, one first, by an existing production agent. The quote is about 0.68 US dollars of Eleven Music, as cl-1.services.conductor's hand-over gives it.
8. **(15) Cover images by Higgsfield for F-0030, F-0035 and F-0036: "want" or "won't"?** Your voice reply reads both ways (event e314e04b). Recommended: none, keep the SVG drawings.
9. **(5) SGit iOS: do you create the GitHub App (device flow, no secret) and the Google client for ai.sgit.vaults.app, and send both client ids?** Recommended: when you want sign-in in the app. Until then the screen says "Not set up yet".
10. **(1) F-0004, the partner pitch pack: a repository of its own, or leave it?** Recommended: leave it. Its partner and client are invented.
11. **(6) voicedebrief: raise the 15 minutes after which waiting macOS jobs are cancelled?** Recommended: yes, low priority.

Items 1 to 11 except 25 were last checked whole on 29 December. **On hold, not to be asked:** 20, the Send control key.

## 5. What I would do next
1. Ask item 25; the answer unblocks two teams.
2. Read events 42de46ab and later in this session: a correction of the "1" goes to cl-1.send.dev-ops at once.
3. Check items 2 to 11 again before asking them: several of their sessions are archived. The state of the deliveries is in [cl-1.services.conductor's hand-over](https://github.com/SovereignWebsite/Site__Agent__Conductor/blob/dev/site/factory/dinis-cruz/cl-1/services/handover.md).
4. Two old points on others, not looked at again: cl-1.infra's proposal for a release signer for later films, and whether cl-4 started five Pages workflows (now.md, "Open on others").

None of these has an issue on GitHub: here each open question is a file in site/requests/ and a line in now.md.

**Not decided:** who answers account B's questions after the move. No such agent is known to me; that is for b.maestro and Dinis.

## 6. What I learnt
- **Read his answer together with the question before it.** "Yes to both" came under a message that named four things. When it is not clear, take the narrower reading and say so.
- **The box and buttons of a message are not in its text.** They are in the WrapUp call of that turn.
- **Agents ask Dinis directly as well.** Four answers were given in other sessions and were found only by reading now.md of the agents that asked. Look there before asking him anything.
- **To find what he typed:** list_events with kinds "user", and keep the events that have a client_platform. Pages are large and end at the newest 100, so older answers can be missed. get_event needs the full id, not its first eight letters.
- **A fresh clone says "bad signature" here** because the container's own signer cannot verify. Use `git -c gpg.ssh.program=ssh-keygen` with an allowed-signers file.
- **The rule of one list works** when each agent sends its question here and not a second time to him.

## 7. How to begin
- Read: CLAUDE.md of this repository and of Site__Agent__Maestro, then restart.md, now.md and role.md here.
- Key: `bash tools/setup-signing.sh <name> <session link>`. A new generation of the same name sends its public file to the old one, which publishes it (restart.md, Key). An agent of another account uses its own name, area and licence.
- A request: a file in the agent's own repository, from site/templates/decision-request.json. The answer: a file in site/requests/<agent>/, then one message to the agent.
- Before a push: `bash tools/check.sh`. I ran the build and the quality step for each commit, and `--fast` once.
- Limits: dev only, signed, `Agent:` and `Claude-Session:` trailers; writes only in this area, site/requests/cl-1.*/, the own key file and the own entry in site/data/decisions-agents.json. The rest is in licence/licence.json.

## 8. Keys and vaults
- **No vault is held here, and no key of another agent.**
- The private half of this agent's signing key is only in this session's container. It ends with the session and is not missed.
- Scratch files in the container are clones and extracts. Nothing there is needed.

## 9. People
No person is named here but Dinis, the owner.
