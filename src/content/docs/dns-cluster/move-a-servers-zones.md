---
title: Move a server's zones
description: "Joining a DNS cluster and moving an Elpan server's zones into it without an interruption: what to do before, what the move does and why it may stop, changing dns1 and dns2 in the parent zone, zones the cluster refuses because another server has them, and the way back."
sidebar:
  order: 3
---

A server joins the cluster first, which changes nothing, and moves its zones
when you say so. Domains resolve throughout, and nobody but you has to do
anything.

The example is `srv1.kerinci-data.test`, which answers at `198.51.100.21`
and `2001:db8:1::21`. It is a secondary itself, named Singapore, and the
other one, Frankfurt, is at `203.0.113.53` and `2001:db8:2::53`.

## Before

1. **Have two secondaries**, one of them [on this
   server](add-a-secondary.md#on-an-elpan-server) if you can. Without one
   here, this server goes on answering at the old addresses with zones that
   no longer change, until the world has the new ones.
2. **Lower the TTL** of the `dns1` and `dns2` address records in the parent
   zone, to 300 for example, and wait as long as the old TTL was. At a
   registrar, where these are glue, you usually can't; the change then takes
   up to two days to reach everybody.
3. **Join.** On the primary's web page, open **Members**, give the server a
   name under **Add a member**, and run the command it shows, on the server:

   ```
   elpanctl dns cluster join https://dns0.example.net/elpan-dns-cluster/ edcm_…
   ```

   The command is good once. If it ends without an answer and **Members**
   lists the server all the same, remove it there and join with a new one.

4. **Look at the name servers.** `elpanctl dns cluster status`, or **DNS
   Cluster** in the admin app's **DNS** menu, shows which secondary `dns1`
   and `dns2` will be at. The join puts `dns1` at this server's own, if there
   is one, and `dns2` at another. To change one:

   ```
   elpanctl dns cluster nameserver dns2 Frankfurt
   ```

## Move them

```
elpanctl dns cluster migrate
```

It copies every zone with its DNSSEC keys, checks each at the secondaries the
two names will be at, and only when all of them are right makes the cluster
the place this server's changes go to. Account holders can go on working:
what they change meanwhile is moved too. For the last moments their changes
wait, and are published right after.

Until that switch, nothing outside has changed. If the move stops, for
whatever reason, the server answers as before; run the command again and it
goes on where it was. Two reasons need you: a secondary that doesn't answer,
and [zones the cluster refuses](#zones-the-cluster-refuses).

After the switch, a secondary on this server answers on its port 53, and the
panel gives `dns1` and `dns2` their new addresses in the server's own zone.
It ends by naming those addresses.

## Change `dns1` and `dns2` in the parent zone

The zone above the server's hostname has the addresses of `dns1` and `dns2`
too, and the panel can't change them there. Do it right after the move:

```
; in the zone of kerinci-data.test, wherever it is hosted
dns1.srv1.kerinci-data.test.  A     198.51.100.21
dns1.srv1.kerinci-data.test.  AAAA  2001:db8:1::21
dns2.srv1.kerinci-data.test.  A     203.0.113.53
dns2.srv1.kerinci-data.test.  AAAA  2001:db8:2::53
```

Here `dns1` is as it was, since this server has a secondary of its own, and
`dns2` has moved. The NS records stay as they are, and so does everything at
the registrars of your account holders' domains. If the parent zone is hosted
on this server, change the records there like any others.

[Private nameservers](docset:admin/providers/white-label#private-nameservers) of
hosting providers move too: each gets the addresses of one of the two
secondaries, never of both. Where such a name is glue at the provider's
registrar, or in a zone hosted elsewhere, only the provider can change it.
Their **Nameservers** page has the new addresses, but nothing is mailed to
them, so tell them. The task's log and `elpanctl dns cluster status` name
the ones that are still wrong.

Then check, from another machine:

```
dig +norecurse @203.0.113.53 srv1.kerinci-data.test SOA
dig +trace dns2.srv1.kerinci-data.test
```

The first is answered by the secondary. The second ends with its address.

:::note[Leave `elpan-dns` installed]
The server's own PowerDNS keeps running with the zones as they were when they
moved. Nobody asks it any more once the parent has the new addresses. You can
remove it then, but [going back](#the-way-back) and [recovering without the
primary](when-something-fails.md#recover-without-the-primary) need it installed
again first.
:::

## A server without `elpan-dns`

A server that has [no DNS of its own](docset:admin/dns-and-addresses/server-without-dns) joins and
migrates with the same two commands. There is nothing to copy, so the migration
only makes the cluster the place for its zones.

Its domains are at other backends, and stay there. From then on a new one
starts on Built-in, and owners can move theirs to it. Move the zone of the
server hostname, wait until it is in the cluster, then delegate the hostname to
`dns1` and `dns2`, with the secondaries' addresses as glue ([as
above](#change-dns1-and-dns2-in-the-parent-zone), and the two NS records):

```
elpanctl dns server-zone backend builtin
```

If `elpan-dns` was removed while zones were on Built-in, the migration is
refused, since their DNSSEC keys are still in what it left on the disk. Install
it again, migrate, and remove it afterwards.

## Zones the cluster refuses

The move stops before its switch and names each zone, with the reason in the
task's log and result:

- **`owned`**: another server of the cluster has this zone. The two servers
  both have the domain, and one of them is wrong. If the domain moved here,
  the other server [releases the
  zone](#move-a-domain-to-another-server-of-the-cluster). If that server is
  gone, or has the domain by mistake, open **Zones** on the primary's web
  page and **Reassign** the zone to this server; only then remove the domain
  on the other one. If the domain isn't this server's,
  [remove it](docset:admin/accounts/remove-a-domain) here.
- **`overlap`**: a zone above or below it is another server's, such as
  `shop.example.com` here and `example.com` there. The more specific zone
  takes its names away from the other, which may be what you want or a
  mistake, so the cluster doesn't decide. When both are right, open **Allowed
  overlaps** on the primary's web page and allow this server the zone.

Then run `elpanctl dns cluster migrate` again.

The same can happen to a domain added later. The account holder sees that the
DNS server refused it, but only you can do something about it:
[DNS Publication Failures](docset:admin/dns-and-addresses/dns-publication-failures) has the zone, and
after you allowed, released or reassigned it, `elpanctl dns republish <zone>`
publishes it.

## Move a domain to another server of the cluster

When both servers of a [domain move](docset:admin/accounts/domain-moves) are in
the same cluster, the zone changes hands there: the old server *releases* it,
and the new one takes it as it is. The secondaries never stop answering, the
DS record stays right, and a domain signed with DNSSEC can move as it is.
`elpan-migrate` does all of this.

To a server outside the cluster, a signed domain can't move, since its keys
stay behind. The move is refused before anything changes, until the holder has
removed the DS record and then turned DNSSEC off.

The name servers at the registrar are still the old server's `dns1` and
`dns2`. The holder changes them to the new server's as after any move.

### A zone that wasn't released

If the new server's first publication is refused as `owned`, the zone wasn't
released during the move. **DNS Publication Failures** there has the two
commands, filled in. First on the old server, with the new server's id, which
is `memberId` in the new server's `elpanctl dns cluster status`:

```
elpanctl dns cluster release example.com <member id>
```

Then on the new server, within seven days:

```
elpanctl dns republish example.com
```

The old server refuses the release until the domain was handed over in the
move.

:::danger[Don't remove the old copy before the release]
Until then the zone is the old server's, and removing the domain there deletes
it from the cluster, keys included: the domain stops resolving. Once it is
released, removing the old copy leaves the zone alone. The cluster refuses to
delete it for as long as the release lasts, and after the new server has taken
it, it isn't the old server's to delete.
:::

## The way back

```
elpanctl dns cluster migrate --back
```

This needs `elpan-dns` on the server; if you removed it, install it first. The
command brings every zone back with its keys, as carefully as it took them there,
and from then on the server answers for them itself. Then put the old
addresses of `dns1` and `dns2` back in the parent zone, and tell providers
with nameservers of their own.

The secondaries keep the zones as they were at that moment, so resolvers with
the old addresses still get an answer. Leave the cluster running for the two
days that can take. After that the old zones have to go: the secondaries answer
with them for as long as they are there, so whoever is still sent to them gets
old records, and nothing fails to tell you.
[Leave the cluster](#leave-the-cluster) and have them deleted.

:::caution[With a secondary on this server]
Moving back gives port 53 to the server's own PowerDNS, which doesn't know
the zones of other servers. If any of them has its `dns1` or `dns2` at this
secondary, give that name another one first, and change it in their parent
zones. While there are other servers in the cluster, whether they use this
secondary or not, moving back is refused until you confirm it:

```
elpanctl dns cluster migrate --back --stop-secondary
```
:::

The primary has to answer for this. When it is lost for good, [recover
without it](when-something-fails.md#recover-without-the-primary).

### Leave the cluster

A server that has its zones back can forget the cluster:

```
elpanctl dns cluster leave
```

This doesn't delete the zones in the cluster. The secondaries go on answering
with them, and another member that takes over one of the domains is refused as
`owned`. Only the cluster's administrator can end that: once the old addresses
of `dns1` and `dns2` are forgotten, [remove the
server](maintain-the-cluster.md#remove-a-server) on the primary's web page, and
choose **Delete all zones** on its page there. Before that, look at `mode` in
`elpanctl dns cluster status` on this server once more: if it is `cluster`, the
zones have moved in again, and [you may be deleting the live
ones](maintain-the-cluster.md#remove-a-server).

If the server joins again later, it does so as a new member. Only when that is
a matter of days, leave it under **Members** instead, and when it is back choose
**Make a token for a new key** on its page.
