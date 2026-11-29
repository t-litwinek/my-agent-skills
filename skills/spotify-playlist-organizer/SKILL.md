---
name: spotify-playlist-organizer
description: >-
  Audits, deduplicates, categorizes, rebalances, sorts, and structures
  Exportify Spotify playlist CSV exports into clean playlists and Spotify
  folder hierarchies. Use when a user wants to organize Spotify playlists
  from CSV files, extract and classify tracks from Liked Songs or
  Shazam/inbox playlists, merge or split overlapping playlists, design a
  Spotify folder structure, sort tracks by artist and album density, or
  generate both full Exportify CSVs and ready-to-paste Spotify URI files.
license: MIT
---

# Spotify Playlist Organizer

Organize a user's Spotify library from flat Exportify `.csv` exports into a clean, deduplicated, sorted, and folder-structured set of playlists — ending with both full Spotify/Exportify `.csv` files and ready-to-paste `spotify:track:...` `.csv` files for fast import into Spotify Desktop.

Scope: Spotify catalog music tracks (`spotify:track:...`) only — podcasts and local files are not supported. Always respond in the user's language, and never modify or overwrite the user's original `.csv` files.

---

## Core Principles

1. **Audit before changing anything:** Inspect all CSVs first and present findings before moving tracks or writing output files.
2. **Respect the user's existing system:** Avoid overly aggressive consolidation. As a default guideline, artists with a substantial catalog (default **≥15 unique tracks**, configurable by the user) deserve their own dedicated playlist.
3. **Detect and ask about external/public playlists:** Use `Added By` to separate the user's own playlists from followed public playlists (e.g., another user's public playlist, an artist-curated playlist, or—when exported—an editorial playlist) and collaborative playlists. Always ask whether to exclude external playlists before classifying tracks.
4. **Combine metadata, audio features, and musical judgment:** Use `Artist Name(s)`, `Album Name`, `Track Name`, `Genres`, and Spotify Audio Features (when present) together — never blindly trust raw `Release Date` (skewed by remasters/compilations) or `Genres` (often missing or mislabeled). Gracefully degrade to metadata and musical judgment if Audio Features or `Genres` are absent.
5. **Proactively suggest a Spotify folder structure (with folder-only emojis):** Exportify flattens all playlists into a single directory, losing any existing Spotify folder hierarchy. Whenever the library has enough playlists to benefit from grouping (typically ~8+), propose a clean, shallow folder structure using **emojis for folders only** (never for playlists by default, since playlists support custom cover art whereas Spotify folders currently do not), chosen for maximally distinct dominant colors and fit with the character/spirit of the playlists inside.
6. **Deliver two mirrored output trees:** Produce both full-column Exportify `.csv` files and headerless `spotify:track:...` ready-to-paste `.csv` files, organized into clean, emoji-free numbered subfolders mirroring the approved Spotify folder hierarchy.

---

## Workflow

### Phase 0 — Onboarding & Exportify Check

Check whether the workspace already contains Exportify `.csv` playlist exports.

- If **no `.csv` playlist files** are present, guide the user to export them with **Exportify** using [references/exportify-and-spotify-guide.md](./references/exportify-and-spotify-guide.md) (log in → click **Export All**, or individual **Export** buttons → unzip into one flat dated folder, e.g., `YYYY-MM-DD/`).
- If `.csv` files **are** present, proceed smoothly with whichever columns and playlists are available (only suggest clicking **Export** next to `Liked Songs` if `Liked_Songs.csv` is missing and the user wants to sort Liked Songs).

### Phase 1 — Discovery & Read-Only Audit

Analyze all `.csv` files using whichever scripting runtime is available in the environment (e.g., Python 3, PowerShell, Node.js). Follow [references/analysis-and-output-spec.md](./references/analysis-and-output-spec.md).

Inspect and report concisely:

1. **Schema & column inventory:** List available columns, fill rates (especially `Genres` and Audio Features if present), and briefly highlight the key columns and data pitfalls.
2. **Playlist classification by ownership & role:**
   - Identify the user's primary Spotify ID from `Added By` (using `Liked_Songs.csv` when populated; otherwise the most frequent non-empty ID, excluding `"spotify"`).
   - Separate: **own playlists**, **external/public followed playlists** (different single `Added By`), **collaborative playlists** (multiple `Added By`), **inbox/dump playlists** (`Liked_Songs`, `Shazam`, etc.), and **duplicate album exports** (e.g., `Saved_Albums.csv` duplicating an existing album playlist).
3. **Vibe & profile per playlist:** Group playlists into initial thematic zones (noting that Exportify flattened any prior Spotify folders) and report track count, unique `ISRC` count, internal duplicates, year span, top artists/genres, and mean audio features (when present).
4. **Artist catalog counts:** Count unique tracks per artist across the user's library (by `ISRC`, then normalized artist + title) to identify which artists meet the dedicated-playlist threshold (default **≥15**) vs. small single-artist playlists below threshold (**<15**).
5. **Inbox / `Liked_Songs` coverage (if present):** Measure how many tracks are already covered in own playlists (exact `Track URI`, same `ISRC`, or alternate edition/remaster) vs. true orphans, and summarize the main orphan clusters.
6. **Overlaps, anomalies & split/merge candidates:**
   - Flag exact/near duplicate playlists, high-overlap pairs, and oversized mixed playlists (>80–100 tracks spanning distinct eras or sonic profiles).
   - Flag anomalies: unsupported non-track rows (`Track URI` not starting with `spotify:track:`, e.g., podcast episodes `spotify:episode:`, local files `spotify:local:`, or empty URIs), single-track playlists, remaster duplicates inside the same playlist, stray unrelated artists inside single-artist playlists, mid-sized artists accidentally fragmented across multiple playlists, and misfiled tracks (e.g., high-energy pop inside a "Chillout" playlist or calm acoustic tracks inside heavy metal).

### Phase 2 — Align on Scope & Rules

Before mapping individual tracks, propose concrete recommended defaults based on the audit and ask **only the decisions actually relevant to this library** (skipping inapplicable items so the user can confirm quickly or tweak exceptions):

1. **External & collaborative playlists:** List detected external/public playlists (other users' or artist-curated followed playlists) and ask whether to exclude them. For collaborative playlists, ask whether to keep them untouched or deduplicate them (warn that re-pasting in Spotify resets `Added By`).
2. **Inbox playlists to unpack:** Confirm whether `Liked_Songs` (and any secondary dumps like `Shazam`) should be distributed across target playlists.
3. **Target playlist architecture:** Confirm the artist-playlist threshold (default **≥15**), suggested merges, any splits of oversized playlists (e.g., separating guitar rock from retro pop or era volumes), and any mood-vs-genre rebalancing (preferring per-artist moves unless per-track exceptions are requested).
4. **Duplicate policy & edge cases:** Ask whether cross-playlist duplicates should be removed (with any desired exceptions, e.g., acoustic ballads kept on both an artist and mood playlist) and how to handle oddball/novelty tracks.
5. **Sorting rule:** Propose the default sort (**Main Artist track count ↓ → A–Z → Album track count ↓ → earliest date ↑ → Album A–Z → original track order within album**) and ask if any playlist needs an override (e.g., album-first for Classical compilations, energy-ascending for focus/ambient, or preserving a user's manual custom order).
6. **Spotify folder structure (for libraries with ~8+ playlists):** Note that Exportify flattened any prior folders; ask whether the user wants to recreate existing Spotify folders or adopt a freshly proposed hierarchy.

### Phase 3 — Reviewable Categorization Proposal

Before generating output files, present a complete, reviewable plan:

- Summary table of all target playlists (sources, base count after deduplication, `+added`, final count) plus cross-playlist cleanups.
- **Proposed Spotify folder hierarchy** (when applicable): Shallow 1-level tree grouping target playlists (plus placement notes for untouched external/collaborative playlists), following the **folder-only emoji** rules in [references/exportify-and-spotify-guide.md](./references/exportify-and-spotify-guide.md).
- **Explicit mapping of every orphan/inbox track** grouped by target playlist with brief notes on borderline choices. For large orphan sets (e.g., >150–200 tracks), write the full per-track table to a reviewable markdown file (e.g., `PLAN.md`) alongside the input folder and show a concise summary plus borderline/uncertain tracks in chat.
- Separate transparent lists of:
  - **Skipped near-duplicates** (alternate remasters/compilations already covered — preferring exact `Track URI` in `Liked_Songs`, then matching `ISRC`, then original studio album).
  - **Uncertain / edge-case tracks** needing a quick decision.

Wait for the user's approval or tweaks before generating CSVs.

### Phase 4 — Generate Mirrored Outputs & Hierarchy

Follow the formatting and layout rules in [references/analysis-and-output-spec.md](./references/analysis-and-output-spec.md).

Create **two sibling output folders** alongside the input folder (using the input folder's `<name>`, never modifying originals):

1. **`<name> organized/`** — Full-column Exportify `.csv` files (exact original columns preserved, UTF-8 without BOM, RFC 4180 quoting, deduplicated, sorted).
2. **`<name> ready-to-paste/`** — Exact same subfolder structure and filenames, containing **only** raw `spotify:track:...` URI lines (one per line, no header, no quotes, no commas) in the exact same sorted order.

When using folders, structure both trees into **shallow, 1-level numbered, emoji-free subfolders** (`01 <Category>/`, `02 <Category>/`, ...) mirroring the approved Spotify hierarchy (keeping utility playlists like Sleep and standalone single-playlist categories at the root). Write a `SUMMARY.md` changelog in `<name> organized/` with final counts, per-playlist deltas, the disk-to-Spotify folder mapping (folder-only emojis), and full tracklists for new or heavily rebuilt playlists.

### Phase 5 — Independent Verification

Always run an automated verification pass over the generated files before finishing:

1. **Schema & syntax:** Every full `.csv` re-parses cleanly with the exact original column count and zero empty/corrupt rows.
2. **Zero internal duplicates:** No duplicate `Track URI` or `ISRC` within any generated playlist.
3. **1:1 mirror parity:** Every full `.csv` has a matching ready-to-paste `.csv` at the exact relative path with identical track count, and every ready-to-paste line matches `^spotify:track:[A-Za-z0-9]+$`.
4. **Coverage & conservation audit:** Re-check `Liked_Songs` (and any unpacked inbox) against the generated playlists and report exact URI matches, same-ISRC matches, alternate editions, intentionally external-only tracks, confirming **0 unexplained orphans** and **0 silently dropped tracks**.

### Phase 6 — Spotify Desktop Handoff

Guide the user through applying the generated files in Spotify Desktop using [references/exportify-and-spotify-guide.md](./references/exportify-and-spotify-guide.md):

- Present the final **Spotify folder hierarchy** (folder-only emojis per the guide, noting untouched external/collaborative and standalone/pinned playlists).
- Explain the fast **copy-paste workflow** in the **Spotify Desktop app** using `<name> ready-to-paste/`: open a file → `Ctrl+A` → `Ctrl+C` → click the target playlist (clearing old tracks with `Ctrl+A` → `Delete` first if replacing) → `Ctrl+V` (for very large playlists — e.g., several hundred tracks — paste in smaller batches if Spotify Desktop freezes or drops tracks on a single paste).
- If the user asks about clearing `Liked_Songs` to use as a future inbox buffer, present both options honestly (keeping `Liked_Songs` sorted newest-first with a cutoff date preserves discovery timestamps and recommendation signals vs. clearing for strict Inbox Zero after verifying imports and external-only tracks).

---

## Reference Files

Load these only when needed:

- [references/exportify-and-spotify-guide.md](./references/exportify-and-spotify-guide.md) — Exportify export instructions, CSV schema pitfalls, Spotify Audio Features glossary, and Spotify Desktop folder/emoji & paste workflow.
- [references/analysis-and-output-spec.md](./references/analysis-and-output-spec.md) — Track identity/dedup rules, ownership detection, similarity & rebalancing heuristics, sorting algorithm, output CSV formatting, and verification checklist.
