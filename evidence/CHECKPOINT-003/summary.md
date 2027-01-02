# CHECKPOINT-003 Summary

## CHECKPOINT-ID
CHECKPOINT-003

## GOAL
Establish repository skeleton. No features.

## SUB-STEP
Scaffold commit

## COMMANDS RUN
1. git status ; git checkout main ; git pull ; git checkout -b checkpoint/003-scaffold (first attempt stopped on an untracked file; rerun succeeded)
2. node --version ; npm --version ; docker --version ; docker info ; git config check
3. New-Item directories ; npx create-next-app@15 web (options as locked) ; nested .git check
4. Created worker, migrations README, root files and scaffold notes
5. Added .env.* to .gitignore ; git check-ignore ; npm run build
6. npm run dev
7. docker build ; docker run
8. Wrote summary.md ; git add ; git commit ; git push -u (first attempt stopped at the 8b confirmation prompt)
9. Opened PR #4: https://github.com/nevoisgreatest/freakonomics/pull/4
10. Updated summary.md ; git add ; git commit -m "CHECKPOINT-003: Record commit hash" ; git push
11. git rev-parse HEAD ; git ls-remote ; git status -sb
12. npm audit ; npm audit --json ; npm view next versions ; npm view next@15.5.31 dependencies.postcss
13. Updated summary.md ; git add ; git commit -m "CHECKPOINT-003: Record npm audit CVE details" ; git push ; git rev-parse HEAD ; git ls-remote ; git status -sb

## EVIDENCE FILES
- apps/web/
- services/video-worker/
- supabase/migrations/README.md
- .gitignore
- .env.example
- README.md
- docs/CHECKPOINT-003-scaffold.md
- evidence/CHECKPOINT-003/summary.md

## WHAT WAS DONE
- Scaffolded apps/web with create-next-app@15 (installed Next.js 15.5.31, Turbopack accepted).
- Created the video worker scaffold, migrations placeholder, root files and scaffold notes.
- Added .env.* to the root .gitignore (approved by the product owner).

## HOW IT WAS DONE
Claude (developer) supplied the commands and file contents. The product owner ran them manually in Windows PowerShell.

## DECISIONS LOCKED
Framework=Next.js 15 (App Router); Styling=Tailwind CSS; Package manager=npm; Language=TypeScript (web), plain JS (worker); Worker runtime=Node.js 24 + FFmpeg (Docker)

## SMOKE TEST RESULTS
- 8a build: PASS - "Compiled successfully in 7.0s", BUILD EXIT CODE: 0
- 8b dev: PASS - "Ready in 2.3s", "GET / 200 in 10501ms"; product owner confirmed the page rendered
- 8c docker build: PASS - "[+] Building 303.8s (10/10) FINISHED", BUILD EXIT CODE: 0
- 8d docker run: PASS - RUN EXIT CODE: 0, output:
    Freakonomics video worker — scaffold
    FFmpeg available:
    ffmpeg version 9.1 Copyright (c) 2000-2026 the FFmpeg developers
    Scaffold OK. Pipeline to be implemented in CHECKPOINT-007.

## SCOPE CONFIRMATION
Scaffold only. No features, no auth, no upload, no database connection, no deployments, no env var values.

## SECRETS CONFIRMATION
No secret values were printed or committed. .env.example contains names only.

## COMMIT HASH
c003a413ace8fee18c7f9bb5a77c06332ac7f233 (scaffold commit)
The hash record commit cannot contain its own SHA; it is reported in the recap.

## BLOCKERS
None.
Note: npm install reported 2 vulnerabilities (1 moderate, 1 high). npm audit fix was not run.

## Deferred: npm audit
CVE/GHSA IDs: GHSA-qx2v-qp2m-jg93 (moderate), GHSA-6g55-p6wh-862q (high), GHSA-fxqj-rqcc-2cmp (moderate), GHSA-r28c-9q8g-f849 (high)
Affected packages: postcss (high), bundled inside next (moderate)
Vulnerable range: postcss <=8.5.22; next 9.3.4-canary.0 - 16.3.0-preview.10
Patched Next.js 15.x available: no (latest 15.x is 15.5.31, which bundles postcss 8.4.31)
Action taken: no action, deferred to pre-deployment. No packages changed; npm audit fix --force not applied.
