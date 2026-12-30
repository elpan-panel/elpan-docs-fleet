---
title: Maintain the cluster
description: "The upkeep of a DNS cluster: the primary's daily backup and getting it off the machine, restoring the primary, the order of updates, changing a secondary's addresses, stopping one, and removing a secondary or a server with its zones."
sidebar:
  order: 5
---

A cluster needs three things from you: a copy of the primary's backup on
another machine, updates in the right order, and [something that watches
it](monitor-the-cluster.md).

## Back up the primary

The primary writes a backup every day to `/var/lib/elpan/dns-cluster/backup`
and keeps the newest seven. Each is a directory that has all that a new
primary needs: the zones with their DNSSEC keys, the access of servers,
secondaries and administrators, and the settings.

:::danger[Copy it to another machine]
The backup is on the disk it protects. On a machine without Elpan, copy the
directory elsewhere every day, encrypted: whoever has it can sign for all
your domains and change them.
:::

On an Elpan server with a backup location, that is done: the **System files**
asset of [the server's backups](docset:admin/backups/what-is-backed-up) has a
fresh copy each day. If the copy fails, so does that backup.

For a backup program of your own, this writes a fresh one into a new or empty
directory:

```
/usr/libexec/elpan-dns-cluster/primary-backup copy <directory>
```

## Restore the primary

On a new machine, [install the primary](install-the-primary.md) first, but
make no administrator and change no setting: they come from the backup. The
primary's name must lead to the new machine, so change its address records
too. Then, on either:

```
/usr/libexec/elpan-dns-cluster/primary-backup restore <directory>
```

After an Elpan server was rebuilt with `elpan-restore`, the directory is
`/var/lib/elpan/dns-cluster/from-server-backup`: [Restore and
recover](docset:admin/backups/restore#after-the-restore) has the steps.

The database that was there is moved aside, not deleted. Each secondary
notices within minutes, copies the zones again, and answers with what it had
meanwhile.

What happened after the backup was made is missing: up to a day of changes.
On every server of the cluster, publish its zones again, which puts back what
its panel has:

```
elpanctl dns republish
```

A domain removed after the backup is back too: the cluster answers for it
again, though its panel no longer has it. The command names such zones. If the
list is right, remove them:

```
elpanctl dns republish --remove-unknown
```

:::caution[Not if the panel was restored too]
A panel that was itself restored from a backup doesn't know the domains added
since, so they would be on that list. Add them again instead.
:::

Servers and secondaries that joined after the backup have to join again. A
domain added after it gets a new DNSSEC key, so its DS record at the
registrar has to be replaced; the **Delegation** tab of the zone reports it.

## Update

`dnf upgrade` updates the cluster's packages like all others. The order
matters:

1. **The primary first.** A secondary can only follow a primary with the same
   major version of PostgreSQL, so when an update brings a new one, the
   primary has to have it before them. Wait until the primary's web page is
   back.
2. **Then the secondaries, one at a time.** Each is away for some seconds,
   and longer when it has to copy the zones again. Go on when it is `serving`
   on the primary's web page.

Between the two steps the secondaries go on answering with what they have, so
nobody notices when they are a few hours apart.

On an Elpan server the cluster's packages are updated with the rest of it.
When it is both the primary and a secondary, both restart at once, which is
one more reason for a second secondary elsewhere.

## Change a secondary's addresses

Give the machine the new addresses first and let port 53 through to them.
Then, on the secondary, name all the addresses it should have from now on, not
only the new ones:

```
elpan-dnsc addresses set 203.0.113.60 2001:db8:2::60
```

`elpan-dnsc addresses` shows what the cluster has now and what the machine has.

The servers whose `dns1` or `dns2` is there publish the new addresses within
minutes. You change them in the parent zones, and providers with nameservers of
their own change theirs. Keep the old addresses answering until they are
forgotten, up to two days for glue at a registrar.

A secondary that moves to another machine doesn't need that: [add the new
one](add-a-secondary.md), give the name to it, and remove the old one.

## Stop a secondary for a while

A service watches the secondary and starts its containers again within half a
minute, so stop that one first:

```
systemctl stop elpan-dns-cluster-secondary-watch.service
systemctl stop elpan-dns-cluster-secondary-pod.service
```

Resolvers then ask the other name server. On an Elpan server too nothing else
answers on port 53 meanwhile. To go on, start the watch, which starts the
rest:

```
systemctl start elpan-dns-cluster-secondary-watch.service
```

A reboot starts it too.

## Remove a secondary

1. On every server that has `dns1` or `dns2` there, give the name to another
   secondary, and change its addresses in the parent zone. The server's page
   under **DNS Cluster** says where each name is.

   ```
   elpanctl dns cluster nameserver dns2 <other secondary>
   ```

2. Wait until the old addresses are forgotten: as long as the TTL in the
   parent zone, up to two days for glue at a registrar.
3. On the secondary:

   ```
   elpan-dnsc leave
   dnf remove elpan-dns-cluster-secondary
   ```

If the machine is gone, remove it under **Secondaries** on the primary's web
page instead. On one that still runs, that makes it answer REFUSED within a
minute.

Removing the package without `leave` keeps the machine in the cluster, and
its copy on the disk: installed again, it goes on where it was.

:::caution[On an Elpan server]
Port 53 goes back to the server's own PowerDNS. While the cluster has the
server's zones, that one has them as they were when they moved, so don't skip
the first two steps for `dns1` here either.
:::

## Remove a server

A server that still runs [moves its zones
back](move-a-servers-zones.md#the-way-back) first. Check that it answers for
its domains itself: on that server, `mode` in `elpanctl dns cluster status` has
to be `local` or `joined`. Then, or when it is gone for good, open it under **Members** on the primary's web page and choose **Remove
this member**.

:::danger[If `mode` is `cluster`, its zones may be live]
A server may have moved its zones back and later into the cluster again. If it
never left in between, or joined again with a token for a new key, it is still
the same member, and its zones here are the live ones. Removing it cuts it off,
so none of its changes get out, and **Delete all zones** then takes its domains
off the internet, and their DNSSEC keys made in the cluster are gone. Compare
`memberId` in the same status with **Id** on the member's page: when they are
the same, don't remove it. When they differ, the server has joined again as a
new member, and this old one can go.
:::

Its zones stay, and are answered as they were, but nobody can change them.
**Needs attention** lists the server until you have decided about them, on its
page:

- **Its domains are now on another server of the cluster**: **Move all
  zones** gives them to that one, with their DNSSEC keys. For a few of them,
  use **Reassign** under **Zones**.
- **It was removed by mistake, or installed again and joined as new**: to the
  cluster it is a new member, refused its own old zones. If its hostname is the
  same, the new member's page offers **Give them back**. If not, use **Move all
  zones** on the old one's.
- **Its domains are gone, or are answered elsewhere**: **Delete all zones**.

:::danger[Deleting the zones can't be undone]
A domain whose registrar still leads to the cluster stops resolving within
seconds, and its DNSSEC keys are gone. After a server moved its zones back,
wait until the old addresses of its `dns1` and `dns2` are forgotten.
:::

If a server that is still a member only lost its key, or was installed again,
don't remove it: **Make a token for a new key** lets it join as the same
member, with its zones.
