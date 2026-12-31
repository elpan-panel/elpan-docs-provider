---
title: Customer accounts
description: Creating customer accounts within your allowance, usernames, first domains, setup links, what suspending and terminating an account does to its websites and mail, how long a terminated account can be restored, signing in as a customer, mail held for review, and what only the server administrator does.
sidebar:
  order: 1
---

Each customer has an *account*: what they sign in to, and the owner of
their domains, websites, mail and databases. Create and manage your
customers' accounts under **Hosting** › **Accounts**; your customers manage
what is inside them in their own control panel, covered in the
[account owner docs](docset:account/).

## Create an account

**Create Account** asks for a username, optionally a first domain, and
either a [hosting plan](./hosting-plans.md) or individual limits.

- **Username**: the account's system user name—a lowercase letter followed
  by up to 15 lowercase letters or digits (for example, `tambora`).
  Usernames are shared across the entire server (yours, other providers'
  and the server administrator's), so a name may already be taken; the
  panel does not reveal by whom. A username is never reused, even after its
  account is deleted: a customer who comes back after that gets a new
  username.
- **Limits**: start at the server's defaults and stay within your allowance
  and per-account ceilings. [What the limits
  do](./hosting-plans.md#what-the-limits-do) explains those that the form
  does not.
- **Language**: starts at the one you chose on
  [Brand](../white-label/brand.md#language).
- **Customer**, the contact and the note: see [Your notes about the
  customer](#your-notes-about-the-customer).

A new account has no password. The panel displays a single-use *setup link*
and an eight-digit PIN once: hand them to your customer over a channel you
trust so they can set their own password or passkey. The link opens your
control panel under your brand ([Brand](../white-label/brand.md)). It
expires after 7 days, and a few wrong PINs cancel it; **Reset credentials**
makes a new one. What your customer sees is in [Your setup
link](docset:account/getting-started/your-setup-link).

The account works from the moment it is created, with or without a
password: you can prepare a website in it with [**Sign in
as**](#sign-in-as-a-customer) before you hand over the link.

### First domain

Entering a **Domain** gives the account its first domain at once, with its
website, mail and sign-in, just as the provider API and WHMCS do. The
domain counts against your **Domains** allowance and is refused if it is
invalid, exceeds your allowance, or belongs to another account on the
server.

Leave **Domain** empty if your customer will add their own domains, each
proved with a DNS record or by delegating it to this server
([Add a domain](docset:account/domains-and-services/add-a-domain)).

The account's **Domains** limit decides whether they can. Every domain the
account holds counts, the first one included:

| **Domains** limit | With a first domain given here |
| --- | --- |
| `0` | Your customer keeps that domain, and can neither add nor remove one. |
| `1` | Your customer cannot add a second domain, but can remove the first and add another. |
| `3` | Your customer can add two more, and remove any of them. |

### A second domain, on the customer's behalf

You cannot add a domain to an existing account from the provider panel.
There are two ways:

- **Sign in as** the account and add it on **Domains**, as your customer
  would: with the DNS proof, and within the account's **Domains** limit.
- Ask the server administrator, who can add it without the proof.

## Your notes about the customer

The **Customer** card on an account's page keeps who the account belongs
to, a contact name and email address, and a note, such as a contract number
or what you agreed. The search of the accounts list finds all four.

They are for you alone. Your customer does not see them, the server
administrator does, and the panel sends nothing to the address. Do not keep
passwords in the note: every staff user can read it.

## Suspend, terminate, restore

On an account's page (**Status** card):

| Action | What it does |
| --- | --- |
| **Suspend** | Stops the account's websites, mail and sign-in; deletes nothing. Record a reason for your staff. |
| **Unsuspend** | Lifts your suspension. |
| **Terminate** | Turns the account off and schedules it for deletion after the server's grace period. |
| **Restore** | Cancels deletion before the account's data is removed. The account returns suspended; **Unsuspend** turns it back on. |

### What your customer loses

| | Suspended | Terminated |
| --- | --- | --- |
| **Websites** | Answer `503` with a page that says the account is suspended. | The same. |
| **Incoming mail** | Delayed, not refused: the senders' servers keep trying, usually for days, and the mail arrives once you unsuspend. If the suspension lasts longer than they try, the sender gets it back. | Refused. The sender gets it back. |
| **Sign-in** | The control panel, API keys, SSH, FTP and mail programs all refuse. | The same. |
| **Programs** | Cron jobs, app servers and containers stop, and database users are locked out. | The same. |
| **DNS** | Every record keeps answering, so services hosted elsewhere, such as mail at another company, go on working. | Records that the panel makes keep answering. Records that your customer added by hand stop, including those for services hosted elsewhere. |

Files, mail and databases stay until a terminated account is deleted. A
suspended account comes back with **Unsuspend**; a terminated one with
**Restore**, then **Unsuspend**. Mail refused while the account was
terminated does not come back.

:::caution[Termination stops DNS records for services elsewhere]
Records your customer added by hand stop answering once the account is
terminated, for example the `MX` records of a mail service hosted
elsewhere, or the record that proves the domain to another service. Mail to
that service then fails, although the service itself is not yours. Tell your
customer before you terminate an account whose domain is used elsewhere, so
that they can move the domain's DNS first. **Restore** brings the records
back.
:::

The panel does not email your customer about a suspension or a
termination. Tell them yourself, before you do it if you can.

### How long you can restore it

The grace period is the server's setting, 30 days unless the server
administrator changed it. An account is not always deleted on the day the
period ends, because automatic deletion is the server administrator's
choice too; ask them what applies on your server. The date on the account's
page, **Can be restored at least until**, is the earliest day of its
deletion. Once deleted, an account cannot be restored.

### Whose suspension it is

An account can carry separate suspensions from you, from the server
administrator, and from a suspension of your provider. **Unsuspend** lifts
only yours: a suspension **by the server administrator** stays until the
server administrator lifts it.

During the grace period you can still restore a terminated account, and
it still counts against your **Accounts** allowance. While an account is
suspended or terminated, you cannot change how its owner signs in, and you
cannot **Sign in as** it. To let your customer take a copy of their data,
unsuspend the account first.

## Back up an account now

The server backs up every account on its own schedule, away from the server.
The backups are incremental: each uploads only what changed. Before you change
something in a customer's account, or terminate it, select **Back up now**
on the account's **Backups** card: it backs up the home directory, every
database and every mailbox. You can do this twice a day for an account.

A large account takes a while, since the server runs a few backups at a
time. To see how each one went, or to restore from one, [sign in
as](#sign-in-as-a-customer) the account and open **Backup**
([Backups](docset:account/files/backups)).

## Bandwidth

The accounts list shows what each account transferred this month and, above
it, all of them together. An account's **Bandwidth** tab breaks it down by
service, day and hour, as your customer sees it in their own panel
([Bandwidth](docset:account/insights/bandwidth)).

Months are calendar months in UTC. The switch between in, out and both
starts on the server administrator's choice, which is also the figure WHMCS
gets.

Give an account a **Bandwidth limit** in its limits or its
[hosting plan](./hosting-plans.md), such as 100 GB each calendar month. The
accounts list then shows how much of it is used. **When the bandwidth is used
up** decides what happens:

- **Stop the websites**: visitors see a page that says the bandwidth is used
  up. Email, files, databases and the control panel keep working.
- **Only notify**: your customer is told, and nothing stops.

Your customer gets an email at 80%, 95% and 100%. The limit acts up to about
10 minutes late, and stopped websites come back by themselves when there is
bandwidth again. To give more before that, press **Reset** on the account's
**Bandwidth** tab: it forgives what was used so far and keeps the limit. A
higher limit keeps counting what was used.

## Sign in as a customer

**Sign in as** on an account's **Signing In** card opens your customer's
control panel in a new window, signed in as them, so you can see what they
see and resolve issues without asking for their password. The panel asks for
your own password or passkey first, unless you gave it in the last few
minutes. The server administrator may switch this permission off for your provider.

In that session you can do almost everything your customer can, changes
and deletions included, and the panel does not ask you to confirm each of
them. It is the way to work inside an account: see [Work inside
an account](./work-inside-an-account.md).

Each session is recorded in your
[Activity](../staff-and-security/activity.md) log, with the staff user's
name. Your customer's **Account Activity** page leaves these sessions out,
and only the auth log of their API lists them, so tell your customer when
you have changed something.

## Credentials and sign-in help

From the **Signing In** card of an active account, you can also:

- **Reset credentials**: ends all sessions, invalidates the current
  password, and generates a new single-use setup link and PIN. It is not
  the same as **Reset credentials** for a staff user: the account's
  passkeys, authenticator app, registered devices, SSH keys and API keys
  all keep working. Remove those you do not trust with **Sign in as**, on
  **Password & Security** and **Integrations**. An authenticator app left
  in place is still asked for after a sign-in with the new password; a
  passkey made with the setup link needs no second step.
- **Set password**: assigns a password directly when you prefer not to hand
  over a setup link.

When a customer locks themselves out and submits **Can't sign in?**, handle
the request under [Sign-in Help Requests](./sign-in-help-requests.md).

## When a customer's outgoing mail is held

The server puts the outgoing mail of one address on hold when it looks as
if somebody else is sending from it, for example after a stolen password.
A device with alerts on tells you about it, as does a
[webhook](../automation/webhooks.md), and the account's page shows the
address, the reason and how many messages wait. Nothing is lost at
once: held mail waits, by default for 4 days, and is then deleted.

1. On the account's page, read the reason. **Sign in as** beside the
   address opens its **Quarantine** tab in your customer's panel, which has
   the ways to end the hold.
2. If the password was stolen, choose **Lock Down and End**. It resets the
   address's sign-in, deletes the mail still on hold and ends the
   quarantine.
3. If the mail is genuine, ask the server administrator to release it,
   which sends the held mail on. You can release it yourself, in the
   account, only when the account's owner started the quarantine.

The rules, and what the person at that address sees, are in [Outgoing
Quarantine](docset:account/email/outgoing-quarantine).

## What only the server administrator does

Ask the server administrator to:

- delete a terminated account before its grace period ends;
- add a domain to an existing account without the DNS proof;
- grant AI Site Builder credits beyond the starting credits;
- release mail held in outgoing quarantine;
- move an account to another provider
  ([what changes for its owner](./work-inside-an-account.md#hand-an-account-over));
- change anything about the server itself.
