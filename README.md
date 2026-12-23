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

In that case install `git-delta` yourself, Git uses it to show diffs.

You will be asked some questions in order to customize your installation. Hit <kbd>Enter</kbd> for default value.

Install the font used by the prompt and select `MesloLGS NF` in your terminal:

```shell
brew install --cask font-meslo-for-powerlevel10k
```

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
- `~/.gitconfig.local` - optional machine-specific settings, loaded last and not managed by chezmoi
- `~/.gitignore` - global git ignore file - applies to all repositories and includes system and IDE files

### Shell settings

`~/.zshrc` is the same on every machine. Put anything specific to one machine, such as nvm, SDKMAN or lines added by
installers, in `~/.zshrc.local`. It's loaded last and isn't managed by chezmoi.

`~/.zprofile`, `~/.hash.zsh`, `~/.ssh/config` and `~/.claude/settings.json` are only created when missing. You can edit them
freely, but later changes in this repo have to be copied over by hand.

### AI agent settings

[`home/dot_agents/AGENTS.md`](home/dot_agents/AGENTS.md) is deployed to `~/.agents/AGENTS.md` and holds global
instructions for coding agents (code style, git, and writing conventions).
`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.gemini/GEMINI.md` are symlinked to it, so all three tools
share the same instructions.

Skills live in a separate [skills](https://github.com/IonBazan/skills) repository, cloned to `~/.local/share/skills`.
It's linked for each agent, so new skills are picked up without changing this repo:

- `~/.claude/skills/ion` for Claude Code, which loads it as a plugin
- `~/.agents/skills/ion` for Codex
- `~/.gemini/skills` for Gemini, which doesn't look into nested directories

For Claude Code and Codex, only the `ion` link is managed. Skills from other sources can be installed next to it, for
example with `npx skills add <repo> -g`. They stay out of the skills repository and `chezmoi apply` leaves them alone.

`~/.gemini/skills` is linked as a whole, so anything installed there ends up in the skills repository. Use `~/.agents/skills`
for other skills instead, Gemini reads it too.

The [`AGENTS.md`](AGENTS.md) at the repo root is separate: it only describes this repo for agents working
on it directly, and lives outside the `home/` source root, so it is never deployed or synced to any machine.
