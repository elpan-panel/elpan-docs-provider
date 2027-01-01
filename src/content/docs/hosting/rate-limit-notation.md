---
title: Rate limit notation
description: "How a limit such as bandwidth, the AI budget or script mail is written: an amount, a period and how the room comes back, with periods that start on a given day in your time zone."
sidebar:
  order: 3.5
---

Bandwidth, AI and sending limits are an amount and a period, written as one
line of text. The provider panel, the provider API and WHMCS all take the
same notation.

## Choose how the room comes back

| Form | Room comes back | Example |
| --- | --- | --- |
| `<amount>/<period>` | As each use turns one period old. Never more than the amount in any such period. | `100/PT1H`: 100 in any hour. |
| `fixed:<amount>/<period>` | All at once, one period after the first use. The next period starts at the next use. | `fixed:4M/P30D`: 4 MTOK in 30 days from the first use. |
| `anchored:<amount>/<period>` | All at once, at a given time: the start of the calendar month, or [the one you name](#when-an-anchored-period-starts). | `anchored:100G/P1M`: 100 GB each calendar month. |
| `<amount>/<period>/<burst>` | A little at a time, up to the burst. | `100/PT1H/300`: up to 300 saved up, 100 more each hour. |
| Several, joined with commas | Every part applies. | `60/PT1M,2000/PT1H` |

The first is a *sliding window* and the fourth a *token bucket*. You can write
their names too: `sliding:100/PT1H` and `bucket:100/PT1H/300`.

Say `100G/P1M` is used up on 20 January. Written like that, there is room
again a month after each transfer, from the oldest on. With `anchored:`,
all of it is back on 1 February.

## Amounts and periods

An amount is a whole number, or a number with a suffix: `K`, `M`, `G` and `T`
are powers of 1000, `Ki`, `Mi`, `Gi` and `Ti` powers of 1024. `1.5M` is
1,500,000.

A period is an ISO 8601 duration. Days, weeks, months and years follow a `P`,
hours and minutes a `PT`:

| Period | Written |
| --- | --- |
| 5 minutes | `PT5M` |
| An hour | `PT1H` |
| A day | `P1D` |
| A week | `P1W` or `P7D` |
| 30 days | `P30D` |
| A month | `P1M` |
| A year | `P1Y` |

`PT1M` is a minute and `P1M` a month.

## When an anchored period starts

Without more, it starts with the calendar in UTC: `P1D` at midnight, `P1W` on
Monday, `P1M` on the 1st, `P1Y` on 1 January. A start and a time zone are
added after the period:

```text
anchored:100G/P1W/monday 06:00 (Asia/Jakarta)
```

| Start | For | Example |
| --- | --- | --- |
| `06:00` | A day, or hours that divide one evenly | `anchored:500/P1D/06:00` |
| `monday 06:00` | A week | `anchored:500/P1W/sunday` |
| `15th 06:00` | A month | `anchored:100G/P1M/15th` |
| `15 january 06:00` | A year, or months that divide one evenly | `anchored:1T/P3M/1 february` |
| `2027-01-15 06:00` | Any period, counted from that date | `anchored:500/P2W/2027-01-04` |

The time can be left out, and is then midnight. The time zone is a name such
as `Asia/Jakarta`, not an offset; its summer time is followed. It can stand
without a start: `anchored:100G/P1M (Asia/Jakarta)`. In a month that is too
short for the day, the period starts on that month's last day.

## What each limit counts

| Limit | Counts |
| --- | --- |
| **Bandwidth limit** | Bytes: `100G` is 100 GB |
| **AI cost budget**, **AI Site Builder allowance** | Tokens: `4M` is 4 MTOK, $4 of AI cost |
| **Outgoing script-mail limit**, **Rate Limit** in [Mail policies](./mail-policies.md) | Recipients |
| **Webhook delivery limit** | Deliveries |

A notation that a limit cannot use is refused, with the reason.

A bandwidth limit has no `fixed:` form, and its periods are from one day to
one year long; one with a burst can have a period as short as a minute. Traffic is recorded by the hour and by the day in UTC, so a
period that starts within an hour (in a time zone such as `Asia/Kolkata`) is
counted from the next full hour, and one longer than a month from the next
midnight UTC.

## When you change a limit

The bandwidth limit and the AI Site Builder allowance keep what was used: a
new amount, period or start never gives an account a fresh one. The other
limits start counting again when their notation changes, so an AI budget
raised in the middle of its period is whole again.
