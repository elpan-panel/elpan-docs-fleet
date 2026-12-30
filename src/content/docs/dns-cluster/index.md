---
title: DNS cluster
description: "Serving your servers' DNS from more than one machine: what fails with one, what the primary and the secondaries do, what stays the same for account holders, the smallest cluster that helps, registries such as DENIC (.de) that refuse two name servers at one address, and what every machine of the cluster holds."
sidebar:
  order: 0
---

A *DNS cluster* answers for the domains of one or more Elpan servers from
other machines, so they go on resolving while their own server is down.

Without one, a server answers for its domains itself, and `dns1` and `dns2`
are two names for that one machine. When it is down, its sites and its mail
are down anyway, but so is everything of those domains that is somewhere
else: mail at another provider, a shop at a hosted service, a site on another
server. And a registry that insists on two addresses refuses the domain.

## The parts

```mermaid
flowchart LR
    A["Elpan server"] -->|changes| P["Primary<br/>holds the zones,<br/>answers no DNS"]
    B["Elpan server"] -->|changes| P
    P -->|copy| S1["Secondary<br/>port 53"]
    P -->|copy| S2["Secondary<br/>port 53"]
    R["The internet"] -->|dns1| S1
    R -->|dns2| S2
```

- **Primary**: holds the zones of every server in the cluster, and has a web
  page for its administrators. It answers no DNS itself, so nobody notices
  when it is away for a while.
- **Secondaries**: answer on port 53, from a full copy that follows the
  primary within seconds. They need the primary only for changes.
- **Members**: the Elpan servers that keep their zones in the cluster. Each
  sees and changes its own zones only.

The primary and a secondary can each be on an Elpan server or on a machine
with nothing else of Elpan, and one machine can have both roles.

## When it is worth it

- **You have domains that must resolve while their server is down**, because
  their mail or a part of them is elsewhere.
- **You run several servers.** One primary and two secondaries do for all of
  them.
- **A registry refuses your name servers** because they share an address.

The smallest cluster that helps is your server and one small machine at
another provider: the primary and a secondary on the server, another
secondary on the machine. While the server is down, the machine answers alone,
[for as long as it takes](when-something-fails.md#the-primary-is-down). When all
that your domains have is on that one server, a cluster gains them little:
they resolve, to a server that is down.

In our lab, a secondary's containers used 86 MB of memory and a primary's
115 MB, with 100 zones and 10,000 records. That is one measurement of the
containers alone, without the operating system, and not a requirement.

## What stays the same

Nothing changes for account holders. Their zones' backend still reads
**Built-in**, their domains keep the name servers `dns1.<server hostname>`
and `dns2.<server hostname>`, and the DS records at the registrars stay
right, since the zones move with their DNSSEC keys. What moves is the
addresses behind those two names, which you change once for each server, in
the zone above its hostname.

A zone an account holder moved to
[another backend](docset:admin/dns-and-addresses/dns-backends) stays there. Only the server's own copy
of it, [the mirror](docset:admin/dns-and-addresses/dns-backends#the-mirror), goes to the cluster.

A [server without its own DNS](docset:admin/dns-and-addresses/server-without-dns) can join too, and
then has the Built-in backend.

:::caution[Every machine of the cluster holds the private keys]
The primary and each secondary have the private DNSSEC keys of every zone.
Whoever has root on one of them can sign answers for all your domains. Use
only machines you control.
:::

## .de, and other registries that want two addresses

DENIC, the registry of `.de`, refuses a domain whose two name servers share
an IPv4 address. With `dns1` and `dns2` at secondaries on two machines they
don't, and that check passes. Other registries may have a rule of their
own; the registrar can tell you.

The check is of the addresses, so it is done for every domain of the server
at once when you [change them in the parent
zone](move-a-servers-zones.md#change-dns1-and-dns2-in-the-parent-zone).

## Set one up

1. [Install the primary](install-the-primary.md).
2. [Add two secondaries](add-a-secondary.md).
3. [Move a server's zones](move-a-servers-zones.md), one server after the
   other.

Then read [When something fails](when-something-fails.md) before something
does, and set up a copy of the [primary's
backup](maintain-the-cluster.md#back-up-the-primary) somewhere else, and
[something that watches the cluster](monitor-the-cluster.md).
