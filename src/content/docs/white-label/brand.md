---
title: Brand
description: "Setting your name, light and dark logos, wordmarks, colours and fonts, the language of new accounts, support contact, help link and footer for your customers' control panel and mail, and what they see where you set nothing."
sidebar:
  order: 2
---

**White Label** › **Brand** controls what your customers see on their
control panel, its sign-in pages, its About page and the mail the panel
sends them.

## Name, logo and look

The name, the images, the colours, the corners and the fonts need no hostname
of your own. Without a **Control panel** [hostname](./hostnames.md) your
customers see them once they are signed in, and in their mail; the sign-in
page they come through is the server's.

What you leave out falls back in two parts, each as a whole:

| You set no | Your customers see |
| --- | --- |
| Name | A plain panel named "Control Panel", or the server's or the product's name and logo if the server administrator lets them see the product. Your own images stay hidden until there is a name. |
| Look | The server's colours, corners and fonts. |

So a name and a logo alone are enough: they show in the server's colours. A
name without a logo gets a neutral mark, never another company's logo.

### Move it to another server

**Export** downloads all of it as one file, `theme.json`, images included, and
**Import** on another server's **Brand** page takes it. The footer, the
language and the support details are not in the file.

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

Once you have set a name, your customers' About page shows it with your
support details, and newly added authenticator apps carry it. The product's
version and license and the server's hostname are there too only if the
server administrator lets your customers see the product. A few low-level
identifiers still name the server itself: the SSH and SFTP hostname, and the
`Received` headers of outgoing mail.
