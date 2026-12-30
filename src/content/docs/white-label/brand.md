---
title: Brand
description: "Setting your name, light and dark logos, wordmarks, footer, theme colours, the language of new accounts, support contact, and help link for your customers' control panel and mail."
sidebar:
  order: 2
---

**White Label** › **Brand** controls what your customers see on their
control panel, its sign-in pages, its About page and the mail the panel
sends them.

## Name and logo

Click **Edit** on **Name and logo** to set your provider name, light and
dark logos, light and dark wordmarks, and footer. This requires your
**Sign-in and brand** hostname to be **In use** on
[Hostnames](./hostnames.md); without one, your customers see a plain
control panel named "Control Panel" with no logo.

Prepare up to four images, each a PNG, JPEG, WebP or SVG of at most 500 KB:

- a roughly square logo (**Brand Image**), shown beside your name;
- a wide logo that includes your name (**Wordmark**), shown in place of
  both;
- a version of each for the dark theme, if yours are hard to see on a dark
  background.

## Theme

Click **Edit** on **Theme** (also requires your **Sign-in and brand**
hostname) to set the colours used on your customers' control panel, sign-in
pages and system mail.

## Language

**Language of new accounts** is the language that the control panel of a new
account starts in, and that the panel's notices to it are in. It does not
require a custom hostname. You can choose another for one account when you
create it, and a customer who chooses a language keeps their choice.

## Support

Click **Edit** on **Support** to set:

- **Support contact**: your support email address, phone number or hours.
- **Help link**: a URL to your own help or documentation site.

Both appear on your customers' About page, and the help link appears in
their control panel menu. Support details do not require a custom hostname.

The account owner docs, like these, are published under the CC BY 4.0
licence: you may translate them, or publish a copy under your own brand,
and make that your **Help link**. The licence asks you to credit the
original.

## What your customers see

Once your brand is set, your customers' About page shows your brand and
support details rather than the product or the server, and newly added
authenticator apps carry your brand name. A few low-level identifiers still
name the server itself: the SSH and SFTP hostname, and the `Received`
headers of outgoing mail.
