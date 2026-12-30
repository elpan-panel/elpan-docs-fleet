---
title: Monitor the cluster
description: "Finding out that a DNS cluster's secondary or primary is down before your customers do: asking each secondary from outside, elpan-check on each machine, sending the cluster's metrics to a collection system of your own, what to alert on, and what a silent primary hides."
sidebar:
  order: 6
---

A cluster with one secondary down works as before, until the other one is down
too, and nothing mails you about it. **Needs attention** on the primary's web
page and `elpan-dnsc status` on a secondary say what is wrong, but only when
you look. Let something ask for you.

## Ask each secondary from outside

This is the check to have if you have only one. From a machine that is not
part of the cluster, ask every address of every secondary for the cluster's
test record:

```
dig +short @203.0.113.53 canary.elpan-dns-cluster.internal TXT
```

The answer is the Unix time at which the primary last renewed it, once a
minute. No answer means that the secondary is down or port 53 is closed. A
time more than three minutes old means that it answers with old zones, or,
when all of them give the same one, that the primary has stopped renewing it.
Most monitoring services can ask a DNS server for a record; one that can't
compare the time still tells you when a secondary is silent.

## Check each machine

[`elpan-check`](docset:admin/operations/check-the-server) checks the role a
machine has. It comes with the primary and with the secondary, on a machine
without Elpan too. The primary's check includes that its last backup is recent. Run it
from a timer and alert on its exit status.

## Send the metrics to your own collection system

The primary can send the metrics of the whole cluster to your [observability
server](../observability/enrol-the-servers.md#hosts-that-are-not-elpan-servers),
or to anything else that takes OTLP over HTTPS with a user name and a password,
as [an Elpan server does](docset:admin/operations/telemetry). There is nothing to set up on the
secondaries. On the primary:

```
elpan-dnsc telemetry enroll --endpoint https://<receiver> --server-id <id>
```

It asks for the password. The id is the user name, and the label `elpan.server.id` on every metric. On an
Elpan server this is separate from the server's own telemetry: enrol both, and
give the cluster an id of its own. The firewall there lets the cluster's
metrics out to port 443 only.

The first metrics arrive within a minute. If they don't, this has the reason:

```
journalctl -u elpan-dns-cluster-primary-otelcol.service
```

`elpan-dnsc telemetry remove` stops the sending and deletes the password.

Nothing collects the metrics from outside: their port is open only inside the
cluster. Worth an alert:

| Metric | Alert when |
| --- | --- |
| `elpan_dnsc_canary_answering` | It is 0 for an address: the secondary doesn't answer there. When it is 0 for all, no domain of the cluster resolves. |
| `elpan_dnsc_canary_age_seconds` | It is over 180: the secondary answers with old zones. |
| `elpan_dnsc_powerdns_up`, `elpan_dnsc_postgresql_up` | It is 0: no server can change its zones. |
| `up{job="dns-cluster-gateway"}` | It is 0, or missing for some minutes: the primary is down or can't send. |

:::caution[A silent primary hides everything else]
All of these come from the primary. While it is down, a secondary that stops
afterwards raises no alert, and that is when you need the secondaries most.
Keep the check from outside beside the metrics.
:::
