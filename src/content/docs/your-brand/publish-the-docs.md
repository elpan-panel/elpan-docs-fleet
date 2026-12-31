---
title: Publish the docs under your brand
description: "Building Elpan's documentation sets as your own help site: which sets to publish, one brand directory for all of them, made from your theme file, a build script, where to host the result, linking to it from every server, the credit the licence asks for, and taking updates."
sidebar:
  order: 2
---

Your own help site, made from the documentation of Elpan: your name, logo and
colours, at your address, with the pages you want to change changed. The
documentation is licensed under [CC BY
4.0](https://creativecommons.org/licenses/by/4.0/), which allows it as long as
you give credit.

One site serves every server of the fleet. The pages don't name a server.

## Choose the sets

Each set is a repository of its own, for one kind of reader:

| Set | Repository | Publish it for |
| --- | --- | --- |
| `account` | [elpan-docs-account](https://github.com/elpan-panel/elpan-docs-account) | Your customers. Start with this one. |
| `user` | [elpan-docs-user](https://github.com/elpan-panel/elpan-docs-user) | The people with an address on your customers' domains. |
| `provider` | [elpan-docs-provider](https://github.com/elpan-panel/elpan-docs-provider) | Hosting providers on your servers, if you have any. |
| `admin` | [elpan-docs-admin](https://github.com/elpan-panel/elpan-docs-admin) | Your own staff, if you want your own notes in it. |
| `fleet` | [elpan-docs-fleet](https://github.com/elpan-panel/elpan-docs-fleet) | The same. |

The sets link to each other. You say where each one is, and a link to a set you
don't publish becomes plain text.

## Get the sources

You need git and Node.js 22.12 or newer, on your own computer or a build
machine. The screenshots are drawn while the docs are built, with a copy of
Chromium that the build script below downloads.

```bash
mkdir help && cd help
git clone https://github.com/elpan-panel/elpan-docs-account.git
git clone https://github.com/elpan-panel/elpan-docs-user.git
```

## Make the brand

The brand is one directory beside the clones, used for all the sets:

```
help/
├── brand/
│   ├── theme.json
│   └── brand.mjs
├── elpan-docs-account/
└── elpan-docs-user/
```

`brand/theme.json` is [the theme you gave your
servers](./white-label-a-server.md#3-set-the-brand), the same file. The site
takes its name, logo, favicon and accent colour from it, and the screenshots
of the control panel are drawn in its colours, corners and fonts, with your
name and logo in them. When your brand changes, replace the file and build
again.

`brand/brand.mjs` has the rest. It is JavaScript, so it can give each set its
own title:

```js
const titles = {
  account: 'Kerinci Data help',
  user: 'Kerinci Data help for mailbox users',
};
const set = process.env.DOCS_BASE.split('/').filter(Boolean).pop();

export default {
  title: titles[set],
  // Where each set you publish is. Leave out the others.
  docSets: {
    account: '/account/',
    user: '/user/',
  },
};
```

What you set there wins over the theme. For anything else about the site's
look, add a `brand/brand.css`, with
[Starlight's custom properties](https://starlight.astro.build/guides/css-and-tailwind/)
or styles of your own. It changes the site, not the screenshots.

If your theme names a font from a [font
package](docset:admin/providers/white-label#the-theme-editor), copy the font's
directory from `/usr/lib/elpan/fonts/fonts.d/elpan/` on a server to `brand/fonts/`. Without it
the build warns, and the screenshots have the standard font.

The `src/brand/brand.mjs` of each repository lists the other options, such as
separate logos for light and dark, and icon links in the header.

## Change the pages

The title of each set's main page names Elpan, and the sidebar shows it on
every page. Change it in `src/content/docs/index.md`:

```yaml
title: Kerinci Data help
```

Then look through the pages for what doesn't fit your company, and commit your
changes in each clone. The account docs name Elpan in a few other places, such
as the page about the `elpan-migrate` tool. Change as little as you can: every
page you leave alone takes our updates by itself.

## Build it

Save this as `build.sh` beside the clones:

```bash
#!/bin/bash
set -euo pipefail
cd "$(dirname "$0")"
help=$PWD

rm -rf site
mkdir site
for set in account user; do
  (
    cd "elpan-docs-$set"
    npm ci
    npx playwright install chromium
    DOCS_SITE=https://help.kerinci-data.test DOCS_BASE="/$set/" \
      DOCS_BRAND="$help/brand" npm run build
  )
  cp -R "elpan-docs-$set/build" "site/$set"
done
```

It leaves the whole site in `site/`, with a set in each directory. A broken
link between the pages of a set stops the build. Links from one set to another
are not checked.

There is no page at `/` yet. Redirect it to `/account/` in the web server, or
put an `index.html` of your own in `site/`.

## Host it

The result is static files, for any web server or static host. A website on
one of your own servers works too, but then the help is down when that server
is, which is when customers look for it. Another place is better.

```bash
rsync -a --delete site/ help@www.kerinci-data.test:public/help/
```

:::caution[The path is part of the build]
A set built for `/account/` works only at `/account/`. To serve it somewhere
else, change `DOCS_BASE` and `docSets`, and build again.
:::

## Link to it from the servers

On each server, set the **Help link** of the default provider to
`https://help.kerinci-data.test/account/`, on the **Brand** tab under
**Support** ([White-label a server](./white-label-a-server.md#3-set-the-brand)).
Your customers then have **Help** in the menu of their control panel, and the
link on its **About** page.

Neither the sign-in portal nor webmail has a link to help in its menu, so send
your customers the address of the `user` set, to pass on to the people on their
domains.

## Give the credit

The footer of every page says "Based on the Elpan documentation, licensed under
CC BY 4.0". Keep it, or give the same credit elsewhere, for example on a page
about the site. It names the product, so a customer who reads that line learns
what your servers run. The licence covers the text, not the name or logo of
Elpan.

The screenshots have a licence of their own: you may publish them as part of
the docs, but not use the saved pages they are made from for anything else.

## Take updates

The docs follow the product, so update them when you update your servers. In
each clone:

```bash
git pull --rebase
```

Your commits are put on top of ours. A page that both of us changed is a
conflict for you to settle. Then run `build.sh` and publish again.
