---
title: API keys and the provider API
description: "Creating provider API keys (erpat_…), calling the provider API (by default at provider.<server hostname>/api/v1/), status codes and permissions, and running elpanctl with a downloaded provider profile."
sidebar:
  order: 1
---

Your billing system and scripts manage your customers' accounts through the
provider API, authenticated with a provider API key (`erpat_…`). The
provider API uses the same paths and payloads as the server admin API's
account and plan operations, scoped strictly to your own accounts, so tools
built for the admin API—including `elpanctl` and the WHMCS module—work out of the
box.

## API Keys

**Settings** › **API Keys** (shown while the server administrator allows
your provider API keys) › **Create API Key**:

- **Name**: identifies the system holding the key (for example, `whmcs`).
- **Access**: **Read your accounts**, or **Read and manage your accounts**
  (needed by a billing system).
- **Expires At**: leave empty for a key that does not expire.

The token (`erpat_…`) is shown once, alongside **Download Profile** for
`elpanctl`; store it in your billing system's secrets.

Every key acts as the staff user who created it and is deleted if that
staff user is removed ([Staff Users](../staff-and-security/staff-users.md)).
:::tip[Give your billing system a staff user of its own]
Add a staff user such as `billing` ([Staff
Users](../staff-and-security/staff-users.md)), sign in as it once to create
the key, and keep its sign-in with your other shared secrets. The key then
survives a colleague who leaves, and **Activity** shows the setup links
and passwords that the billing system issued under a name of its own.
Like every staff user, it has full access: give it a passkey, let only the
people who look after billing reach its sign-in, and look for its
sign-ins in **Activity**.
:::

Every staff user sees and can **Revoke** any of your provider's keys (the
server administrator sees them too). All keys are refused while the server
administrator has API keys switched off for your provider, or while your
provider is suspended.

## The provider API

The base URL is `/api/v1/` on the provider panel's address, by default
`https://provider.<server hostname>/api/v1/`, using your key as a bearer
token:

```bash
curl -H "Authorization: Bearer erpat_…" https://provider.srv1.kerinci-data.test/api/v1/accounts
```

Open **API Documentation** in the provider panel for the live reference of
every operation, field and response (`/api/docs`, OpenAPI JSON at
`/api/docs.json`). Summary of endpoints:

| Operation | Route |
| --- | --- |
| List, view accounts | `GET /api/v1/accounts`, `GET /api/v1/accounts/{username}` |
| Your allowance, its use and what is left | `GET /api/v1/allowance` |
| Create an account (with optional first domain) | `POST /api/v1/accounts` with `username`, `domain`, `plan` or limits, `locale`, and [your notes about the customer](../hosting/customer-accounts.md#your-notes-about-the-customer) |
| Change limits, plan or your notes | `PATCH /api/v1/accounts/{username}` |
| Suspend, unsuspend | `POST`, `DELETE /api/v1/accounts/{username}/suspension` |
| Terminate, restore | `POST`, `DELETE /api/v1/accounts/{username}/termination` |
| Issue setup link; set password | `POST /api/v1/accounts/{username}/setup-links`; `…/password-resets` |
| Back up an account now; how its backups go | `POST`, `GET /api/v1/accounts/{username}/backups` |
| Sign in as an account | `POST /api/v1/accounts/{username}/impersonations` (one-shot URL) |
| Hosting plans | `GET`, `POST /api/v1/plans`; `GET`, `PATCH`, `DELETE /api/v1/plans/{name}` |
| [Mail policies](../hosting/mail-policies.md) of your provider, of one account | `GET`, `PATCH /api/v1/mail-policy`; `GET`, `PATCH /api/v1/accounts/{username}/mail-policy` |
| [What AI cost](../hosting/ai-usage.md): your accounts and staff, one account | `GET /api/v1/ai-usage`, `GET /api/v1/accounts/{username}/ai-usage` |
| Connectivity and server info | `GET /api/v1/ping`; `GET /api/v1/server` |

What to expect:

- **Accounts outside your provider return `404`**: accounts belonging to
  other providers or the server administrator are invisible.
- **Allowance limits return `422`**, reporting which limit was hit and what
  is left.
- **Disabled permissions return `403`**: signing in as accounts, managing
  your own plans, or choosing offered plans when switched off by the server
  administrator.
- **What only the server administrator does is not there**: adding a domain to an
  existing account, deleting an account immediately before its grace period
  ends, and managing account-level API keys.

- **A mail policy change that deletes mail is refused** until the request
  also has `"expiryAcknowledgement": true`
  ([Deleting old mail](../hosting/mail-policies.md#deleting-old-mail)).

The list of accounts takes `username`, `domain` (each a part of the name),
`search` (your notes about the customer too), `plan` and `status` to narrow
it, and gives each account's plan, domains,
storage and bandwidth this month, so a report needs one request instead of
one for each account:

```bash
curl -H "Authorization: Bearer erpat_…" \
  'https://provider.srv1.kerinci-data.test/api/v1/accounts?domain=tambora-supply.test'
```

A system that a [webhook](./webhooks.md) cannot reach, for example one
inside your office network, can ask instead: `GET
/api/v1/accounts/{username}` gives an account's status, its usage, and for a
terminated account the earliest date of its deletion (`purgeableAfter`).

A key with **Read your accounts** is restricted to read-only operations.

The same key also connects an AI client to your provider's MCP server
([Connect an AI client](./connect-an-ai-client.md)).

## Using `elpanctl`

`elpanctl` works remotely against your provider panel with a profile file:

```json
{
  "url": "https://provider.srv1.kerinci-data.test/",
  "token": "erpat_<id>_<secret>"
}
```

**Download Profile** on the newly created key card generates this file. Run
`elpanctl --profile=./bromo.json list` to see the commands your key can
run, or `elpanctl --profile=./bromo.json account list` to list your
accounts. Protect the file (`chmod 600`) because it holds your bearer
token.
