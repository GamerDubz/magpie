---
name: magpie
description: Use magpie when the user wants to pool paid AI plans, put any coding agent on any model, fail over when a quota runs out, or run magpie's local gateway. Covers install, adding providers, wiring agents, profiles, and checking quotas.
---

# magpie

magpie pools every AI plan you pay for behind one local gateway. Agents keep their own configs; magpie edits the one key that points each agent at the gateway and the model you picked. Docs: https://usemagpie.ai/docs/start — full CLI and options: `docs/reference.md` in this repo.

Prefer the `magpie` CLI over editing agent config files by hand. Run `magpie <command> --help` (or `-h`) before inventing flags.

## Install

```sh
curl -fsSL https://usemagpie.ai/install.sh | sh
```

Or download from https://usemagpie.ai. Alternatives the README documents: Nix (`nix profile install github:yetone/magpie-releases`), `go install github.com/yetone/magpie@latest`, Docker (`ghcr.io/yetone/magpie`). Uninstall: `curl -fsSL https://usemagpie.ai/install.sh | sh -s -- --uninstall` (add `--purge` to remove `~/.config/magpie`).

If `magpie` is missing after install, open a new shell or put the install location on `PATH`.

## Quick start

```sh
magpie provider add deepseek sk-…          # preset: key only
magpie claude deepseek/deepseek-v4-pro     # Claude Code on that model
magpie codex moonshot/kimi-k2.5            # Codex on Kimi
magpie models                              # catalog agents see (provider/model)
magpie quota                               # what is left on every plan
magpie ls                                  # detected agents and their settings
```

Open the app with bare `magpie`, the terminal UI with `magpie tui`, or the gateway alone with `magpie serve`.

## Wire an agent

```sh
magpie <agent> <provider/model>    # set model, e.g. magpie claude deepseek/deepseek-chat
magpie <agent>                     # show that agent
magpie <agent> <field>             # show one field, e.g. magpie codex effort
magpie <agent> <field> <value>     # set a field, e.g. magpie codex effort high
magpie <agent> default             # take magpie out; restore what the agent had
magpie agents                      # every supported agent id
```

Agent ids include `claude` (alias `cc`), `codex`, `gemini`, `opencode` (alias `oc`), and many others listed by `magpie agents` / `magpie ls`. Model ids are always `provider/model` as shown by `magpie models`.

For a computer that does not run magpie itself, print config for another gateway:

```sh
magpie agent config codex --gateway http://nas.lan:3425 --key-env MAGPIE_KEY
```

## Profiles

```sh
magpie save work                   # snapshot every agent's settings
magpie use work                    # apply a profile
magpie profiles
magpie rename old new
magpie rm work
```

## Quotas and usage

```sh
magpie quota                       # every subscription, plan and key balance
magpie quota <provider> --json
magpie quota wait <provider|account> [--timeout <d>]
magpie usage [today|7d|30d|all]    # tokens and cost (default 30d)
magpie usage --csv [today|7d|30d|all]
```

## When to use the other skills

- Providers, API keys, subscription accounts, and community provider plugins → skill `magpie-providers`
- Routing groups, failover, and intent routing → skill `magpie-routing`

## Feedback

This repository does not take pull requests. Questions and requests go to Discord: https://discord.gg/vGSnD3ZKQF
