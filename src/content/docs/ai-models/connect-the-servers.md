---
title: Connect the servers
description: "Giving each server a key of its own on the LiteLLM proxy, one at a time or all of them with a loop, testing the connection, and cutting a server off."
sidebar:
  order: 2
---

Each server gets a key of its own on the proxy, so that you can see what it
spends, limit it, and cut it off without touching the others.

## One server

On the proxy:

```bash
./llmctl key create srv1.kerinci-data.test --budget 200
```

`--budget` is in US dollars for each 30 days, or for the period in
`--duration`; [Budgets and spend](./budgets-and-spend.md) says what it does.
The key is shown once.

On the server, as root:

```bash
elpanctl server ai edit --mode=proxy --proxy-url=https://llm.kerinci-data.test --proxy-key
```

It asks for the key without showing it. The **AI Models** page of the admin app
sets the same. Then test it:

```bash
elpanctl server ai test
```

That makes one tiny call for each purpose, from the server through the proxy to
the model. What the errors mean is in
[AI models](docset:admin/ai-features/ai-models#test).

:::caution[Never give a server the master key]
The `LITELLM_MASTER_KEY` in the proxy's `.env` would work on a server too. It
can make keys and has no budget, and it can't be revoked for one server alone.
:::

## All of them

`elpanctl` reads the key from standard input when it isn't on a terminal, so a
loop on the proxy can pass each key straight to its server. This one takes the
servers' names from your `~/.ssh/config`:

```bash
for server in srv1 srv2 srv3; do
  ./llmctl key create "$server.kerinci-data.test" --budget 200 |
    sed -n 's/^LLM_API_KEY=//p' |
    ssh "root@$server" elpanctl server ai edit --mode=proxy \
      --proxy-url=https://llm.kerinci-data.test --proxy-key
done
```

When a server can't be reached, its key is made but lost. Revoke it, and run
the loop again for that server.

An account sees the assistant once it has [a
budget](docset:admin/ai-features/ai-assistant#the-budget) on its server.
Connecting the server gives it none.

## Cut a server off

```bash
./llmctl key revoke srv1.kerinci-data.test
```

The server's calls are refused from then on, and its accounts see errors from
the assistant. To take the assistant away instead, turn it off on the server:

```bash
elpanctl server ai edit --mode=off
```

To replace a key, revoke it and make a new one. The server has no AI in
between.
