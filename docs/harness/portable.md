# Pstack across harnesses

Read this guide once per session when a skill refers to host tools or settings. The
workflow names come from Cursor. Identify the current harness from its tools and
runtime, since the same model can run in several harnesses. Keep the whole plugin
together so skill references, playbooks, and scripts resolve from their original paths.

| Harness | How to translate the workflow |
| --- | --- |
| Cursor or Grok Build | Use the upstream controls the current session exposes and apply the capability guidance to the rest. Pass the model selected by the workflow when launching a worker. The upstream `poteto-agent` default for an otherwise unspecified role is `claude-opus-5-5-xhigh-fast`, where available. |
| Codex | Read [the Codex adapter](codex.md). |
| Claude Code | Read [the Claude Code adapter](claude-code.md). |
| Antigravity | Use the guidance below, including the Antigravity mappings. |
| Other harnesses | Use the capability guidance below. |

## Match the capability

- Resolve a named Pstack skill to `skills/<name>/SKILL.md` in this package and
  read it. Resolve Principle names to `skills/principle-<name>/SKILL.md`. Use
  the current host's invocation syntax when presenting a command to the user.
- Use the current host's file, shell, search, planning, and question tools. Use
  the active workspace's transcript only when the host exposes it and the
  workflow requires it. Use the current forge integration or the workflow's
  documented forge CLI for PR work.
- Start a fresh worker when the workflow calls for an independent result.
  Preserve its tool limits, model requirements, and exact checkout. Start the
  brief with `Read <pstack>/skills/poteto-mode/worker.md before anything else.`
  using the absolute path. Give a `poteto-agent` worker the absolute
  `skills/poteto-mode/SKILL.md` path and the role instructions from
  `agents/poteto-agent.md`. Keep distinct writable worktrees for parallel edits.
- Use only models and effort levels the current host exposes. For
  `inherit-parent` or `auto`, omit the override or use the native inherit
  setting. Keep the upstream `xhigh` ceiling for explicit effort choices.
  Preserve the number of independent runs, context isolation, and actual model
  vendors when a workflow requires them. Use its blocked or skip path when
  those conditions cannot be met.
- Follow the host's permission and invocation controls. For a skill marked
  `disable-model-invocation: true`, prefer explicit selection on hosts
  without a native equivalent. Codex enforces this through
  `agents/openai.yaml`. That policy file is Codex metadata.
- Translate a host-only step only when an exposed tool can preserve its
  behavior and authorization. A Git worktree provides checkout isolation.
  Steps that require a cloud VM, browser recording, an exact PR watch, or a
  scheduled event need those actual capabilities. If one is missing, follow
  the workflow's skip or blocked rule and describe the gap. Keep setup choices
  in the session when the harness has no preference path in this guide or its adapter.

## Antigravity

- Install this checkout as a plugin so its `skills/`, `agents/`, scripts, and
  relative references travel together. For a generic skill installation,
  Antigravity's workspace path is `<workspace>/.agents/skills/` and the shared
  global location is `~/.gemini/config/skills/`. [Antigravity skill discovery](https://antigravity.google/docs/skills)
- Map `Task` to the available Antigravity delegation tool, such as
  `invoke_subagent`. Use a fresh invocation for independent work and native
  worktree isolation when the tool offers it. Pass the actual read/write and
  tool restrictions the workflow requires. Under a supervisor such as T3, use
  the supervisor's delegation tools when available and follow its rules.
  Supply a supported model tier such as `inherit`, `flash`, or `pro` when
  the tool accepts a tier. A tier alone does not establish another model
  vendor. [Antigravity subagents](https://antigravity.google/docs/subagents/)
- In `setup-pstack`, keep the upstream role table and confirmation step.
  Use choices supported by the active delegation tool. Read and write
  `~/.gemini/config/pstack-models.md` in plain Markdown for Antigravity
  preferences. Read it explicitly before selecting roles and write it only
  after the user confirms the choices in setup.
