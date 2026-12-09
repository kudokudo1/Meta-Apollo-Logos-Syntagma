# CHANGELOG // META APOLLO LOGOS // SYNTAGMA

This file records meaningful changes to the shared rules interface; Git preserves commit-level detail.

## 2026-10-15 // DEDICATED SYNTAGMA REPOSITORY

- Established the separate seven-room repository and document maps.
- Reused family SVG chassis assets and Syntagma-specific banner text.
- Imported the then-current shared operating protocols from the original How I Think workstream with source provenance and external personal-model links.
- Deliberately retained personal cognitive model, evidence and archaeology outside this repository.
- Retired the old How I Think shared-rule bodies to link-only compatibility pointers, with Git history and a dated source-map archive preserving provenance.
- Updated family repository README links to the dedicated Syntagma rules entry, leaving the ongoing Lan Mouse verification gate separate until its CI completes.

## UNRELEASED

Future rule changes should record scope, decision, provenance and compatibility impact.

### 2026-12-08 // CLOSE GLYPH: `×` → `༒︎`

- **Scope:** `OPERATE/POST-APOLLO-ICON-GRAMMAR.md` §2 and §7.
- **Decision:** the operator's new Close button is the sword/dagger mark `༒︎` (U+0F12 + U+FE0E), already implemented in Post-Apollo `components/CrossCloseButton.qml`. The old `×` Close rule is superseded.
- **Provenance:** operator voice direction, 2026-12-08.
- **Compatibility:** Remove-from-list and notification dismiss keep `×` pending an operator decision. Existing `CloseButton.qml` callers are migration backlog, not part of this rule change.
