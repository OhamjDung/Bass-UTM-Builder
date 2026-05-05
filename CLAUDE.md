# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML application (`bass_utm_builder.html`) — no build system, no npm, no compilation. Open the file directly in a browser to run it.

## Running / Testing

- Open `bass_utm_builder.html` directly in any modern browser — no server required.
- To use the Supabase backend, replace the placeholder credentials near the top of the script section:
  ```js
  const SUPABASE_URL = 'YOUR_SUPABASE_PROJECT_URL';
  const SUPABASE_ANON_KEY = 'YOUR_SUPABASE_ANON_KEY';
  ```
- Without valid Supabase credentials, the app silently falls back to localStorage — full UI still works.

## Architecture

All HTML, CSS, and JavaScript live in `bass_utm_builder.html`. The structure within the file is:

1. `<head>` — Google Fonts imports and CSS custom properties + component styles
2. `<body>` — Two-panel layout: builder panel (left, fixed 460px) and log panel (right, flex)
3. `<script>` — All application logic

### State (global JS variables)

| Variable | Purpose |
|---|---|
| `selectedSources` | Array of active channel keys (`instagram`, `linkedin`, `facebook`, `twitter`, `email`, `custom`) |
| `dbLogs` | All saved UTM entries retrieved from Supabase or localStorage |
| `generatedLinks` | URLs generated in the current session, before saving |
| `isConnected` | Whether Supabase is reachable |
| `supabaseClient` | Supabase SDK instance (null if credentials missing) |

### Data flow

1. User fills destination URL, selects channels, sets `utm_medium` / `utm_campaign` / `utm_content`
2. Any input change triggers `updateUI()` → regenerates all URLs per selected channel
3. "Save All to Log" calls `saveToLog()` → writes to Supabase `utm_logs` table (or localStorage)
4. `fetchLogs()` pulls updated entries; `renderLog()` rebuilds the log table
5. Supabase real-time subscription (INSERT/UPDATE/DELETE) keeps the log in sync across tabs/users

### Supabase table schema (`utm_logs`)

Columns: `id`, `created_at`, `date`, `source`, `medium`, `campaign`, `content`, `notes`, `url`

The `campaign` dropdown is populated dynamically from distinct values already in the database (`fetchCampaignPresets()`), so campaigns accumulate over time without any hardcoded list.

### Fallback behavior

If `supabaseClient` is null, `saveToLog()` writes to `localStorage` under key `utm_logs`, and `fetchLogs()` reads from the same key. The connection status badge in the UI reflects which mode is active.

## External dependency

Supabase JS SDK v2 loaded from CDN — no other external dependencies.
