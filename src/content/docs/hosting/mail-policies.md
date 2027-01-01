---
title: Mail policies
description: "Defaults and enforced rules for the mail of all your customer accounts: how mailbox users sign in, which mail protocols they can reach, sending rate, quota and retention. What each policy is before you set it, when to enforce, and who overrides whom."
sidebar:
  order: 5
---

Mail policies are rules for the mailboxes of your customers' domains: how
the people who use them sign in, which mail programs they can use, how much
they can send and how long mail is kept. You do not have to set any of
them: without yours, the server's defaults apply.

- **Hosting** › **Mail Policies** is for every account of your provider.
- **Mail Policies** › **Manage** on an account's page is for that account
  alone.

## What you can set

| Page | Policy | Until somebody sets it |
| --- | --- | --- |
| **Authentication Policy** | **Traditional password authentication**: whether mail programs may use the mailbox's own password, or only app passwords | The password works |
| | **Modern (browser-based) authentication**: whether webmail and the sign-in portal ask for a second step (two-factor authentication) or a passkey | A password is enough |
| | **Trusted devices** and **Approval on another device**: shortcuts for the second step | |
| **Email Access Policy** | IMAP, POP3, sending (**Submission (SMTP) Access**), calendars and contacts (**DAV (CalDAV/CardDAV) Access**), and AI apps (**MCP (AI Apps) Access**) | On |
| | **Sieve (ManageSieve) Access**: filter rules edited from a mail program | Off |
| **Account Policy** | **Rate Limit**: how fast one mailbox can send | `1/PT1M/60`: one message a minute, up to 60 at once ([notation](./rate-limit-notation.md)) |
| | **Allowed IP Addresses**: where mailbox users can sign in from | Anywhere |
| | **Spam Score Threshold** | 6.0 |
| | **Mailbox Quota** | No limit of its own |
| | **Delete mail older than** | Never |

**MCP (AI Apps) Access** lets the person who uses a mailbox connect it to
an AI app such as Claude or ChatGPT, which can then read their mail,
calendars and contacts. They sign in as themselves and choose what the app
may do; sending is a choice of theirs too. What the app reads goes to the
company that runs it ([Connect a mailbox to an AI
app](docset:account/ai/connect-a-mailbox)). Enforce it off if your
organization's rules do not allow that.

Webmail cannot be turned off, so nobody is locked out of their mail
altogether. What each choice means for the people who use the mailboxes is
in [Email policies](docset:account/email/email-policies) in the account
owner docs.

The server administrator can set other defaults for the whole server; the
page shows what you inherit.

:::note[These are rules for mailboxes, not for control panels]
A policy that asks for a second step covers mailbox users. It does not
make your customers use one for their control panel, nor your staff for the
provider panel.
:::

## Default or enforced

Five levels can set a policy, and the value nearest to the mailbox wins:

```text
Server › Hosting provider › Account › Mail domain › Mailbox
```

- **Not enforced:** your value is a default. An account, a mail domain or a
  mailbox that has a value of its own keeps it, stricter or not.
- **Enforced:** your value applies to all of them. Theirs are kept but
  ignored until you turn enforcement off.
- **Enforced, for an authentication policy:** your value is a minimum. An
  account, a mail domain or a mailbox can be stricter, never weaker. The
  weakest value sets no minimum.
- **Enforced by Server:** the server administrator enforces it, and that
  goes before every other level, yours included. On an authentication policy
  the badge is **Minimum set by Server**, and yours applies when it is
  stricter.

If you enforce **Allow password with 2FA** and a customer chose
**Passwordless (using any Passkeys)**, their mailboxes stay passwordless.

:::caution[The other policies replace a stricter choice too]
Outside the **Authentication Policy** page, an enforced value is not a
minimum. If you enforce **POP3** as on and a customer had turned it off,
their mailboxes accept POP3 again. Enforce only what every customer must
have in exactly that form; leave the rest as a default.
:::

A change that turns something off can stop mail programs that people use
today: before you turn off the password for mail programs or IMAP for every
account, tell your customers and give them time to change over. A new
policy counts from the next sign-in.

### No limit where the server sets one

An empty field takes the value of the level above. To have *no* quota or *no* retention limit
where the server sets one as a default, enter `unlimited` in **Mailbox
Quota** or `never` in **Delete mail older than**. A quota is a size such as
`5Gi` (5 GiB) or `5G` (5 GB, 7% less).

## Deleting old mail

:::danger[A shorter retention deletes mail for good]
Setting, shortening or enforcing **Delete mail older than** permanently
deletes older mail in every mailbox it reaches, on the next nightly run:
read or not, flagged or not, sent mail and drafts included. That is why
saving it asks for a confirmation. Tell your customers first.
[Delete old mail](docset:account/email/deleting-old-mail) has what it
removes and what it does not.
:::

The [provider API](../automation/api-keys-and-provider-api.md) reads and
changes the same policies.
