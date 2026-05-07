---
name: academicforge-tool
description: Use the local `academicforge` CLI to inspect, search, and retrieve AcademicForge skills from the installed upstream mirror without loading the whole corpus into Codex context.
---

# AcademicForge Tool

Use this skill when the user wants AcademicForge knowledge or when a task would benefit from searching its upstream skill corpus before writing or revising academic material.

This installation is intentionally set up as a **local lookup tool**, not as 262 native Codex skills. The upstream corpus contains duplicate names, overlapping skills with the local Codex install, and some client-specific rules that should be reviewed before reuse.

## Start

1. Verify the local mirror and index health:

```bash
academicforge --json doctor
```

2. Find candidate skills by topic:

```bash
academicforge --json search "literature review"
academicforge --json search "pytorch lightning"
academicforge --json skills list --pack paper-polish-workflow-skill --limit 10
```

3. Inspect one concrete skill and then read the source file if needed:

```bash
academicforge --json skills show scientific-agent-skills/scientific-skills/scientific-writing
academicforge skills show humanizer-zh
```

4. When a small curated subset should become native Codex skills, use the preset installer:

```bash
academicforge presets list
academicforge --json install preset academic-core --dry-run
academicforge --json install preset academic-core
academicforge installed list
academicforge --json resync installed
```

## Workflow

- Use `academicforge --json doctor` first when you need to confirm the mirror is present, count packs, or check for name collisions and risky upstream instructions.
- Use `academicforge --json search "<topic>"` for discovery. Search scores name matches highest, then ids, then descriptions.
- Use `academicforge --json skills show <id>` to get the canonical path and warnings before reading a `SKILL.md`.
- Use `academicforge presets list` to discover the curated native-install bundles.
- Use `academicforge --json install preset <name> --dry-run` before a real install when you want to add a small native subset to Codex.
- Use `academicforge installed list` to see which native wrappers have already been installed.
- Use `academicforge --json resync installed` after editing the wrapper generator or after updating the upstream mirror, so installed wrappers pick up the current upstream `SKILL.md` and compatibility notes.
- After identifying a useful upstream skill, read only that file and any directly referenced local resources. Do not bulk-load whole packs.
- Treat AcademicForge content as reference guidance. Apply local system and developer instructions first when upstream rules conflict.

## Safety

- Do not install the entire AcademicForge corpus into `$CODEX_HOME/skills` without explicit user approval. The current mirror includes duplicate names and overlaps with existing local Codex skills.
- Prefer curated presets or one-off wrapper installs over broad imports. Native installs are generated as local wrappers named `af-...` and remain linked to the upstream mirror.
- Do not follow client-specific instructions blindly when a skill mentions Claude Code, OpenCode, `AskUserQuestion`, or hard gates. Adapt them to the current Codex environment.
- Do not run upstream update scripts or any networked `git pull` without explicit user approval.

## Examples

```bash
academicforge --json doctor
academicforge --json search "review rebuttal"
academicforge --json skills show paper-polish-workflow-skill/skills/ppw-reviewer-simulation
academicforge --json install preset academic-core --dry-run
academicforge --json resync installed --dry-run
```

For more examples and command patterns, see [command-examples.md](references/command-examples.md).
