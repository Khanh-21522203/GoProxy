# GoProxy Spec-Completion Work

## Checklist
- [x] Recreate `tasks/` tracking files and baseline templates
- [x] Add missing contract docs under `docs/contracts/`
- [x] Add missing ops docs under `docs/ops/`
- [x] Add missing security docs under `docs/security/`
- [x] Create matching plan files under `plans/`
- [x] Update `docs/README.md` documentation index
- [x] Update `plans/README.md` index/classification
- [x] Update `implementation_roadmap.md` with Spec-Completion phase and new mappings
- [x] Verify link/reference consistency across docs and plans
- [x] Add review summary in this file

## Notes
- User approved recreating `tasks/` first due to missing directory.

## Review
- Recreated `tasks/` with:
  - `tasks/todo.md` (this checklist)
  - `tasks/lessons.md` (feature-vs-foundation correction pattern)
- Added 10 new specification docs:
  - `docs/contracts/*` (4 files)
  - `docs/ops/*` (4 files)
  - `docs/security/*` (2 files)
- Added 10 matching specification plans:
  - `plans/spec-contracts-*.md` (4 files)
  - `plans/spec-ops-*.md` (4 files)
  - `plans/spec-security-*.md` (2 files)
- Updated indexes:
  - `docs/README.md` with Contracts/Operations/Security sections
  - `plans/README.md` with `Specification` plan category
- Updated `implementation_roadmap.md`:
  - added spec-to-plan mappings in Sources of Truth
  - added mandatory Pre-Phase for specification completion/contract freeze
  - updated phase order and weekly milestones accordingly
- Consistency checks passed:
  - all new docs and plans exist
  - no stale references to removed architecture `plan-*` names
