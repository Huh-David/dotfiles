# dotfiles

Personal dotfiles, managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Install

```sh
# 1. Dependencies (macOS)
brew install stow fzf eza bat direnv

# 2. oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 3. zsh plugins
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/Aloxaf/fzf-tab ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/fzf-tab

# 4. Symlink the dotfiles
git clone https://github.com/davidhuh/dotfiles ~/Workspace/dotfiles
cd ~/Workspace/dotfiles
stow zsh vim scripts

# 5. Reload
exec zsh
```

## fzf-tab

Replaces zsh's default tab-completion menu with an [fzf](https://github.com/junegunn/fzf) fuzzy finder.

- Press `Tab` to complete — results open in fzf.
- Press `<` / `>` to switch between completion groups.
- `cd` completions show a directory preview via `eza`.

Load order matters: fzf-tab must come **after** `compinit` and **before**
`zsh-autosuggestions` / `zsh-syntax-highlighting` (both wrap ZLE widgets). In
`zsh/.zshrc` this is handled by the position of `fzf-tab` in the
`plugins=(...)` array, and by setting `fpath` before oh-my-zsh runs `compinit`.

## Inline autocomplete

`zsh-autosuggestions` shows a greyed-out completion ahead of the cursor as you
type, drawn from shell history (falling back to the completion system).

- `→` accepts the whole suggestion; `Ctrl+Space` does the same without moving
  to end-of-line first.
- `Alt+→` accepts one word at a time.

This replaces what Fig used to provide. Fig itself is discontinued — it became
Amazon CodeWhisperer, then Amazon Q, then Kiro CLI. The spec-driven popup menu
of subcommands and flags now lives in [Kiro CLI](https://kiro.dev), which needs
an AWS login and a background daemon; it is deliberately not set up here.
Between `fzf-tab` on `Tab` and history suggestions while typing, most of the
day-to-day Fig behaviour is covered without either.

## Layout

Each top-level directory is a stow package; its contents mirror `$HOME`.

| Package   | Contents    |
| --------- | ----------- |
| `zsh`     | `.zshrc`    |
| `vim`     | `.vimrc`    |
| `scripts` | `.scripts/` |

## Git worktrees: `wt-sweep`

AI agents create a lot of worktrees and rarely remove them. The rules:

1. Worktrees live only in `<repo>/.claude/worktrees/<branch-slug>`. Don't use sibling
   folders, `/tmp` or scratchpads.
2. One worktree = one branch = one PR.
3. Never leave uncommitted changes in a worktree. Commit and push, or discard on purpose.
4. When the PR is merged or closed, the worktree goes. A worktree nobody has touched
   for 7 days goes too, after a backup.
5. Never use `git worktree remove --force` or `git branch -D` unless a person typed it.

`scripts/.scripts/wt-sweep` enforces rule 4 for everything under `~/Workspace`:

```sh
wt-sweep           # dry run: lists what it would do and what it keeps, and why
wt-sweep --apply   # prunes dead entries, removes done and stale worktrees
```

It never touches a main checkout, a locked worktree, or one that a process has as its
working directory. "Idle" means the newer of two things: the last time HEAD moved, and
the last time a modified or untracked file was written.

- **Done** (idle 24h): no modified or untracked files, and the work is on the default
  branch. That means HEAD is in `origin/<default>`, or HEAD is the exact head commit of
  a merged or closed PR, or every commit is patch-equal upstream. It is removed with
  plain `git worktree remove`, and its local branch is deleted.
- **Stale** (idle 7 days), whatever its state: first its full state (local commits,
  staged, unstaged and untracked files) is saved as a commit under
  `refs/wt-backup/<date>/<name>` in the repo. Then it is removed. Its branch is kept.
- Everything else is kept and printed with the reason.

Gitignored files (`node_modules`, `.env`) are deleted with the worktree and are not
part of the backup.

Get a stale worktree back:

```sh
git for-each-ref refs/wt-backup              # list backups in this repo
git worktree add .claude/worktrees/restored refs/wt-backup/<date>/<name>
git -C .claude/worktrees/restored reset HEAD~1   # turn the backup commit back into uncommitted changes
git update-ref -d refs/wt-backup/<date>/<name>   # drop a backup you no longer need
```

Run it daily with launchd (macOS):

```sh
stow launchd    # links ~/Library/LaunchAgents/local.wt-sweep.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.wt-sweep.plist
tail ~/Library/Logs/wt-sweep.log
```
