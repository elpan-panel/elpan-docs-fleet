---
title: Models and prices
description: "Which model answers each purpose for the whole fleet: changing one in config.yaml, going to a provider directly, why every model needs a price, falling back to a second provider, and replacing a provider's key."
sidebar:
  order: 3
---

`config.yaml` on the proxy says which model answers each purpose, for every
server. The servers don't change when it does.

## Change a model

The file begins with a catalogue of models and their prices, under `x-models`.
Below it, `model_list` puts one of them behind each purpose:

```yaml
model_list:
  - model_name: elpan/assistant
    <<: *claude-opus-5-5
  - model_name: elpan/summarizer
    <<: *claude-haiku-5-5
```

Change the name after `*` to that of another model in the catalogue, then:

```bash
./llmctl restart
./llmctl check --live
```

Servers use the new model from their next request. They read its price again
within the hour. To have a server do it at once, restart its agent there:

```bash
systemctl restart elpan-ai-agent.service
```

Spend on `elpan/assistant`, where the quality shows, and save on the three
small purposes. The comments in the file say what each one needs.

:::caution[Replace an entry, don't add one]
Two entries for the same purpose are not a choice of which wins: LiteLLM
divides the calls between them.
:::

## Every model needs its price

The servers charge their accounts what the proxy says a call cost. A model
without a price costs $0.00, so no budget ever stops it, and nothing else
looks wrong. You pay the provider all the same.

LiteLLM knows the prices of the models that were out when it was released, but
not of newer ones. So the catalogue states every price, in US dollars for *one*
token, reading from and writing to the cache included. A model you add needs
the same fields:

```yaml
x-models:
  my-model: &my-model
    litellm_params:
      model: openrouter/vendor/my-model
      api_key: os.environ/OPENROUTER_API_KEY
    model_info:
      input_cost_per_token: 0.000002        # $2 per million
      output_cost_per_token: 0.00001        # $10 per million
      cache_creation_input_token_cost: 0.0000025
      cache_read_input_token_cost: 0.0000001
      canonical_model: vendor/my-model
      max_input_tokens: 1000000
      max_output_tokens: 128000
      supports_prompt_caching: true
```

- **`canonical_model`** is the real model's name. The servers need it to use
  prompt caching, without which a long conversation costs several times as
  much.
- **`max_input_tokens`** tells the assistant how long a conversation may get.

Providers change their prices. The catalogue doesn't follow by itself: compare
it with their price lists now and then.

## Go to a provider directly

Each model in the catalogue has the lines for its own provider in comments.
Take the comments off those, put them on the OpenRouter ones, and set the key
in `.env` under the name the lines use, such as `ANTHROPIC_API_KEY`. Then check
the prices, and `./llmctl restart`.

What your customers write, and what the assistant reads in their files to
answer, goes to the provider you choose here, under its terms.

## Fall back to a second provider

When a provider is down, a purpose can go to another model. Give it an entry of
its own, and name it as the fallback:

```yaml
model_list:
  - model_name: elpan/assistant-alt
    <<: *gpt-6-2-sol

router_settings:
  fallbacks:
    - elpan/assistant: ["elpan/assistant-alt"]
```

Use a model from another provider, and go to at least one of the two directly.
If both go through OpenRouter, they fail together. Then run
`./llmctl restart`, and `./llmctl key sync`, which lets the servers' keys use
the new entry.

## Replace a provider's key

Change it in `.env` and run `./llmctl restart`. The servers have keys of the
proxy's, so nothing changes for them.
