---
name: writing-adrs
description: >-
  Creates and reviews Architecture Decision Records (ADRs) for the USER.MCP project
  in the established UM-ADR format. Use when the user asks to write, draft, add, renumber,
  or review an ADR, fix an ADR's structure, record a decision/invariant, or check ADR
  cross-reference integrity. Enforces the project vocabulary (Self model / My Context /
  USER.MCP Exchange), the invariant-level tag (system / meta-process / owner-contract),
  required sections, reference integrity, and a CJK-character check. Does not invent
  decisions; it formats and verifies decisions the user has made.
---

# Writing UM-ADRs (USER.MCP)

Procedure for producing an ADR that matches the project's established form. This skill encodes the form refined across UM-ADR-0000…0012 so it need not be re-derived each time. It is a **process** aid (UM-ADR-0011): it shapes how the ADR is written; a separate gate/review still checks the result.

## Before writing — gather, do not invent

An ADR records a decision the **user** has made. Do not fabricate the decision, its rationale, or its trade-offs. If the decision, its trigger, or its scope is unclear, ask the user one focused question rather than guessing. Formatting ≠ deciding.

## Required structure

Every UM-ADR has:

1. **Title** — `# UM-ADR-NNNN — <short decision statement>` (or `NNNN.M` for a clarification subordinate to a parent).
2. **Header block** (bullet list):
   - `Статус:` Accepted | Proposed | Superseded (+ activation milestone if deferred).
   - `Тип:` short nature (invariant / clarification / retractable invariant / meta-process / owner-contract / ...).
   - `Уровень:` **`level: system` | `level: meta-process` | `level: owner-contract`** plus **`guardian: machine` | `discipline-contour` | `owner`** (per UM-ADR-0010 — both mandatory on new ADRs). Guardian usually maps from level (system→machine, meta-process→discipline-contour, owner-contract→owner) but is a separate field: a system invariant with no mechanical check yet may temporarily carry `guardian: discipline-contour` or `owner` — that mismatch is a useful signal, not a bug.
   - `Дата:`
   - `Происхождение:` if migrated from PKMS — cite old number and term-mapping.
   - `Связанные:` / `Родитель:` — related ADRs by number.
3. **Контекст** — the problem/tension this decision resolves. What was unclear or at risk without it.
4. **Решение** — the decision itself, stated so it can be checked later.
5. **Последствия** — `Положительные` / `Цена / на что смотреть` / `Нейтральные`. The cost section is not optional — an ADR without honest costs is incomplete.
6. **Заметки / activation** — forward-looking notes, triggers, milestone activation if deferred.

Clarifications (`NNNN.M`) are subordinate documents under a parent ADR — same structure, plus a `Для кого:` line naming the misreading they prevent. Do not create a new top-level ADR for what clarifies an existing one.

## Project vocabulary — enforce, do not auto-replace

Use the canonical vocabulary (UM-ADR-0000). When migrating or referencing, resolve by **meaning**, never blind find-replace:

- **USER.MCP** — the project.
- **Self model** — the core / source of truth (the user's model of self and world).
- **My Context** — the product for the human (views).
- **USER.MCP Exchange** — the product for agents (command contour + exchange contract).
- Agent memory — **any provider**, out-of-scope (not just `memory.md`).
- "PKMS" in legacy text → resolve per context: the project → USER.MCP; the user-facing product → My Context; the core model → Self model. A single blind replace will be wrong somewhere — read each occurrence.

## Level tag (UM-ADR-0010) — choose by guardian, not topic

- `system` — an invariant of USER.MCP; guarded mechanically (verification contour / CI).
- `meta-process` — how the system is built; transferable to any project; guarded by the discipline contour.
- `owner-contract` — the owner's contract with their own process; **no external guardian** — only the owner's honesty. Make such ADRs especially visible.

## Don't-proliferate rule

One ADR per distinct decision. If the thought clarifies an existing decision → it is a clarification (`NNNN.M`) under that parent, not a new ADR. If several thoughts share one invariant → one ADR with sections, not several. Apply the user's own test: "does this introduce a separate invariant, or is it a facet of an existing one?"

## After writing — verification checklist (run every time)

1. **CJK check** — scan the file for stray CJK/ideographic characters (they slip in during generation):
   `grep -nP '[\x{3000}-\x{9fff}]' <file>` → must be empty. If found, fix before delivering.
2. **Reference integrity** — every `UM-ADR-NNNN` reference points to an ADR that exists on disk:
   `grep -rn 'UM-ADR-' docs/decisions/` and confirm no reference targets a missing number.
3. **Level + guardian tags present** — new ADRs carry both `level:` (system / meta-process / owner-contract) and `guardian:` (machine / discipline-contour / owner).
4. **Cost section present** — `Последствия` includes an honest "Цена / на что смотреть".
5. **Vocabulary consistent** — Self model / My Context / USER.MCP Exchange used correctly; no stray "PKMS" except in `Происхождение`/legacy citations.
6. **On-disk verification** — after writing, confirm the file is actually on disk with the intended content (`cat <file> | head`), not merely reported written. (Sandbox/self-report mismatch has happened; trust the disk, not the report.)

## Renumbering / migration

When migrating an ADR (e.g. PKMS → UM-ADR), renumber per the registry in UM-ADR-0000, and **verify terms by meaning** (see vocabulary). Renumbering is deliberate, never `sed`. Update the origin line to cite the old number.

## What this skill does NOT do

- Does not decide anything for the user (formatting + verification only).
- Does not replace the gate/review of the result (process aid, not result guarantee — UM-ADR-0011).
- Does not freeze form prematurely: if the ADR form itself evolves, update this skill in sync (else it canalizes into a stale form).
