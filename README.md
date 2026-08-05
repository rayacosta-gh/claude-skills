# claude-skills

Personal Claude Code skills, kept in a real repo for version history instead of relying on Dropbox alone.

## Usage

Each skill lives in its own directory with a `SKILL.md`. To use one, symlink it into `~/.claude/skills/`:

```
git clone https://github.com/rayacosta-gh/claude-skills.git
ln -s "$(pwd)/claude-skills/<skill-name>" ~/.claude/skills/<skill-name>
```

## Skills

- **git-workflow** — branch → PR → squash-merge workflow, plus fixes for the GH007 noreply-email push rejection and stale local remote-tracking branches after a merge.
