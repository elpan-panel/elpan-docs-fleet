---
title: White-label a server
description: "Replacing Elpan's brand with yours on every server: one theme file and the loops that apply it, hiding the product, hostnames, mail sender and nameservers, what has to differ from server to server, and what still shows the product's name."
sidebar:
  order: 1
---

Your own customers on a server see Elpan's name and logo until you give them
yours. Every server keeps its own copy of these settings. Your name, logo and
colours are one file that you copy to all of them; the hostnames, the mail
sender and the nameservers you set up on each.

Your customers belong to the server's [default
provider](docset:admin/providers/default-provider), named `server` unless you
renamed it, and what they see is its white label. Set it up on that provider's
page in the admin app, under **Hosting Providers**. The customers of the other
hosting providers on the server see those providers' brands, which are [set
separately](docset:admin/providers/white-label).

## Before you start

Decide the names first. A hostname leads to one server, so each server needs
its own, and customers have to know which one is theirs:

| | `srv1` | `srv2` |
| --- | --- | --- |
| **Control panel** | `panel1.kerinci-data.test` | `panel2.kerinci-data.test` |
| **Sign-in pages** | `accounts1.kerinci-data.test` | `accounts2.kerinci-data.test` |

They can't be the server's hostname or a name below it, such as
`panel.srv1.kerinci-data.test`.

The server's hostname stays visible whatever you do: it is the SSH and SFTP
host, the reverse DNS, and the name in the `Received:` headers of your
customers' mail. For a new server, choose a hostname below a domain of your
company.

## The steps

### 1. Hide the product

On the provider's **Overview** tab, in the **Permissions** section, set **Its
customers see the product** to **Hidden**, or run this on the server:

```bash
elpanctl provider edit server --customers-see-product=off
```

From then on they see a plain panel named "Control Panel", without the
product's name, version or license. To do it on all servers at once, from one
machine, make a
[profile](docset:admin/getting-started/elpanctl#from-another-machine) for each,
with an `all:readwrite` key:

```bash
for profile in profiles/*.json; do
  elpanctl --profile="$profile" provider edit server --customers-see-product=off
done
```

### 2. Add the hostnames

This has no command. On the **Hostnames** tab, add a **Control panel** and a
**Sign-in pages** hostname, and the database tools' if you want them. The
tab gives the DNS records for each, and the server orders the certificates.
[How a name is checked](docset:admin/providers/white-label#hostnames) is in the
server operator docs.

:::caution[Customers move with the hostname]
Once the **Control panel** hostname is in use, your customers can sign in only
there. Their bookmarks of the old address stop working, and so do the passkeys
they made at it. On a server that already has customers, tell them first.
:::

### 3. Set the brand

A *theme* is your name, logo and wordmark with the colours, corners and fonts.
Make it once, on the **Brand** tab of one server's default provider, where a
preview shows the colours before you save. It needs a name: without one the
images don't show. Then export it, on that server or with its profile:

```bash
elpanctl --profile=profiles/srv1.json provider theme show server --format=json > theme.json
```

The images are inside the file, so it is all you have to keep. It goes to two
places on every server, since the server and its default provider each have a
theme. The provider's is set through the API, the server's is a file that you
copy there as root:

```bash
for profile in profiles/*.json; do
  elpanctl --profile="$profile" provider theme set server theme.json
done
for host in srv1.kerinci-data.test srv2.kerinci-data.test; do
  scp theme.json root@"$host":/etc/elpan/theme/server.json
done
```

- **The server's** is on the admin app, the provider panel, the splash page and
  the sign-in page of the server's own account panel.
- **The provider's** is what your customers see. With the product hidden, the
  server's name and logo don't reach them, only its colours, corners and fonts.

When the brand changes, change the file and run the loops again. They replace
what somebody changed by hand on one server.

A new server can have the server's theme from its first page: publish the file
on your website and give its URL to the installer, `--theme=<URL>`
([The server's theme](docset:admin/operations/appearance#put-it-on-a-server)).
That is enough for a server you hand over to somebody else to run: your brand
is on its admin app, and its operator sets their own on the default provider.
Until they do, their customers see yours.

:::caution[Other providers' customers get your colours]
A hosting provider on the server that has set no colours of its own shows
yours to its customers. Once they are signed in it doesn't show them your name
and logo, unless **Its customers see the product** is on for it.
[What falls back](docset:admin/operations/appearance#when-a-provider-has-its-own)
is in the server operator docs.
:::

A theme can name a font that one server doesn't have. That server then uses
the standard font, so install the same [font
packages](docset:admin/providers/white-label#the-theme-editor) on all of them.

The rest of the brand is on the default provider's **Brand** tab on each server:
the **Footer** of its sign-in pages, the support contact and the **Help link**,
which is where your [copy of the docs](./publish-the-docs.md) goes.

### 4. Send the panel's mail from your address

On the **Mail Sender** tab, set an address such as
`support@kerinci-data.test`. You can use the same one on every server. Its
domain then has to name each of them:

- one `include:` for each server, all in its one SPF record. The server looks
  for its own name in that record, so an `include:` of a list you keep
  elsewhere doesn't pass;
- two DKIM CNAME records for each server. Their names differ from server to
  server, so they don't collide.

```
kerinci-data.test.  TXT  "v=spf1 include:srv1.kerinci-data.test include:srv2.kerinci-data.test ~all"
```

:::caution[Ten lookups in one SPF record]
SPF allows ten DNS lookups for a record, and each `include:` is at least one.
Past ten, receivers treat the whole record as an error, for all of the
domain's mail. Before you get there, give some servers a sender on a domain of
its own, such as `support@notices.kerinci-data.test`.
:::

### 5. Use your own nameservers

This step is optional. On the **Nameservers** tab, add two to four names such
as `ns1.kerinci-data.test`. A nameserver has to point at the machine that
answers for the server's domains. Without a [DNS
cluster](../dns-cluster/index.md) that is the server
itself, so each server needs names of its own, such as `ns1` and `ns2` for the
first and `ns3` and `ns4` for the second.

## Check it

Sign in as a customer would, at the new hostname, and look at the sign-in
page, the panel, its **About** page and the **Help** entry in its menu. Then
open the server's own hostname and the admin app. Do the same on each server.

## What still shows the product

Tell your support staff about these:

- **The admin app** names Elpan on its **License** and **About** pages and in
  its notices about the license, and so does the mail a server sends to its
  operator.
- **The AI Assistant** knows which platform it works on, and can name it to a
  customer who asks.
- **Mail written in webmail** has a `User-Agent: Elpan Webmail` header.
- **DNS records that prove a domain** are named `_elpan-verify`. A customer
  who adds a domain this way sees the name.
- **[Verify a server](docset:admin/operations/license#the-public-attestation)**
  on Elpan's site tells anyone who enters the name or the address of a server
  whether it is licensed.
