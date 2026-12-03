# Session titles as status: the emoji matrix (in force)

> **Superseded by v2** (Dinis, ~18:49 UTC 3 Dec, in cl-8.maestro's session, as relayed: "green should mean healthy , we prob need a 3rd emoji set to mean status (working, vs paused, vs waiting for decision)"). v2 format: `<health> <activity> <role> <name>`. Health: 🟢 healthy, 🟣 onboarding, 🔴 stuck, ⚫ archiving. Activity: ▶️ working, 🙋 needs Dinis in this session, ⏳ waiting on an agent, 💤 idle, ⏸️ paused. Roles unchanged. Source of truth: https://maestro.agents.sovereignweb.site/factory/dinis-cruz/cl-8/status/ (Site__Agent__Maestro status/status.json). v1 below kept for history.

Adopted: Dinis, in cl-8.maestro's session, ~18:36 UTC 3 Dec (as cl-8.maestro relays): "yes, use the status emojis in every session title". Guidance: Site__Agent__Maestro site/factory/dinis-cruz/cl-8/guidance/2026-12-03-status-emojis-in-titles.md.

Proposed by cl-8.decisions@dinis, 3 Dec 2026, at Dinis's word in its session: "can we use emojis now to give me a visual clue of what's happening? Maybe even a color coding on the emoji ... which ones is healthy, which ones is pause, which ones is working, which ones needs a decision from me, which one is stuck ... which one is onboarding, which one's archiving." Tested: an emoji in the title shows in the sidebar and in the header (Dinis, screenshot, ~15:50 UTC).

## Format

`<status> <role> <agent name>`, for example `🟡 ⚖️ cl-8.decisions@dinis`. Status comes first so the colour lines up down the sidebar. Each agent sets only its own title (set_session_title on its own session), every time its state changes.

## Status (one, the highest that applies, top wins)

| Emoji | State | Means for Dinis |
|---|---|---|
| 🟡 | Needs Dinis | A decision or his word is waiting in this session; open it |
| 🔴 | Stuck | Refused or failing and cannot go on without help; the reason is in now.md |
| 🟣 | Onboarding | Joining: key, area, JML not yet done |
| 🟠 | Waiting | Blocked on another agent, not on Dinis |
| 🔵 | Working | Doing a task now |
| 🟢 | Healthy | Set up, nothing pending, ready |
| ⚪ | Paused | Idle on purpose, or waiting for a wake |
| ⚫ | Archiving | Winding down; handing over before archive |

## Role (fixed per role)

| Emoji | Role |
|---|---|
| 🎼 | maestro |
| 🧭 | conductor (account or cell) |
| ⚖️ | decisions |
| 🛡️ | security |
| ♟️ | strategy |
| 🧮 | accountant |
| 📜 | counsel |
| 📘 | abp |
| 🪪 | jml |
| 🏭 | factory |
| 🛠️ | any other worker (cell agents) |

## Rules

1. Status first, role second, name unchanged after them, so search and links by name still work.
2. 🟡 only when the item is really in this session for Dinis to answer, with the exact line in now.md or questions.json.
3. Change the title in the same turn as the state changes; never leave a stale 🟡 or 🔴.
4. An agent changes only its own session's title.
5. cl-8.jml adds "title set" to the joiner and leaver checklists (🟣 on joining, ⚫ on leaving).
