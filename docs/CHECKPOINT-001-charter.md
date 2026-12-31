# Freakonomics Marketing App — Project Charter

**Version:** 1.3.2

**Status:** Approved by product owner. Locked.

**Source:** Idea Brief v1.3.2 (LOCKED)

**Supersedes:** v1.2, v1.1, v1.0, v0.1.

**Changes vs v1.2:** terminology table added; filming, captioning, payment workflow lines corrected; email automation confirmed as Phase A.

## Terminology

Mandatory — bare "owner" is banned.

| Term | Means |
|---|---|
| Business | The client company using the app |
| Business owner / manager | The client's owner or management |
| Client marketing team | The client's marketing staff (optional role) |
| Staff | The client's front-line employees (waiter, cashier, security, receptionist, sales assistant) |
| Freakonomics team | Your side: admin, managed posting, manual edit, caption writing, recommendations, payment confirmation, activation |
| Freakonomics owner | You, personally, where a named human action is meant (end-of-month call) |

## Product

B2B SaaS marketing execution platform for businesses. Takes content — video, image, carousel, or a mixture — to tracked, repeat customers: content → sales → follow-up.

## Buyer

Businesses (SMEs first) spending on marketing without clear proof of turnover.

## Problem (working assumption)

Businesses spend on marketing but often cannot tell what brings in sales or brings customers back. Working assumption; to be tested with business owners. The 10-owner interview step runs in parallel and does not block the charter.

## Users and roles

| Role | Who | Core permissions |
|---|---|---|
| Business owner / manager | Client owner or management | Full business access: upload, request filming, approve/download posts, create campaigns/codes, record sales, capture customers, view sales and social dashboards, invite/remove users, assign PINs, view customer contacts, correct sale entries (audit-logged). Also has all Client Marketing Team access. |
| Client marketing team (optional role) | Client's marketing staff | Upload, request filming, approve/download if business owner grants, create campaigns/codes, capture customers, view dashboards, view contacts. Cannot manage users or billing. |
| Staff (front-line) | Waiter, cashier, security, receptionist, sales assistant | Record sale with campaign code and amount; separate screen to capture customer email/phone with consent; record opt-out. Cannot view dashboards, totals, content, other staff entries, or other businesses. Own entries only. PIN login issued by business owner. Cannot upload content. |
| Freakonomics team | Your side | Support, managed posting where business requests, manual edit fulfilment, caption writing, professional recommendations, payment confirmation, activation. |

## Phase A demo flows

**Upload:** the business owner or client marketing team uploads video, image, carousel, or a mixture. Video limit: max 5 min / 150 MB; image/carousel limits set at architecture gate.

**Filming:** the business owner or client marketing team may film and upload content themselves. Alternatively, the business owner or client marketing team submits a **filming request** describing what they want filmed; the **Freakonomics team** fulfils it. Filming is optional on both sides.

**Edit choice at upload:** the business chooses app edit or manual edit. Manual edit is part of the paid service and fulfilled by the Freakonomics team.

**App editing (non-negotiable):** trim/clip, template overlay (logo, contacts, key points).

**Captioning — 4A workflow (corrected):** the business (owner or marketing team) requests a caption → the Freakonomics team writes the caption → the business receives the result. No AI captioning.

**Posting — Phase A manual (corrected):** the business posts itself, or the Freakonomics team posts on the business's behalf where managed posting is requested. Automatic posting is Phase B. Social accounts may be connected read-only for analytics in Phase A without auto-posting.

**Campaign codes — all attachment methods:** caption text, QR code, link/UTM. Each campaign has its own code. Staff record sale + amount with the code in a few seconds.

**Sales dashboard:** the business owner sees sales count and value per campaign. Social analytics pulled from connected accounts.

**Staff customer capture:** separate screen; email/phone + consent checkbox; no consent = sale recorded, no marketing contact stored; opt-out recorded. Staff PIN login issued by the business owner.

**Lead follow-up — contact capture + email:** consented contacts receive automated email follow-up until they buy again. Templates authored by the Freakonomics team; opt-out link included; rule-based automation; no AI generation.

**Recommendations (corrected):** written by the Freakonomics team (professional on your side), never automated; downloadable by the business.

**Channels:** email in Phase A (automated follow-up); SMS test optional; WhatsApp and ads management roadmap only; YouTube/Snapchat Phase B.

**Payment — manual retainer (corrected):** the business pays to the **M-Pesa till or by bank transfer** → the **Freakonomics team** confirms payment manually from the **M-Pesa SMS/statement or bank statement** → the **Freakonomics team** activates service manually → 5 days before service end, a reminder is sent to the business → on the last day, the **Freakonomics owner** is notified → the **Freakonomics owner** calls the business for feedback → the business pays again to continue. No Daraja, no STK push, no auto-recurring.

**Offline staff entry:** deferred, not Phase A.

**Form factor:** mobile-friendly web app first; desktop/laptop-friendly analytics dashboard from the start. Both must work well.

## Demo moment

Business uploads content → app edits or manual edit fulfilled → posts manually → campaign code attached → staff records sale at POS → sales dashboard shows count and value per campaign → consented customers receive automated email follow-up → professional recommendations downloaded → client concludes: "I probably don't need a social media manager."

## Non-negotiable

Analytics — social analytics plus sales count/value per campaign.

## Phase A acceptance criteria

From PDF "Done when" table, adapted to v1.3.

| Feature | Done when |
|---|---|
| Accounts and roles | Each role sees only what its role allows; no business sees another's data; enforced at database level (Supabase RLS), not just UI |
| Content upload and filming requests | From a phone, the business owner or client marketing team can upload video, image, carousel, or a mixture, or submit a filming request. Staff are not permitted to upload content. |
| Content creation | Uploaded or filmed material yields draft posts (clips, images, carousels) and captions the business can edit, approve, and download; manual edit fulfilled by the Freakonomics team |
| Campaign codes | Each campaign has its own code, attachable via caption, QR, or link/UTM; staff can record a sale with amount in a few seconds |
| Sales dashboard | Business owner sees sales count and value per campaign; social analytics pulled from connected accounts (read-only) |
| Staff customer capture | Separate screen captures email/phone with explicit consent; no consent = no marketing contact; opt-out recorded; staff PIN login |
| Email follow-up | Consented contacts receive rule-based automated email until repeat purchase; templates by Freakonomics team; opt-out link |
| Payment | Manual till or bank transfer + manual confirmation + manual activation + reminder cadence + end-of-month feedback call |
| Recommendations | Written by Freakonomics team, downloadable by business |

## Out of scope for Phase A

AI bot; AI captioning; AI-written recommendations; automatic posting to social platforms; second-level engagement timestamp analytics; lead pipeline step 3; L1 manual DM to likers; full CRM for staff; email collection through promotions and article pages; paid business features on the Freakonomics page; events and ground marketing; full-package agency-service billing shift; WhatsApp and ads management depth; SMS beyond test; YouTube, Snapchat, other platforms; offline staff entry; Daraja / STK push / auto-recurring billing.

## Constraints

- Privacy and security first.
- Kenya Data Protection Act compliance and EU data residency both apply. Consent, opt-out, privacy notice, lawful cross-border transfer basis, retention period. Compliance gate before launch.
- Product must be explainable clearly to the client.
- Payment gateway risk mitigated by manual confirmation.
- EU residency: Supabase EU, R2 EU, Render/Railway EU; Cloudflare edge only.
- Free-tier risk exception stands for Phase A; 99.9% uptime and RPO/RTO apply from Phase B after paid capacity.
- 50 concurrent active users for demo; 500-user gate at production.
- Ownership: code, accounts, domain, data in the product owner's name.
- Platform API dependency register: TikTok Content Posting audit, Meta App Review, LinkedIn org scope, X rate limits. Check access/approval requirements first; affects launch date. Read-only analytics connection is the Phase A path.
- Business data isolation enforced at database level (Supabase RLS), not just UI.
- Small testable stages; checkpoint and GitHub protocol as locked in Working Agreement v1.
- Pilot business: TBD; product owner's own business acceptable as pilot.
- Pricing: to be decided.

## Deferred register

- Second-level engagement timestamp analytics
- Lead pipeline step 3
- L1 manual DM to likers
- Automatic posting to social platforms
- Full CRM for staff
- Email collection through promotions and article pages
- Paid business features on Freakonomics page
- Events and ground marketing; full-package agency-service billing shift
- WhatsApp and ads management depth; SMS beyond test
- YouTube, Snapchat, other platforms
- Offline staff entry
- Paid capacity review after demo

## Open items

- Pilot business: TBD (product owner's own business acceptable as pilot).
- Pricing: TBD.
- 10-owner interviews: run in parallel, do not block the charter.
