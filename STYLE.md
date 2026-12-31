# Writing guidelines

These docs cover **running several Elpan servers as one fleet**: putting them
under one brand, publishing the docs under that brand, giving every server's
AI one LiteLLM proxy, watching all of them from one observability server,
answering for their domains from a DNS cluster, keeping their backups in one
place, and connecting a billing system.

The reader is responsible for more than one server, usually at a hosting
company. They know Linux, DNS and containers, and have a root shell on every
server. Often they are also the operator of each server; when they are not,
they work with the people who are. Address the reader as "you".

The other readers have their own docs. Link there; don't explain again here:

- **Server operators** (`elpan-docs-admin`, <https://elpan.io/docs/admin/>):
  everything about one server: installing it, the admin app, `elpanctl`,
  accounts, mail, backups, updates.
- **Hosting providers** (`elpan-docs-provider`): the provider panel.
- **Account owners** (`elpan-docs-account`) and **domain users**
  (`elpan-docs-user`): what the reader's customers read.

## Who the page is for

Before you add something, ask: does it still matter if there is only one
server? If it matters just as much, it is the server operator docs'. What
belongs here:

- a service that serves the whole fleet, and connecting a server to it;
- a setting that has to be the same on every server, and how to get it there;
- what differs from server to server where the reader expects one answer;
- what one machine's failure does to all the servers.

The DNS cluster and billing systems are here in full, though one server can
use them too: they stand beside the servers and usually serve all of them. The
server operator docs link here and don't explain them.

### Nothing only the developers need

Information that only helps the people who build Elpan never goes in these
docs, however accurate it is: put it in the dev docs, elpan-panel `docs/`, or
in the README of the stack it is about.

### Nothing that will soon be obsolete

Document the product as it is and will stay. Leave out a deprecation or a
migration in progress, a one-time event at an upgrade, "since release X", "no
longer", "used to", a workaround for a defect about to be fixed. Leave out
version numbers of images and models too, unless the page is about choosing
one: they are in the stacks' own files.

## Voice

Write like an engineer explaining the setup to a colleague: plain, direct, and
short. Say what a thing is, what it does, and what to watch out for, then stop.

- **Lead with the point.** Open a page with one sentence that says what the
  thing is or what the guide gets you.
- **Cut the throat-clearing.** No "This page explains", "It is important to
  understand".
- **Say it once.** Don't restate a sentence in other words, and don't end a
  section by summarizing it.
- **Natural sentences.** Join closely related facts; split a sentence that
  runs past about 30 words.
- **Plain words.** "use", not "utilize"; "need", not "require".
- **Imperatives for instructions.** "Open **Brand**", not "You should open".
- **Concrete over abstract.** Give an example instead of describing the
  general case at length.
- **No idioms that don't translate.**
- **Inform, don't exclaim.** No exclamation marks. No "simply", "just",
  "easy", "obviously", "of course".
- **Describe only what the product does.** Run it, or read it in the code.

Break a list of things into a **list** and a comparison into a **table**. Use
*italics* when you introduce a term and **bold** for UI labels. Do not
translate the UI's own words into other words; explain what a label can't
show: a cause, a timing, a consequence, what to do.

**Asides hold the traps** (Starlight's four kinds; a title in brackets when
the point fits into a phrase). Two or three on a page is usually correct:

| Type | Use for |
| --- | --- |
| `:::danger` | Loss of data, loss of access, or a security hole. |
| `:::caution` | The common mistake. The thing that fails without a message. |
| `:::tip` | The shortcut, the recommended choice. |
| `:::note` | A limit or an exception, stated one time. |

## Terminology

| Term | Meaning |
| --- | --- |
| fleet | All the Elpan servers the reader is responsible for. Not a feature: no screen or command is named so, and the servers do not know of each other. |
| server | One Elpan server. One installation is one server. |
| fleet manager | The reader. In a page, "you". |
| server operator | Whoever administers one server; often the same person. |
| hosting provider, default provider | As in the server operator docs. The *default provider* of a server is the one its operator's own customers belong to. |
| customer | Whoever hosts with the reader, through a server's default provider. "Account holder" where the page is about the account itself. |
| the proxy | elpan-llm-proxy: LiteLLM, Caddy and Postgres on a machine of its own. |
| observability server | elpan-observability on a machine of its own. Never "the monitoring". |
| purpose | What the AI on a server asks a model for, such as `elpan/assistant`. |
| credential | A server's own password at the observability server. "Key" is the proxy's word. |

UI labels and command names are word for word, checked in elpan-panel
(`packages/app-admin/`, `packages/app-provider-ui/`) and `elpanctl list`.

## Commands

- Put a command in a code block, ready to paste. Say on which machine it
  runs: the proxy, the observability server, one server, or your own computer.
- A secret never goes on a command line in an example when the command can
  read it from standard input.
- A loop over the servers assumes their names are in the reader's
  `~/.ssh/config`; say so once on the page.

## Titles and casing

Page titles, headings, and `_category_.json` labels use **sentence case**. A
title that is a screen's label, word for word, takes the label's Title Case. A
title that describes a task is imperative ("Connect the servers"); one that
names a thing is a noun phrase ("Alerts").

## Structure

- One page for each task or concept, under about 1,200 words.
- A page is `src/content/docs/<section>/<page>.md`. Its front matter holds
  `title` (shown as the page's heading: the body has no `#` heading of its
  own), `description`, and `sidebar: {order: N}`.
- A section is a directory with a `_category_.json` (`label`, and `position`
  among its siblings) and an `index.mdx`: what the section is about and a card
  for each page in it (`<CategoryIndex />`).
- **Default hostnames.** `admin.`, `provider.`, `control.` and
  `accounts.<server hostname>` are defaults, not fixed names. Say "by
  default" where a page gives one as the address of something.
- **Links.** Link another page of these docs by its file, relative to the
  page; the build turns it into the page's URL and fails on a missing page or
  heading. Link the other documentation sets with `docset:` and the path of
  the page there, never a URL (`[Telemetry](docset:admin/operations/telemetry)`):
  a white-labeled copy points them at its own sites (README.md,
  "White-labeling").
- Never depend on position ("as shown above", "the image below"), so pages
  translate cleanly.
