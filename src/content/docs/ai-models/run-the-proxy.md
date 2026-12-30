---
title: Keep the proxy running
description: "What happens when the LiteLLM proxy is down, watching it, upgrading LiteLLM safely, what to back up, limiting who can reach it, and what it logs."
sidebar:
  order: 5
---

When the proxy is down, the assistant and AI Site Builder are down on every
server. Everything else on the servers works on.

## Watch it

`https://llm.kerinci-data.test/health/liveliness` answers while LiteLLM runs.
With an [observability server](../observability/index.mdx), add the proxy to
`fleet.yaml` as a host that is not an Elpan server, with that address as a
site:

```yaml
- id: llm
  ips: [203.0.113.30]
  names: [llm.kerinci-data.test]
  sites:
    - url: https://llm.kerinci-data.test/health/liveliness
      status: [200]
  tier: production
```

A failure is a [ticket](../observability/alerts.md), not a page. The check says
that the proxy runs, not that a model answers. For that there is
`./llmctl check --live`. The logs are in `./llmctl logs litellm`.

## Upgrade it

The version of LiteLLM is fixed in `compose.yaml`. To take ours:

```bash
git pull
./llmctl up
./llmctl check --live
```

:::caution[Don't follow LiteLLM's latest]
The proxy holds every provider key you have, and versions of LiteLLM with
stolen-credential code in them have been published. Never use a tag that moves,
such as `main-latest`. If you choose a version yourself, read its release notes
and compare the image's digest with the published one.
:::

## Back it up

- **`.env` and `config.yaml`**: your settings and the keys.
- **The Postgres database**: the servers' keys and the spend. If you lose it,
  every server needs a new key.

```bash
./llmctl compose exec -T postgres pg_dump -U litellm litellm > litellm.sql
```

## Limit who can reach it

From outside, the proxy answers only what the servers call. Making keys, the
spend and LiteLLM's own page are not reachable. You can also let in only your
own servers, with a file `local/caddy/site/allow.caddy`:

```
@strangers not remote_ip 203.0.113.10 203.0.113.11 2001:db8::/64
handle @strangers {
	respond "not here" 404
}
```

Then `./llmctl compose restart caddy`. A server you add later, or whose address
changes, has to go in the list, or it has no AI. So does the address of an
observability server that checks the proxy.

## What it logs

Prompts and answers are not logged. They hold your customers' files and
conversations, from all your servers. Leave `turn_off_message_logging` on in
`config.yaml`, and think before you connect LiteLLM to a logging service.
