---
title: White-label a server
description: "Replacing Elpan's brand with yours for a server's own customers: hiding the product, hostnames, brand, theme, mail sender and nameservers, what has to differ from server to server, and what still shows the product's name."
sidebar:
  order: 1
---

Your own customers on a server see Elpan's name and logo until you give them
yours. Every server keeps its own copy of these settings, so you go through
the steps once on each.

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
| **Sign-in and brand** | `accounts1.kerinci-data.test` | `accounts2.kerinci-data.test` |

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
product's name, version or license. This is the one step you can do on all
servers at once, with a
[profile](docset:admin/getting-started/elpanctl#from-another-machine) for each:

```bash
for profile in profiles/*.json; do
  elpanctl --profile="$profile" provider edit server --customers-see-product=off
done
```

The steps that follow have no command. Do them in the admin app.

### 2. Add the hostnames

On the **Hostnames** tab, add a **Control panel** and a **Sign-in and brand**
hostname, and the database tools' if you want them. The tab gives the DNS
records for each, and the server orders the certificates. [How a name is
checked](docset:admin/providers/white-label#hostnames) is in the server
operator docs.

:::caution[Customers move with the hostname]
Once the **Control panel** hostname is in use, your customers can sign in only
there. Their bookmarks of the old address stop working, and so do the passkeys
they made at it. On a server that already has customers, tell them first.
:::

### 3. Set the brand

On the **Brand** tab, set your name, logos, footer and theme, which need the
**Sign-in and brand** hostname in use, then your support contact and the
**Help link**. The help link is where your [copy of the
docs](./publish-the-docs.md) goes. Keep the image files and the theme's colours
together somewhere: you'll enter the same ones on the next server.

### 4. Set the server's theme

[**Appearance**](docset:admin/operations/appearance) sets the colours and
fonts of everything that has no theme of its own: the admin app, the provider
panel, and the panels of providers without a brand. It changes neither the
name nor the logo there.

### 5. Send the panel's mail from your address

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

### 6. Use your own nameservers

This step is optional. On the **Nameservers** tab, add two to four names such
as `ns1.kerinci-data.test`. A nameserver has to point at the machine that
answers for the server's domains. Without a [DNS
cluster](docset:admin/dns-and-addresses/dns-cluster/) that is the server
itself, so each server needs names of its own, such as `ns1` and `ns2` for the
first and `ns3` and `ns4` for the second.

## Check it

Sign in as a customer would, at the new hostname, and look at the sign-in
page, the panel, its **About** page and the **Help** entry in its menu. Do the
same on each server.

## What still shows the product

Tell your support staff about these:

- **The server's own hostname and bare IP addresses** open a splash page with
  Elpan's logo and the state of the license.
- **The admin app and the provider panel** carry Elpan's name. They are for
  you and your providers' staff.
- **The AI Assistant** knows which platform it works on, and can name it to a
  customer who asks.
- **Mail written in webmail** has a `User-Agent: Elpan Webmail` header.
- **DNS records that prove a domain** are named `_elpan-verify`. A customer
  who adds a domain this way sees the name.
- **[Verify a server](docset:admin/operations/license#the-public-attestation)**
  on Elpan's site tells anyone who enters the name or the address of a server
  whether it is licensed.
