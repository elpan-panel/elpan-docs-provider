# Writing guidelines

These docs cover **operating as a hosting provider on an Elpan server**:
the **provider panel** at `https://provider.<server hostname>/`, the
provider API at `/api/v1`, `elpanctl` with a provider profile, WHMCS
integration, and webhooks.

The reader is the staff of a hosting provider—either a company allocating
hosting services from a server under its own name, to its customers or
within its own organization (what other control panels call a reseller),
or the server operator's own support staff working on the server's default
provider. Don't write as if every provider sells: some hand out accounts
to their own departments or members.

Address the reader as "you". Call the person who runs the underlying server
"the server administrator", and call the people who hold accounts under the
provider "your customers" (as the provider panel calls them).

The other two tiers have their own docs:

- **Account owners** (`elpan-docs-account`, <https://elpan.io/docs/account/>):
  link here for what your customers see inside their control panel; don't
  explain it again here.
- **Server operators** (`elpan-docs-admin`, <https://elpan.io/docs/admin/>):
  how the server itself is installed and administered. Link there only when
  a provider's staff needs to understand a concept defined on the server
  (such as account limit definitions); never document server administration
  here.

## Who the page is for

Tell the provider's staff only what they see, decide and run in the
provider panel, its API, WHMCS and webhooks. Keep out:

- how the underlying server is installed, configured or updated;
- operator-only actions (creating providers, setting allowances, purging
  accounts immediately, server-wide mail queues, backups, DNS backends);
- developer internals (packages, database tables, internal files, design
  rationale that changes nothing a provider does).

### Nothing only the developers need

Information that only helps the people who build Elpan (the panel's
developers, us) never goes in these docs, however accurate it is: put it in
the dev docs, elpan-panel `docs/`. If you are documenting a feature you
just built, most of what you know about it is of this kind.

### Nothing that will soon be obsolete

Document the product as it is and will stay. Leave out what stops being
true or useful within a release or two:

- a deprecation or a migration in progress (an algorithm, a key type, a
  format or a registration method being phased out) and the steps for it;
- a one-time event at an upgrade ("everyone is signed out once at the
  upgrade that brings …");
- "since release X", "no longer", "used to" history;
- a workaround for a defect about to be fixed.

If such a change needs telling, it belongs in the release notes or the
news, not here. Once a transition is over, the docs describe its end state
only.

## Voice

Write like an engineer explaining the panel to a colleague: plain, direct,
and short. Say what a thing is, what it does, and what to watch out for,
then stop. The model is [rekalogika.dev](https://rekalogika.dev).

- **Lead with the point.** Open a page or a section with one sentence that
  says what the thing is or what it lets you do.
- **Cut the throat-clearing.** No "This page explains", "It is important
  to understand", "Learn this idea first". Start with the idea.
- **Say it once.** Don't restate a sentence in other words, and don't end a
  section by summarizing it. If a table or list already says it, the prose
  doesn't repeat it.
- **Natural sentences.** Join closely related facts in one sentence instead
  of a string of short ones. Split sentences that grow past ~30 words.
- **Plain words.** "use", not "utilize"; "set", not "configure" when either
  works; "need", not "require". Contractions are fine.
- **Active voice** when who acts matters; imperatives for instructions
  ("Open **Accounts**", not "You should open **Accounts**").
- **Concrete over abstract.** Use the mock names of `AGENTS.md`
  (`bromo-hosting.test` for the provider's brand, `tambora-supply.test` /
  `tambora` for a customer, `srv1.kerinci-data.test` for the server), or
  neutral `example.com`.
- **No idioms that don't translate.** Avoid wordplay and culture-bound
  idioms.
- **Inform, don't exclaim.** No exclamation marks. No "simply", "just",
  "easy", "obviously", "of course".
- **Describe only what the panel does.** Check every UI label and route
  against `elpan-panel` (`packages/app-provider/` and
  `packages/app-provider-ui/`).

## Tone and asides

- Respect the reader. Do not restate the UI's own labels, badges, buttons
  or columns in a gloss table. Explain only what the screen can't show: a
  cause, a timing, a consequence, what to do next.
- **Asides hold the traps** (Starlight's four kinds; a title in brackets,
  `:::caution[Title]`, is optional):
  - `:::danger` — Loss of data, loss of access, or a security hole.
  - `:::caution` — The common mistake or irreversible transition (such as
    moving customers to a custom control panel hostname).
  - `:::tip` — The shortcut or recommended posture (such as turning on
    device alerts).
  - `:::note` — A limit or exception stated once, or the reason behind a
    design decision.

## Terminology

Use UI labels word for word in **bold**, checked against
`packages/app-provider/src/Menu/ProviderMenu.php` and
`packages/app-provider-ui/templates/` in `elpan-panel`.

| Term | Meaning |
| --- | --- |
| hosting provider | A company allocating hosting services from the server under its own name (called a reseller in other control panels), or the server's default provider. "Provider" for short when the context is clear. |
| provider panel | The web panel at `https://provider.<server hostname>/` where your staff manages accounts, plans, white label and billing integrations. |
| staff user | A person who signs in to the provider panel for your provider. |
| server administrator | The operator who runs the Elpan server and sets your allowance and permissions. |
| allowance | The total pool (accounts, storage, domains, mailboxes) and per-account ceilings the server administrator gives you. |
| account | A hosting account owned by one of your customers. |
| customer | The owner of a hosting account under your provider. |
| hosting plan | A named set of limits (your own, or offered to you) that accounts can follow. |
| provider API | The HTTP API at `https://provider.<server hostname>/api/v1/`, authenticated with a provider API key (`erpat_…`). |

## Titles and casing

Page titles, headings, and `_category_.json` labels use **sentence
case**, except when a page title names a panel screen word for word (such
as **Hosting Plans**, **Sign-in Help Requests**, **AI Site Builder**,
**Hostnames**, **Nameservers**, **Mail Sender**, **Brand**, **Staff Users**,
**API Keys**, **Webhooks**, **Activity**), which takes the UI label's Title
Case. Sidebar categories are always sentence case.

## Structure

- One page per feature or concept. Keep each page under ~1,500 words.
- A page is `src/content/docs/<group>/<page>.md`. Its front matter holds
  `title` (shown as the page's heading: the body has no `#` heading of its
  own), `description`, and `sidebar: {order: N}` (its place in its group).
- A group is a directory with a `_category_.json` (`label`, and `position`
  among its siblings) and an `index.mdx`: the group's page, its
  description and a card for each page in it (`<CategoryIndex />`).
- **Default hostnames.** `provider.` and `control.<server hostname>`,
  `accounts.<domain>` and `mail.<domain>` are
  defaults, not fixed names. Say "by default" where a page gives one as the
  address of something; an example ("such as", "e.g.") and a command need
  no such words. Say that a name can be changed only where the product has
  a way to change it.
- **Links.** Link another page of these docs by its file, relative to the
  page (`[Hosting Plans](../hosting/hosting-plans.md#limits)`); the build
  turns it into the page's URL and fails on a missing page or heading.
  Link the other documentation sets with `docset:` and the path of the page
  there, never a URL (`[Limits](docset:admin/accounts/limits/)`): a
  white-labeled copy points them at its own sites (README.md,
  "White-labeling").
- **The product's name.** Name Elpan where the reader sees the name (the
  main page, the licence, a `User-Agent`); otherwise say "the panel" or
  "the server", so a white-labeled copy has less to change.
- Never depend on position ("as shown above", "the image below"), so pages
  translate cleanly.
