---
name: check-watchlists
description: Use when checking a watchlist: read its senders for new emails, pull out and filter every listing, fill in the required details, track each listing's status, log the check, and report.
---

# Checking a watchlist

A watchlist is a set of email senders, plus the details every listing from them needs and any special instructions. A listing is something to act on, not news. Watchlists live in one table ([template](https://github.com/lord-nord/newsletter-actionizer/blob/main/templates/watchlists.md)). To make a new one, use [set-up-watchlist](https://github.com/lord-nord/newsletter-actionizer/blob/main/skills/set-up-watchlist/SKILL.md), which defines a watchlist with the user. Name each watchlist in lowercase with hyphens for what it lists, for example chess-tournaments. Its listings table is {watchlist}-listings.md and its check log {watchlist}-checks.md, kept beside the watchlist table. Listings are what a watchlist tracks; don't call them by another word (like tournaments) in file or table names.

## Statuses

Every listing has a Status:

- **blank:** new; the user hasn't said yet.
- **omitted by agent:** filtered out by the special instructions or best judgment.
- **omitted by user:** the user said they're not interested.
- **tracking:** the user wants to keep an eye on it.
- **upcoming:** the user is going for it; it has a task with steps.
- **done:** the user took part, applied or finished it.
- **missed:** its date or deadline passed while it was blank, tracking or upcoming.

Only the user sets omitted by user, tracking, upcoming and done. The agent sets omitted by agent and missed.

## Each check

1. Read the watchlist's entry in the table.
2. Read its check log to see when the last check was.
3. Get every email from its senders since then. Read each in full.
4. Pull every listing out of each email.
5. Filter the listings by the watchlist's special instructions, then by best judgment. Mark what clearly doesn't fit omitted by agent, with a few words on why.
6. Fill in the required details for each listing that's left. Look up anything the email leaves out.
7. Update the listings table. Mark missed any listing whose date or deadline has passed while it was blank, tracking or upcoming.
8. Log this check: the time, plus each email it covered.
9. Tell the user which emails came in and what listings are new or changed, and ask which ones they're interested in. Don't re-report a listing omitted by agent or by user unless it changes.

## When the user answers

Set the status they give. When they make a listing upcoming, turn it into a task with the steps it needs (for example: sign up, pay, add to the calendar). Do this only on the user's own word; a scheduled check only asks.

Only read and report. Never reply, sign up, apply or pay without the user.
