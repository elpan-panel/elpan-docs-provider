---
title: Staff Users
description: "Adding and removing staff users in the provider panel, setup links and credential resets, the rule that everybody must use a second step, why API keys disappear with a removed staff user, and Password & Security."
sidebar:
  order: 1
---

**Settings** › **Staff Users** lists every person who can sign in to the
provider panel for your provider. Every staff user has full access to your
provider panel, and with it to every one of your accounts; there are no
sub-roles. Staff users sign in with the panel's own passwords and passkeys:
there is no sign-in through a directory (Active Directory, LDAP) or a
single sign-on service.

For somebody who should work on one account only, such as a freelancer, do
not add a staff user: [give them access to that
account](../hosting/work-inside-an-account.md#give-somebody-access-to-one-account).

## Adding and managing staff

Adding a staff user, setting their password, resetting their credentials or
second step, and removing them all ask you to re-authenticate first. You
cannot perform those actions on your own staff user—manage your own sign-in
under **Settings** › **Password & Security**.

A new staff user receives a single-use setup link and an eight-digit PIN,
shown once: send them over a channel you trust. **Reset credentials**
removes a staff user's password, passkeys, authenticator app and registered
devices, ends all of their sessions, and issues a fresh setup link—the
recovery path when a colleague loses all sign-in factors.

:::caution[A staff user's API keys go with them]
Every provider API key acts as the staff user who created it and is deleted
automatically when that staff user is removed. The dialog that asks you to
confirm names those keys, with when each was last used. When your WHMCS or a
script runs on one of them, make it a new key first
([API keys and the provider API](../automation/api-keys-and-provider-api.md)).
:::

The same care is needed for a key you want to keep for years: let a staff
user that belongs to no person create it, such as `billing`.

## Check everyone's second step

The list shows who has a second step: look for a colleague with **None**
under **Second Step** and `0` under **Passkeys**, who signs in with a
password alone. A passkey counts as both steps, so somebody who signs in with
one needs no authenticator app.

To make it a rule, turn on **Second step for every staff user** under
**Staff Sign-In Rules** on the same page. It is off by default.

- A colleague without an authenticator app is not signed out. They set the
  app up at their next sign-in with the password, before they reach anything
  else. If they have a passkey, they are asked for it instead. A browser the panel remembers can stay signed in for up to 30 days.
- API keys go on working, and a new colleague's setup link opens as before.
- Nobody can turn off their app while the rule is on, only replace it.
- The rule is about your staff users, not about your customers' accounts.
  Whether accounts must use a second step is the server administrator's
  choice.

When a colleague leaves, remove their staff user the same day. That ends
their sessions and their sign-in. Change any password that was shared
outside the panel yourself, and remove an SSH key they put into a
customer's account: look in each account they worked in, since no list
shows them all.

## Password & Security

Each staff user manages their own password, passkeys, authenticator app,
backup codes and alert devices under **Settings** › **Password & Security**
(also reachable from your username in the top bar). These screens match the
account panel's security settings:
[Password & Security](docset:account/password-and-security),
[Second steps](docset:account/password-and-security/second-steps)
and [Devices](docset:account/password-and-security/devices).
