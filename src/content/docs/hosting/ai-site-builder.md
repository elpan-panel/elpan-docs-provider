---
title: AI Site Builder
description: "Setting AI Site Builder allowances (fixed windows, sliding windows, token buckets) and starting credits on accounts and hosting plans, resetting an account's allowance, and reading your accounts' usage and model cost in USD and tokens."
sidebar:
  order: 4
---

Your customers can build and edit websites in their control panel with AI
Site Builder ([AI Site Builder](docset:account/ai/site-builder/)
in the account owner docs). Everything your accounts spend is metered in
*tokens*, a unit of money here, not a count of words: `1 MTOK` is US$1 of
model cost, and `1 MTOK` is `1000 kTOK` or `1000000 TOK`. Every `$` on
this page is a US dollar.

:::tip[A monthly allowance is enough for most]
Give an account or a plan **AI Site Builder allowance**
`anchored:4M/P1M`: `$4` of model cost, which starts again in full each
calendar month. With a model like Claude Sonnet, that is about a new five-page
site and thirty changes; the models your server uses may cost more or
less. Change
the first number for more or less (`anchored:10M/P1M` is `$10`), and
start low, because you can raise it at any time. The other kinds below are for
spreading the use over the month.
:::

An account with no allowance and no credits has no AI Site Builder. That is
how you keep it out of one plan or one account. The AI assistant in the
control panel is a separate limit, **AI cost budget** ([What the limits
do](./hosting-plans.md#what-the-limits-do)).

## Allowances and starting credits

Whether you can give your customers AI Site Builder—and how much—is bounded
by your **AI** permission and ceilings on **Home** (**Per account** card):

- **AI**: must be allowed by the server administrator. If AI is off for
  your provider, your accounts cannot use AI Site Builder.
- **AI Site Builder allowance**: the largest allowance you can give any
  account (for example, `fixed:4000000/P30D` for `4 MTOK` every 30 days).
  An account's allowance is compared with it in two ways: what it gives
  in the long run, and the most one spend can take (a window's amount, a
  bucket's burst). A change that raises either above the ceiling is
  refused.
- **AI Site Builder starting credits**: the maximum one-time starting
  credit balance you can include when creating or editing an account.

Set both per account (**Hosting** › **Accounts** › account › **Limits** ›
**Edit**) or on a [hosting plan](./hosting-plans.md) so every account on
the plan follows the allowance. Starting credits are granted once per
account—raising the setting later does not top up accounts that already
received starting credits.

An allowance is one or more parts in the [rate limit
notation](./rate-limit-notation.md), with amounts in
tokens. Each part is one of four kinds, which differ in
how the room comes back to your customer:

| Part | Example | How the room comes back |
| --- | --- | --- |
| Fixed window | `fixed:1500000/PT5H` | 1.5 MTOK that comes back in full five hours after the first use. |
| Anchored window | `anchored:4000000/P1M` | 4 MTOK that comes back in full when the next calendar month starts. |
| Sliding window | `1500000/PT5H` | 1.5 MTOK in any five hours: room comes back as the oldest spends leave the five hours. |
| Token bucket | `250000/PT1H/1500000` | Up to 1.5 MTOK saved up, refilled continuously at 250 kTOK an hour. |

Several parts join with commas, and every one of them applies:
`fixed:1500000/PT5H,6000000/P7D` is 1.5 MTOK in five hours and 6 MTOK in
any seven days. A change of the allowance, the kind of a part included,
keeps what the account already used: it never gives a fresh allowance.
Parts are known by their position, so keep their order when you change
one.

:::note[Credit grants and top-ups]
You cannot give an account more credits than its starting credits, and
cannot sell it extra credits; only the server administrator can grant
them. The server administrator pays the AI models for what your
accounts spend; whether and how they charge you for it is between you and
them. The [usage report](#usage-report) shows the amount.
:::

## Viewing and resetting an account's allowance

On an account's page, the **AI Site Builder** card shows:

- each part of the allowance, its kind, how many tokens were used against
  its amount, and when room comes back: a fixed window is full again at
  once, a sliding window has more from the time its oldest counted spend
  leaves, and a bucket is full again once it has refilled;
- **Credits left** in the account's prepaid credit balance.

Click **Reset** on that card to empty the account's allowance early. The
next run has the whole amount: fixed windows start again in full, buckets
are full, and sliding windows count only what is spent after the reset.
Existing credits and spend history stay untouched.

## Usage report

**Hosting** › **AI Site Builder** adds up what your accounts spent on AI
Site Builder runs:

- **Group by**: **Account**, **Model**, **Day**, or **Month** (UTC).
- **Period**: **Last 7 days**, **Last 30 days**, **Last 90 days**, or
  **Last 365 days**.

Each row shows **Runs**, **Cost (USD)**, total **Tokens**, and the
breakdown by what paid for them: **Allowance**, **Credits**, **Free**
(the free questions the server administrator allows each account), and
**Overage**. When the money runs out in the middle of a run, the run gets
one short last step to leave the website in a usable state; what nothing
pays of that step is the overage, and the account is not charged for it. Failed runs that were refunded on the
server's side are left out of the report. [AI Usage](./ai-usage.md) has them,
with what the AI Assistant cost.
