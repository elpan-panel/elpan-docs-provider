---
title: Hostnames
description: "Putting your customers' control panel, sign-in pages, phpMyAdmin, and Adminer on your own hostnames, proving ownership with _elpan-verify TXT records, and what a change of hostname does to bookmarks and passkeys."
sidebar:
  order: 1
---

By default, your customers sign in at the server's account panel (by
default `control.<server hostname>`) under a plain brand named "Control
Panel" (or under the product's brand if the server administrator lets your
customers see the product). **White Label** › **Hostnames** puts your
customers' control panel, sign-in pages and database tools on your own
domain. The server administrator may switch off custom hostnames for your
provider; the page says so when it is off.

## Hostname roles

You can add one hostname for each role:

| Hostname | For | E.g. |
| --- | --- | --- |
| **Control panel** | Where your customers sign in and manage their accounts. | `panel.bromo-hosting.test` |
| **Sign-in and brand** | The sign-in pages that carry your brand. Setting your name, logos and theme requires it. | `accounts.bromo-hosting.test` |
| **phpMyAdmin**, **Adminer** | The database tools your customers open from their control panel. | `phpmyadmin.bromo-hosting.test` |

For a panel fully under your name, add **Control panel** and **Sign-in
and brand**; the database tools are optional.

Webmail has no provider hostname: each of your customers' mail-enabled
domains gets its own, by default `mail.<domain>`. Mail programs and phones
use that name as well ([Mail clients and
webmail](docset:account/domain-users/mail-clients-and-webmail)).

## Add and verify a hostname

Use names under a domain you control. After clicking **Add**, configure two
things in that domain's DNS (wherever its DNS is hosted):

1. **Prove the name is yours**: add a `TXT` record at `_elpan-verify.<name>`
   (for example, `_elpan-verify.panel.bromo-hosting.test`) with the token
   the page shows. A hostname whose domain is hosted in one of your own
   accounts on this server needs no `TXT` record.
2. **Point it at this server**: add the `A` and `AAAA` records the page
   lists (and no others), or a `CNAME` to a name that resolves to them.

You do not have to wait for DNS. The panel checks by itself for 7 days, less
often as time passes, and tells your staff's devices with alerts on when
the name is proved, or when it stops checking. The hostname then says
**Proved, not in use yet**: click **Use it now** when you are ready for your
customers to move, and the server orders its TLS certificate.

**Check now** checks at once (at most once a minute), and also after those
7 days. When both checks pass on your click, the hostname becomes **In use**
at once. **What the check saw** reports anything still missing.

A hostname that another account or another provider on the server
already uses is refused.

:::caution[Your customers move to your control panel]
Once your **Control panel** hostname is **In use**, your customers sign in
there and only there: at the server's account panel, their username is no
longer recognized. Bookmarks to the old URL stop working, and passkeys
registered on the old hostname stop working, because a passkey works only
at the hostname where it was made: affected customers sign in with their password and register a
new passkey. Tell your customers before switching. The same happens in
reverse if you remove the hostname. The **Control panel** card shows how
many of your customers' accounts currently have passkeys.
:::
