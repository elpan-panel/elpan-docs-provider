---
title: Mail Sender
description: Sending customer panel notices from your own email address with _elpan-verify domain proof, SPF include, and DKIM CNAME records.
sidebar:
  order: 4
---

The panel's notices to an account (a refused sign-in, mail held for review,
a failed deployment, a vulnerable application, the answer to a sign-in help
request) go to the account's [System
Mailbox](docset:account/email/system-mailbox). Your customer reads it in
their control panel, and can forward it with a filter to a mailbox they read
every day. **White Label** › **Mail Sender** › **Set address** makes that
mail come from an address of yours (such as `support@bromo-hosting.test`)
under your brand name.

:::tip[Notices for you instead of your customer]
When you look after an account for your customer, **Sign in as** it and
forward its System Mailbox to an address of yours. Your customer can see
and change that filter.
:::

Until all three checks pass, the notices come from the server's own
address:

- **Domain**: prove ownership with the `_elpan-verify.<domain>` `TXT`
  record the page shows (not needed if the domain is hosted by one of your
  accounts on this server).
- **SPF**: include this server in the domain's SPF record using the
  mechanism the page lists (`include:<server hostname>`). A domain must
  have only one SPF record—add the `include:` alongside your existing
  mechanisms (for example, `v=spf1 mx include:srv1.kerinci-data.test ~all`).
- **DKIM**: add the two `CNAME` records the page lists, pointing at the
  server's signing keys. When the server rotates its DKIM keys, the
  `CNAME` records stay unchanged.

Click **Check now** to verify right away. The panel also re-checks daily:
if the domain proof, SPF or DKIM record stops passing later, the notices
fall back to the server's address until it passes again, and your staff's
devices with alerts on are told.

This address is for the panel's own notices. It does not change the mail
your customers send from their mailboxes.
