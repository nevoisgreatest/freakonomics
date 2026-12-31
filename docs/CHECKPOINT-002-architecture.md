# Freakonomics Marketing App — Architecture

**Version:** 1.0

**Status:** Locked

**Source:** Idea Brief v1.3.2 (LOCKED) + CHECKPOINT-002 product owner decisions

**Scope:** Documentation only. No code. Architecture describes intent; implementation happens in later checkpoints.

## System overview

### Component diagram

```text
Users (business owner / manager, client marketing team, staff, Freakonomics team)
   |
Cloudflare edge (CDN, WAF, DNS)
   |
Web app: Vercel, Next.js (frontend + light API)
   |
   +-- Supabase (EU): Postgres with RLS, Auth, Storage, Edge Functions
   |
   +-- Cloudflare R2 (EU): media storage <--> Video worker: Railway, FFmpeg
   |
   +-- Resend: email
   |
   +-- Africa's Talking: SMS

GitHub: code and evidence trail
```

### Components

| Component | Description |
|---|---|
| Web app (frontend + light API) | Vercel. Next.js. Mobile-first for business owner / manager, client marketing team, staff. Desktop-friendly for analytics dashboards. |
| Database, Auth, Storage | Supabase (EU region). Postgres with Row Level Security (RLS) enforced at database level, not just UI. Supabase Auth for email/password (business owner / manager + client marketing team). Supabase Edge Functions for light server-side API. |
| Media storage | Cloudflare R2 (EU bucket location). Buckets: `freakonomics-media-dev` and `freakonomics-media-prod`. Signed URLs for customer media (expire after short window, e.g. 15 minutes; exact TTL set at implementation). Public URLs only for template assets (logos, watermarks, generic graphics). |
| Video processing worker | Railway. FFmpeg. Queue-based, one video at a time. See Media pipeline. |
| Email | Resend. |
| SMS | Africa's Talking (Kenya). |
| Cloudflare edge | CDN, WAF, DNS. Edge only: not primary storage, not primary processing. |
| GitHub | Code, evidence trail per checkpoint protocol. |

## Hosting and EU residency mapping

| Component | Host | Region | Stores |
|---|---|---|---|
| Web app | Vercel | EU (choose EU region) | no persistent data |
| Database | Supabase | EU (project region EU) | all structured business data, personal data, consent records |
| Auth | Supabase Auth | EU | credentials, sessions |
| Media storage | Cloudflare R2 | EU bucket location | videos, images, carousels, template assets |
| Video worker | Railway | EU region (choose closest EU) | temp files only; deleted after each job |
| Email | Resend | EU sending region (choose EU) | email log (retention 12 months) |
| SMS | Africa's Talking | Kenya processing; no persistent storage on their side beyond delivery | phone numbers, delivery receipts |
| Edge | Cloudflare | global edge | cache only |

Backup and log residency: Supabase EU backups; Resend EU logs; Railway logs EU; Cloudflare logs local to edge.

Compliance requirement: the Kenya Data Protection Act cross-border transfer basis is to be documented with the privacy notice.

## Auth and role-based access

- **Business owner / manager:** email + password (Supabase Auth). Full business access per charter.
- **Client marketing team (optional role):** email + password. Scoped access per charter.
- **Staff (front-line):** PIN login issued by the business owner. PIN login is scoped to the business and to the sale-entry + customer-capture functions only.
- **Freakonomics team:** email + password with admin scope. Scope limited to support actions; must be auditable.
- Role-based access is enforced at DB level via Supabase Row Level Security. UI permissions are UX, not security. No business can see another business's data. Every role's access matches the charter role matrix exactly.
- Staff cannot upload content (erratum v1.3.1).
- **Audit log:** every sale entry, correction, contact capture, consent change, role change, and admin action is logged with user, timestamp, business_id. Retention: 12 months minimum.

## Data model (draft tables)

Columns that reference a user end in `_user_id`. Where the acting party must be distinguished, explicit party names are used (`business` / `freakonomics_team`).

| Table | Purpose | Key fields | Notes |
|---|---|---|---|
| businesses | Client companies | id, name, status (active/suspended), created_at | one row per client business |
| users | Business-side users | id, business_id, role (business_owner_manager, client_marketing_team, staff), email (business owner / manager, client marketing team) or pin_hash (staff), created_at | staff are PIN-login |
| freakonomics_admins | Freakonomics team | id, email, role, created_at | separate table to keep admin scope isolated |
| content_items | Uploaded media | id, business_id, type (video/image/carousel), status (uploaded/processing/ready/failed/rejected), source_bucket_key, output_bucket_key, uploaded_by_user_id, created_at | see Media pipeline |
| editing_requests | Edit choice + manual edit workflow | id, content_item_id, mode (app_edit/manual_edit), status, requested_by_user_id, assigned_to_user_id, delivered_at | manual edit fulfilled by Freakonomics team |
| caption_requests | 4A captioning workflow | id, content_item_id, status, requested_by_user_id, delivered_by_user_id, delivered_at | Freakonomics team writes caption |
| filming_requests | Filming service | id, business_id, description, status, requested_by_user_id, fulfilled_by_user_id, created_at | fulfilled by Freakonomics team |
| campaigns | Campaign + code | id, business_id, name, code (unique), created_at | code attachable via caption, QR, link/UTM |
| posts | Posts created from content | id, campaign_id, content_item_id, caption_text, status (draft/approved/posted), approved_by_user_id, posted_at, posted_by_party (enum: business \| freakonomics_team), posted_by_user_id, social_platform, social_post_ref | Phase A posting is manual |
| sales | Sale records | id, business_id, campaign_id, campaign_code, amount, recorded_by_user_id, recorded_at, notes | entered in a few seconds on phone |
| customers | Customer contacts | id, business_id, email, phone, consent_given_at, consent_withdrawn_at, last_purchase_at | retention per Compliance section |
| customer_capture | Link between sale and consent | id, sale_id, customer_id, captured_by_user_id, captured_at | no consent = sale recorded, no customer row |
| email_templates | Freakonomics-authored templates | id, name, subject, body, created_by_user_id, updated_at | rule-based automation only |
| email_sends | Email log | id, customer_id, template_id, campaign_id, sent_at, status, opt_out_link_used | retention 12 months |
| sms_test_log | SMS test records | id, phone, message, sent_at, status | pilot release only |
| recommendations | Professional recommendations | id, business_id, period_start, period_end, written_by_freakonomics_user_id, file_bucket_key, created_at | downloadable by business |
| payments | Manual payment records | id, business_id, amount, method (enum: mpesa_till \| bank_transfer), reference, confirmed_by_freakonomics_user_id, confirmed_at, service_start, service_end, reminder_sent_at, freakonomics_owner_notified_at, freakonomics_owner_feedback_call_done_at | no Daraja, no STK push, no auto-recurring |
| audit_log | Cross-cutting log | id, actor_user_id, actor_role, business_id, action, target_type, target_id, timestamp | 12 months minimum |

## Media pipeline (with Railway facts)

### Upload

- Browser uploads directly to Cloudflare R2 (presigned URL from the app). Server does not proxy the file.
- Accepted file types: video, image, carousel (multi-image).
- Resolution cap: 1080p or lower.

| Type | Limit |
|---|---|
| Video | up to 5 minutes and up to 150 MB |
| Image | max 10 MB per file; longest side max 1920 px |
| Carousel | 2–10 images; each max 10 MB; total max 50 MB |

Reject messages (exact wording, use verbatim):

| Case | Message |
|---|---|
| Resolution | "Uploads of up to 1080p or lower accepted." |
| Video over 150 MB or over 5 min | "This file is over our processing limit. Please upload a shorter or smaller file and try again." |
| Image | "This image is over our processing limit. Please upload a smaller image: max 10 MB and longest side 1920px." |
| Carousel | "This carousel is over our processing limit. Please upload fewer or smaller images: max 10 images, each max 10 MB, total max 50 MB." |

Compression path: user compresses externally and re-uploads. In-app compressor is NOT Phase A.

### Processing

- Railway worker (Railway Free: up to 1 vCPU and 0.5 GB RAM per service, $5 usage credit per month).
- Worker fetches file from R2, processes with FFmpeg, writes result back to R2. Delete temp files after each job.
- Queue: jobs queued; one video at a time. No parallel processing on free tier.
- Output: 720p. FFmpeg command:

```text
ffmpeg -threads 1 -i input.mp4 -vf scale=-2:720 -c:v libx264 -preset veryfast -threads 1 -c:a aac output.mp4
```

- Landscape video: `scale=-2:720`. Portrait video: `scale=720:-2`.
- 4K footage will likely run out of memory, even under 150 MB. Hence the 1080p resolution cap above.
- UX: "processing" status shown to user. Realistic time: 3–10 minutes for a 5-minute 1080p video. Display this estimate so the user does not refresh and assume failure.

### Cost and upgrade trigger

- Cost reality: $5 credit covers a few hundred videos per month, less if shared with other Railway usage.
- Upgrade trigger: when videos queue or jobs run out of memory, move Railway worker to Railway Hobby ($5/month including $5 usage), ~2 vCPU / 2 GB RAM. Set a spending limit.

## Email automation (Resend)

- Resend is the email provider. EU sending region.
- Templates authored by Freakonomics team only (no AI generation).
- Rule-based automation: consented customers receive follow-up emails until they buy again. Trigger rules defined by Freakonomics team per campaign.
- Every email includes an opt-out link. Opt-out recorded in `customers.consent_withdrawn_at`. Opted-out customers receive no further marketing email.
- No AI-written content. No AI-personalized content.
- Email log retained 12 months.

## SMS test (Africa's Talking, pilot release)

- Africa's Talking (Kenya) is the SMS provider.
- Scope: pilot release only. One manual test SMS to verify the pipeline end-to-end. Automated SMS to customers is NOT Phase A.
- Sender ID configured per Africa's Talking requirements.

## Campaign codes and sales tracking

- Each campaign has one unique code.
- The code can be attached to posts via any of: caption text, QR code image, link with UTM parameters.
- Staff enter: campaign code, amount, optionally customer email/phone + consent checkbox.
- Sale entry must be possible in a few seconds on a phone: minimal taps, large targets.
- Customer capture is a SEPARATE screen, not part of the sale screen.
- No consent = sale recorded, no customer contact stored.
- Staff PIN login is issued by the business owner.

## Dashboards

- **Sales dashboard:** business owner / manager sees sales count and value per campaign. Desktop-friendly layout; mobile-friendly too.
- **Social analytics:** pulled from connected social accounts (read-only), per platform, in Phase A.
- Social analytics connection is READ-ONLY. No auto-posting in Phase A. Auto-posting is Phase B.
- The Platform API dependency register lists per-platform requirements.

## Payment (manual retainer)

- Business pays to M-Pesa till or by bank transfer.
- Freakonomics team confirms payment manually from the M-Pesa SMS/statement or bank statement.
- Freakonomics team activates service manually.
- 5 days before service_end: reminder sent to business.
- On last day: Freakonomics owner notified.
- Freakonomics owner calls business for feedback before reactivation.
- No Daraja. No STK push. No auto-recurring billing. No automated reconciliation.
- The `payments` table records the manual confirmations and reminder/notification timestamps.

## Recommendations

- Written by Freakonomics team (professional on your side). Never automated. Never AI-generated.
- Stored as files in R2; downloadable by the business.
- One recommendation document per period (period_start, period_end).

## Compliance — Kenya DPA and EU residency

- Kenya Data Protection Act compliance applies.
- EU data residency: Supabase EU, R2 EU, Railway EU, Resend EU, Cloudflare edge only.
- **Consent capture:** consent checkbox shown at customer capture screen with link to the privacy notice. Consent recorded with timestamp.
- **Opt-out:** available in every email (link), in customer records, and via staff capture screen.
- **Privacy notice:** in-app page AND downloadable PDF. Exact URL to be filled when domain is known; placeholder `<APP_BASE_URL>/privacy`.
- **Retention:** customer contacts retained 24 months after last purchase, OR 30 days after consent withdrawal, whichever comes first. Then deleted. Sale record remains (without personal contact).
- **Audit log retention:** 12 months minimum.
- Cross-border transfer basis documented with the privacy notice.
- **Compliance gate before launch:** legal sign-off on privacy notice and DPA basis is a pre-launch requirement, not a build blocker.

## Platform API dependency register

| Platform | Read-only analytics path | Auto-post path (Phase B) | Approvals/risks |
|---|---|---|---|
| TikTok | Research/Display API or Business Account connection (confirm exact scope at implementation) | Content Posting API | Requires Content Posting API audit; private-only until audit passes; video.publish scope |
| Meta (Instagram/Facebook) | Graph API with business account | Instagram Reels via Graph API | Requires Instagram professional account + app review; 400 containers/24h; container TTL 24h |
| X | v2 API; rate limits are tight on free tier (reported ~17 media requests/day) | v2 media upload + POST /2/tweets | Rate limits apply |
| LinkedIn | Posts API with company page scope | Posts API + video asset | w_organization_social scope; tokens 60 days; videos up to 500 MB / 30 min |

Phase A path is read-only analytics. Auto-posting is Phase B. Approvals may affect launch date; start approval work early where feasible.

## Free-tier capacity and Phase B upgrade trigger

- **Phase A target:** 50 concurrent active users for demo.
- **Final production gate:** 500 concurrent authenticated users for 10 minutes; error rate <1%; p95 API latency <1s; DB connections within pool; no OOM/timeout.
- Free-tier risk exception stands: no 99.9% SLA, no guaranteed RPO/RTO in Phase A.
- **Phase B (after paid capacity approved):** 99.9% uptime; DB RPO 24h, DB RTO 2h; other layers RPO 0, RTO 0–15 min. Verified by load and backup/restore tests before production.
- **Free-tier limits to watch:** Supabase free project pausing, Vercel free function duration, Railway $5 credit, Resend free send cap, R2 free storage/class A/B ops.

## Environment variable names

Names only. Values never go in the repo.

```text
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
R2_ACCOUNT_ID
R2_ACCESS_KEY_ID
R2_SECRET_ACCESS_KEY
R2_BUCKET_NAME
RESEND_API_KEY
AT_API_KEY
AT_USERNAME
AT_SENDER_ID
APP_BASE_URL
```

Values are held by the product owner in Vercel, Railway, and Supabase dashboards. No values printed in the repo. No .env files committed.

## Domain placeholders

Domain is TBD by product owner. Architecture uses placeholders:

- `app.<DOMAIN_TO_BE_PROVIDED>`
- `admin.<DOMAIN_TO_BE_PROVIDED>`

When the domain is provided, replace placeholders in the privacy notice URL, APP_BASE_URL, and email sender configuration.

## Open items

Known-pending items, carried from the charter. They do NOT block CHECKPOINT-002.

- Domain name: TBD (placeholder used above)
- Pilot business: TBD (product owner's own business acceptable)
- Pricing: TBD
- 10-owner interviews: run in parallel; do not block
- Platform API approvals: start per the Platform API dependency register
