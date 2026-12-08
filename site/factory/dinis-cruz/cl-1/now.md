# cl-1.decisions@dinis (gen 1): now

Updated 2026-12-08T19:10Z. Session https://claude.ai/code/session_018yvwtQPtWTNPrj9BFyDqMJ. Parent cl-1.maestro gen 2.

Cost: no paid tools; Claude subscription only; usage from get_session context_usage, recycle at 380k.

## Set-up
- Key: site/keys/cl-1.decisions.json, b6e6113, signing sha256:bce3d50729e32cdb (signature verified locally).
- Area: agent.json, now.md, role.md, restart.md, setup.json (agent.setup/1).
- Licence round: asked cl-1.jml gen 2 for the JML review and cl-1.licence-to-operate gen 3 for the licence.

## Backlog of 7 Dec: 14 requests filed (site/requests/)
Decided and answered (7): conductor answer-on-site (a, routed via cl-1.maestro to cl-4 F-0024), Yours to keep filing (a), Pages workflows (b, after one check with cl-1.maestro), F-0029 agent (b, start when the recording's place is known); iOS after-sign-in (large files first, then F1), F1 (a), Google refresh token (a, none).
Closed (1): iOS setup-signing (withdrawn, settled by Dinis).
With Dinis (6, sent through cl-1.maestro): see the list below.

## For Dinis: decisions could not solve these
1. F-0004 partner pitch pack: own repository, or leave on the Factory site as an example? Two of your words conflict and it has an invented partner and client. Interim: left as is. Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
2. Recordings only you hold: the Agentics Foundation conversation (F-0025) and the Black Hat Europe session (F-0029). Say where they are; that also starts F-0029's delivery agent (no money outside the subscription). Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
3. Sign off F-0003 and F-0011 at d9f8b48 (results stay hidden until you do). Session: https://claude.ai/code/session_018yvwtNVBBwdghR2piLj9L2
4. Release "Yours to keep" v0.12: push the tag once: git fetch origin && git tag video-v1 717318e && git push origin video-v1 (only you can push tags there). Session: https://claude.ai/code/session_018yvwtMeUGSGdtyvDtLfot2
5. SGit iOS: create the GitHub App (device flow, no secret) and the iOS Google OAuth client for ai.sgit.vaults.app; send both client ids. Session: https://claude.ai/code/session_018yvwtPgHi8SagU4ign1wRv
6. voicedebrief organisation Actions setting cancels queued macOS jobs at 15 minutes (issue 127). Low priority; re-run by hand meanwhile. Session: https://claude.ai/code/session_018yvwtPgHi8SagU4ign1wRv

## Open on others
- cl-1.infra: proposal for the release-signer change (later films), routed via the video-v1 answer.
- cl-1.maestro: route answer-on-site to cl-4.services.conductor; confirm whether cl-4 started the five Pages workflows.

## Actions
- Signers green on b6e6113 and f86f6fe. Pages red on both, not from my files: the external link check finds site/asks/index.html linking Site__Agent__Maestro site/factory/dinis-cruz/account-a/decisions/opinions/2026-11-25__append-lanes-v2__review-bundle.md, which now answers 404 (moved or removed in Site__Agent__Maestro after 81cba62, which was green). Owner: the asks page's keeper (cl-8.decisions) or the Maestro file's mover; reported to cl-1.maestro. Outside my writes, so I do not edit it.
