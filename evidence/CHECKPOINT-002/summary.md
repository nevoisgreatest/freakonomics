# CHECKPOINT-002 Summary

## CHECKPOINT-ID
CHECKPOINT-002

## GOAL
Lock architecture and environment design derived from Idea Brief v1.3.2 and CHECKPOINT-002 product owner decisions.

## SUB-STEP
Architecture commit

## COMMANDS RUN
(complete list, filled after Step 5)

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
12. Bank transfer: restored per erratum v1.3.2 (M-Pesa till + bank transfer)

## SCOPE CONFIRMATION
Documentation only. No code, no installs, no architecture decisions invented by Claude, no API calls.

## SECRETS CONFIRMATION
No secret values were printed or committed.

## COMMIT HASH
(filled after Step 5)

## BLOCKERS
None for CHECKPOINT-002.
