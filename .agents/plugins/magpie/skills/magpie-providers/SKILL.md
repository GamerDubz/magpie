---
name: magpie-providers
description: Add and manage magpie providers, API keys, subscription accounts, and community provider plugins. Use when signing in to Claude, ChatGPT, Copilot or Gemini plans, pasting a coding-plan key, installing a moved built-in as a plugin, or refreshing model lists.
---

# magpie providers and accounts

Providers are the backends magpie's gateway calls. Agents pick models as `provider/model`. Full detail: Providers section of `docs/reference.md` and https://usemagpie.ai/docs/start.

## Presets and custom providers

```sh
magpie presets                     # vendors magpie knows (vendors, relays, local)
magpie providers                   # yours: host, key, models, who uses them
magpie provider add deepseek sk-…  # preset needs only the key
magpie provider add ollama         # local servers need none
magpie provider add "My Relay" url=https://relay.example.com/v1 key=sk-… models=gpt-5.5,claude-sonnet-5
magpie provider deepseek           # one provider in detail
magpie provider key deepseek sk-…
magpie provider test deepseek
magpie provider rm deepseek
magpie import <magpie://import?…>  # provider link from a vendor site
```

Model list for one provider:

```sh
magpie provider models deepseek                         # re-fetch; print exposed ids
magpie provider models deepseek +deepseek-v4 -deepseek-chat
magpie provider models deepseek a b c                   # replace the exposed list
magpie provider models deepseek all                     # default: expose the vendor list
magpie provider refresh deepseek                        # re-fetch; drop picks the vendor no longer has
magpie provider refresh-every relay 6h                  # periodic refresh (off; at least 10m)
magpie provider auto-include relay 'gpt-*' 're:claude-.*'
```

Remote magpie (use another computer's providers through its gateway key):

```sh
magpie provider add remote-magpie sk-magpie-… url=http://192.168.1.20:3425 id=office
```

## Subscription accounts

magpie can read agents' own sign-ins (Claude Code, Codex, Keychain). Turn that off with Settings → Privacy → Subscription accounts, `magpie accounts discovery off`, or `MAGPIE_NO_ACCOUNTS=1` for one run.

```sh
magpie accounts                    # every subscription magpie knows
magpie accounts add <agent>        # another Claude, ChatGPT or Google (Gemini CLI / Antigravity) sign-in
magpie accounts add copilot [--host <name>.ghe.com]
magpie accounts switch <agent> <email|name>
magpie accounts switch <claude|codex> next
magpie accounts refresh            # renew saved ChatGPT and Claude sign-ins now
magpie accounts checkin            # WorkBuddy daily check-in now
magpie accounts discovery [on|off]
```

Import/export of account files (holds live sign-ins — treat as secrets):

```sh
magpie accounts import <codex|claude|antigravity|factory|<plugin>> <file>... [--yes]
magpie accounts export <codex|claude> [<email>...] [--format sub2api|cliproxyapi] [--to <folder>] [--yes]
```

## Community provider plugins

Many former built-in subscriptions now live as community OpenCode plugins (Cursor, Factory, Kiro, Qoder, WorkBuddy, Zed, and others listed in `AGENTS.md`). The plugin does sign-in, refresh, models, requests, usage and errors.

```sh
magpie plugin                      # installed plugins and sign-in state
magpie plugin add workbuddy        # community plugin by short name
magpie plugin add opencode-gemini-auth
magpie plugin login google-plugin
magpie plugin logout google-plugin
magpie plugin off opencode-gemini-auth
magpie plugin on opencode-gemini-auth
magpie plugin rm opencode-gemini-auth
magpie plugin update
magpie plugin move <subscription>  # migrate a built-in's accounts onto its plugin
```

Browse packages at https://github.com/magpie-community/plugins. Antigravity's community plugin is withdrawn for new installs; existing users keep it, and new users are pointed at Antigravity (local agy CLI) / `@magpie-community/opencode-agy-cli-auth` instead.

## Model catalog tweaks

```sh
magpie models
magpie model price <provider/model> [in,out,cacheRead,cacheWrite]
magpie model context <provider/model> <n>
magpie model output <provider/model> <n>
magpie model api <provider/model> chat|responses|anthropic|gemini|auto
magpie model wire <provider/model> <vendor-name>
magpie model alias <id> <counted-as>
magpie model spec <provider/model> --context 128k --output 16k --vision on
```

## Check what is left

```sh
magpie quota
magpie quota <provider> --json
magpie usage today
```
