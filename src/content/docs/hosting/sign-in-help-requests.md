---
title: Sign-in Help Requests
description: Answering customer requests when they cannot sign in to their control panel, verifying identity out of band, and using Open requests, Closed requests, Reset credentials, Set password, Mark as handled, and Decline.
sidebar:
  order: 3
---

The panel has no "forgot password" email: an email reset would make an account
only as safe as one mailbox. Instead, a customer who cannot sign in uses
**Can't sign in?** under their sign-in form, which sends a request to you
(with a push alert to your registered devices that have alerts turned on)
and to the server administrator. Submitting a request changes nothing on
the account.

## Choose what the page offers

**Edit** on **What the Page Offers** decides what a customer finds under
**Can't sign in?**: the request form, your contact details instead, for
example the address of your help desk, or nothing. Without the form no
request reaches you.

Your choice applies on a **Control panel** hostname of your own
([Hostnames](../white-label/hostnames.md)). Until you have one, your
customers use the server's address, and the page there offers what the
server administrator chose. **Same as the server** keeps that choice on
your own hostname too.

## Verify who asked

:::caution[The request is not verified]
The panel cannot know who filled in the form. Before you issue a setup link
or set a password, verify the request with your customer through a channel
you already trust, such as a support ticket from their verified billing
account, the phone number on file with you, or your organization's staff
directory. Do not use a phone number or an email address that the request
itself or its sender gives you.
:::

## Review and answer requests

**Hosting** › **Sign-in Help Requests** has two tabs:

- **Open requests**: at most one per account; asking again raises its
  count. A warning also appears at the top of the account's own page. A
  request that nobody answers expires after 14 days.
- **Closed requests**: what became of each one, and who closed it.

The server administrator sees the same requests and can answer them too.
Agree with them who does, and look at **By** under **Closed requests** when
one is gone before you got to it.

Once you have verified who asked, resolve the request in one of four ways:

- **Reset credentials** (on the account's **Signing In** card via **Open
  account**): invalidates the current password, ends all sessions, closes
  the open request, and gives you a single-use setup link and PIN to hand
  to your customer. The account's passkeys, authenticator app, devices,
  SSH keys and API keys keep working ([Credentials and sign-in
  help](./customer-accounts.md#credentials-and-sign-in-help)). A customer
  who lost their authenticator app signs in with a backup code, or makes a
  passkey when they open the setup link.
- **Set password** (on the account's **Signing In** card): sets a new
  password directly and closes the request.
- **Mark as handled**: closes the request without changing anything on the
  account—use this when you helped the customer another way. The panel
  notifies the account.
- **Decline**: closes the request with a reason that the panel sends to the
  account's system mailbox.

:::note[A customer who is locked out cannot read the answer]
The system mailbox opens only from inside the control panel. If the request
was genuine but you declined it, or you need to ask something, contact your
customer another way.
:::
