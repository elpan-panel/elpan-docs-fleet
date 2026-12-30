---
title: Keep it running
description: "Updating the observability server, what to back up, reaching the storage and the alert manager directly, and what happens to the servers' metrics while it is down."
sidebar:
  order: 5
---

While the observability server is down, your servers keep their metrics on disk
for about a day and send them when it is back. Your customers notice nothing.
You get no alerts, which is what the [Watchdog](./alerts.md#notice-when-it-is-down-itself)
is for.

## Update it

```bash
cd /opt/elpan-observability
git pull
./obsctl compose --profile tools build
./obsctl up
./obsctl compose restart caddy otelcol vmagent vmalert alertmanager
```

Don't leave out the restart. Those containers read their configuration from
single files, and go on reading the old ones after `git pull` until they are
restarted.

Your own settings are in files git doesn't touch: `.env`, `fleet.yaml`,
`satellites.yaml`, `compose.override.yaml` and everything in `local/`.

## Back it up

- **Your settings**: the files above, and `state/`, which holds the
  credentials' hashes. If you lose `state/`, every server has to be enrolled
  again.
- **The metrics**: the `vm-data` volume. Have VictoriaMetrics take a snapshot
  first, with `curl http://127.0.0.1:8428/snapshot/create`, and copy that.
- **Grafana**: the `grafana-data` volume, with the users and what you made in
  its pages.

If the past is worth less to you than the disk, back up the settings alone. A
new machine then starts with an empty history and all the servers.

## Look at the parts

VictoriaMetrics, vmalert and Alertmanager have pages of their own, for finding
out why an alert did or didn't fire. They are not open to the internet:

```bash
ssh -L 8428:127.0.0.1:8428 -L 8880:127.0.0.1:8880 -L 9093:127.0.0.1:9093 root@obs.kerinci-data.test
```

Then open `http://127.0.0.1:8428/vmui` for the metrics,
`http://127.0.0.1:8880` for the rules, and `http://127.0.0.1:9093` for the
alerts.

`./obsctl ps` shows the containers, and `./obsctl logs <service>` the log of
one.

## Extend it

Dashboards of your own go in `local/grafana/dashboards/`, and other services in
`compose.override.yaml`. Logs are not collected: the servers [can send
them](docset:admin/operations/telemetry#logs), but you have to add a place to
store them. The repository's README lists every file you can add and what reads
it.
