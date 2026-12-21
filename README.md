# Sticker discovery and creation platform

A no-account sticker browser, editor, upload interface, local library, and Supabase-backed public catalog. The working name is intentionally provisional and is easy to replace in `src/main.tsx` and `index.html`.

## Current project status

The client is implemented and the production build succeeds. Without Supabase configuration, local publishing, sticker packs, metadata, reports and moderation work in this browser using IndexedDB. Built-in previews are clearly illustrative. With a Supabase project and Edge Functions deployed, the existing shared catalog path can be enabled. The app has not been deployed to a hosting provider or connected to a real Supabase project in this workspace.

WhatsApp sticker import is not something a website can silently perform. Buttons download media and explain the remaining import step; direct pack import requires a native companion app using WhatsApp's platform-specific sticker-content integration and its pack metadata requirements. Original video media can be played with audio on the website, starts muted, and has explicit controls.

## Requirements and local development

- Node.js 20.19+ (or 22.12+) and npm.
- Supabase is optional and only needed for shared online content. Local publishing, storage, reports and moderation work without credentials.

```sh
npm install
npm run dev
```

Supabase environment variables are optional. To enable the shared backend, copy `.env.example` to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Only the public anon key belongs in the client. Never put service-role or admin tokens in a `VITE_` variable. Run `npm test` for unit/component tests, then `npm run build`; serve `dist/` with any static host that supports SPA fallback to `index.html`.

### Shared backend options with free tiers

- **Appwrite Cloud Free** is a credible alternate candidate for a shared catalog: the published free plan lists 2 GB media storage, 5 GB monthly bandwidth, 750,000 function executions, one database/bucket, and two functions per project. Free quotas are hard limits; exhausted resources can disable API access. Verify signup/billing requirements for your account before depending on it. [Appwrite pricing](https://appwrite.io/pricing) · [Free-plan limits](https://appwrite.io/docs/advanced/billing/free).
- **Supabase Free** remains supported by the existing adapter and currently lists a 500 MB database and 1 GB file storage; projects can pause after inactivity. This may not be available to this workspace/account, and it is not a promise of continuous hosting. [Supabase pricing](https://supabase.com/pricing).
- **Cloudflare Workers + D1 + R2** has attractive no-cost quotas (Workers and D1 free allowances; R2 lists 10 GB-month storage, 1M Class A and 10M Class B operations with free egress). However, Cloudflare's R2 setup requires an R2 subscription checkout and over-quota usage can be billed, so it should not be treated as a guaranteed no-card/zero-bill option. [Workers/D1 pricing](https://developers.cloudflare.com/workers/platform/pricing/) · [R2 pricing and setup](https://developers.cloudflare.com/r2/pricing/) · [R2 setup](https://developers.cloudflare.com/r2/get-started/).

No alternative hosted provider is configured in this repository yet. Until a provider is configured, local creations are explicitly personal and do not enter the public gallery. The adapter boundary is in `src/lib/catalog.ts`; a provider can be added there without changing gallery/editor components.

## Architecture

- React + strict TypeScript + Vite client, Framer Motion interactions and Lucide icons.
- Browser canvas editor exports 512x512 PNG; image transforms, overlay text, text/image positioning, zoom, flip, rotate and reset are client-side.
- The local catalog stores sticker/pack/report metadata and binary media in IndexedDB; localStorage is reserved for lightweight favourites.
- Supabase Postgres stores categories, stickers, packs, reports and download events; Supabase Storage stores media. Public catalog reads are RLS-limited to published records.
- `supabase/functions/publish` checks MIME signatures and size/count limits, applies a hashed-source hourly rate limit, then uses the server-side service key. `report` accepts anonymous reports. `admin` uses a server secret for report review/removal/restore/dismissal.

## Supabase setup

1. Create a Supabase project.
2. Apply `supabase/migrations/202612200001_init.sql` using the Supabase CLI or SQL editor.
3. Deploy the `publish`, `report`, and `admin` Edge Functions.
4. Set server function secrets: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and a high-entropy `ADMIN_API_TOKEN`. The Supabase runtime may provide the first two automatically; confirm in project function settings.
5. Set the Vite public URL/key in the host environment and redeploy the client.

### Data model

`categories` holds the fixed expandable taxonomy. `stickers` stores media path/type, description, category, optional pack, tags, publish status and counters. `sticker_packs` groups stickers. `reports` can target exactly one sticker or pack. `download_events` is provisioned for future real download analytics; no popularity counters are fabricated. `publish_rate_limits` tracks an hourly anonymous source quota. Storage bucket `stickers` is private and client-write-disabled; published files are immutable by visitors.

The database currently stores category slugs as text in sticker/pack rows to keep anonymous ingest small. The report/admin Edge Functions are necessary: do not add public table insert/update policies or expose a service-role key.

## Upload and moderation

The browser and Edge Function accept PNG/JPEG/WebP/GIF/MP4/WebM, at most 25 MB each and 30 files per pack. Both check content signatures (server-side validation remains authoritative); the Edge Function limits each source to 8 publish/report requests per hour using a one-way hash rather than storing the raw IP. The UI supports anonymous reports and the admin route at `/admin` prompts for a 32+ character configured token. Production hardening still needed: stronger per-network abuse controls, video duration/codec checks, image decoding and pixel/dimension limits, cleanup of uploaded storage objects on partial failure, and a token rotation/revocation workflow. Signature checks alone are not a full media malware/content-safety pipeline.

## Sticker/editor and downloads

Canvas image creation, crop-to-square positioning, resize/zoom, rotate, flip, text overlay and PNG export are implemented. Uploaded files are checked by signature and browser decoding for corruption, dimensions and video duration; duration is capped at 60 seconds, dimensions at 8192 px / 40 MP, and sizes at 25 MB. Browser-native decoding also rejects codecs it cannot play. Browser-based automatic background removal is not bundled; the editor preserves transparency when a transparent source is provided. Pack downloads are generated as ZIP archives from available pack media. Built-in sample previews do not have real source files and therefore cannot be downloaded; remote published files can.

WhatsApp's official third-party sticker integration remains native: Android exposes a sticker `ContentProvider` and launches WhatsApp's add-pack intent; iOS packages JSON onto the pasteboard and opens the WhatsApp URL scheme. This website cannot host those native OS integration points, so its buttons are download/export fallbacks rather than install buttons. Official pack assets require 512x512 images, 3-30 stickers, static/animated separation, and strict WebP size/animation limits. Official packs can also include optional sounds: Ogg Opus `.opus` or AAC-in-MP4 `.m4a`, at most 10 seconds and 256 KB, on supported Android/iOS versions. This project does not yet accept/package sound assets, convert videos to animated WebP, or emit the official mobile payload. A native Android/iOS companion is required for direct add-to-WhatsApp and sound-pack handoff.

## Environment variables

See `.env.example`. `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are browser-visible public project identifiers. `SUPABASE_SERVICE_ROLE_KEY` and `ADMIN_API_TOKEN` are server/Edge Function secrets only.

## Production readiness and known gaps

- No real Supabase credentials, deployed Edge Functions, hosting target, or real public media have been supplied, so persistent publishing cannot be exercised in this workspace.
- Built-in sample sticker/pack items are illustrative preview data, not real published content or popularity results.
- No installable WhatsApp/WhatsApp Business companion app is included; current share buttons download and provide the manual compatible-app fallback.
- Audio-enabled WhatsApp sticker export/import is not implemented; website video playback supports user-controlled audio.
- Local moderation is browser-local and intentionally not production-secure. Local reports can be viewed, dismissed, removed, and restored; shared Supabase operations remain server-authorized.
- Automated tests cover core navigation/search/report UI, local IndexedDB media and metadata persistence, local packs/reports, validation limits, report/admin validation and ZIP generation. They do not replace live Supabase integration tests or device-level WhatsApp import testing.

## Files
- `src/App.tsx` — application UI and browser workflows.
- `src/main.tsx` — client entry point.
- `src/lib/` — media validation, ZIP generation and report/admin validation.
- `src/*.test.ts(x)` — Vitest unit/component tests.

