---
title: AI Assistant
description: "The AI Assistant in the provider panel: when your staff have it, what it reads, how you apply the changes it proposes, the budget your staff share, and who sees a conversation."
sidebar:
  order: 2
---

The AI Assistant is a chat beside the provider panel's pages: ask about
your customers' accounts and hosting plans in your own words, and when
something should change, it proposes the change for you to apply. You open it
with **AI** in the top bar. If the button is not there, the server
administrator has not given your provider's staff an AI budget, or has the
assistant switched off on the server.

## What it reads

It reads what you can read in the provider panel, and nothing else: your
provider's accounts with their limits and status, your allowance, your
hosting plans and the ones offered to you, and the mail policies. An account
of another provider does not exist for it. It does not see your customers' files,
mailboxes, websites or databases; for a problem inside an account, your
customer has an assistant of their own if you give the account an AI cost
budget.

It also knows which page you have open beside it. On an account's page, you
can write "why is this account suspended?" without naming the account.

:::caution[What it reads goes to the model]
What you write and what the assistant reads to answer you (usernames,
domains, limits, the reasons given for a suspension) is sent to the AI
model the server administrator chose.
:::

## It proposes, you apply

The assistant cannot change anything itself. It shows the change it wants,
such as suspending the account `tambora`, as a form filled in for you: apply
it, correct it first, or decline. It is applied as you, so your allowance
and permissions hold as they do on the pages of the panel, and a change they
refuse is refused here too. A change that needs a confirmation, such as
terminating an account, asks you for it in the form.

Read a proposal before you apply it: the assistant can misunderstand which
account you mean.

## The budget

The server administrator pays for the assistant and sets its budget: one
budget for all your staff, counted apart from the AI budgets of your
customers' accounts. **Home** shows what is spent of it under **Allowance**.
When it is spent, the assistant stops for everyone on your staff until the
budget is renewed; ask the server administrator if you need more.
What each of your staff used in a month is on [AI
Usage](../hosting/ai-usage.md).

## Conversations

A conversation belongs to the staff user who started it. Other staff users
do not see it, and it is deleted with the staff user.

## Your own AI client

To work with your accounts from Claude Code or another AI client, with a
model you pay for yourself, [connect it with an API
key](../automation/connect-an-ai-client.md). That needs API keys to be on
for your provider; the AI Assistant does not.
