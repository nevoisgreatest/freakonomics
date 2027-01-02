# Freakonomics Video Worker

Railway-hosted video processing worker. FFmpeg-based. Docker image: node:24-alpine.

## Current state (CHECKPOINT-003)

Scaffold only. Runs `ffmpeg -version` to verify the environment. Actual video pipeline comes in CHECKPOINT-007.

## Build and run locally

    docker build -t freakonomics-video-worker:dev .
    docker run --rm freakonomics-video-worker:dev

## Deploy

Deployed to Railway. Environment variables (names only, values in Railway dashboard):
- R2_ACCOUNT_ID
- R2_ACCESS_KEY_ID
- R2_SECRET_ACCESS_KEY
- R2_BUCKET_NAME
