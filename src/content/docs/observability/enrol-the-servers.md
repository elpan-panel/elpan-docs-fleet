---
title: Enrol the servers
description: "Adding a server to the fleet's registry, giving it a credential, and turning on its telemetry; doing it for many servers; hosts that are not Elpan servers, DNS clusters, and taking a server out."
sidebar:
  order: 2
---

Each server is an entry in `fleet.yaml` on the observability server, and has a
credential of its own. The entry is enough for the checks from outside. The
credential lets the server send its metrics.

## Add a server

**1. On the server**, as root, print its entry:

```bash
elpan-telemetry-fleet-entry --id srv1 --tier production
```

It takes the addresses, the SSH port, the zone and the mail names from the
server itself:

```yaml
- id: srv1
  panel: control.srv1.kerinci-data.test
  ips: [203.0.113.10, 2001:db8::10]
  ssh_port: 41222
  zone: srv1.kerinci-data.test
  names: [mail-out.srv1.kerinci-data.test]
  tier: production
```

Choose the `id` to last. All of the server's history is stored under it, and it
stays the same when the server's name or addresses change.

**2. On the observability server**, paste the entry into `fleet.yaml` and
enrol it:

```bash
./obsctl enroll srv1
```

This makes the credential, starts the checks, and prints the command for the
next step. The credential is shown once.

**3. On the server**, as root, run that command. To keep the credential out of
the shell's history, leave out its value, and the command asks for it:

```bash
elpanctl server telemetry enroll --endpoint=https://obs.kerinci-data.test \
  --server-id=srv1 --tier=production --credential
```

Within a minute the server is on the *Fleet* dashboard.
`elpanctl server telemetry status` on the server says whether its agent runs,
and `./obsctl list` which servers have a credential.

:::note[When the entry changes]
`fleet.yaml` is not updated by itself. When a server gets another address or
SSH port, print its entry again, replace the old one, and run
`./obsctl render`.
:::

## Many servers

Collect the entries first. This runs on the observability server and takes the
servers' names from your `~/.ssh/config`:

```bash
for server in srv1 srv2 srv3; do
  ssh "root@$server" elpan-telemetry-fleet-entry --id "$server" --tier production
done >> fleet.yaml
./obsctl check
```

Then enrol them, each credential going straight to its server:

```bash
for server in srv1 srv2 srv3; do
  ./obsctl enroll "$server" |
    sed -n 's/^ *credential: *//p' |
    ssh "root@$server" elpanctl server telemetry enroll \
      --endpoint=https://obs.kerinci-data.test \
      --server-id="$server" --tier=production --credential
done
```

When a server can't be reached in the second loop, run it for that server
again with `./obsctl enroll "$server" --rotate`, which makes a new credential.

## Hosts that are not Elpan servers

The machines around the fleet, such as the [LiteLLM
proxy](../ai-models/run-the-proxy.md), can be watched too. Their entry has no
`panel`, and `sites` says what a good answer is. For the checks from outside,
the entry and `./obsctl render` are enough. For the metrics of the host, there
is an agent in `examples/generic-host/`; the repository's README has the steps.

A [DNS cluster](docset:admin/dns-and-addresses/dns-cluster/monitor-the-cluster)
is an entry of its own with `dns_cluster: true`, and its primary reports for all
of it.

## Take a server out

On the server, `elpanctl server telemetry disable` stops it sending. On the
observability server:

```bash
./obsctl revoke srv1
```

Then remove its entry from `fleet.yaml` and run `./obsctl render`. While the entry
is there, the checks from outside go on, and alert once the machine is switched
off. The history stays until it
is 13 months old.
