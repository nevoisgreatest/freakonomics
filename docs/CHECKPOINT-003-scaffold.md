# CHECKPOINT-003 — Project Scaffold

Version: 1.0

Status: Committed

Source: Idea Brief v1.3.2 + CHECKPOINT-002 architecture

Scope: First code-bearing checkpoint. Repository skeleton only.

## Goal
Establish the repository skeleton for the Freakonomics Marketing App. No features, no functionality.

## Decisions locked
- Framework: Next.js 15 (App Router)
- Styling: Tailwind CSS
- Package manager: npm
- Language: TypeScript (web app); plain JavaScript (worker, scaffold stage)
- Worker runtime: Node.js 24 + FFmpeg (Docker image based on node:24-alpine)

## What was scaffolded
- apps/web: Next.js 15 with TypeScript, Tailwind, ESLint, App Router, src/ directory, @/* import alias, npm. Placeholder page at src/app/page.tsx.
- services/video-worker: package.json, index.js (ffmpeg -version check only), Dockerfile (node:24-alpine + apk add ffmpeg), .dockerignore, README.md.
- supabase/migrations: placeholder README. No SQL migrations.
- Root: .gitignore, .env.example (12 names, names only), README.md.

## Smoke tests
- Web: cd apps/web; npm run build → exit 0; npm run dev → localhost:3000 renders placeholder; Ctrl+C to stop
- Worker: cd services/video-worker; docker build -t freakonomics-video-worker:dev . ; docker run --rm freakonomics-video-worker:dev → prints "Freakonomics video worker — scaffold" and FFmpeg version

## What this checkpoint does NOT include
- No login, no auth, no upload, no R2 calls, no database connection, no worker pipeline beyond ffmpeg -version, no deployments, no env var values anywhere.

## Next checkpoint
CHECKPOINT-004 — Auth (email/password for business owner + client marketing team; PIN login for staff).
