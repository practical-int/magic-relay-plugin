---
name: analytics-readout
description: Tell the person how their social posts and accounts are doing with Magic Relay. Use for questions like "how did my post do", "how are my accounts doing", or a review of recent results.
---

# Reading out analytics

- **An account:** `get_analytics`, with `account_id` for one account or none for all. Where the app shows Magic Relay's card, it draws the numbers, so add what they mean rather than repeating them.
- **One post:** `get_analytics` with `post_id` from `get_posts` or `create_post`.
- **A review of recent posts:** `get_posts` for the account, then `get_analytics` for the few that matter. Say which ones you looked at.
- **Over time:** add `timeframe` to either call, such as `1h`, `24h` or `7d`, or `start` and `end` for exact times. Each result then has a `history`: the readings Magic Relay kept in that time, and `change`, how far each number moved.

## Stay honest with the numbers

- Report only what the result contains. Each platform gives different metrics, and some are missing or cover only a recent period, so say so rather than filling a gap.
- Never add or compare one platform's numbers with another's unless the metric plainly means the same thing. Say which platform each number came from.
- Compare only numbers a result gave you. Magic Relay doesn't return an average, so don't claim a post beat "your usual" unless you read the posts you're comparing it with, and name how many.
- Magic Relay keeps a reading each time the numbers are asked for, and takes one itself once a day for each connected account and for each post in its first week. So a `change` runs between two of those moments, not always the whole time you asked about. Say the time it really covers, from `change_from` to `captured_at`, and pass on the result's `note` when it has one. Don't call it "the last hour" when it was counted from a reading days ago.
- When a result has no `change`, there was nothing earlier to compare with. Say why, using its `note`. Asking again later shows a change only when this call read the numbers now and Magic Relay keeps readings of them: not for a time that has already ended, and not for a post made in the platform's own app. Don't promise one otherwise.
- Numbers a platform counts over its own recent days, such as views in the last day or the last 28 days, are in the readings and left out of `change`. Don't subtract them yourself.
- A new post may read zero because no one has seen it yet. Say how long it has been out, and when it's worth checking again.
- Say when the numbers are from, using `captured_at`.

## Keep reads few

Each `get_analytics` call reads the platform, and each account's reading costs a little from the balance. A call for a time that has already ended (an `end` in the past) uses the kept readings alone and costs nothing. X reads are billed and count against a monthly budget, and once it's used up X reads fail until the next month. Read what the question needs, and ask before reading many X posts.

## How to answer

Lead with one or two findings in plain words, then the numbers behind them. End with one thing to try next, based on what you read or the person's saved profile, and be clear when it's only a suggestion from a few posts.
