---
title: Add a secondary
description: "Making a machine answer DNS for the cluster: where to put the secondaries, joining with a token, naming the addresses, what happens to port 53 on a machine of its own and on an Elpan server, and checking that it answers."
sidebar:
  order: 2
---

A secondary answers DNS for every zone of the cluster. Have two at least, at
different providers or in different places: what takes one down should leave
the other up.

One of them can be the Elpan server whose zones you'll move, and that is
usually best for it: `dns1` then keeps its address, and only `dns2` changes.
A machine that is nothing but a secondary needs Enterprise Linux 10 and a
public address.

## Join

On a machine without Elpan, add the package repository first. An Elpan server
has the package in its own.

```
dnf config-manager --add-repo https://repo.elpan.io/dns-cluster/elpan-dns-cluster.repo
```

Then, on either:

```
dnf install elpan-dns-cluster-secondary
```

If dnf asks whether to trust a key, compare it with [the two
fingerprints](install-the-primary.md#on-a-machine-of-its-own).

Nothing runs yet. On the primary's web page, open **Secondaries**, give the
new one a name under **Add a secondary**, and run the command it shows, as
root, on the machine:

```
elpan-dnsc join https://dns0.example.net/elpan-dns-cluster/ edcj_…
```

The token works once, within 24 hours. The command copies the zones and
returns when they are served. If the copy fails, the machine has joined all
the same and goes on trying; don't make a new token.

### Which addresses

The addresses it joins with become those of the name server that is put
there. With one public IPv4 and one IPv6 address there is nothing to choose.
With more, `join` lists them and asks whether to answer on all; say no if some
are for something else, and name the right ones:

```
elpan-dnsc join <url> <token> --address 203.0.113.53 --address 2001:db8:2::53
```

A script has nobody to ask, so there `join` stops with the list unless it has
`--address` or `--all-addresses`. Always give `--address` when the public
address isn't on the machine but mapped to it (NAT).

On an Elpan server, name the addresses of its [shared IP address
group](docset:admin/dns-and-addresses/shared-ip-address-groups), the ones `dns1` has now. [Behind a 1:1
NAT](docset:admin/dns-and-addresses/shared-ip-address-groups#behind-a-11-nat) that is the public
address, not the machine's own.

Every address has to answer on port 53. One that never does makes the whole
secondary count as `stale`, and no server can move its zones to it. You can
[change them later](maintain-the-cluster.md#change-a-secondarys-addresses).

## Port 53

### On a machine of its own

From the join on, port 53 of the machine's public addresses is the
secondary's. TCP and UDP 53 must be open, at the provider too. With firewalld:

```
firewall-cmd --permanent --add-service=dns && firewall-cmd --reload
```

Another DNS server on the machine keeps running, but isn't asked from
outside any more.

If you have a firewall of your own that drops forwarded traffic, let through
what was redirected to the secondary (`ct status dnat`, to 10.91.7.3 and
fd91:7::3).

### On an Elpan server

The server answers DNS already, for its own zones, so the join leaves port 53
alone. The secondary is ready behind it, and shows as `joining` on the
primary's web page. [Moving the server's
zones](move-a-servers-zones.md) switches port 53 to the secondary at the
right moment, and moving them back returns it. The server's firewall needs
nothing from you.

:::danger[Don't switch port 53 by hand on a server that keeps its own zones]
`elpan-dnsc port53 on` does it at once, and the secondary knows only the
cluster's zones: the server's own domains stop resolving. An Elpan server
that stays out of the cluster can't be one of its secondaries.
:::

## Check it

On the secondary:

```
elpan-dnsc status
```

**State** should be `serving`. From any other machine, ask it for the
cluster's test record, which the primary renews every minute:

```
dig @203.0.113.53 canary.elpan-dns-cluster.internal TXT
```

The primary asks the same every 30 seconds, and the secondary is `serving`
on its web page once every address has answered. When that doesn't come, the
secondary's own page there has the reason for each address. Port 53 closed at
the provider is the usual one.

### Not checked from here

An address marked **not checked from here** is one the primary has no route
to, usually an IPv6 address when the primary has only IPv4. It says nothing
about the secondary, and doesn't count against it. But nobody watches that
address, so you won't be told when it stops answering. Ask it yourself with
`dig`, from a machine that has IPv6, after the join and after changes to the
network or a firewall.

A secondary with no other address is `unchecked`. A server can still move its
zones to it, since the move asks the secondary itself. To have it watched,
give the primary's machine IPv6.

With two secondaries, [move a server's zones](move-a-servers-zones.md).
