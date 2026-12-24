# krasi-mods: model-guard

**Decide, by rule, which model each Claude Code subagent runs on.**

For Claude Code users whose sessions start many subagents and who want, say, small requests lifted to
a stronger model, or subagents kept off the main model unless a call names one. It does nothing until
you configure it.

[![latest release](https://img.shields.io/github/v/release/KrasimirKralev/krasi-mods)](https://github.com/KrasimirKralev/krasi-mods/releases/latest)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<p align="center">
  <img src="assets/model-guard-flow.svg" width="880"
       alt="Three Agent calls. haiku matches the rule haiku to sonnet and runs on sonnet. No model, or inherit, takes the default and runs on sonnet. opus matches no rule and runs on opus.">
</p>

`krasi-mods` is a marketplace of small mods (Claude Code plugins that run code inside it).
model-guard is the first. Unofficial; not affiliated with Anthropic.

> Want **one** model for every subagent? You don't need this plugin: set `CLAUDE_CODE_SUBAGENT_MODEL`
> and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (forks, and skills that run in a subagent with
> `model: inherit`, still run on their parent's model). model-guard is for rules.

## What it does for you

- **A default** for subagents whose call names no model.
- **Rules** that swap a requested model for another, matched by regular expression, first match wins.
- **Forks**, if you like, refused, since a fork always runs on your main model.
- **Nothing by surprise:** with empty settings every spawn runs as it would without the mod.
- **Short enough to read.** One file. It hooks `agent.spawn` and `session.start` and writes one log
  line when a setting is broken; no files, processes or network.

## Install

One command from your shell, with a first setting (this `--marketplace` flag needs Claude Code
2.1.292 or later):

```sh
claude plugin install model-guard --marketplace KrasimirKralev/krasi-mods --config default=sonnet
```

Or inside a Claude Code session, on any version model-guard supports:
`/plugin install model-guard --marketplace KrasimirKralev/krasi-mods`,
then set the `model-guard` rows in `/config`. The install may say options are not set yet; that is
fine, since empty means off.

A mod is code that runs with your permissions. To see what this one hooks and calls before you install
it, clone the repository and run `claude plugin validate plugins/model-guard`.

## First use

Set a rule, in `/config` or from a shell:

```sh
echo '{"rules": "[{\"match\": \"haiku\", \"model\": \"sonnet\"}]"}' \
  | claude plugin configure model-guard@krasi-mods --values-stdin
```

```text
Configuration saved. Restart Claude Code to apply it.
```

Restart, start a subagent, and it runs on the model your rules pick. If a setting is broken, a dim
`model-guard: …` line at the start of the session says what is wrong.

| The Agent call asks for | Claude Code alone runs | With `default` = `sonnet` and the rule above |
|---|---|---|
| no model | the agent definition's model, else `CLAUDE_CODE_SUBAGENT_MODEL`, else the main model | `sonnet` |
| `inherit` | the main model | `sonnet` |
| `haiku` | `haiku` | `sonnet` |
| `opus` | `opus` | `opus` |
| a fork | the main model | the main model (or refused, with `forks` = `deny`) |

## Settings

| Row in `/config` | Empty (the default) | Set |
|---|---|---|
| `model-guard.default` | Claude Code decides, as without the mod | The model for a call that names none (leaves `model` out, or passes `inherit`): an alias such as `sonnet`, a full model id, or `inherit` for the main model |
| `model-guard.rules` | No rules | A JSON array of `{"match": "<regex>", "model": "<alias or id>"}`, checked in order against the model a call names |
| `model-guard.forks` | `passthrough`: a fork starts | `deny`: a fork is refused, so the caller starts a regular subagent instead |

Two recipes, both covered by tests:

```json
{ "default": "sonnet" }
```

```json
{ "rules": "[{\"match\": \"haiku\", \"model\": \"sonnet\"}]" }
```

The first keeps subagents off your main model unless the call names one. The second lifts every haiku
request, alias or full id, to sonnet.

## How a spawn is decided

1. **A workflow script's agents** pass through untouched. Claude Code lets a hook refuse one, never
   change it.
2. **A fork** always runs on the main model. With `forks` set to `deny`, it is refused.
3. **A call that names no model** gets `default`, when it is set.
4. **A call that names a model** gets the `model` of the first rule whose `match` fits
   (case-insensitive). When no rule fits, it keeps what it asked for.
5. **If `rules` is broken** (not JSON, not an array, a rule without `match` or `model`, a bad regular
   expression), no rule applies. One broken rule turns them all off, so that a later catch-all never
   takes the requests the broken rule was meant to answer.

## Requirements and limits

- Claude Code **2.1.287 or later** in the terminal (2.1.286 in the desktop app), where mods are on by
  default. The tests pass on 2.1.357.
- **`default` also overrides the `model:` line in an agent's own definition**, because the model a mod
  sets counts as the call's own.
- Claude Code does not call a mod for every kind of subagent, and a workflow script's agents cannot be
  changed.
- It cannot give a subagent a model your account or provider does not offer.
- Mods can be turned off (`--safe-mode`, `disableAllHooks`, or your organization's policy); then
  model-guard does nothing.

## Uninstall

```sh
claude plugin uninstall model-guard@krasi-mods
claude plugin marketplace remove krasi-mods
```

## Contributing

Issues and pull requests are welcome; [CONTRIBUTING.md](CONTRIBUTING.md) says how to run the tests.
Changes are in the [changelog](CHANGELOG.md).

## How it was built

model-guard began in October 2026 as a private mod with one hard-coded routing policy, written with Claude Code
against its function-hooks API. This public version replaces that policy with three `/config` settings, ships with no
policy at all, and adds tests for setting parsing, broken input and rule order, run by `claude plugin test`.

## License

[MIT](LICENSE). Built on Claude Code's plugin and mods APIs.

More from [@KrasimirKralev](https://github.com/KrasimirKralev): [Harvest Hollow](https://github.com/KrasimirKralev/harvest-hollow),
a co-op farming game you play in the browser.
