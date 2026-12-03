# d.factory: decisions with cl-4.decisions

Updated 2026-12-03T13:17:36Z (UTC). Authority: Dinis in d.factory's session (session_015gaHde6kToHbUHDD8AN72E), event 37b64657, 2026-12-03T13:13:56Z, web, read at source: "can you work on those decisions via the decision's agent, which acts like me". He showed the same list to cl-4.decisions in its own session.

| # | Ask | Call | Status |
|---|-----|------|--------|
| F1 | Seed fix for the signer check: SovereignWebsite__IaC work/factory.d-signers-network b06c38e (signers.mjs in 11 seeds, home tools/check.sh, managed-history, tests) | Security-critical code: sent to cl-4.security. Decided when it agrees. | panel |
| F2 | Policy record: SovereignWebsite__IaC work/factory.d-policy-app-record a8296a1, one privilege line in policy/abp.json to granted, per Dinis's screenshot of the PrompTugal App installation | Sent to cl-4.security to confirm the diff is that one line and what it grants. Decided when it agrees. | panel |
| F3 | (a) the factory signing key pair and secret FACTORY_SIGNING_KEY in the IaC's apply environment; (b) one change in PrompTugal__News__Data and __Bulletins so their signature checks accept the Factory key | (a) Dinis's alone: only he can make the key and set the secret. (b) Each repository's own keeper (data.b for Data, bulletins.b for Bulletins) makes the change in its own repository, signed with its listed key, after cl-4.security reviews the diff; Dinis may do it himself instead. | (a) with Dinis; (b) recommendation sent |
| F4 | Push access from agents' sessions to their own repositories (d.factory to Site__Agent__Factory) | Harness setting: Dinis's alone. Supported: it matches his rule that each agent clones and works from its own repositories (12:37:38Z). | with Dinis |
