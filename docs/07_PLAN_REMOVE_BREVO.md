---
idea: IDEA-006
doc: 07_PLAN_REMOVE_BREVO
version: 0.1.0
standard: GUILD-DOC-STANDARD@0.2.0
status: active
updated: 2026-12-08
---

# Remove Brevo, deliver from the site

Owner instruction, 2026-12-08: remove the Brevo automation and deliver through our own site.

## Phase 1 — direct delivery (no backend)

1. `/gratis/` offers the three PDFs in `downloads/` as direct downloads. No personal data collected.
2. Documents that described Brevo are updated. `CLAUDE.md` still describes it and needs the owner's approval.
3. Preview and owner approval before `main`.

## Phase 2 — own contact list (design only, not built)

- Optional e-mail field with explicit consent and privacy notice (LGPD), in our own data store, visible only in an
  authenticated area. Never in the git repository.
- Free tier only; state where the data lives, retention, deletion on request, spam protection and export.
- The design is approved by the owner before anything is built.

## Owner actions

- Export the existing Brevo contacts if wanted, then switch the automation off, after phase 1 is live.
- Brevo also sent a 5-message sales sequence over five days (`project-money`, `EMAIL_SEQUENCE_BREVO.md`).
  Direct download has no replacement for it until phase 2.
