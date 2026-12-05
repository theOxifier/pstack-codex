# Harness compatibility

This is the complete Pstack plugin adapted in place. `skills/` is the only skill tree.
All upstream skills, including `poteto-mode`, `swarm`, setup, principles, playbooks, scripts,
and references remain available under their original names and paths.

The [harness guide](docs/harness/portable.md) selects the runtime translations.

- Host-dependent entrypoints point to the guide. Skill frontmatter, playbooks, scripts,
  references, and workflow bodies retain their upstream text.
- The shared worker agent inherits its parent's model unless the caller overrides it.
  Antigravity rejects the original static Cursor model slug. The workflows still choose
  their per-role defaults, including the original Cursor default when a worker role has
  no other choice.
- The 59 upstream explicit-only skills retain their Cursor flag and Codex
  `agents/openai.yaml` policies. `setup-pstack` keeps its upstream automatic behavior.
- [Codex](docs/harness/codex.md) and [Claude Code](docs/harness/claude-code.md) keep
  their native tool, model, path, and transcript mappings. Antigravity uses native
  delegation and its own Pstack model preferences. Other clients use the guide to
  match available capabilities and honor the upstream skip or blocked rules.

The portable root `plugin.json` packages the entire skill tree. The upstream
`.cursor-plugin/plugin.json` stays in place, and the Claude manifest adds native
plugin discovery. Codex and Claude Code can read the same local marketplace at
`.claude-plugin/marketplace.json`, which points to this checkout's root. Installation
stays opt-in, and the package retains upstream attribution and license.

`upstream.json` pins the original monorepo revision and Pstack-only history revision. `main`
contains that extracted source history. Review with `git diff main -- skills/ agents/ docs/`
and use `git log --follow -p -- skills/<name>/SKILL.md` for a skill's original history.
For updates, follow [SYNC.md](SYNC.md): replay each `pstack/`-only patch in order, preserving
the upstream author, author date and full message. Commit harness adaptations and sync
metadata separately. Never merge the whole monorepo into this repository.

Loader and manifest checks establish discovery. A workflow that needs delegation,
independent review, a browser, or another external service needs an end-to-end check
in the intended harness.
