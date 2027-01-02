---
title: Work inside an account
description: "For staff who build or look after their customers' websites. Putting a site online, showing a change before it goes live, updates and backups, giving a developer access to one account and not the others, bringing sites in from elsewhere, and handing an account over."
sidebar:
  order: 1.5
---

If you build or look after websites for your customers, most of your work
is inside their accounts, not in the provider panel. This page says where
each task is done and links to the account owner docs, which have the
steps.

You reach an account's own control panel with [**Sign in
as**](./customer-accounts.md#sign-in-as-a-customer). Whatever you do there
counts against that account's limits, which you set in the provider panel.

## Everyday tasks

| Task | Where in the account | Set first in the provider panel |
| --- | --- | --- |
| Install WordPress or another application | [Applications and updates](docset:account/web-hosting/applications) | |
| Deploy a site from a git repository, on each push | [Deploy from git](docset:account/git/deploy-from-git) | **Deployments** above 0 |
| Go back to the release before | [Builds, releases and rollback](docset:account/git/deployment-builds) | |
| Run a Node.js or Python program | [App servers](docset:account/web-hosting/app-servers) | **Application servers** above 0 |
| Restore a site, a database or a mailbox | [Backups](docset:account/files/backups) | |
| Set up mail programs and phones | [Mail clients and webmail](docset:account/domain-users/mail-clients-and-webmail) | |

Backups run by themselves, on a schedule that the server administrator sets,
for the whole server or for a [hosting plan](./hosting-plans.md#backups).
Usually the files are copied every day, each mailbox every three days, and each
database once a week; each backup's page in the account shows its schedule and
how many copies are kept. Before a risky change, select **Back up now** on the
account's page, which copies everything in the account, and wait until it is
done.

:::tip[Watch every account from one place]
The provider panel has no list of the updates or backups of all your
accounts. A [webhook endpoint](../automation/webhooks.md) for
`webapp.vulnerable` and `backup.failed` tells you when an application in
any of them has a known security problem, or a backup did not work.
:::

## Show a change before it goes live

- **A site deployed from git** can build each pull request into a
  [preview](docset:account/git/pull-request-previews) at an address
  of its own, which you send to your customer. The live site is not
  touched.
- **Any other site**: make a second website, such as
  `staging.tambora-supply.test`, copy the files and the database into it, and
  [restrict access](docset:account/web-hosting/restricting-access) to it
  while you work. An application such as WordPress keeps the site's
  address in its database: change it in the copy, or the copy sends
  visitors to the live site. To go live, copy back only what you changed:
  a whole copy back replaces what the live site received in the meantime,
  such as orders and form entries.

## Give somebody access to one account

Do not make a freelancer or a customer's own developer a [staff
user](../staff-and-security/staff-users.md): every staff user can open and
terminate all of your accounts. An account has one sign-in, so do not share
its password either. Give the person only the part they need:

| They need | Give them | What it opens |
| --- | --- | --- |
| To change the code of a site | Access to its git repository, with the site [deployed from git](docset:account/git/deploy-from-git) | No sign-in to the server. Builds do run as the account, so somebody who can push to the deployed branch can reach the account's files and databases. |
| The files of one folder | A [share](docset:account/files/shares) for a domain user, over SFTP or FTPS | That folder only. |
| A command line, or the whole account's files and databases | Their own [SSH key](docset:account/system/ssh) in the account | Everything in that one account. |

Give each person a key or a domain user of their own, so that you can take
away one without affecting the others. When the work ends, delete the share
or the SSH key, and look for keys the person may have added: somebody with
SSH access can add more.

## Bring sites in from elsewhere

Create the account first, with its **Domains** limit high enough for every
domain that comes and its storage limit for all of the content. You can
lower the limit afterwards; that removes nothing.

| From | How |
| --- | --- |
| A cPanel server | [Import a cPanel account](docset:account/migration/import-a-cpanel-account) from its full backup: domains, websites, databases, and mailboxes with their passwords. |
| Another account, here or on another server that runs this panel | [Move a domain](docset:account/migration/move-a-domain), or [a whole account](docset:account/migration/move-your-account). |
| Anywhere else, Plesk and DirectAdmin included | By hand: upload the files, load the database dump, create the mailboxes, and copy the mail over IMAP. |

## Hand an account over

Which way depends on where the account goes:

- **To another person in the same organization.** In the
  account, remove the passkeys, authenticator app, devices and SSH keys of
  the person who leaves on **Password & Security**, and their API keys
  under **Integrations**. Then use **Reset credentials** in the provider panel
  and give the setup link to the new person. **Reset credentials** on its
  own stops only the password and the open sessions.
- **To another provider on this server.** Ask the server administrator to
  move it. Its websites, mail, data and limits stay. Its owner signs in at
  the other provider's control panel from then on, with their password; a
  passkey made at yours no longer works. If the two providers' nameservers
  differ, the owner also has to change them at the registrar.
- **To another server that runs this panel.** The account's owner, or you
  with **Sign in as**, [moves the whole
  account](docset:account/migration/move-your-account).
- **To a different kind of server.** Copy the files, a dump of each
  database, and the mail over IMAP.
- **To the customer, on this server.** If they only want to look after it
  themselves, nothing moves: give them a setup link.
