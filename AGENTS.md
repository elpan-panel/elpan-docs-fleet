# elpan-docs-fleet

The fleet manager docs of Elpan (Astro and Starlight), served at
<https://elpan.io/docs/fleet/>. The reader is a *fleet manager*: whoever is
responsible for several Elpan servers together, and for what is shared by
them: the brand their customers see, the docs they publish, the LLM proxy, the
observability server, the DNS cluster, the storage and maintenance of the
backups, and the billing system.
elpan-website builds and publishes them with Elpan's brand (its README,
"The documentation sets"). The repository itself is a standalone site that
licensees fork and white-label (CC BY 4.0; `README.md`, "White-labeling",
elpan-issues `plans/docs-astro.md`, `plans/docs-fleet.md`).

Read `STYLE.md` before you write or change a page, and follow it. The rules
broken most often:

- **Only what is about several servers.** What an operator does on one
  server, a screen of the admin app, a command's options, is the server
  operator docs' (`elpan-docs-admin`): link there with `docset:admin/…`. A
  page here says what changes when there is more than one server: what to set
  up once, what to repeat, and what goes wrong between them. The exceptions
  are the DNS cluster and billing systems, which are here in full (STYLE.md).
- **The stacks' READMEs are the reference.** elpan-llm-proxy and
  elpan-observability document every command, file and variable in their own
  `README.md`. The pages here take the reader from nothing to a working
  setup and explain the choices; they do not copy the reference. When one of
  those repositories changes a command, a file or a default a page quotes,
  change the page in the same piece of work.
- **Nothing only the developers need**, and **nothing that will soon be
  obsolete** (STYLE.md).
- **Don't restate the UI**, and **say it once.**
- **Use UI labels word for word**, in bold, checked against the code in
  elpan-panel, and run every command before you write it down, in the lab's
  `llm` and `obs` instances where it needs a stack.
- **Mock names, one per role.** The reader's company is **Kerinci Data**: its
  servers are `srv1.kerinci-data.test`, `srv2.kerinci-data.test`, the proxy
  `llm.kerinci-data.test`, the observability server `obs.kerinci-data.test`,
  its docs `help.kerinci-data.test`. A hosting provider is **Bromo Hosting**
  (`bromo-hosting.test`), an account **Tambora Supply** (account `tambora`).
  Never `Northwind`, `Acme`, `Contoso`, or `Fernhollow`. The full table is in
  elpan-dev's `AGENTS.md` ("Mock names").
- **Screenshots.** A screenshot of the panel is a saved page, not an image:
  `panel/screens/<name>.html`, drawn in the brand's theme when the docs are
  built, light and dark. Take it with the `panel-screenshot` skill
  (`.agents/skills/panel-screenshot/SKILL.md` in `elpan-dev`) and link it from
  the page as `src/assets/screens/rendered/<name>.png`, by its relative path.
  Never edit a saved page by hand, nor `theme/` and `panel/rules/`, which are
  copies. This repository is public: a saved page holds only what it shows.
- **No Elpan look in the repository.** It ships Starlight's default look
  and a neutral `src/brand/` for licensees to replace; Elpan's own brand
  for elpan.io is elpan-website `docs-brand/`. Keep `src/brand/` small and
  stable: every change there is a conflict in a licensee's rebase.
- **Links** to another page are to its file
  (`../ai-models/connect-the-servers.md`), to another documentation set
  `docset:<set>/<path>`, never an elpan.io URL (STYLE.md, "Structure").

`npm run build` checks the links and headings; run it before you commit. It
does not check `docset:` links: check those against the other sets' files.
