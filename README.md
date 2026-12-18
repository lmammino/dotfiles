# dotfiles

My personal collection of dotfiles.

## Install

Clone the repo locally with:

```bash
git clone https://github.com/lmammino/dotfiles.git
```

## Shell configuration (Fish shell 🐟)

In order to enable one or more scripts you just need to source them in your
`~/.config/fish/config.fish` config file.

For instance:

```bash
# ~/.config/fish/config.fish

set DOTCONF $HOME/Documents/dotfiles/shell # make sure this matches where you cloned the repo

source $DOTCONF/00_brew.sh
source $DOTCONF/atuin.sh
source $DOTCONF/asdf.sh
source $DOTCONF/beep.sh
source $DOTCONF/clearf.sh
source $DOTCONF/deno.sh
source $DOTCONF/encryption.sh
source $DOTCONF/env.sh
source $DOTCONF/finder.sh
source $DOTCONF/flutter.sh
source $DOTCONF/fuck.sh
source $DOTCONF/git.sh
source $DOTCONF/go.sh
source $DOTCONF/localbin.sh
source $DOTCONF/ls.sh
source $DOTCONF/mp3.sh
source $DOTCONF/nim.sh
source $DOTCONF/node.sh
source $DOTCONF/php.sh
source $DOTCONF/python.sh
source $DOTCONF/ruby.sh
source $DOTCONF/rust.sh
source $DOTCONF/ssh.sh
source $DOTCONF/starship.sh
source $DOTCONF/tailscale.sh
source $DOTCONF/vim.sh
source $DOTCONF/yarn.sh
source $DOTCONF/yazi.sh
source $DOTCONF/zfz.sh
```

## Claude Code status line

[Claude Code](https://code.claude.com) supports a custom status bar that runs
a shell script and displays whatever it prints. The script lives in
[`config/claude/statusline.sh`](config/claude/statusline.sh) and shows the
current model (+ effort), the working directory with its git branch, and the
context-window usage percentage (color-coded).

Running `setup.sh` symlinks it into `~/.claude/statusline.sh`. To activate it
in Claude Code, add the following to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "sh $HOME/.claude/statusline.sh"
  }
}
```

## Atuin config

[Atuin](https://atuin.sh) (shell history) configuration lives in
[`config/atuin/config.toml`](config/atuin/config.toml). Running `setup.sh`
symlinks it into `~/.config/atuin/config.toml`.

## Starship config

[Starship](https://starship.rs) (prompt) configuration lives in
[`config/starship/starship.toml`](config/starship/starship.toml). Running
`setup.sh` symlinks it into `~/.config/starship.toml`.

The Google Cloud segment is hidden by default and never shows the account
email. To show it in a project, set `CLOUDSDK_CORE_PROJECT` there, for example
with a `mise.toml` in the project root:

```toml
[env]
CLOUDSDK_CORE_PROJECT = "your-gcp-project-id"
```

## Contributing

Everyone is very welcome to contribute to this project. You can contribute just
by submitting bugs or suggesting improvements by
[opening an issue on GitHub](https://github.com/lmammino/dotfiles/issues).

You can also submit PRs as long as you adhere to the code standards and write
tests for the proposed changes.

## License

Licensed under [MIT License](LICENSE). © Luciano Mammino.
