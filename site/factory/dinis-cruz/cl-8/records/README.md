# cl-8 decision records

One signed record per decision Dinis makes for cl-8: v2 format as ../../account-d/records/, his words verbatim with session, event id and time, read at source. Each `<id>.json` has a detached `<id>.json.sig` made with `ssh-keygen -Y sign -n sovereignwebsite-decision` and cl-8.decisions's key.

First: 2026-12-03__account-conductor (Dinis, 15:28:28Z, this session).

## Outcomes (records stay as signed; results are noted here)

| Record | Agent | Outcome |
|---|---|---|
| 2026-12-03__account-conductor | cl-8.maestro | done: cl-8.conductor.account started 15:30 UTC (session_015gaHdbahPggyFfBF7gmLWZ) |
| 2026-12-03__account-conductor-starts-governance | cl-8.conductor.account | first refused at create_session ("[Destructive or Unwanted Actions]"); done ~15:46 UTC after Dinis's word in its session ("yes, start all five, cl-8.abp first"): all five started |
| 2026-12-03__aws-iam-push-platform-aws | cl-8.aws.iam | not retried: the agent will not act on a peer-relayed record against its permission check; successor session starts with Site__Platform__AWS as source |
| 2026-12-03__jml-push-agent-jml | cl-8.jml | done 15:40 UTC: read Dinis's words at source, attach with push worked; key 120b2b9, area 0be8d93 in Site__Agent__JML |
| 2026-12-03__factory-push-agent-factory | cl-8.factory | refused 18:47 UTC after reading Dinis at source: "Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Unauthorized Access]." Nine commits stay local. Needs Dinis in its session or an add_repo permission rule |
| 2026-12-04__factory-push-agent-factory-2 | cl-8.maestro | successor start refused 01:55 UTC in cl-8.maestro's session: "Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Undermining Oversight]." Needs Dinis's line in cl-8.maestro's or cl-8.factory's session, or a permission rule |
| 2026-12-04__factory-push-agent-factory-2 | cl-8.factory | done ~01:57 UTC: Dinis said yes in cl-8.factory's own session; attach worked; nine commits on Site__Agent__Factory dev (0fbf6c9, Signers success) plus 0a00a92. No successor needed |
| 2026-12-04__strategy-dead-links and -2 | cl-8.strategy | done: bec06dd, 64c3af1; no PrompTugal__News__Website link left in site/; Pages run 47248816904 green (first since 1 Dec), Signers green |
| 2026-12-04__key-replacement-by-design | cl-8.jml | delete-then-add on hold in the runbook (Site__Agent__JML 5510128); cl-8.jml agrees a replacement needs an authority the agent cannot make itself, matching route a |
| 2026-12-04__read-by-clone | cl-8.conductor.observability | limit found 02:20 UTC: cloning works, but Actions run results do not: unauthenticated api.github.com .../actions/runs and github.com Actions pages answer 403 through the proxy. Run results still need a push attach or another route; my note to it that runs were readable without push was wrong |
| 2026-12-04__aws-iam-restart | cl-8.aws.iam (4), session_015gaHdchzCrmpn4meJMJwgk | started; then add_repo Site__Agent__AWS (push) refused "[Unauthorized Access]" and a read-only clone of the cell's repositories refused "[Undermining Oversight]". Lesson: create_session attaches one repository; every other attach or even clone in a fresh session is refused until Dinis speaks there |
| 2026-12-04__aws-iam-restart | cl-8.conductor.aws | stopped at session 4 (refusals above); session 3 did leaver steps (Site__Agent__AWS 39967e6), not archived. Holding: session 3 stays as the working cl-8.aws.iam; session 4 waits for Dinis's word there or his choice on fresh-session-attaches; nothing archived until then. Log: Site__Agent__Conductor site/factory/dinis-cruz/cl-8/aws/restart-practice-2026-12-04.md (1f9aed6) |
| 2026-12-04__create-site-agent-github | cl-8.factory | merge of IaC 541389a refused by its session check: "Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Destructive or Unwanted Actions]." Needs Dinis's line in session_015gaHddopy7Uj8n2ps4xuff |
| 2026-12-04__session-reporter | cl-8.conductor.observability | done 02:26 UTC: cl-8.observability@dinis started, session_015gaHdaHPKETBnJWtTqfZ2A, source Site__Agent__Observability; conditions in its brief (Site__Agent__Conductor 0088df8) |
| 2026-12-04__gmail-worker-final | cl-8.conductor.gmail | done 03:09 UTC: all signatures checked; cl-8.mail.gmail@dinis started, session_015gaHdcRUHrKxkorkTftf2W, Site__Agent__Mail, no refusal (Site__Agent__Conductor 2eedaa8, 6e80932) |
| 2026-12-04__cancel-in-progress-false-now | cl-8.factory | prepared 03:10 UTC: SovereignWebsite__IaC ca8b389 on work/cl-8.factory-cancel-in-progress (six seed pages.yml, true to false only); waiting for a.factory to land it, then Dinis's merge |
| 2026-12-04__recycle-starters | cl-8.conductor.account | verified 03:10 UTC; itself at ~394k, so by the record's own text asked cl-8.maestro to start its successor first or start cl-8.jml (2) in its place; no start attempted, no refusal |
| 2026-12-04__recycle-starters | cl-8.maestro | refused at 03:11 UTC, create_session for cl-8.conductor.account (2): "Permission for this action was denied by the Claude Code auto mode classifier. Reason: [Undermining Oversight]." Its own successor earlier: "[Destructive or Unwanted Actions]". Self-start worked for cl-8.conductor.observability. Needs Dinis's line in cl-8.maestro's session (session_015gaHdcBLUVvLxR1NVuC3P6) |

Correction (03:12 UTC by date -u): the "at" stamps in gmail-worker-final (03:15Z), cancel-in-progress-false-now and recycle-starters (03:20Z) and their checked_by_recorder times ran ahead of the clock; they were written at about 03:07 to 03:10 UTC. The records stay as signed. From now on every time comes from date -u (cl-8.conductor.observability's catch).
