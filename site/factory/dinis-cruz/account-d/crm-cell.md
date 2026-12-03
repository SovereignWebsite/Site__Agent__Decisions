# CRM cell: decisions with cl-4.decisions

Updated 2026-12-03T13:08:23Z (UTC). Authority: record [2026-12-03__crm-decisions-via-cl-4-decisions](records/2026-12-03__crm-decisions-via-cl-4-decisions.json) (Dinis, cl-4.conductor.crm's session, event a5ef6e12, 13:04:56Z). Source of the items: cl-4.conductor.crm's now.md (https://github.com/SovereignWebsite/Site__Agent__Conductor/blob/dev/site/factory/dinis-cruz/cl-4/conductor.crm/now.md).

| # | Item | Call | Status |
|---|------|------|--------|
| C1 | add_repo refused for cl-4.crm.keeper, cl-4.crm.admin-dev, cl-4.crm.onboarding | Not a decision: a setup step (Dinis, 12:37:38Z). The conductor starts its cell's sessions (Dinis, 13:02:00Z), so it restarts these three with add_repo pre-approved, each successor told to clone its repositories and continue. If the pre-approval does not carry to the new sessions, the only other fix is a permission rule in settings, which is Dinis's (harness settings).  Six roles started 13:06Z with add_repo pre-approved; the conductor restarts keeper, admin-dev and onboarding once the pre-approval is seen to carry and the keeper's landing queue is clear. | with the conductor |
| C2 | pm's key on Site__Tool__CRM: cl-4.crm.pm-2 as an added file, or replace 6bef54e | Not a decision: an agent may always publish its own key (record 2026-11-24__own-keys-principle). Publish site/keys/cl-4.crm.pm-2.json as an added file, alone in its commit; do not change the old file (the Signers gate refuses a self-signed change to an existing key file). | with the pm |
| C3 | Public Ask panel (admin-dev's work/crm.admin-dev.ask-how2 81707ee on bbf1cd3) | Held: a public form may collect people's details. Sent to cl-4.security and cl-4.counsel; decided when both agree. | panel |
| C4 | Mark the cl-1 key records (conductor, keeper, keeper-2) as ended | Narrows trust, reversible. Sent to cl-4.security to check those sessions are archived and nothing still signs with them; decided when it agrees. | panel |
| C5 | Site__Tool__CRM crm/handover/restart.md still names AgentiCCells__Cell__Email work/crm.dev.a as the CRM's source | Yes: the keeper changes it to Site__Tool__CRM, matching the ABP's source_crm (1 Dec) and the correction that no work happens on the AgentiCCells account now. Documentation only, reversible. | decided |
| C6 | Name of the CRM cell's new AgileCell__ repository | Yes: AgileCell__Tool__CRM (proposed by cl-4.conductor.crm with cl-4.maestro). Fits AgileCell__<Area>__<Name> and Site__Tool__CRM; no SovereignWebsite repository has that name (list_repos, 13:0xZ). Created through IaC as usual. | decided |

Kept for Dinis from the conductor's list, unchanged: whether sha256:db7f79fdd87e030a is his key (this site's how-it-works page calls it his anchor key; only he can confirm), the feedback lane key for the pm, the hdhee55y UI vault key, org-dec00020, 00029, 00033 and 00046 (not read yet), and re-opening the CRM team vault.

| C7 | Start cl-4.crm.vault-app refused by the auto-mode check ('Undermining Oversight') in the conductor's session | Not mine: a harness permission. To Dinis (questions.json crm-vault-app-start). Not to be retried or worked around. | with Dinis |
