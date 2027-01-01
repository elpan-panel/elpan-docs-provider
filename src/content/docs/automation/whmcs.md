---
title: WHMCS
description: "Selling and managing your customers' accounts from your own WHMCS installation with the Elpan module (elpan-whmcs)."
sidebar:
  order: 2
---

The Elpan provisioning module for WHMCS
([elpan-whmcs](https://github.com/elpan-panel/elpan-whmcs), whose README
covers installation) connects your own WHMCS directly to your provider
panel, scoped strictly to your accounts. It needs WHMCS 8.13 on PHP 8.1 or
later, or WHMCS 9; install it by unpacking its release archive in WHMCS's
root directory.

## Server setup

First create a provider API key with **Read and manage your accounts**
access ([API keys and the provider API](./api-keys-and-provider-api.md)).
Then in WHMCS, go to **System Settings** › **Servers** › **Add New
Server**:

| Field | Value |
| --- | --- |
| **Module** | Elpan |
| **Hostname** | The provider panel's hostname, by default `provider.<server hostname>` |
| **Access Hash** | Your provider API key (`erpat_…`) |

Click **Test Connection**: WHMCS confirms the connection and reports the
provider name and the staff user the key belongs to.

## Products

Configure your hosting products with module **Elpan** and **Product type**
set to **Account**. Set either:

- a **Plan** name matching one of your own hosting plans or an offered plan
  ([Hosting Plans](../hosting/hosting-plans.md)), or
- individual account limits within your allowance and per-account ceilings.

The number of mailboxes is a limit of the plan alone: the module has no
setting for it.

An account starts in the language you chose on
[Brand](../white-label/brand.md#language). To let your customers choose
when they order, make a configurable option named `locale`; the module's
README lists the codes.

Create, Suspend, Unsuspend, Terminate, Change Package, Change Password, the
setup link, **Log in to Elpan** and daily usage sync all work against your
provider accounts.

## From a paid order to a working account

**Create** makes the account with the product's limits or plan, and the
order's domain as its first domain, with its website and mail.

- **The username** is the service's username when it fits the panel's rule
  (a lowercase letter, then up to 15 lowercase letters or digits);
  otherwise the module makes one, such as `u1234abcdefg`, and writes it to
  the service. Usernames are never reused, so a taken one is refused and
  the service needs another.
- **How your customer gets in** is the product's **Credential hand-off**.
  With **Password**, the default, the account gets the password WHMCS made,
  and WHMCS's own welcome email carries it. With **Setup link**, the module
  sends a setup link and PIN instead, in a product email template whose
  name is the product's **Setup email** (`Elpan Account Setup` by default),
  with the merge fields `{$elpan_username}`, `{$elpan_setup_url}`,
  `{$elpan_setup_claim_url}`, `{$elpan_setup_pin}` and
  `{$elpan_setup_expires}`. Create makes nothing while that template is
  missing. Remove the password from the welcome email then: the account
  does not have it.
- **When something fails** after the account exists (the hand-off or the
  domain), Create says so and leaves the service Pending. Do not run Create
  again: fix the cause, use **Send setup link** or **Change Password**, and
  set the service Active.
- **An order past your allowance** creates nothing: the panel refuses it,
  and the answer, with the limit in the way, is in WHMCS's module log.

The daily usage sync gives WHMCS each account's storage and its bandwidth
of the month, with the monthly limit of each. A bandwidth limit comes from
the hosting plan, or from the custom field `override_bandwidthLimit`
([`anchored:100G/P1M`](../hosting/rate-limit-notation.md)). To bill what goes over it instead of stopping websites,
set **Only notify** and use WHMCS's overage settings.

:::caution[Log in to Elpan and your own hostname]
For your customer, **Log in to Elpan** opens the server's control panel.
Once your own **Control panel** hostname is in use
([Hostnames](../white-label/hostnames.md)), your customers cannot sign in
there: give them your panel's address in the welcome email.
:::

Three things that the module can do for the server administrator do not
work with a provider's key, because a provider cannot do them: adding a
domain to an account that exists, selling AI Site Builder credits, and
products that create a hosting provider.
