---
title: Budgets and spend
description: "What each server and each customer spends on AI, seen from the proxy, the budget on a server's key as a second limit, and LiteLLM's own admin page."
sidebar:
  order: 4
---

The proxy records what every call cost, by server and by customer.

## See the spend

On the proxy:

```bash
./llmctl key list            # each server: its spend and its budget
./llmctl customer tambora    # one customer
```

A customer is counted by the user name of the account. Two accounts with the
same user name on different servers are one customer here, and their spend is
added up. If you want to tell them apart, don't give the same user name twice
in the fleet.

What an account has used of its own budget is on its server, in the admin app
and in `elpanctl account view`.

## Budget a server

The limits that matter from day to day are the accounts' budgets, on each
server. A budget on the server's key is for when those are wrong: one set too
high, or too many accounts with one.

Set it well above what the server normally spends. When it is used up, the
proxy refuses every call from that server until the period ends, for all its
accounts, including those with budget left.

The budget is set when the key is made. To change it for a server that is
connected, use LiteLLM's own page.

Set a spend limit at each provider as well. It is the only limit above the
proxy itself.

## LiteLLM's own page

It has the keys, the spend over time, and a log of the calls without what was
in them. It is not open to the internet. Reach it through SSH from your own
computer:

```bash
ssh -L 4000:127.0.0.1:4000 root@llm.kerinci-data.test
```

Then open `http://127.0.0.1:4000/ui` and sign in with `UI_USERNAME` and
`UI_PASSWORD` from `.env`.

Don't change models there. `config.yaml` decides those.
