# CHECKPOINT-002 Summary

## CHECKPOINT-ID
CHECKPOINT-002

## GOAL
Lock architecture and environment design derived from Idea Brief v1.3.2 and CHECKPOINT-002 product owner decisions.

## SUB-STEP
Architecture commit

## COMMANDS RUN
1. Charter header fix: git checkout main ; git pull ; git fetch ; git checkout -b checkpoint/002-architecture (from checkpoint/001-charter) ; edit ; git add ; git commit ; git push
2. PR #1 and PR #2 merged to main on GitHub
3. git checkout main ; git pull ; git log ; git ls-tree ; git checkout checkpoint/002-architecture ; New-Item evidence/CHECKPOINT-002 ; git status -sb
4. Charter erratum v1.3.2: edit ; git diff ; git add ; git commit
5. Downloaded the architecture file ; Get-FileHash ; Copy-Item to docs ; git status
6. Wrote summary.md ; git status
7. git add (architecture, summary) ; git commit -m "CHECKPOINT-002: Architecture and environment design" ; git push
8. Opened PR #3: https://github.com/nevoisgreatest/freakonomics/pull/3
9. Updated summary.md ; git add ; git commit -m "CHECKPOINT-002: Record commit hash" ; git push
10. git rev-parse HEAD ; git ls-remote ; git diff --name-only ; git status -sb
11. QC correction: edited charter Payment row and summary.md ; git diff ; git add ; git commit -m "CHECKPOINT-002: Align payment acceptance criterion with erratum v1.3.2" ; git push ; git rev-parse HEAD ; git ls-remote ; git status -sb

## EVIDENCE FILES
- docs/CHECKPOINT-002-architecture.md
- evidence/CHECKPOINT-002/summary.md

## WHAT WAS DONE
- Updated the charter header to v1.3.1 (commit 13cf3ed1fa643bcbecce819c170cf9ddb07bf1d8).
- Applied charter erratum v1.3.2, bank transfer (commit ca85ce611c40fe9291d9d288b46c9593edbd25bd).
- Wrote the architecture document with QC Resolutions 1-3 applied (image/carousel limits, bank transfer, column naming).

## HOW IT WAS DONE
Claude (developer) formatted the locked decisions into the architecture document, applying the _user_id rule to all user reference columns. The product owner downloaded it, verified it by SHA-256 hash and ran each command manually in Windows PowerShell.

## SOURCE
Idea Brief v1.3.2 (LOCKED) + CHECKPOINT-002 product owner decisions

## DECISIONS LOCKED
1. Email provider: Resend
2. SMS provider: Africa's Talking (pilot release - SMS test only, not automated customer SMS)
3. Domain: TBD placeholder (app.<DOMAIN> / admin.<DOMAIN>)
4. R2 buckets: freakonomics-media-dev, freakonomics-media-prod
5. R2 URL policy: signed URLs for customer media; public URLs only for template assets
6. Backend: Vercel frontend + Supabase Edge Functions + Railway video worker
7. Video resolution cap: 1080p; reject message exact wording recorded in architecture
8. Retention (customer contact): 24 months after last purchase OR 30 days after consent withdrawal, whichever first
9. Privacy notice: in-app page + downloadable PDF + consent checkbox at capture
10. Audit log retention: 12 months minimum
11. Backend host: Railway (video worker), per Railway Free Tier PDF reviewed 30 December 2026
12. Bank transfer: restored per erratum v1.3.2 (M-Pesa till + bank transfer) — acceptance criteria row updated in this correction

## SCOPE CONFIRMATION
Documentation only. No code, no installs, no architecture decisions invented by Claude, no API calls.

## SECRETS CONFIRMATION
No secret values were printed or committed.

## COMMIT HASH
707e33229f1999d922a6422d4433f841e7121dac (architecture commit)
The hash record commit cannot contain its own SHA; it is reported in the recap.

## BLOCKERS
None for CHECKPOINT-002.
