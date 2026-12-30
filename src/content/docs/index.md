---
title: Elpan for hosting providers
description: "Documentation for hosting providers: the provider panel, customer accounts, hosting plans, mail policies, AI Site Builder, white label, staff users, API keys, WHMCS, and webhooks."
sidebar:
  order: 1
---

Manage hosting accounts under your own brand from the provider panel.
A *hosting provider* is what other control panels call a reseller: a
company that gives out hosting accounts from the server under its own
name, to its customers or inside its own organization. These docs are for
its staff, and for the server administrator's own support staff, who work
on the server's default provider.

If you run the underlying server, see the
[server administrator docs](docset:admin/). If you own a hosting
account and manage your own websites, domains and email, see the
[account owner docs](docset:account/).

## Ways in

| | What it is | Where |
| --- | --- | --- |
| **Provider panel** | The web panel for your accounts, plans, white label, staff and billing setup. Your customers never see it. | `https://provider.<server hostname>/` by default |
| **Provider API** | An HTTP API for your billing system and scripts, scoped to your accounts. | `/api/v1` on the provider host, with a provider API key (`erpat_…`). |
| **`elpanctl`** | The command-line client, pointed at the provider panel with a downloaded profile. | Any machine with your profile JSON. |
| **WHMCS** | Automated provisioning and lifecycle management from your own WHMCS. | The Elpan module for WHMCS (`elpan-whmcs`). |

:::note[Your allowance and permissions]
Your customers' accounts live within an *allowance* (total accounts,
storage, domains, mailboxes and per-account ceilings) and *permissions*
(own plans, offered plans, signing in as accounts, custom hostnames, API
keys) set by the server administrator. The server administrator runs the
server itself and holds its Elpan licence: one licence for the server,
sized by the number of hosting accounts on it, yours included. What you
pay for your allowance is agreed with the server administrator.
:::

## Words used here

| Here | In other control panels | What it is |
| --- | --- | --- |
| hosting provider | reseller | You: the business, or the department, that gives out accounts. |
| staff user | — | A person who signs in to the provider panel for you. |
| account | hosting account, cPanel account | One customer's hosting: what they sign in to, with their domains, websites, mail and databases. |
| hosting plan | package | A named set of limits that accounts follow. |
| allowance | reseller limits | What the server administrator lets all your accounts use together. |
| setup link | welcome email with a password | A single-use link where your customer sets their own password or passkey. |

## Set up in this order

Your customers see the result of steps 2 to 4 from their first sign-in, and a
later change of the control panel's hostname makes them sign in somewhere
else. So do them before you create the first account:

1. **Your own sign-in**: a second step, and a device with alerts on
   ([The provider panel](getting-started/the-provider-panel.md)).
2. **[Hostnames](white-label/hostnames.md)**, then your
   **[Brand](white-label/brand.md)**, which needs the **Sign-in and brand**
   hostname.
3. **[Nameservers](white-label/nameservers.md)**, if your customers'
   domains should be delegated to names of yours.
4. **[Mail Sender](white-label/mail-sender.md)**, so the panel's notices
   come from your address.
5. **[Hosting Plans](hosting/hosting-plans.md)**, if several accounts will
   have the same limits.
6. **[The first account](hosting/customer-accounts.md)**.

Steps 2 to 5 are optional. Without them your customers use the server's own
addresses and a plain, unbranded control panel, which can be all you need
when the accounts are for your own organization.

## Where to start

- **You build or look after your customers' websites.** Most of your work
  is inside their accounts: start with [Work inside an
  account](hosting/work-inside-an-account.md).
- **The accounts are for your own organization.** Give each department or
  team an account; "customer" in these docs is the person who holds it.
  You can skip WHMCS and white label. What staff users can do, and what
  the panel records about them, is in [Staff
  Users](staff-and-security/staff-users.md) and
  [Activity](staff-and-security/activity.md).
- **You sell hosting.** Connect [WHMCS](automation/whmcs.md) after your
  first plans; it creates, suspends and terminates the accounts as your
  customers pay.

## How the docs are organized

- **[Getting started](./getting-started/index.mdx)**: sign in to [the provider
  panel](getting-started/the-provider-panel.md), turn on device alerts,
  read your allowance, see what happens if the server administrator
  suspends you, and ask the [AI
  Assistant](getting-started/ai-assistant.md) about your accounts.
- **[Hosting & accounts](./hosting/index.mdx)**: create and manage [customer
  accounts](hosting/customer-accounts.md), [work inside
  them](hosting/work-inside-an-account.md), group limits into [Hosting
  Plans](hosting/hosting-plans.md), set [Mail
  policies](hosting/mail-policies.md), answer [Sign-in Help
  Requests](hosting/sign-in-help-requests.md), give your customers [AI Site
  Builder](hosting/ai-site-builder.md), and see what [AI](hosting/ai-usage.md)
  cost.
- **[White label](./white-label/index.mdx)**: put your customers on your own
  [Hostnames](white-label/hostnames.md), set your [Brand](white-label/brand.md),
  publish your own [Nameservers](white-label/nameservers.md), and send
  customer notices from your [Mail Sender](white-label/mail-sender.md)
  address.
- **[Staff & security](./staff-and-security/index.mdx)**: manage [Staff
  Users](staff-and-security/staff-users.md) and review your
  [Activity](staff-and-security/activity.md).
- **[Automation & billing](./automation/index.mdx)**: issue [API keys and use the
  provider API](automation/api-keys-and-provider-api.md), connect
  [WHMCS](automation/whmcs.md), receive account events with
  [Webhooks](automation/webhooks.md), and work with your accounts from
  Claude Code or another [AI client](automation/connect-an-ai-client.md).
