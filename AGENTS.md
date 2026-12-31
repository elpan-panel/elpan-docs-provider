# elpan-docs-provider

The hosting provider docs of Elpan (Astro and Starlight), served at
<https://elpan.io/docs/provider/>. The reader is the staff of a hosting
provider on an Elpan server (a company allocating hosting services from the
server under its own name, or the server operator's support staff working on
the default provider).
elpan-website builds and publishes them with Elpan's brand (its README,
"The documentation sets"). The repository itself is a standalone site that
licensees fork and white-label (CC BY 4.0; `README.md`, "White-labeling",
elpan-issues `plans/docs-astro.md`).

Read `STYLE.md` before you write or change a page, and follow it. The rules
broken most often:

- **Only what a provider's staff needs.** These docs are for hosting
  providers; the server administrator docs (`elpan-docs-admin`) are for
  running the server, and the account docs (`elpan-docs-account`) are for
  account owners. Never explain how the server is run or configured, and
  link to the account docs for what customers see inside their accounts.
- **Nothing only the developers need.** Information that only helps the
  people who build Elpan (us) never goes in these docs, however accurate:
  it goes in the dev docs, elpan-panel `docs/` (STYLE.md, "Nothing only
  the developers need").
- **Nothing that will soon be obsolete.** No deprecation or migration in
  progress, no one-time upgrade note, no "since release X" or "no longer"
  history: document the product as it is and will stay (STYLE.md,
  "Nothing that will soon be obsolete").
- **Don't restate the UI.** The provider panel's wording is meant to be
  clear on its own. Never add a table or list that maps what the page says
  to what it means, or glosses labels, badges, buttons or columns with
  their own words again. Explain only what the screen can't show: a cause,
  a timing, a consequence, what to do.
- **Say it once.** No summary of what a table or a list already says.
- **Use UI labels word for word**, in bold, checked against the code in
  `elpan-panel` (`packages/app-provider/` and `packages/app-provider-ui/`),
  not guessed.
- **Mock names, one per role.** The reader's company is **Bromo Hosting**
  (`bromo-hosting.test`, with the white-label hostnames below it); another
  provider is **Palawan Hosting** (`palawan-hosting.test`). The server is
  its operator's, `srv1.kerinci-data.test`. A customer account is **Tambora
  Supply** (account `tambora`, domain `tambora-supply.test`), a second one
  **Sumba Loom** (`sumba`, `sumba-loom.test`). `server.test` is the server
  in screenshots only. Keep neutral `example.com` where prose needs no
  brand; never use `Northwind`, `Acme`, `Contoso`, or `Fernhollow`. The
  full table is in elpan-dev's `AGENTS.md` ("Mock names").
- **Screenshots.** A screenshot of the panel is a saved page, not an image:
  `panel/screens/<name>.html`, drawn in the brand's theme when the docs are
  built, light and dark. Take it with the `panel-screenshot` skill
  (`.agents/skills/panel-screenshot/SKILL.md` in `elpan-dev`) and link it from
  the page as `src/assets/screens/rendered/<name>.png`, by its relative path.
  Never edit a saved page by hand, nor `theme/` and `panel/rules/`, which are
  copies. This repository is public: a saved page holds only what it shows.
- **No Elpan look in the repository.** It ships Starlight's default look
  and a neutral `src/brand/` for licensees to replace; Elpan's own brand
  for elpan.io is elpan-website `docs-brand/`. Keep `src/brand/` small and stable:
  every change there is a conflict in a licensee's rebase.
- **Links** to another page are to its file (`../hosting/hosting-plans.md`),
  to another documentation set `docset:<set>/<path>`, never an elpan.io
  URL (STYLE.md, "Structure").

`npm run build` checks the links and headings; run it before you commit.
