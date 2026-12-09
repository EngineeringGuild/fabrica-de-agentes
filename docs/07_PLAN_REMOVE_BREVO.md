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

## Owner vision, added 2026-12-08 (record only; nothing to build yet)

Context from the owner: the Brevo funnel was a test, had no traffic, and sending visitors to another page does not
inspire trust. Delivery and registration are internal, on our own site.

- **Registration on our site.** The person registers with us and receives the free material there.
- **Bonus for a complete registration**, plus **one month free of another Guild product**, so the person enters the
  ecosystem.
- **Purpose of this product: acquire new users.** More products like it can follow: each one sells now (cash) and
  brings audience and users into the Guild ecosystem.

This changes phase 2 from a contact list into the entry door of a shared Guild account.

Open points, to settle when it is designed: which product gives the free month; what the bonus is; which fields make
a registration "complete" (collect the minimum); one account for all Guild products; where the data lives, LGPD
consent and deletion; abuse of the free month; what happens when the month ends.
Prerequisite kept: personal data is visible only behind a login.
