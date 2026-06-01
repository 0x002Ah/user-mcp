# Claude Code adapter for USER.MCP software repository

This file is the Claude Code-specific adapter for the USER.MCP software
repository.

It is **not** the primary contract. Read `AGENTS.md` first. When operating
locally, also obey the machine-level and project-level `AGENTS.md` files.

If this file conflicts with `AGENTS.md`, `AGENTS.md` wins. Privacy, secrets,
public-safety, Git-boundary, and cross-scope transfer rules always remain strict.

## How to operate

- Work from the repository root: `$USER_MCP_PUBLIC_REPO`.
- Before editing, read the target file from disk.
- After editing, read back the changed section from disk.
- Use `MAP.md` for first navigation only; verify disk state before file
  operations.
- Before any Git operation, verify `pwd`, then run `git status --short` and
  `git ls-files`.
- Do not copy from `$USER_MCP_ROOT/current/`, `$USER_MCP_ROOT/user/`,
  `Transfer/`, legacy workspaces, or personal directories into this repository
  unless explicitly authorized and public-safe.

## Claude Code-specific rules

- Do not run Git from `$USER_MCP_ROOT` or `LOCAL_USER_ROOT`.
- Do not treat draft synthesis files as baseline architecture.
- Use available skills for structured tasks such as ADR writing/review.
- Do not invent owner decisions.
- Keep reports short: files changed, checks performed, blockers.
