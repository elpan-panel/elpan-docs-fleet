---
title: Backups
description: "Backups of several servers: one storage account with a bucket and two keys for each server, one maintenance host that expires and prunes them all, the recovery kits in one vault, watching that they run, and running the storage yourself."
sidebar:
  order: 7
---

Each server backs itself up, to a location of its own, with a key of its own.
What a fleet shares is around that: the storage, one *maintenance host* that
removes expired snapshots for all the servers, and one vault for what you need
when a server is lost.

[Backups](docset:admin/backups) in the server operator docs has how it works
on one server. This page is about doing it for all of them.

## What to share

| | For the fleet | For each server |
| --- | --- | --- |
| Storage account or cluster | One | |
| Bucket | | One |
| Server's key, which can't delete | | One |
| Maintenance key, which can | | One |
| Encryption password and recovery kit | | One |
| Maintenance host | One | An env file and two jobs on it |

**A bucket for each server** keeps a stolen key to one server's backups. With
one bucket for all, every server's key could read and overwrite the others'.

That also keeps deduplication within one server: what accounts on two servers
have in common is stored twice.

**The maintenance host is the machine to guard.** It holds the keys that can
delete the backups of every server. Don't make it an Elpan server, and let
none of the servers sign in to it. It needs Docker or Podman, and little else.

## Choose the storage

For a fleet, take storage that can make a key that can't delete and that keeps
old versions: the servers' [ransomware
resistance](docset:admin/backups/ransomware-resistance) depends on both. [Compatible storage](docset:admin/backups/compatible-storage)
lists the services and the software that do. With several servers, storage of
your own can be cheaper than a service:

| Choose | When |
| --- | --- |
| A service such as Wasabi or AWS S3 | You want the backups away from your own network and nobody to look after the storage |
| Ceph | You run it already, or need storage over several machines |
| SeaweedFS or RustFS | One or a few machines with large disks |

:::caution[Storage of your own has to be somewhere else]
A storage cluster in the servers' own rack is lost in the same fire. Keep it
in another location, or keep a second copy in one.
:::

Your own storage also needs an address with a certificate the servers trust,
reachable from every server and from the maintenance host.

## Add a server

On the maintenance host, run the wizard once for each server, each in a
directory of its own:

```bash
mkdir -p /root/elpan-backup/srv1
docker run --rm -it --user 0:0 -v /root/elpan-backup/srv1:/out:Z \
  ghcr.io/elpan-panel/elpan-backup-maint:1 setup
```

It asks for an administrator key of the storage, makes the server's bucket and
keys, and says what to run on the server ([Quick
start](docset:admin/backups/quick-start)). Give each server the short name it
has elsewhere in your fleet, such as `srv1`: the bucket and the keys are named
after it.

To do this from a script instead, use the [AWS CLI
commands](docset:admin/backups/bucket-with-aws-cli) with another `SERVER` and
`BUCKET` each time. They work on AWS, Wasabi, Ceph and SeaweedFS, not on
RustFS, MinIO or Garage.

## One job for all the servers

With an env file for each server at
`/root/elpan-backup/<server>/elpan-backup-maint.env`, one script does the
maintenance of all of them. Save it as `/usr/local/sbin/elpan-backup-maint`,
mode `0755`:

```bash
#!/bin/bash
# elpan-backup-maint <expire|prune|status>, for every server
failed=0
for env in /root/elpan-backup/*/elpan-backup-maint.env; do
  server=$(basename "$(dirname "$env")")
  docker run --rm --env-file "$env" \
    -v "elpan-backup-maint-$server:/cache" \
    ghcr.io/elpan-panel/elpan-backup-maint:1 "$1" \
    > "/var/log/elpan-backup-$server-$1.json" 2> "/var/log/elpan-backup-$server-$1.log" ||
    { echo "$server: $1 failed with exit code $?, see /var/log/elpan-backup-$server-$1.log"; failed=1; }
done
exit $failed
```

Then, in root's crontab:

```
MAILTO=ops@kerinci-data.test
15 5 * * * /usr/local/sbin/elpan-backup-maint expire
45 6 * * 0 /usr/local/sbin/elpan-backup-maint prune
```

A server that fails doesn't stop the others, and cron sends a mail only when
one does. Exit code 2 from `expire` means that the server hasn't backed up for
three days, and that nothing was removed because of it ([When the server
stops backing up](docset:admin/backups/retention-and-pruning#when-the-server-stops-backing-up)).

## Keep the recovery kits together

A lost server can be rebuilt only with its encryption password, which is in
its [recovery kit](docset:admin/backups/locations#the-encryption-password-and-the-recovery-kit).
Collect the kits in the vault your team uses, one entry for each server, and
add a server's kit on the day you add the server. The server's S3 secret goes
with it.

## Know that they run

- **On each server**, [`elpan-check`](docset:admin/operations/check-the-server)
  warns about expired snapshots that nobody removes.
- **For all of them**, the [observability
  server](./observability/index.mdx) has [an alert](./observability/alerts.md) for a backup that is late.
- **On the maintenance host**, the mail of the two jobs.

None of these shows that a backup can be restored. A few times a year, rebuild
one server from its kit on a spare machine with
[`elpan-restore`](docset:admin/backups/restore#bare-metal-disaster-recovery),
another server each time.
