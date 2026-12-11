# Don't Panic — Mardo × Supabase 50 GiB Log Studio

> Built for **Supabase Builder Day** · Heart of Gold Edition (`v0.42`)

**Open 50 GiB of Supabase logs locally in 180 ms. Find the Postgres deadlock in 2.55 ms. Audit with the Dreambase 17-Point Launch Checklist. Publish Markdown incident reports live to Supabase.**

## Live Demo

- **Web Showcase & Live Supabase Incident Hub:** https://dont-panic-logs.flooflogic.workers.dev
- **Hosted Supabase Project:** `dont-panic-logs` (`https://yfxhnalrblinkipmigei.supabase.co`)

## What's Inside

1. **Mardo Plugin (`plugin/`, ID `mardo.supabase-logs`)**
   - **120 Hz Structured Log Viewer** (`viewer.js`, `viewer.css`, `log_parser.js`): Renders multi-GiB `.ndjson`, `.jsonl`, and `.log` files with severity highlighting, structured field filtering (`level:error`, `stream:postgres`, `status:504`), a 64-bucket error-density timeline scrubber, expandable JSON metadata, related-event correlation navigation (`cf_ray`, `request_id`, `session_id`, `execution_id`), `Structured | Split | Raw` view switching, and Markdown incident report export without modifying a single byte of the source log.
   - **Zero-Bloat Sparse Search Reuse:** Delegates literal searches (`≥ 10` bytes) directly to Mardo's `mardo-super-search` C11 `min-bloom` index (`2.55 ms` median on 50.00 GiB, `0.977%` index size, `34.5 MiB` peak RAM, `0` false negatives) alongside `slice_reader.mjs` for `< 1 ms` random-access byte windows.
   - **Supabase & Dreambase Sidebar** (`sidebar.js`, `supabase_client.js`, `dreambase_checklist.js`): Auto-connects to your Supabase CLI/project, pulls live NDJSON via `supabase logs --remote --output-format stream-json`, triggers Edge Function incident bursts, runs the Dreambase 17-Point Launch Checklist against live Postgres catalog diagnostics + open log evidence, and publishes Markdown incident reports straight to Supabase.

2. **Hosted Supabase Project (`demo-project/`)**
   - Actively uses **all five core Supabase features**:
     - **Database (Postgres + RLS):** `incident_reports`, `incident_evidence`, `launch_checklist_runs`, `demo_orders`, `demo_telemetry`, and `get_launch_checklist_diagnostics()` RPC.
     - **Auth:** Investigator sign-in/sign-up session guarding writes via RLS.
     - **Storage:** Public-read, authenticated-write `incident-artifacts` bucket storing exported `.md` reports and `.ndjson` evidence slices.
     - **Edge Functions:** `traffic-burst` (fires real DB writes, deliberate RLS policy denial test, Storage upload, and Realtime telemetry) and `incident-triage` (server-side Dreambase Launch Checklist scoring).
     - **Realtime:** Live `postgres_changes` broadcast so incident reports published from Mardo appear immediately in the web hub.

3. **Cloudflare Pages Live Showcase (`web/`)**
   - Two-act visual storyboard: **Act 1 (Mardo logging into Supabase)** → **Act 2 (instant structured 50 GiB project log view)**, followed by live Realtime incident reports, live Edge/Postgres telemetry, live Dreambase Launch Checklist RPC diagnostics, and measured 50 GiB benchmarks.

## Install Plugin in Mardo

```sh
mardo plugin install ./plugin
```

## Deploy Your Own Supabase Instance

```sh
cd demo-project
supabase login
./scripts/setup-and-deploy.sh <PROJECT_REF>
```
