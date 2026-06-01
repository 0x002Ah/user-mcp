# USER.MCP Software Repository Map

This file maps the USER.MCP public/shareable software repository.

It is for first navigation only. It is not proof of current state and not
authority over rules. Before file operations, verify the disk with `ls`,
`test -e`, `find`, or `cat`.

## Repository root

```text
$USER_MCP_PUBLIC_REPO
```

This directory is the Git root for the public/shareable USER.MCP repository.

## Expected top-level layout

```text
$USER_MCP_PUBLIC_REPO/
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
├── MAP.md
├── README.md
├── LICENSE
├── LICENSE-DOCS.md
├── NOTICE
├── docs/
├── scripts/
├── tests/
├── examples/
└── .claude/
```

## Expected scripts layout

```text
scripts/
├── precommit_guard.sh
└── install_hooks.sh
```

- `scripts/precommit_guard.sh` — pre-commit safety guard (hard-blocks
  private subtrees, secret-like filenames, files >1 MiB).
- `scripts/install_hooks.sh` — installs the guard into `.git/hooks/`.
  Must be run from inside the public software repo, after `git init`.

Some directories may not exist yet. Verify the disk before assuming presence.

## Expected docs layout

```text
docs/
├── decisions/
├── design/
├── plans/
└── ext-recs/
```

- `docs/decisions/` — ADRs, genealogy, rationale.
- `docs/design/` — current architecture once assembled.
- `docs/plans/` — public-safe execution plans.
- `docs/ext-recs/` — external recommendations / reference materials. Public-safe; not authority.

## Expected skill layout

```text
.claude/
└── skills/
```

Known intended skill:

```text
.claude/skills/writing-adrs/SKILL.md
```

## Public-safety reminder

This repository is public. It must not contain:

- current/local coordination state;
- private USER.MCP data;
- raw captures;
- inboxes;
- secrets;
- logs;
- local runtime artifacts;
- personal documents;
- hard-coded resolved local paths unless explicitly public-safe.

## Map maintenance

If the repository structure changes stably, update this map in the same change
or report the discrepancy if you can not resolve it.

Do not create extra maps automatically unless repeated navigation requires it or
the owner asks. Maps record observed disk facts; they are not rule authority.
