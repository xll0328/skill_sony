# skill_sony

Personal Codex skill mirror for Sony.

Synced on 2026-05-07 from the local Codex installation on macOS.

## Layout

- `skills/` - main local skills from `~/.codex/skills`.
- `plugin-skills/github/` - GitHub plugin skills from the installed GitHub plugin cache.
- `extras/pua-codex/` - extra PUA package skill entrypoints, including language variants not exposed by the main `~/.codex/skills` symlink.

## Current Inventory

- Main skills: 92 `SKILL.md` files.
- GitHub plugin skills: 4 `SKILL.md` files.
- PUA package entries: 3 `SKILL.md` files.

The main `skills/pua` directory is stored as real files, not as the original absolute symlink. Broken auxiliary symlinks inherited from local AcademicForge skill folders were removed from this mirror because they pointed at unavailable `/data/sony/...` paths.

## Restore

To restore the main skill set onto a Codex machine:

```bash
rsync -a skills/ ~/.codex/skills/
```

Plugin skills normally belong to their plugin cache, so keep `plugin-skills/github/` as a reference unless you are rebuilding that plugin installation manually.

