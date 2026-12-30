---
title: Activity
description: Reviewing staff sign-ins, security changes, customer sign-in actions, impersonations, and server administrator visits in the provider Activity log.
sidebar:
  order: 2
---

**Settings** › **Activity** shows who signed in, and who did what to your
customers' sign-in, over the last 90 days:

- your staff users' sign-ins, failed sign-ins and security changes;
- everything your staff users and provider API keys did to customer sign-in
  access (password resets, setup links, and **Sign in as** sessions), with
  who performed each action.

Your own personal entries alone also appear under **Your Activity** on
**Settings** › **Password & Security**.

## What it does not record

- **Changes to accounts, plans, mail policies and white label settings.**
  An account's page says who suspended it and why. For a record of what
  happened to your accounts, send the `account.*` events of a
  [webhook](../automation/webhooks.md) to a system of yours and keep them
  there. An event says what happened to which account and gives its limits
  afterwards, not who did it. Changes to plans, mail policies and white
  label settings send no event.
- **Work inside an account** during a **Sign in as** session, for example a
  file deleted. The session is listed, not what it changed on the websites,
  mail and databases.
- **Anything older than 90 days.** The page has no export; copy what you
  need to keep.

## Server administrator sessions

The server administrator can sign in to the provider panel as one of your
staff users to troubleshoot what you see. Such a session cannot add, remove
or change staff users or credentials, and **Settings** › **Activity** logs
it clearly.
