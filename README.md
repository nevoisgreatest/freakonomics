# Freakonomics Marketing App

B2B SaaS marketing execution platform for businesses. Takes content — video, image, carousel, or a mixture — to tracked, repeat customers: content → sales → follow-up.

## Status

CHECKPOINT-003: Project scaffold (in progress).

## Documentation

- Idea Brief v1.3.2 — docs/CHECKPOINT-001-charter.md (locked product charter)
- Architecture — docs/CHECKPOINT-002-architecture.md (locked architecture and environment design)
- Scaffold notes — docs/CHECKPOINT-003-scaffold.md
- Evidence per checkpoint — evidence/

## Repository structure

- apps/web — Next.js web app (Vercel)
- services/video-worker — Railway video processing worker
- supabase/migrations — SQL migrations (placeholder; tables added in later checkpoints)
- docs — project documentation
- evidence — checkpoint evidence trail

## Local development

### Web app

    cd apps/web
    npm install
    npm run dev

See apps/web/README.md for details.

### Video worker

    cd services/video-worker
    docker build -t freakonomics-video-worker:dev .
    docker run --rm freakonomics-video-worker:dev

See services/video-worker/README.md for details.

## Environment variables

Names only in .env.example. Values are held in Vercel, Supabase, and Railway dashboards. Never commit .env files.
