---
name: set-up-watchlist
description: Use when the user wants to start watching a kind of email listing: define a new watchlist with them, add it to the table, and optionally backfill and schedule checks.
---

# Setting up a watchlist

A watchlist covers one category of listings. Once it's set up, [watchlist](https://github.com/lord-nord/newsletter-actionizer/blob/main/skills/watchlist/SKILL.md) runs it: it checks the senders, reports new listings and tracks each one's status.

1. Name the category with the user.
2. Find the senders. Search the user's email for that category over the last few months, and propose the senders you find.
3. Pick the required details: what the user needs to decide and act on a listing (for example: name, date, place, cost, deadline, link, source email).
4. Add location labels if place matters.
5. Agree what to report right away. Everything else just goes in the listings file.
6. Add the entry to the watchlist table ([template](https://github.com/lord-nord/newsletter-actionizer/blob/main/templates/watchlists.md)), with a listings file (one row per listing, with a Status column) and a check log.
7. Offer a backfill: run watchlist as if the last check was a few months ago.
8. Offer a scheduled check that runs watchlist on this list, as often as the user wants.

Filters: add none until the user confirms them. You may suggest filters. The user can also filter case by case as listings come up.

Confirm each choice with the user before you save it. Only read and set up. Never reply, sign up, apply or pay.
