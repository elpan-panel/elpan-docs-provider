---
title: Nameservers
description: "Publishing custom nameservers for your customers' domains, proving ownership, the two-nameserver threshold, and registrar delegation and glue records."
sidebar:
  order: 3
---

**White Label** › **Nameservers** lets your customers delegate their
domains to your own nameserver names (such as `ns1.bromo-hosting.test` and
`ns2.bromo-hosting.test`) instead of the server's `dns1` and `dns2`. They are
answered by the server's existing DNS; no extra DNS software runs. The
server administrator may switch custom nameservers off for your provider, and
a server that answers no DNS itself can't have them.

They are optional. If your customers do not manage their own registrar, or
the names at the registrar do not matter to them, leave the page empty.

## Add nameservers

You can add two to four nameservers:

- **In a domain hosted by one of your accounts on this server**: checking
  it sets up the nameserver and publishes its addresses automatically.
- **In an external domain**: prove ownership (`_elpan-verify.<name>` `TXT`
  record) and point it at the addresses the page shows, much as on
  [Hostnames](./hostnames.md#add-and-verify-a-hostname). It is checked in
  the background for 7 days in the same way, and waits for your **Use it
  now**.

Once at least two nameservers are **Ready**, every DNS zone belonging to
your accounts lists your nameservers, and the **Delegation** tab in your
customers' DNS records tells them to delegate to yours.

:::caution[Updating customer registrars and glue records]
Existing customer domains stay delegated to the server's nameservers at
their registrars until each customer updates their registrar to your
nameservers. Until they do, their **Delegation** tab reports a mismatch, and
their domains keep working. If your nameservers live inside your own domain
(such as `ns1.bromo-hosting.test` inside `bromo-hosting.test`), add glue
records for them at your domain's registrar: for each nameserver, its name
and the IP addresses that its `A` and `AAAA` records have. Registrars often
call these "child nameservers" or "host records".
:::

## When the addresses change

The server's administrator may move its DNS to other machines, so that your
customers' domains go on resolving while the server is down. Your nameservers
keep their names and get new addresses, which then differ from one nameserver
to the next. This page shows the right ones for each. Your customers have
nothing to do.

What you change depends on where a nameserver's name is:

- **In a domain hosted by one of your accounts on this server**: its `A` and
  `AAAA` records change by themselves. If you added glue records at the
  domain's registrar, replace the addresses there. Nothing here checks them, so
  the page can't remind you.
- **In an external domain**: change its `A` and `AAAA` records where that
  domain's DNS is, and its glue records if it has any. Then click **Check
  now**.

Do it as soon as you learn of it. Until then resolvers may still ask the old
addresses, which can stop answering or answer with outdated records. Remove the
old addresses rather than adding the new ones beside them, and don't give two
nameservers the same address: some registries, such as `.de`'s, refuse a
domain whose nameservers share one.
