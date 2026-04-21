# claude

My personal user-level [Claude Code](https://claude.com/claude-code) config.

## Tracked files

- `CLAUDE.md` — global coding directives (applied to every project unless overridden by a project-level `CLAUDE.md`)
- `settings.json` — user-level harness settings

## Layout

The canonical copies live in this repo. `~/.claude/CLAUDE.md` and `~/.claude/settings.json` are symlinks pointing here.

## Install on a new machine

```sh
mkdir -p ~/gitroot/github.com/greggkp
git clone git@github.com:greggkp/claude.git ~/gitroot/github.com/greggkp/claude

# back up anything already there, then symlink
mkdir -p ~/.claude
[ -e ~/.claude/CLAUDE.md ] && mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak
[ -e ~/.claude/settings.json ] && mv ~/.claude/settings.json ~/.claude/settings.json.bak
ln -s ~/gitroot/github.com/greggkp/claude/CLAUDE.md ~/.claude/CLAUDE.md
ln -s ~/gitroot/github.com/greggkp/claude/settings.json ~/.claude/settings.json
```
