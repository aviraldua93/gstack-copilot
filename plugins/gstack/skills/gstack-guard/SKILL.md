---
name: guard
description: |
  Full safety mode: destructive command warnings + directory-scoped edits.
  Combines /careful (warns before rm -rf, DROP TABLE, force-push, etc.) with
  /freeze (blocks edits outside a specified directory). Use for maximum safety
  when touching prod or debugging live systems. Use when asked to "guard mode",
  "full safety", "lock it down", or "maximum safety". (gstack)
---
<!-- AUTO-GENERATED from SKILL.md.tmpl — do not edit directly -->
<!-- Regenerate: bun run gen:skill-docs -->
> **Safety Advisory — not enforced on GitHub Copilot CLI:** advisory, not blocked. GitHub Copilot CLI runs no gstack safety hooks, so nothing stops a command automatically. On Claude Code this skill's hooks check bash commands for destructive operations (rm -rf, DROP TABLE, force-push, git reset --hard, etc.) before execution, and check PowerShell operations for safety, and verify file edits are within the allowed scope boundary before applying, and verify file writes are within the allowed scope boundary before applying, and check NotebookEdit operations for safety; here, do those checks yourself: always pause and verify before executing potentially destructive operations. If uncertain about a command's safety, ask the user for confirmation before proceeding.


# /guard — Full Safety Mode

Activates both destructive command warnings and directory-scoped edit restrictions.
This is the combination of `/careful` + `/freeze` in a single command.

**Dependency note:** This skill references hook scripts from the sibling `/careful`
and `/freeze` skill directories. Both must be installed (they are installed together
by the gstack setup script).

## Setup

Turn on every destructive-command check for this session, in Codex and in
subagents too; pass on what it says if it isn't `CAREFUL_SESSION=on`:
```bash
[ -d "${GSTACK_ROOT:-/-}/bin" ]&&[ -d "$GSTACK_ROOT/lib" ]||{ _r=~/.copilot/skills/gstack;[ -d "$_r/bin" ]||_r=$(git rev-parse --show-toplevel 2>/dev/null)/.copilot/skills/gstack;[ -d "$_r/bin" ]||{ echo "gstack: no install found (tried $_r). Fix: ./setup --host copilot from your gstack checkout; ./setup --status shows it.">&2;exit 1;};GSTACK_ROOT=$_r;}
bash "$GSTACK_ROOT/careful/bin/careful-session.sh" on
```

Ask the user which directory to restrict edits to. Use AskUserQuestion:

- Question: "Guard mode: which directory should edits be restricted to? Destructive command warnings are now on. Files outside the chosen path will be blocked from editing."
- Text input (not multiple choice) — the user types a path.

Once the user provides a directory path:

Set the user-selected boundary with the shared writer, which resolves a physical absolute path and serializes replacement with investigation cleanup:
```bash
[ -d "${GSTACK_ROOT:-/-}/bin" ]&&[ -d "$GSTACK_ROOT/lib" ]||{ _r=~/.copilot/skills/gstack;[ -d "$_r/bin" ]||_r=$(git rev-parse --show-toplevel 2>/dev/null)/.copilot/skills/gstack;[ -d "$_r/bin" ]||{ echo "gstack: no install found (tried $_r). Fix: ./setup --host copilot from your gstack checkout; ./setup --status shows it.">&2;exit 1;};GSTACK_ROOT=$_r;}
bash "$GSTACK_ROOT/freeze/bin/freeze-state.sh" set "<user-provided-path>"
```

On helper failure, do not claim the boundary is active. Preserve the state and report recovery; never bypass the shared writer with a direct write or deletion.

Tell the user:
- "**Guard mode active.** Two protections are now running:"
- "1. **Destructive command guard** — rm -rf, SQL DELETE and DROP TABLE, force-push, etc. warn before executing (overridable); catastrophic shapes (recursive delete of /, ~ or a system folder, force-push to main or the default branch, wiping a disk) are hard-denied"
- "2. **Edit boundary** — file edits restricted to `<path>/`. Edits outside this directory are blocked."
- "To remove the persistent edit boundary, run `/unfreeze`. Ending the session stops its hooks but does not delete that boundary."
- Who the edit boundary restricts: this session only when the helper printed `FREEZE_SCOPE=session`, every session without its own when it printed `shared`. Pass on any `FREEZE_NOTE`.

## What's protected

See `/careful` for the full list of destructive command patterns and safe exceptions.
Its SQL rule applies here too: get a yes before any SQL that deletes rows, with
or without a `WHERE`, through any tool. The hook never sees database or MCP tools,
or SQL in a file.
See `/freeze` for how edit boundary enforcement works.
