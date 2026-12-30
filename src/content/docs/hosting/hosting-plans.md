---
title: Hosting Plans
description: Creating and managing your own hosting plans, using plans offered to you, what each limit controls, applying plan changes atomically against your allowance, the limits of deployments from git of git servers and of Matrix servers, and detaching or deleting a plan.
sidebar:
  order: 2
---

A *hosting plan* is a named set of account limits, such as "Basic" or
"Business 20". An account assigned to a plan takes every limit of the plan
and follows it: whenever the plan changes, its accounts change too.

**Hosting** › **Hosting Plans** lists two kinds of plans:

- **Your own plans**, which you create, edit, apply and delete.
- **Offered plans**, which another provider (usually the server's default
  provider) makes available to you; you can assign accounts to them but
  cannot edit or delete them.

The server administrator controls whether you can manage your own plans and
whether you can choose offered plans. If both are switched off, **Hosting
Plans** is hidden from the menu.

## Create and edit your own plans

Plan limits stay within your per-account ceilings on **Home**. When you
save a plan, the panel checks the new limits against your allowance for all
the accounts on that plan together:

- If they do not fit, the plan is not saved, and the form says which limit
  is in the way, what the change needs and what is left. Free room in your
  allowance, or ask the server administrator to raise it.
- If they fit, the plan is saved and its accounts are given the new limits
  in the background: all of them, or none. When something else took the room
  in the meantime, none change, and the plan's page (**Applied to Its
  Accounts**) says which limit failed. Free room, then click **Apply
  Again**.

## What the limits do

A plan and an account have the same limits. The form explains most of them;
these need a little more:

| Limit | What it controls |
| --- | --- |
| **Storage limit** | Everything together: the account's files, mail, databases and mailing list archives. `10Gi` is 10 GiB; `10G` is 10 GB, 7% less. The memory limit and a mailbox quota are written the same way. |
| **Bandwidth limit** | What the account may transfer, such as 100 GB each calendar month (UTC). **When the bandwidth is used up** stops its websites until there is more, or only notifies your customer. [Bandwidth](./customer-accounts.md#bandwidth). |
| **Memory limit**, **CPU quota (%)**, **Process limit** | All of the account's programs together, so one busy account cannot take the server from the others: PHP, app servers, containers, builds and cron jobs. At the memory or process limit, programs fail to start or are stopped, and visitors see errors; at the CPU limit they get slower. |
| **IO weight** | The account's share of the disk when several accounts want it at once. An account with 200 gets twice the share of one with 100. |
| **Persistent services** | Containers, and other programs of the customer that must keep running with nobody signed in. |
| **Application servers** | How many Node.js, Python or other programs of the customer's own can serve websites ([App servers](#app-servers)). Not needed for a PHP site. |
| **Outgoing script-mail limit** | Mail that websites and cron jobs send without signing in, such as a contact form's. Over it, mail is refused, not queued. Mail sent from a mailbox has a limit of its own, **Rate Limit** in [Mail policies](./mail-policies.md). |
| **Domains** | How many domains your customer can reach by adding them. `0` also stops them removing one ([First domain](./customer-accounts.md#first-domain)). |
| **Mailboxes** | How many mailboxes the account can have. Forwarders and send-only addresses do not count. Lowering it removes nothing. |
| **AI cost budget** | The AI assistant in your customer's control panel. Left empty, the account has no assistant. What it cost each month is on [AI Usage](./ai-usage.md). |
| **AI Site Builder allowance**, **AI Site Builder starting credits (tokens)** | [AI Site Builder](./ai-site-builder.md). With neither, the account has none. |

### Limits written as a rate

**Outgoing script-mail limit**, **AI cost budget** and **AI Site Builder
allowance** are an amount and a period, for example 4 MTOK every 30 days.
The form says what an empty amount means for each.

Choose **Custom** as the period for anything else: a burst, another period,
or several limits at once. The limit is then written as text, in the
notation below. **Webhook delivery limit** is always written this way, and
so are all of these limits in the provider API and WHMCS, where AI limits
are in tokens: 4 MTOK is `4000000`. The period is in ISO 8601: `PT1M` is
one minute, `PT1H` one hour, `PT24H` one day, `P30D` thirty days.

| Form | Means | Example |
| --- | --- | --- |
| `<amount>/<period>` | At most the amount in any such period. | `60/PT1M`: 60 in any minute. |
| `<amount>/<period>/<burst>` | The amount per period on average, and up to the burst at once after a quiet time. | `100/PT1H/300`: 100 an hour, up to 300 at once. |
| `fixed:<amount>/<period>` | The amount, whole again when the period ends. | `fixed:10000/PT24H`: 10000 a day. |
| Several, joined with commas | Every part applies. | `60/PT1M,2000/PT1H` |

## Deployments from git

Three limits of a plan, or of an account, govern
[deployments from git](docset:account/git/deploy-from-git), which
build a branch of a customer's repository into their website or app server:

| Limit | Default for a new plan or account |
| --- | --- |
| **Deployments** | 5 |
| **Deploy run time limit (minutes)** | 15 |
| **Deployment previews** | 5 |

- **Deployments** counts the account's deployments. Lowering it, to 0
  included, only refuses new ones: the deployments the account already
  has keep deploying and serving.
- **Deploy run time limit (minutes)** covers a whole run, from fetching
  the code to the end of the build. A build runs as the account, inside
  its memory, CPU and process limits, so a longer limit gives the account
  more time, not more of the server; there is no monthly budget of build
  minutes. A build still going at the limit is stopped and fails, and the
  customer's live site keeps serving.
- **Deployment previews** caps the previews of pull requests an account's
  deployments keep at once.

Each has its ceiling under **Per account** on **Home**.

## App servers

**Application servers** is how many
[app servers](docset:account/web-hosting/app-servers) an account can have:
the customer's own programs, in Node.js, Python or any other language, that
serve a website. A new plan or account has 0, which means none.

- An app server starts at the first request and stops after **Application
  server idle time**, 10 minutes unless you change it. A stopped one uses no
  memory of the account. With a longer time, visitors wait less often for
  the program to start, and it holds its memory for longer.
- The idle time also holds for the account's git and Matrix servers. Those
  don't count as application servers.
- Lowering the limit removes and stops nothing.

Both have a ceiling under **Per account** on **Home**.

## Git servers

**Git servers** is how many
[git servers](docset:account/git/git-server) an account can have:
git repositories with a web interface, issues and pull requests, at a
hostname of the customer's, for the people they choose. A new plan or
account has 0, which means none.

- Repositories count against the account's storage limit, and the program
  runs inside its memory limit. Give a plan with git servers room in both.
- Lowering the limit removes nothing.

**Git servers per account**, under **Per account** on **Home**, is the most
you can give one account.

## Matrix servers

**Matrix servers** is how many
[Matrix servers](docset:account/domain-users/matrix-server) an account can
have: chat for the users of a mail domain, at one server for each domain. A
new plan or account has 0, which means none.

- A server with people connected keeps running, in the account's memory
  limit; one nobody uses stops. Messages and files count against the storage
  limit.
- Lowering the limit removes nothing.

**Matrix servers per account**, under **Per account** on **Home**, is the
most you can give one account.

## Detaching and deleting a plan

- **Changing any limit directly on an account** (**Edit** on the account's
  **Limits** card) takes that account off its plan. It keeps its current
  limits, and future edits to the plan no longer affect it. Select the plan
  again on **Edit** to re-attach it.
- **Deleting a plan** leaves every account that used it with its current
  limits, on no plan.

## When plan permissions are switched off

If the server administrator switches off your own plans or the offered
ones, accounts already on such a plan keep the plan and its limits, and
saving their **Edit** form leaves them on it. You cannot choose those plans
for another account until they are switched on again.
