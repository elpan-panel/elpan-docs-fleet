---
title: Elpan for fleet managers
description: "For whoever runs several Elpan servers: putting them under one brand, publishing the docs under it, one LiteLLM proxy for the AI of every server, and one place to watch them all from."
sidebar:
  order: 1
---

What to set up once when you run more than one Elpan server, and what to
repeat on each. How to install and run one server is in the
[server operator docs](docset:admin/), and these pages assume it is done.

Elpan has no central panel. Each server is complete by itself: it has its own
accounts, admin app and license, and doesn't know of the others. A fleet is
what you add around them:

| You add | It gives you | Without it |
| --- | --- | --- |
| [Your brand](./your-brand/index.mdx) on every server, and on a copy of the docs | Customers who see one company, whichever server they are on | They see Elpan |
| [One LiteLLM proxy](./ai-models/index.mdx) | The AI providers' keys in one place, a budget for each server, and a model changed for all of them at once | Each server calls the provider with a key of its own |
| [An observability server](./observability/index.mdx) | Metrics, alerts and dashboards of every server, and checks from outside | You learn that a server is down from its customers |

They don't depend on each other, so start with any of them. The proxy and the
observability server are each a small machine of their own. Neither is in the
path of your customers' sites and mail, which go on working while one of them
is down.

:::note[Reference implementations]
The proxy and the observability server are not part of the platform. An Elpan
server speaks open protocols to both, the OpenAI API and OTLP, so you can put
something else in their place. The two repositories these docs use are the
ones Elpan's authors run, made to be extended without changing their files.
:::

## Also for more than one server

These are in the server operator docs:

- [A DNS cluster](docset:admin/dns-and-addresses/dns-cluster/) answers for
  the domains of all your servers from other machines, so that they go on
  resolving while their own server is down.
- [`elpanctl` from another
  machine](docset:admin/getting-started/elpanctl#from-another-machine) drives
  any of your servers with a profile, a file with its address and an API key.
- [The server API and webhooks](docset:admin/integrations/) connect one
  billing system to all of them.
- [Domain moves](docset:admin/accounts/domain-moves) and [account
  moves](docset:admin/accounts/account-moves-and-holds) take customers from
  one server to another.
