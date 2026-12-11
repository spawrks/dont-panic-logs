# Supabase Log Studio (`mardo.supabase-logs`)

Structured 120 Hz multi-GiB log viewer and official Supabase + Dreambase connector for Mardo Plugin API v1.

- **Structured Log Viewer:** Renders `.ndjson`, `.jsonl`, and `.log` files (from 1 KB to 50 GiB+) with severity highlighting, structured field filtering (`level:error`, `stream:postgres`, `status:504`), a 64-bucket error-density timeline scrubber, expandable JSON metadata, related-event navigation (`cf_ray`, `request_id`, `session_id`, `execution_id`), and `Structured | Split | Raw` switching without modifying a single byte of the underlying file.
- **Reuses `mardo-super-search`:** Delegates literal searches (`≥ 10` bytes) directly to Mardo's existing `<1%` `min-bloom` C11 search binary (`2.55 ms` median on 50 GiB) and expands exact byte offsets into complete structured NDJSON cards.
- **Supabase & Dreambase Integration:** Auto-detects linked Supabase projects and `supabase` CLI sessions, pulls official remote NDJSON (`supabase logs --remote --output-format stream-json`), correlates logs + Postgres catalog RPC diagnostics with the Dreambase 17-Point Launch Checklist, exports pinned evidence to Markdown incident reports inside Mardo, and publishes live to Supabase Database (RLS), Auth, Storage, Edge Functions, and Realtime.
