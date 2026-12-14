# goatty plugin template

Start here to build a plugin for [goatty](https://github.com/goatty-dev/goatty), the batteries-included terminal. This repository is a complete, working plugin for [fd](https://github.com/sharkdp/fd): copy it, then replace fd with your tool.

A goatty plugin is one declarative file, [`plugin.toml`](plugin.toml), plus optional shell files (zsh, and PowerShell for Windows). It tells goatty:

- **what to download**: release archives pinned by sha256, installed into goatty's own directory (never system-wide, never sudo) and put on `PATH` only in goatty shells;
- **which settings to show**: each option with a label and a plain-words explanation, rendered as toggles, choices, steppers or text fields on goatty's Plugins settings page;
- **zsh plugins**: a package can be a zsh script goatty sources (a distribution's copy first), loaded in the shell's startup at the slot you choose (`zsh.load`) and after the plugins you name (`zsh.after`);
- **how settings reach the tool**: aliases, environment variables, a generated config file, or (only when needed) a small zsh file (and a `.ps1` for goatty's PowerShell on Windows);
- **palette commands and snippets**: tasks people would otherwise look up, with typed inputs, run in the focused pane or in a split or tab of their own;
- **scripts**: the plugin's own helper scripts, put on `PATH` in goatty shells (`[[script]]`, one per OS: a `#!` script for Linux and macOS, a `.ps1` for Windows).

goatty shows users all of this before installing: the downloads with their checksums, the permissions with your explanations, and the full text of any shell code.

## Files

```
plugin.toml                    the manifest (every field explained in comments)
scripts/                       optional helper scripts on PATH ([[script]]; none in this example)
zsh/init.zsh                   optional shell code (here: the `fcd` helper; pwsh/init.ps1 for Windows)
showcase.toml                  how the galleries show it: section and examples with real output
.github/workflows/validate.yml CI: validate, render, check downloads, zsh -n
.claude/skills/create-goatty-plugin/SKILL.md   a Claude Code skill that builds a plugin with you
```

## Workflow

```sh
# The authoring tool (one-time):
cargo install --git https://github.com/goatty-dev/goatty --locked goatty-plugin

# 1. Describe your tool in plugin.toml. For each release asset:
goatty-plugin hash https://github.com/OWNER/REPO/releases/download/vX/tool-x86_64-unknown-linux-musl.tar.gz
#    → sha256, size, and the executables inside (for `bin` and `root`).
#    Compare the sha256 with upstream's (GitHub lists a sha256 digest per asset).

# 2. Check it:
goatty-plugin validate .            # every problem, with its location
goatty-plugin render . --set hidden=on   # the zsh code and files goatty generates
goatty-plugin check-downloads .     # every asset downloads and matches

# 3. Show how it's used, with real output (see "Showcase" below):
goatty-plugin showcase capture --type "fd main" -- fd main   # a ready-to-paste [[example]]
goatty-plugin showcase check showcase.toml
goatty-plugin showcase preview showcase.toml

# 4. Try it in goatty (on the machine running goattyd):
goattyd plugin validate .           # the checks of the goattyd you run, and its plan (goatty after 0.4.5)
goattyd plugin install --path .     # shows the install plan, marked "local, unverified"
goattyd plugin set fd hidden on     # or use Settings → Plugins
goattyd plugin uninstall fd
```

### Just your own scripts?

For helpers you write for yourself, you don't need this template or a registry: a *personal plugin* is enough.

```sh
goattyd plugin create my-tools --script ./upload   # writes ~/.config/goatty/plugins/my-tools, installs it
goattyd plugin validate my-tools                   # after you edit it: check it, see the plan
goattyd plugin reload my-tools                     # then review the diff and install it
goattyd plugin share my-tools                      # every host that follows your shared config gets it
```

A coding agent can do all of this for you: without a terminal, `create` and `reload` stop before installing, and `goatty open goatty://plugins/my-tools` shows you the review in goatty, where you approve it with one click. Don't put passwords or tokens in an ordinary setting (settings are stored as plain text and shared with your other hosts): use a `type = "secret"` setting (goatty 0.4.6 or newer), which goatty keeps on each host in a file only you can read and hands your script as a path. For older goatty builds, use a `path` setting that points at a file only you can read (`chmod 600`).

Settings → Plugins marks it **Personal**, with **Reload** and **Open folder**. A shared personal plugin travels as text inside goatty's signed shared config (at most 48 KiB, no downloads), and each host reviews it once before it runs there. Scripts are per OS: if your other machines run Windows or macOS, give them their own `[[script]]` (see `plugin.toml`).

Using Claude Code? Open this repository and ask it to "create a goatty plugin for <tool>": the bundled skill (`.claude/skills/create-goatty-plugin`) knows the format, the rules and the checks.

## Showcase

[`showcase.toml`](showcase.toml) is how goatty's website and Settings → Plugins → Browse show your plugin: its gallery section (`files`, `git`, `languages`, `data`, `shell` or `system`) and 1–4 examples, each what you type (or the keys you press), what it does in a few plain words, and what the terminal prints back. It only describes the plugin; it never changes what gets installed. Without one, the plugin lands under "More tools" with no examples.

Use real output: `goatty-plugin showcase capture -- <command>` runs the command on a terminal and turns its colors into the showcase's markup (the 16 terminal color names, so every gallery can use its own theme). Run it in an example folder, keep it to what the plugin's default settings do, and leave out personal data. The file explains every field in comments; the registry's [CONTRIBUTING.md](https://github.com/goatty-dev/goatty-registry/blob/main/CONTRIBUTING.md#3-showcase) has the rules.

## Publishing

Plugins reach users through a registry. To get into the official one, open a pull request against [goatty-registry](https://github.com/goatty-dev/goatty-registry) that adds your plugin as `plugins/<id>/<version>/` (this directory's `plugin.toml` and `zsh/`, without `.github`, `.claude` or this README) and its showcase as `plugins/<id>/showcase.toml`, next to the version directories. Its [CONTRIBUTING.md](https://github.com/goatty-dev/goatty-registry/blob/main/CONTRIBUTING.md) has the rules; maintainers review against [REVIEW.md](https://github.com/goatty-dev/goatty-registry/blob/main/REVIEW.md) and sign the index.

## What makes a good plugin

- **Approachable settings.** Pick the 4–10 options that matter. Labels are short; `help` explains the effect for someone who has never used the tool. Prefer `choice` over free text.
- **Good defaults.** A fresh install should feel right without touching anything.
- **Declarative first.** Aliases, environment variables and config files are generated and quoted by goatty. Shell code is for tools that need it (like `zoxide init`), and must be small, quiet and fast.
- **Honest permissions.** Explain in `[permissions]` why the plugin needs to run programs or shell code.
- **Pinned and static.** Official releases, at least two weeks old, musl builds on Linux when available.

## License

This template is MIT OR Apache-2.0. Your plugin can use any license; the tool it installs keeps its own.
