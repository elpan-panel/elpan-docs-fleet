---
title: When something fails
description: "What a DNS cluster does by itself and what it needs from you when a secondary is down or behind, when the primary is down, and when the primary is lost; and why old secondaries have to be taken down after a recovery."
sidebar:
  order: 4
---

The primary's web page opens on **Needs attention**, which names what is
wrong. Each server's **DNS Cluster** page, and `elpanctl dns cluster status`,
say the same from that server's side.

## A secondary is down

Resolvers ask the other name server, and the domains go on resolving, a
little slower for some. When the machine is back, it catches up by itself.
After a long absence, more than 2 GB of changes, it copies all zones again
instead, and answers with the old ones until the copy is there.

If it won't come back soon, don't stay with one name server: [add another
secondary](add-a-secondary.md), give the name to it on every server that had
it at the lost one, and change the parent zones. A machine that is gone for
good can't leave by itself; [remove it](maintain-the-cluster.md#remove-a-secondary)
on the primary's web page.

## A secondary is behind

It is up and answers, with zones that are out of date. Ask the secondary
itself:

```
elpan-dnsc status
journalctl -u elpan-dns-cluster-secondary-watch.service
```

| It says | Likely cause |
| --- | --- |
| **State** `serving`, and the primary still calls it `stale`, or a server **Not answering at one of its addresses** | Port 53 doesn't reach it from outside: a firewall at the provider, or one of its addresses. |
| **Replication** `not connected` | [The primary is down](#the-primary-is-down), UDP 51830 of the primary is closed, or the primary's name leads somewhere else. |
| **State** `rebuilding` | It is copying the zones again. Wait; if it fails, it tries again within half an hour, and **Problem** says why. |
| **State** `removed` | Somebody removed it on the primary's web page. To bring it back, `elpan-dnsc leave` and join again. |
| **State** `down` | A container isn't running. It is started again by itself; if it stays down, `journalctl -u 'elpan-dns-cluster-secondary-*'` has the reason. |

## The primary is down

Domains go on resolving. What stops is change: new domains, record changes
and wildcard certificates, which need a record of their own, wait. The
panel keeps the changes and publishes them within minutes of the primary
being back. Meanwhile account holders see **Publication is delayed**, and
[DNS Publication Failures](docset:admin/dns-and-addresses/dns-publication-failures) fills with
**Backend unavailable**, on every server of the cluster.

:::caution[Working domains hide it]
The secondaries go on answering with the last records they have, for however
long. Nothing fails, but no change gets out either, and the records become
older every day. Bring the primary back, [restore it](#the-primary-is-lost) or
[recover without it](#recover-without-the-primary).
:::

## The primary is lost

If you have its [backup](maintain-the-cluster.md#back-up-the-primary),
restore it, on a new machine if need be:
[Restore the primary](maintain-the-cluster.md#restore-the-primary). It is the
better way whenever it is possible: the zones keep their DNSSEC keys, and no
server or secondary has to join again.

Without a backup, the zones are not lost: each server has all of its records
in its panel, and can make its own zones again from them.

## Recover without the primary

Each server of the cluster does this for itself, back to its own PowerDNS. It
needs `elpan-dns` installed and running, and never asks the primary. Look at
what it would do first, which changes nothing:

```
elpanctl dns cluster recovery preview
```

What matters is `dsChanges`. The DNSSEC keys on the server are those of the
day its zones moved into the cluster. A domain signed since then, or whose
key changed since, gets a new key, and the DS record at its registrar no
longer fits: resolvers that check DNSSEC then fail the domain until its owner
has replaced it.

1. **Have the owners of those domains remove the DS record** at their
   registrar, and wait until its TTL is over, often a day. The domains
   resolve all the while, unsigned. The secondaries go on answering, so
   there is time for this, but no record can change until you recover.
2. **Recover:**

   ```
   elpanctl dns cluster recovery run
   ```

   It asks first, then makes every zone again, removes the zones the panel
   doesn't have, takes `dns1`, `dns2` and port 53 back, and forgets the
   cluster.
3. **Change `dns1` and `dns2` in the parent zone** to the addresses the task
   ends with, [as after the move](move-a-servers-zones.md#change-dns1-and-dns2-in-the-parent-zone),
   and tell providers with nameservers of their own.
4. **Give the owners the new DS records.** The task's log and result have
   them for each domain. They add them once the old addresses of `dns1` and
   `dns2` are forgotten, up to two days for glue at a registrar: a secondary
   that still answers does so with the old key.

If a record has to change sooner, recover without waiting. The domains in
`dsChanges` then fail for resolvers that check DNSSEC until the DS record is
replaced; all the others go on.

:::caution[With a secondary on this server]
The recovery stops it. Servers whose `dns1` or `dns2` is there lose that name
server, so recover them right after.
:::

If it is interrupted, run it again and it finishes. Until then `dns1` and
`dns2` stay at the secondaries. A zone that failed is on [DNS Publication
Failures](docset:admin/dns-and-addresses/dns-publication-failures) with the reason.

### Take the old secondaries down

A secondary doesn't notice that the servers have left. It answers with the old
records for as long as it runs, to every resolver that is still sent there. The
recovery ends with a warning that names the secondaries and their addresses, as
the primary last told them. A `dns1` or `dns2` that was forgotten in a parent zone, or
the glue of a provider's nameserver, then gives visitors old addresses instead
of failing.

**If other servers were in the cluster**, leave the secondaries running until
each of them has recovered too: until then their domains need them. The warning
says how many there were. When several people run the servers, the cluster's
administrator is the one to take the secondaries down, after the last.

1. When every server is out, ask a name server of the zone above for each
   server's `dns1` and `dns2`, and for the providers' nameservers:

   ```
   dig +norecurse @<name server of the zone above> dns2.srv1.kerinci-data.test
   ```

   The address, in the answer or under `ADDITIONAL SECTION`, must be the
   server's own.

2. Wait until the old addresses are forgotten: as long as the TTL in the parent
   zone, up to two days for glue at a registrar.
3. On each secondary, those on Elpan servers too:

   ```
   elpan-dnsc leave --force
   ```

A machine you can't sign in to any more has to be shut down at its provider.
Without the primary, nothing else stops its answers.

For a new cluster, begin again with [the primary](install-the-primary.md).
