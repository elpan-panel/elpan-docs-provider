---
title: The provider panel
description: "Signing in to the provider panel, by default at provider.<server hostname>, turning on device alerts, the panel's languages, reading your allowance and per-account ceilings on Home, and what happens when the server administrator suspends you."
sidebar:
  order: 1
---

You manage your customers' accounts, hosting plans, white-label settings and
billing integrations from the provider panel, by default at
`https://provider.<server hostname>/` (for example,
`https://provider.srv1.kerinci-data.test/`). If that URL does not open, ask the
server administrator for yours. Your customers never see this panel; they
manage their domains, websites, mail and databases in their own control
panel, covered in the [account owner docs](docset:account/).

## Sign in

The server administrator gives your first staff user a *setup link*, with a
PIN for hand-off over the phone, or a password. The link works once: open it
and set your password, a passkey, or both.

Staff users sign in with a password, a passkey, or a password and a *second
step* (two-factor authentication: an authenticator app, a push to a
registered device, or a backup code). You choose your own second step on **Settings** › **Password &
Security**.

:::caution[Nothing makes you set up a second step]
A staff user can open every account of your provider, and a password alone
is enough until you add a passkey or an authenticator app. Do it at your
first sign-in, and ask it of every colleague: [Staff
Users](../staff-and-security/staff-users.md#check-everyones-second-step)
shows who has not.
:::

**Password & Security** is the same page as in the account panel, described
in the account owner docs:
[Password & Security](docset:account/password-and-security),
[Second steps](docset:account/password-and-security/second-steps)
and [Devices](docset:account/password-and-security/devices).

:::tip[Add a device with alerts on]
A *device* is a phone or a browser that you register on **Password &
Security** to get push notifications from the panel. The panel sends your
staff no email, so a device with alerts on is how you hear that a customer
asked for help signing in, that a customer's outgoing mail was held for
review, that one of your webhook endpoints was disabled, that a hostname
is ready to use, or that you are close to your allowance, as well as about
sign-ins to your own staff user. Alerts go to each person's own
devices: have at least two people register one, so that a day off does not
leave a customer waiting.
:::

A staff user who cannot sign in uses **Can't sign in?** under the sign-in
form: a passkey for a forgotten password, a backup code for a lost
authenticator app, and otherwise another staff user or the server
administrator, who can reset their credentials.

## Languages

The provider panel, your customers' control panel and its sign-in pages
are translated into several languages; English is the default. The
language button in the top bar changes the language for the session you
are in.

You choose the language that new accounts start in, under **Language** on
[Brand](../white-label/brand.md#language), and can choose another for one
account when you create it. The panel's notices to an account are in its
language. Your customers can change it under **Settings** in their control
panel; you cannot change it for them afterwards.

The language button also works in a **Sign in as** session: you can read
your customer's panel in your language without changing theirs.

## Your allowance

**Home** shows what your accounts use against what the server administrator
allows you (**Allowance**), and the most you can give any one account
(**Per account**):

- **Accounts**: how many accounts you may own, whatever their status. A
  terminated account counts until its data is deleted.
- **Storage**: either the sum of your accounts' storage limits (in which
  case every account needs a storage limit) or, when the server
  administrator allows overselling, what your accounts actually use. With a
  storage allowance of 100 GiB, the first way has room for ten accounts of
  10 GiB, however empty they are.
- **Bandwidth**: counted in the same two ways, over the period under the
  figure (`anchored:1T/P1M` is 1 TB each calendar month). Limits with another
  period are counted by what they come to over this one: 10 GB each day is
  about 300 GB each month. When it is used up you cannot create accounts
  until there is room again; the accounts you have keep running.
- **Domains** and **Mailboxes**: totals across all your accounts. One
  account can use all of your **Mailboxes** allowance unless you give it a
  **Mailboxes** limit of its own.
- **Per account**: the most you can give one account, for each of the
  [limits](../hosting/hosting-plans.md#what-the-limits-do). Where a
  ceiling is set, every account needs that limit set.
- **AI Assistant for staff**: what your own staff may spend on the
  [AI Assistant](./ai-assistant.md) of this panel, all together. Unlike the
  others, this one is off, not unlimited, until the server administrator
  sets it.

An account or plan change that would go past your allowance is refused,
reporting the limit and what is left; existing accounts already over a
lowered allowance keep running. Your staff's devices with alerts on hear
when your accounts, storage, bandwidth, domains or mailboxes pass 80 % and
95 % of the allowance. Your own monitoring can ask the
[provider API](../automation/api-keys-and-provider-api.md) (`GET
/api/v1/allowance`). When your customers try to add a domain or
mailbox past your allowance, they are told their hosting provider's plan
has no room for another, with no numbers shown. Ask the server
administrator for a larger allowance.

## When the server administrator suspends you

If the server administrator suspends your provider:

- your staff cannot sign in and open sessions end;
- your API keys are refused and webhook deliveries stop;
- every account you own is suspended, with nothing deleted.

When the server administrator lifts the suspension, your accounts come back
by themselves. An account that you or the server administrator had also
suspended on its own stays suspended.
