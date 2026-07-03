# dotfiles

Configs for [Zed](https://zed.dev), [Ghostty](https://ghostty.org), and [Starship](https://starship.rs), tracked directly in `~/.config` with a whitelist `.gitignore`. Zed extensions auto-install via `auto_install_extensions` in `zed/settings.json`.

## Setup on a new machine

`~/.config` already exists, so clone into it in place:

```bash
cd ~/.config
git init -b main
git remote add origin https://github.com/kanatamon/dotfiles.git
git fetch origin
git checkout -f origin/main -- .
git branch --set-upstream-to=origin/main main
git reset origin/main
```

Then just `git pull` / `git push` to sync.
