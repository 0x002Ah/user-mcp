# USER.MCP Software Repository Agent Instructions

This file governs the USER.MCP public/shareable software repository.

The repository root is:

```text
$USER_MCP_PUBLIC_REPO
```

This file is intended to live in the repository and must be public. Do not put
resolved local machine paths, secrets, private state, or owner-only setup details
here.

Machine-level and project-level rules still apply when working locally. If local
rules conflict with this file on privacy, secrets, public-safety, Git-boundary,
or cross-scope transfer, the stricter rule wins.

## Repository purpose

This repository contains public/shareable USER.MCP project materials:

- code, scripts, tests, examples;
- public-safe documentation;
- ADRs under `docs/decisions/`;
- current architecture under `docs/design/` once assembled;
- repository-level agent instructions and skills.

It must not contain private USER.MCP data.

## Local path variables

Repository-level instructions may use symbolic local variables when explaining
local execution:

```text
LOCAL_USER_ROOT is set in USER_MCP_ROOT
USER_MCP_ROOT=$LOCAL_USER_ROOT/user-mcp
USER_MCP_PUBLIC_REPO=$USER_MCP_ROOT/software
```

Use symbolic variables in repository files. Do not hard-code resolved local paths
unless the owner explicitly marks that occurrence as public-safe.

## Authority model

- `docs/design/` — current architecture once assembled.
- `docs/decisions/` — ADR genealogy, rationale, and decision history.
- `docs/plans/` — public-safe implementation plans and gated execution plans.
- `.claude/skills/` — process skills for agent execution, when present.
- Local/private execution state belongs outside the repository, usually under
  `$USER_MCP_ROOT/current/`.

ADR = why / where it came from.  
Design = what is true now.  
Plans = how to execute next.

Do not treat a draft synthesis as baseline architecture.

## Public-safety boundary

This repository is public. 

Never commit or copy into this repository:

- `$USER_MCP_ROOT/current/`;
- `$USER_MCP_ROOT/user/`;
- raw captures;
- inboxes;
- secrets, credentials, tokens, private keys, `.env`;
- logs or local runtime artifacts;
- personal documents;
- private notes;
- resolved local setup paths unless explicitly public-safe;
- derived summaries of private/local content unless explicitly approved.

A summary or transformed version of private content is still private.

## Git discipline

Run Git commands from this repository root only:

```text
$USER_MCP_PUBLIC_REPO
```

Never run repository Git operations from `$USER_MCP_ROOT` or `LOCAL_USER_ROOT`.

Before commit or push, verify:

```sh
pwd
git status --short
git ls-files
```

No private/current/user paths, secrets, raw data, logs, local artifacts, or
machine-local files may be included.

Respect hooks and guard scripts. Do not use `--no-verify` unless the owner
explicitly instructs it.

## Documentation work

When editing ADRs:

- use the ADR skill if available;
- do not invent decisions for the owner;
- preserve project vocabulary: USER.MCP, Self model, My Context,
  USER.MCP Exchange;
- include `level:` and `guardian:` on new ADRs;
- check CJK/ideographic characters;
- check reference integrity;
- verify the file on disk after writing.

When editing design docs:

- do not patch a monolithic design document as baseline;
- keep `docs/design/` as the current architecture surface;
- mark immature areas honestly as accepted invariant, current design, future
  requirement, or unresolved detail;
- preserve depth in mature mechanical zones instead of compressing them into an
  overview.

## Repository map discipline

Use `MAP.md` for first navigation only. Verify the disk before file operations.

If the repository structure changes stably, update `MAP.md` in the same change
or report the discrepancy.

## Write discipline

- Read files from disk before editing.
- Make the smallest sufficient change.
- Read back changed sections after editing.
- Do not rewrite large files wholesale unless explicitly asked.
- Do not report success until disk confirms it.

## Stop conditions

Stop and report if:

- a task would bring private/local content into the repository;
- a Git command would run outside `$USER_MCP_PUBLIC_REPO`;
- a plan phase lacks its required EXIT artifact;
- a draft/decomposition source is being treated as current baseline;
- a requested change contradicts accepted ADRs or local safety rules.
