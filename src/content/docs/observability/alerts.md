---
title: Alerts
description: "Where the alerts of the fleet go: the three severities, sending them by email and Telegram, silencing one, your own rules, and an outside check that notices when the observability server itself is down."
sidebar:
  order: 3
---

The rules come with the repository. Where their alerts go is yours to set:
until you do, they show in Grafana and nobody is told.

| Severity | When | Such as |
| --- | --- | --- |
| `page` | Act now | A server is gone, its panel, mail or DNS doesn't answer, it is on a major blocklist |
| `ticket` | Next working day | A disk that is filling up, a backup that is late, a failed unit |
| `info` | Shown in Grafana only | A server behind the others in version |

When a server is gone, that is one alert. The others about it are held back.

## Send them

Make a copy of the configuration that is yours:

```bash
cp alertmanager/alertmanager.yaml local/alertmanager.yaml
echo 'ALERTMANAGER_CONFIG=./local/alertmanager.yaml' >> .env
```

In `local/alertmanager.yaml`, set the mail server under `global`, and fill in
the two receivers. This one sends pages to Telegram and tickets by email:

```yaml
global:
  resolve_timeout: 5m
  smtp_smarthost: smtp.example.net:587
  smtp_from: obs@kerinci-data.test
  smtp_auth_username: obs@kerinci-data.test
  smtp_auth_password_file: /etc/alertmanager/local/smtp-password

receivers:
  - name: "null"
  - name: page
    telegram_configs:
      - bot_token_file: /etc/alertmanager/local/telegram-token
        chat_id: -1001234567890
  - name: ticket
    email_configs:
      - to: ops@kerinci-data.test
```

The files with the passwords go in `local/alertmanager/`, which the container
sees as `/etc/alertmanager/local/`. Then:

```bash
./obsctl up
```

:::caution[Not through your own servers]
An alert that a mail server is down can't be sent through that mail server.
Send pages by something outside the fleet, and give `smtp_smarthost` a mail
server that isn't one of those you watch.
:::

## Notice when it is down itself

If the observability server fails, no alert comes, and that looks the same as
when all is well. A rule named **Watchdog** always fires for this reason. Send
it to a service outside that expects a call every few minutes and tells you when
it stops, such as [Healthchecks.io](https://healthchecks.io/).

Add the route *before* the one for `info`, which would otherwise take it:

```yaml
route:
  routes:
    - matchers: [alertname="Watchdog"]
      receiver: watchdog
      group_wait: 0s
      group_interval: 1m
      repeat_interval: 5m
    - matchers: [severity="info"]
      receiver: "null"
    # ... the others as they were

receivers:
  - name: watchdog
    webhook_configs:
      - url: https://hc-ping.com/<your-check>
        send_resolved: false
```

## Silence one

Before planned work on a server, silence its alerts: in Grafana, under
**Alerting**, choose the Alertmanager named *Alertmanager* and add a silence
with the matcher `elpan_server_id` = `srv1`. Give it an end, so that it isn't
forgotten.

## Rules of your own

Put a file of rules in `local/vmalert/`, in the format of those in
`vmalert/rules/`, and give each a `severity`. Then:

```bash
./obsctl check
./obsctl up
```

The first finds a mistake in a rule before the second loads it.
