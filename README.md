# Watchlist skills

Two small agent skills that turn newsletter and alert emails into a tracked list of things to act on.

| Skill | What it does |
|---|---|
| [set-up-watchlist](skills/set-up-watchlist/SKILL.md) | Defines a new watchlist with the user: senders, details, labels, files, schedule. |
| [check-watchlists](skills/check-watchlists/SKILL.md) | Checks a watchlist: reads new emails, pulls out and fills in listings, logs the check, asks what to act on. |

## How it works

- A **watchlist** is one category of listings, defined in one table: [templates/watchlists.md](templates/watchlists.md). Each has its own listings table, `{watchlist}-listings.md`, and check log, `{watchlist}-checks.md`.
- A **listing** is something to act on, not news.
- Each check is logged, so the next one picks up where it left off.
- Every listing has a **status**: omitted by agent, omitted by user, tracking, upcoming, done or missed. Marking a listing **upcoming** turns it into a task with steps.
- Filters are added only after the user confirms them.
- The skills only read and report. They never reply, sign up, apply or pay on their own.

## Install

Add each folder under `skills/` as a skill in your agent. Copy `templates/watchlists.md` somewhere the agent keeps files, then ask it to set up a watchlist.

Needs access to the user's email. Web search helps fill in missing details.

## License

[MIT](LICENSE)
