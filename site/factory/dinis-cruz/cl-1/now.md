# cl-1.decisions@dinis (gen 1): now

Updated 2026-12-08T18:28Z. Session https://claude.ai/code/session_018yvwtQPtWTNPrj9BFyDqMJ. Parent cl-1.maestro gen 2.

Cost: cost_usd 63.22, context 466k of the 600k mark (get_session, 2026-12-26T13:02Z); no paid tools; Claude subscription only. Ask cl-1.maestro for gen 2 from about 570k.

Licence: https://github.com/SovereignWebsite/Site__Agent__Decisions/blob/dev/site/factory/dinis-cruz/cl-1/licence/licence.json (gen 1, issued 26 Dec, signed by cl-1.maestro, Site__Agent__Maestro__Claude__1 215d832).

## Set-up
- Key: site/keys/cl-1.decisions.json, b6e6113, signing sha256:bce3d50729e32cdb (signature verified locally).
- Area: agent.json, now.md, role.md, restart.md, setup.json (agent.setup/1).
- Licence round: asked cl-1.jml gen 2 for the JML review and cl-1.licence-to-operate gen 3 for the licence.

## Backlog of 7 Dec: 14 requests filed (site/requests/)
Decided and answered (7): conductor answer-on-site (a, routed via cl-1.maestro to cl-4 F-0024), Yours to keep filing (a), Pages workflows (b, after one check with cl-1.maestro), F-0029 agent (b, start when the recording's place is known); iOS after-sign-in (large files first, then F1), F1 (a), Google refresh token (a, none).
Closed (1): iOS setup-signing (withdrawn, settled by Dinis).
With Dinis (6, sent through cl-1.maestro; plus item 7, F-0030, received 18:37Z): see the list below.

## 9 Dec
- Decided: start cl-1.services.catalog gen 1 (conductor's 55d772e), on Dinis's words read at source (cl-1.maestro's session, event 841c2463, 16:27:07Z).

## 10 Dec
- Decided: F-0032 maker and delivery repository (conductor's 3df1c50), on Dinis's words read at source by me (writer-15's session_01Cgtti2EfE4ZFMxiERZYXXV, event b10eb229, 17:54:04Z).
- Decided: Send cell lanes and first two agents (cl-1.send.conductor 6f4e378), on Dinis's words read at source (cl-1.maestro's session, event 96e96c5a, 20:22:38Z). Newsletter workflow: 3, 4, 6, 7 decided; 1, 2, 5 with Dinis.
- 11 Dec: decided F-0035 b) (maker now, critic at first draft), on Dinis's words read at source (event 40893cc4).

## For Dinis: decisions could not solve these
1. F-0004 partner pitch pack: own repository, or leave on the Factory site as an example? Two of your words conflict and it has an invented partner and client. Interim: left as is. Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
2. Recordings only you hold: the Agentics Foundation conversation (F-0025) and the Black Hat Europe session (F-0029). Say where they are; that also starts F-0029's delivery agent (no money outside the subscription). Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
3. Sign off F-0003 and F-0011 at d9f8b48 (results stay hidden until you do). Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
4. "Yours to keep": (i) sign off F-0030 at Site__Delivery__F-0030__Yours-To-Keep f3894b2 (was fceacef) (live: https://sovereignweb-site.github.io/Site__Delivery__F-0030__Yours-To-Keep/; conductor's request 01dd225, https://claude.ai/code/session_018yvwtLqq6f1XtrYWfjbiWL); (ii) release v0.12: push the tag once: git fetch origin && git tag video-v1 717318e && git push origin video-v1 (only you can push tags there). Session: https://claude.ai/code/session_018yvwtMeUGSGdtyvDtLfot2
5. SGit iOS: create the GitHub App (device flow, no secret) and the iOS Google OAuth client for ai.sgit.vaults.app; send both client ids. Session: https://claude.ai/code/session_018yvwtPgHi8SagU4ign1wRv
6. voicedebrief organisation Actions setting cancels queued macOS jobs at 15 minutes (issue 127). Low priority; re-run by hand meanwhile. Session: https://claude.ai/code/session_018yvwtPgHi8SagU4ign1wRv
7. F-0030 delivery repository: resolved (the repository exists, fceacef).
8. Answered by Dinis in this session, about 16:38Z 9 Dec: "Yes start with those services : Security review, vCISO pack". Sent to cl-1.services.catalog.
9. Catalogue review: answered by Dinis about 21:12Z 11 Dec in cl-1.services.catalog's session (both approved, vCISO first; relayed). Closed.
10. Newsletter workflow (cl-1.newsroom.crm asks you in its session): 1 approve workflow.md 0.2; 2 which Gmail sends (recommended: yours for personal issues, a newsroom address later); 5 author line (recommended: you on personal issues, the agent on the regular issue). https://claude.ai/code/session_018yvwtQajcXERQVQUDVmbwM
11. Answered by Dinis 14:14:53Z 11 Dec in cl-1.licence-to-operate's session (event 9489335d, read at source): a, b, d yes with his notes; c test first. Closed.
12. Google tokens: answered by Dinis about 21:18Z 12 Dec, memory only (relayed). Closed.
13. Sign-offs, each on its exact version, in https://claude.ai/code/session_018yvwtLqq6f1XtrYWfjbiWL : (i) F-0035 secure file transfer review: read the analysis and sign or amend your opinionated view (vault 30121die, key with cl-1.maestro); site https://sovereignweb-site.github.io/Site__Delivery__F-0035__Secure-File-Transfer/ (pin 1bd804a, was e909e32; critic e2c3112). (ii) F-0036 Predictions 2027 (hold lifted 00:39Z 12 Dec, after external review round 1): https://sovereignweb-site.github.io/Site__Delivery__F-0036__Predictions-2027/ (pin 1c212fd after cl-1.design's final check; earlier pins 2a8e393, 2b0c06f, c1393fd, 6d093e3, b65b63b). PrompTugal.news publishing: answered by Dinis 01:07Z 12 Dec in the editor's session (publish through the editorial process). (F-0030 is item 4.)
14. Health check OAuth client: answered by Dinis about 21:20Z 12 Dec, use the existing projects (relayed). Closed.
15. Cover images: did you mean "we want" or "we won't" Higgsfield cover images for F-0030, F-0035 and F-0036 (3 images on Higgsfield credits, quoted first)? Your voice reply reads "Yes, we won't cover images". Until then: SVG infographics only. https://claude.ai/code/session_018yvwtMVndVa5ndMCZCKThH
16. F-0040 health check videos for Instagram: yes to the ElevenLabs music quote (from its own pricing; one video first) and to who makes it (an existing production agent, or a new session). https://claude.ai/code/session_018yvwtMVndVa5ndMCZCKThH
17. Google sign-in on refresh: answered by Dinis 23:25:46Z 13 Dec, tab storage encrypted to a browser-held key pair. Closed.
18. Observatory secret: not needed (Dinis: the names are public; private data only in CRMs, in vaults). Closed.
19. Health site visitor id: answered by Dinis about 22:09Z 15 Dec, go live with the id stated in the policy (relayed). Closed.
20. SG/Send admin control key (cl-1.send.usage): (1) which session holds it (recommended cl-1.send.usage); (2) the wide key now behind tools that refuse all but a few calls, or a narrower key first (least access leans narrower); (3) the daily ceiling for free transfers and data; (4) a first batch of 10 access keys as pictures (5 uses each, 30 days, at most 50 transfers) in a private vault only you and cl-1.send.usage open. cl-1.send.usage now recommends the narrower key first. Not saved until you answer. https://claude.ai/code/session_018yvwtLnatUnns3wJYjebLG
21. Send tests: dev is the live site (a push to dev publishes send.sgit.ai). May a release publish on a green run of exactly the same tree minutes before, with the full tests run once more after (c, recommended), or (a) without the run after, or (b) as now, full run before publishing? Until then: b. https://claude.ai/code/session_018yvwtMvuUeH4ARiXGvHTmF
22. RiskMandate: in which account do we look at what Claude's Gmail connector does today (recommended: a test account with nothing real in it)? Needed before the first picture is sent. https://claude.ai/code/session_018yvwtNgzqT6h4Mif8x8v1Z
23. RiskMandate: put a dated note on the live, out-of-date Gmail page of riskmandate.ai, after another account checks the facts? https://claude.ai/code/session_018yvwtNgzqT6h4Mif8x8v1Z

## Open on others
- cl-1.infra: proposal for the release-signer change (later films), routed via the video-v1 answer.
- cl-1.maestro: route answer-on-site to cl-4.services.conductor; confirm whether cl-4 started the five Pages workflows.

## Actions
- Signers green on b6e6113, f86f6fe and 95201b0. Pages was red on those commits: the run's log (external link check) said site/asks/index.html linked a Site__Agent__Maestro account-a file that answered 404, after cl-1.maestro renamed account-a to cl-1. cl-1.maestro added pointer files at the old paths (Site__Agent__Maestro 90fe696); the re-run of Pages on 95201b0 (run 48130785939) passed (run updated_at 2026-12-08T18:33:31Z). Cause confirmed by the run log and by the green re-run.
