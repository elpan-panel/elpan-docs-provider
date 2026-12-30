---
title: Connect an AI client
description: "The provider MCP server at https://provider.<server hostname>/mcp: Claude Code or another MCP client managing your customers' accounts and plans with a provider API key. Read-only and read-and-manage keys, confirmations, narrowing the tools with ns, and what the model sees."
sidebar:
  order: 4
---

Your provider's commands are also tools for an AI client that speaks the
Model Context Protocol (MCP), such as Claude Code: one tool for each
`elpanctl` command of your provider, named with `_` for the spaces
(`account list` is `account_list`), taking the command's arguments and
options as its fields. The model can then look at your customers'
accounts, plans and mail policies and, if your key allows it, change them,
under the same checks as the provider panel and the
[provider API](./api-keys-and-provider-api.md).

This is your provider's MCP server. Your customers have their own, which
works inside one account
([MCP server](docset:account/ai/mcp-server) in the account docs). To ask an
AI about your accounts with nothing to connect, use the provider panel's
own [AI Assistant](../getting-started/ai-assistant.md), if your provider has
it.

## Connecting

The server is at `https://provider.<server hostname>/mcp`, and the client
authenticates with a provider API key (`erpat_…`) as a bearer token. Make a
key for the client alone, so you can revoke it without disturbing your
billing system ([API Keys](./api-keys-and-provider-api.md#api-keys)). For a
provider on `srv1.kerinci-data.test`, in Claude Code:

```bash
claude mcp add -t http -s user -H 'Authorization: Bearer <key>' \
  provider_srv1_kerinci_data_test https://provider.srv1.kerinci-data.test/mcp
```

In a client configured with a JSON file, the same connection is usually:

```json
{
  "mcpServers": {
    "provider_srv1_kerinci_data_test": {
      "type": "http",
      "url": "https://provider.srv1.kerinci-data.test/mcp",
      "headers": { "Authorization": "Bearer <key>" }
    }
  }
}
```

Field names vary between clients; the URL and the header are what matter.
The AI sees the name you give the server in every tool it calls, so a name
that says which provider and server the tools act on lets it tell them
apart when the client is connected to several. Some clients take no period
in the name.

A web client such as claude.ai connects from its own provider's servers,
so it needs the provider host reachable from the internet on port 443.
The key is then stored in that service's account and sent from its
servers: give it a key of its own.

Like every provider API key, the client is refused while the server
administrator has API keys switched off for your provider, or while your
provider is suspended.

## What the model can reach

The tools act as the key's staff user, on your provider's accounts and
plans only. An account of another provider or of the server administrator
does not exist for them: the tool answers that the account was not found,
and nothing runs.

A key with **Read your accounts** sees only the tools that read: accounts,
plans, mail policies, your allowance, what AI cost and the server's details. A tool that
changes something, called by name anyway, is refused. A key with **Read and
manage your accounts** sees every tool. Start with a read-only key, and make one
that manages when you have a job for it.

:::caution[What the tools return goes to the model]
Every tool result is sent to the model the client uses, and so to its
provider: usernames, domains, limits, the reasons given for a
suspension. So is every
argument the model passes, a password included. **Sign in as**
(`account_impersonate`) answers a one-time sign-in link to the account,
which the model then holds until it is used.
:::

## Confirmations

A command that asks for confirmation in `elpanctl` (terminating an
account, deleting a plan, resetting credentials) runs as a tool only when
the model passes `"confirmed": true`. Without it, the tool answers that it
was not run and tells the model to ask you first. The tools are also marked
read-only or destructive, for the clients that show it.

That makes the client's own approval prompt the place where you stay in
control: the call with `"confirmed": true` is the one that acts. Let the
client run the read tools without asking if you like, but keep its
approval prompt on the tools that change your customers' accounts.

## Fewer tools

Narrow the list to the namespaces you need, the first words of the
commands (`account`, `allowance`, `plan`, `mail-policy`):

```bash
claude mcp add -t http -s user -H 'Authorization: Bearer <key>' \
  provider_srv1_kerinci_data_test 'https://provider.srv1.kerinci-data.test/mcp?ns=account'
```

The filter shortens the list the client sees; it is not a limit. A tool
outside it still runs if the model calls it by name, as far as the key
allows.
