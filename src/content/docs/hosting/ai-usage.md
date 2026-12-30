---
title: AI Usage
description: "What the AI of your customers' accounts and of your staff cost each month: what is counted, what refunded means and which figure to charge for, whose figures they are, how long they are kept, and the same from the provider API and elpanctl."
sidebar:
  order: 4.5
---

**Hosting** › **AI Usage** adds up what AI cost each calendar month (UTC):
the AI Assistant and AI Site Builder in your customers' accounts, and the
[AI Assistant](../getting-started/ai-assistant.md) of your own staff. The
**AI usage** link in an account's **Limits** card opens the figures of that
account.

Tokens are the unit of [AI Site Builder's
allowances](./ai-site-builder.md), a measure of cost: `1 MTOK` is US$1. The
dollars are what the AI models cost the server administrator, at the prices
set on the server. What you pay for it is between you and them.

What runs on somebody else's model is not here: an AI client that you or
your customers connect over MCP, and a customer's own scripts that call an
AI provider.

## Refunded is part of the cost

When an AI Site Builder run fails on the server's side, the account gets its
tokens back, but the models were still paid for. **Cost (USD)** and
**Tokens** therefore include such runs, and **Refunded** says how much of
**Tokens** they are.

Your customer sees the figure without them ([AI
Usage](docset:account/insights/ai-usage/) in the account docs). When a
customer quotes a lower number than yours, or when you charge for AI, take
**Tokens** less **Refunded**.

:::note[What paid for AI Site Builder is another report]
**Hosting** › **AI Site Builder** divides the cost of the runs into
allowance, credits, free questions and overage, and leaves refunded runs out
([Usage report](./ai-site-builder.md#usage-report)).
:::

## Whose figures these are

- **The accounts you have now.** An account that moves to you brings its past
  months. When an account's data is deleted, its figures are deleted
  too, and your past months get smaller: write down what you charge for
  before that.
- **Your staff, by name.** Every staff user sees what each of the others
  used, but not their conversations. After a staff user is deleted, what
  they used stays in your total.

Your staff's budget on **Home** runs over a period of its own, not a
calendar month, so it does not match the staff's figure here.

If the page says that part of the use has no price, that part is missing from
the cost and is not added later. Only the server administrator can set the
price: tell them.

## Provider API and `elpanctl`

`GET /api/v1/ai-usage` and `GET /api/v1/accounts/{username}/ai-usage` give
the same figures to a key that can read your accounts, and so do the
commands:

```bash
elpanctl --profile=./bromo.json ai usage --month=2026-11
elpanctl --profile=./bromo.json ai usage --group-by=person
elpanctl --profile=./bromo.json account ai usage tambora --by=day
```

`tokens` includes what was refunded, as on the page: charge for `tokens` less
`refundedTokens`. `GET /api/v1/accounts/{username}` has both for the current
month, in `usage.ai`.

Days are kept for 400 days, months for as long as you have the account.
