# My Public DOTfiles

Managed with [chezmoi](https://chezmoi.io/).

## Installation

If it's a fresh PC:
```shell
sh -c "$(curl -fsLS chezmoi.io/get)" -- init --apply IonBazan
```

If you already have `chezmoi` installed:
```shell
chezmoi init --apply IonBazan
```

There are a few `scripts` that set up additional packages and settings.
While they are quite helpful, you might choose to opt out using:

```shell
chezmoi init --apply IonBazan -x scripts
```

You will be asked some questions in order to customize your installation. Hit <kbd>Enter</kbd> for default value.

Run `p10k configure` to install missing terminal fonts.

## Content

It currently configures following:

- Git
- zsh with plugins and themes
- [Powerlevel10k](https://github.com/romkatv/powerlevel10k)
- some Mac OS settings
- installs [brew](https://brew.sh/)
- installs essential brew packages
- SSH client config (`~/.ssh/config`)
- Vim (`~/.vimrc`)
- Global instructions for AI coding agents (Claude Code, Codex, Gemini) - see [AGENTS.md](home/dot_agents/AGENTS.md)

Currently macOS only.

### Git settings

There are following git config files created:

- `~/.gitconfig` - global git settings, includes using `delta` as diff tool, colors, default branch and GPG key config,
uses personal email by default
- `~/.gitconfig_work` - only applied for git repositories located in `~/work/$work_dir/` directory - uses work email
instead of the personal one
- `~/.gitignore` - global git ignore file - applies to all repositories and includes system and IDE files

### AI agent settings

[`home/dot_agents/AGENTS.md`](home/dot_agents/AGENTS.md) is deployed to `~/.agents/AGENTS.md` and holds global
instructions for coding agents (code style, git, and writing conventions).
`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.gemini/GEMINI.md` are symlinked to it, so all three tools
share the same instructions.

Skills live in a separate [skills](https://github.com/IonBazan/skills) repository, cloned to `~/.local/share/skills`.
It's linked to `~/.agents/skills` for Codex and Gemini, and to `~/.claude/skills/ionbazan` for Claude Code, which loads it
as a plugin. New skills are picked up without changing this repo.

The [`AGENTS.md`](AGENTS.md) at the repo root is separate: it only describes this repo for agents working
on it directly, and lives outside the `home/` source root, so it is never deployed or synced to any machine.
