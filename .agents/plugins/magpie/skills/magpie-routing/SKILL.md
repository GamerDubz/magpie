---
name: magpie-routing
description: Build and use magpie routing groups so agents fail over across models and subscriptions. Use when the user wants smart/order/usage/weight routing, intent classification, group share/import, or to point an agent at group/<id>.
---

# magpie routing groups

A routing group is several models agents pick as one id: `group/<id>`. When one model or account is out of quota or down, magpie moves on according to the group's routing. Docs: https://usemagpie.ai/docs/intent and the Routing groups section of `docs/reference.md`.

## Create and use

```sh
magpie groups
magpie group add "Opus anywhere" models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart stays=session
magpie group opus-anywhere
magpie claude group/opus-anywhere
magpie group set opus-anywhere models+=openrouter/anthropic/claude-opus-5.5 routing=usage
magpie group set opus-anywhere models-=copilot/claude-opus-5.5
magpie group set opus-anywhere routing=weight weight=claude/claude-opus-5-5=3,copilot/claude-opus-5.5=1
magpie group copy opus-anywhere "Opus test"
magpie group rm opus-anywhere
magpie group restore <id>          # a group magpie found that you removed
```

`stays` controls how long a conversation sticks to the account that answered: `auto`, `session`, `turn`, or `off`.

## Routing modes

`routing=` accepts (aliases in parentheses):

| Value | Behaviour |
| --- | --- |
| `smart` (`default`, `auto`) | classifier sends hard turns to a strong model and easy ones to a cheap one |
| `order` (`ordered`, `in-order`) | try models in list order |
| `rotate` | round-robin |
| `usage` | prefer the account with the most room left |
| `pace` | pace spend across accounts |
| `weight` | weighted shares (`weight=model=n,…`) |
| `free` / `cheap` / `fast` / `drain` / `pace-drain` / `expiring` / `free-cheap` / `fit` | specialised pickers documented in `magpie group --help` |
| `manual` (`pick`, `picked`, `pinned`) | every request to one member (`magpie group pick`) |

Templates for common setups:

```sh
magpie group template              # list kinds and which of your models each would take
magpie group template smart
magpie group template thrifty
magpie group template steady
```

Manual pin (every request to one member):

```sh
magpie group pick <id> <provider/model>
```

## Intent routing

With `routing=smart` (or effort auto), a small classifier model reads each new turn. Set it on the group:

```sh
magpie group set <id> classifier=<provider/model>
magpie group set <id> effort=auto classifier=<provider/model>
magpie group set <id> intent-sure=0.4
magpie group set <id> classify-prompt="…"   # empty keeps magpie's prompt
```

Live decisions show in the Routing view of the app. Site guide: https://usemagpie.ai/docs/intent

## Share and import

```sh
magpie group share <id> [--title t] [--about text] [--by name] [--unlisted]
magpie group import <link|text|-> [--over <id>]
```

Shared groups appear at usemagpie.ai/g/… (or unlisted). Import maps models you do not have onto ones you do, or leaves them out. No keys or accounts are shared.

## Visibility

```sh
magpie visible <agent> --only-picked
magpie visible <agent> --show-new
magpie visible <agent> --provider-picks
magpie group set <id> listed=no    # members only via the group, not as bare models
```

## Gateway keys (shared gateway)

When LAN sharing or remote clients use this magpie, hold each key to models, accounts, spend and MCP:

```sh
magpie gateway-key add "Remote laptop"     # prints the credential once
magpie gateway-key list
magpie gateway-key limit <id> week --tokens 2m --cost 5
magpie gateway-key models <id> openai/gpt-5 anthropic/*
magpie gateway-key accounts <id> codex/me@example.com
magpie gateway-key mcp <id> all|none|<server>…
magpie lan on                              # share on this network
magpie serve                               # gateway alone
```
