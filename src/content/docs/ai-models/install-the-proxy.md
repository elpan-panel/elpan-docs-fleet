---
title: Install the proxy
description: "Setting up elpan-llm-proxy, a LiteLLM proxy with Caddy and Postgres, on a machine of its own: what the machine needs, the first configuration, the models behind each purpose, and checking it."
sidebar:
  order: 1
---

From an empty Linux machine to a proxy that answers for every purpose, with
[elpan-llm-proxy](https://github.com/elpan-panel/elpan-llm-proxy): LiteLLM,
Caddy for TLS, and Postgres for the keys and the spend.

## The machine

- 2 vCPU, 2 GB of RAM and a few GB of disk. Use a machine of its own, not one of
  your Elpan servers: Caddy needs ports 80 and 443.
- Docker Engine with Compose v2, or Podman 5 with `docker-compose`.
- A DNS name, such as `llm.kerinci-data.test`, and ports 80 and 443 open to the
  internet, for the certificate.
- An API key at one AI provider or more.

Put it close to the providers rather than to your servers: one answer of the
assistant is many calls to the model.

## Set it up

As root:

```bash
git clone https://github.com/elpan-panel/elpan-llm-proxy.git /opt/elpan-llm-proxy
cd /opt/elpan-llm-proxy
./llmctl init
```

`init` writes the two files that are yours, `.env` with random passwords and
`config.yaml` with an example of every purpose. Neither is in git, so updating
the repository leaves them alone.

In `.env`, set the proxy's name, an address for the certificate authority, and
your provider's key:

```bash
DOMAIN=llm.kerinci-data.test
ACME_EMAIL=ops@kerinci-data.test
OPENROUTER_API_KEY=...
```

The example sends every model through OpenRouter, so that one key is enough to
start with. [Models and prices](./models-and-prices.md) says how to go to a
provider directly.

Then start it and check it:

```bash
./llmctl up
./llmctl check --live
```

`check` looks for a missing purpose and for a model without a price. `--live`
also sends one tiny request for each purpose, which costs a fraction of a
cent, and shows what it cost.

:::danger[.env holds the keys of the whole fleet]
Whoever reads it can spend at your providers and make keys on the proxy.
`init` makes it readable by its owner alone; keep it so, and keep it out of git
and out of backups that others can read.
:::

## The purposes

| Purpose | What asks for it |
| --- | --- |
| `elpan/assistant` | The assistant's conversations. Nearly all of the spend. |
| `elpan/summarizer` | A title for each conversation. |
| `elpan/classifier` | A check of every message before the assistant sees it. |
| `elpan/condenser` | A summary in place of the old part of a long conversation. |
| `elpan/builder` | AI Site Builder: the plan and the first version of a site. |
| `elpan/builder-edit` | AI Site Builder: changes and questions. |

The first four have to be there. The two for AI Site Builder go together:
without both, it is off on every server that uses the proxy.

Next, [connect the servers](./connect-the-servers.md).
