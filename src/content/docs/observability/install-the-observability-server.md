---
title: Install the observability server
description: "Setting up elpan-observability on a machine of its own: what the machine needs, the first configuration, starting it, and signing in to Grafana, also with an Elpan identity provider."
sidebar:
  order: 1
---

From an empty Linux machine to a Grafana that waits for your servers, with
[elpan-observability](https://github.com/elpan-panel/elpan-observability): an
OpenTelemetry gateway, VictoriaMetrics, Alertmanager and Grafana behind Caddy.

## The machine

- 2 vCPU and 4 GB of RAM for up to about 30 servers.
- About 7 GB of disk for each server and year. It keeps 13 months, unless you
  change `VM_RETENTION`.
- Docker Engine with Compose v2, or Podman 5 with `docker-compose`.
- A DNS name, such as `obs.kerinci-data.test`, and ports 80 and 443 open to the
  internet and to your servers.

:::caution[Not beside what it watches]
Put it with another provider than your servers. If it shares their data centre
or network, it goes down with them, and no alert is sent.
:::

## Set it up

As root:

```bash
git clone https://github.com/elpan-panel/elpan-observability.git /opt/elpan-observability
cd /opt/elpan-observability
./obsctl init
```

`init` writes `.env`, with a random password for Grafana, and `fleet.yaml`, the
list of your servers. Both are yours and not in git.

In `.env`, set the name and an address for the certificate authority:

```bash
DOMAIN=obs.kerinci-data.test
ACME_EMAIL=ops@kerinci-data.test
```

`fleet.yaml` starts with an example server. Empty the file; your own servers go
in it [afterwards](./enrol-the-servers.md). Then:

```bash
./obsctl check
./obsctl up
```

With Podman, IPv6 needs one more file before `up`, `compose.override.yaml`:

```yaml
networks:
    obs:
        enable_ipv6: true
```

## Sign in

Grafana is at `https://obs.kerinci-data.test/`. The user is `admin`, and the
password is `GRAFANA_ADMIN_PASSWORD` in `.env`. Its home page, *Fleet*, has a
row for each server, the worst first.

For more than one person, let your staff sign in with their own addresses. If
your company's domain is on one of your Elpan servers, its identity provider
can do it: Grafana becomes an application of that provider, and a group for
each role decides who may do what. The steps are at the top of
`examples/grafana-elpan-oidc.yaml`. Keep the `admin` password: you need it when
the server with the identity provider is the one that is down.
