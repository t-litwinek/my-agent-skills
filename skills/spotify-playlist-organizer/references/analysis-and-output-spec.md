# Analysis, Sorting & Output Specification

## 1. Track Identity & Deduplication Rules

Match tracks using a three-tier identity hierarchy so remasters, single edits, and compilation releases are handled accurately:

1. **Exact `Track URI`:** `spotify:track:<id>` — exact same Spotify catalog object.
2. **Normalized `ISRC`:** `ISRC.strip().upper()` (when non-empty) — exact same studio recording across different albums/singles. Use this as the primary deduplication key inside every playlist.
3. **Normalized `(MainArtist, BaseTitle)` (near-duplicate detection):**
   - `MainArtist`: first artist before `;` in `Artist Name(s)`, lowercased and trimmed.
   - `BaseTitle`: lowercased `Track Name` with trailing edition suffixes stripped (`- remaster...`, `- rerecorded...`, `- single...`, `- radio...`, `- live...`, `- album...`, `- edit...`, `- version...`, `- 19xx/20xx...`, `- deluxe...`, `- bonus...`, `- from ...`), parenthetical/bracketed tags stripped, and punctuation collapsed.
   - **Rule:** Never silently drop near-duplicates without surfacing them. Distinguish *true duplicate editions* (e.g., original album vs. remaster/re-recording of the same song → keep one, preferring in order: **(1) exact `Track URI` present in `Liked_Songs.csv`** so Spotify's liked badge stays lit, **(2) matching `ISRC` in `Liked_Songs.csv`**, **(3) original studio album over compilations/re-recordings**) from *distinct artistic performances* (e.g., live concert medley, orchestral cover, different artist's cover, different classical soloist → offer to keep both and annotate clearly).

---

## 2. Ownership & Playlist Role Detection (`Added By`)

Inspect `Added By` across all exported CSVs before proposing changes:

- **User's primary ID:** The single non-empty `Added By` value in `Liked_Songs.csv` (when present and populated); otherwise the most frequent non-empty `Added By` across playlists **excluding** `"spotify"` (if any Spotify-owned playlist appears in the export). If still ambiguous, ask the user to confirm.
- **Own playlist:** 100% of non-empty `Added By` values equal the user's primary ID.
- **External / public followed playlist:** 100% of `Added By` values belong to a *different* ID (e.g., another user's public playlist, an artist-curated playlist, or—when exported—a Spotify-owned playlist). Note that due to Spotify's November 2024 API restrictions, Exportify may omit Spotify-owned editorial/algorithmic playlists altogether.
  - **Mandatory check:** Explicitly list these external playlists and ask the user whether to skip/exclude them.
  - **Coverage catch:** If an external playlist is excluded, recompute `Liked_Songs` orphans *excluding* that playlist — or verify whether tracks found only in that external playlist should stay intentionally covered by it rather than copied into the user's own playlists.
- **Collaborative playlist:** Contains rows from the user's ID *and* one or more other IDs. Keep intact unless the user explicitly asks to deduplicate or sort it.
- **Inbox / dump playlists:** `Liked_Songs.csv` plus discovery dumps (e.g., Shazam exports) whose contents should be unpacked into specific playlists.
- **Album export duplicates:** Check `Saved_Albums.csv` (if present) for 95–100% overlap with any existing full-album playlist.

---

## 3. Similarity, Splitting & Rebalancing Heuristics

### Detecting Merge Candidates
For pairs of own playlists `(A, B)`, inspect:
- **Track overlap:** `shared_unique_ISRC / min(|A|, |B|)`
- **Artist & genre overlap:** shared top artists and dominant genres
- **Audio profile comparison (when Audio Features are present):** compare mean `Energy`, `Valence`, `Danceability`, `Acousticness`, `Instrumentalness`, and `Loudness` (do **not** use `Popularity`, which fluctuates per release/remaster)

Prioritize conservative merges:
1. Near-100% duplicate playlists or album exports.
2. Small single-artist playlists **below the user's artist threshold** (default `<15` unique tracks across the whole library; artists with `≥15` unique tracks keep a dedicated playlist).
3. Overlapping genre/vibe playlists whose tracks share artists and sonic profiles (after relocating any misfiled tracks first — e.g., moving soundtrack/metal tracks out of a pop playlist, or removing stray unrelated artists from a single-artist playlist).

### Splitting Oversized Mixed Playlists
When a single broad playlist grows unwieldy (>80–100 tracks) and mixes incompatible vibes:
- Do **not** split on raw `Release Date` (remaster/compilation skew).
- Inspect natural clusters combining **audio features** (`Acousticness` vs. `Energy` vs. `Danceability`, when present), **genres**, and **actual historical eras**:
  - E.g., calm/acoustic vintage oldies (50s–60s soul/crooners/folk) vs. upbeat retro pop/disco/synth (70s–90s) vs. guitar-driven classic rock vs. 2000s dance-pop vs. modern radio/house pop.
- Keep all tracks by the same artist together unless the user explicitly wants era-based splits for a multi-decade artist.

### Rebalancing Overlapping Mood vs. Genre Playlists (Per-Artist Rule)
When balancing a calmer/mood playlist against a heavier/genre playlist:
- Compute **per-artist mean profiles** (`Energy`, `Acousticness`, `Valence`, `Loudness`, `Tempo` when available) across both playlists.
- Propose moving entire artists to the better-fitting playlist to avoid fragmenting an artist across both lists, unless the user requests specific exceptions (e.g., keeping a heavy band's acoustic ballads on a calm mood playlist).

---

## 4. Default Track Sorting Algorithm

Sort every output playlist deterministically unless the user specifies an exception:

1. **Level 1 — Main Artist Density:** Count of tracks on that playlist sharing the same `MainArtist` (first artist before `;` in `Artist Name(s)`) **descending**; tie-break by `MainArtist` case-insensitive `A–Z`.
   - *Why first artist only:* Keeps collaborations (e.g., `Artist A;Artist B`) grouped right next to `Artist A`'s solo tracks.
2. **Level 2 — Album Density:** Count of tracks within `(MainArtist, Album Name)` **descending**; tie-break by earliest `Release Date` in that `(MainArtist, Album Name)` group **ascending**, then `Album Name` case-insensitive `A–Z`.
   - *Why album density over album date:* Remaster and Greatest Hits compilation dates frequently break chronological order on Spotify; density reliably places the user's core albums at the top of each artist's section.
3. **Level 3 — Original Relative Order:** Preserve the original relative order of tracks inside the same `(MainArtist, Album Name)` group so full albums and suites keep their intended tracklist sequence.

### Supported Per-Playlist Overrides (Offer When Relevant)
- **Album-first sort** (e.g., Classical/Opera compilations where different soloists appear on one compilation album): `Album Name` track count DESC → `Album Name` A–Z → original relative track order.
- **Energy ascending** (when Audio Features are present — e.g., ambient/study playlists where calmest tracks should play first and dynamic tracks last).
- **Custom manual order adaptation:** If the user shares an existing custom track order (e.g., screenshot or pre-ordered CSV), preserve their manual placements and slot newly added tracks cleanly into matching count/alphabetical positions.

---

## 5. Mirrored Output Folders & CSV Formatting

Never overwrite the input directory. Create two sibling directories beside the input folder using the input folder's `<name>` (e.g., `<name> organized/` and `<name> ready-to-paste/`).

### Folder Hierarchy Layout
When using a Spotify folder hierarchy (recommended for ~8+ playlists), mirror it on disk using **1-level numbered subfolders** with clean, emoji-free names:

```text
<name> organized/                      <name> ready-to-paste/
├── 01 <Category>/                     ├── 01 <Category>/
│   ├── Playlist_A.csv                 │   ├── Playlist_A.csv
│   └── Playlist_B.csv                 │   └── Playlist_B.csv
├── 02 <Category>/                     ├── 02 <Category>/
│   └── ...                            │   └── ...
├── Standalone_Playlist.csv            ├── Standalone_Playlist.csv
└── SUMMARY.md
```

- Map each numbered disk folder to its suggested emoji-prefixed **Spotify UI** folder name in `SUMMARY.md` and the final reply, following the **folder-only emoji** rules in [exportify-and-spotify-guide.md](./exportify-and-spotify-guide.md) (no default emojis on playlists, including standalone root playlists).
- Keep utility playlists (e.g., *Sleep / White Noise*) and single-playlist categories (e.g., standalone *Classical*) at the root rather than inside 1-playlist folders.
- Do not include excluded external playlists in the output folders; note their recommended Spotify folder placement in `SUMMARY.md` and the final reply.

### Full Exportify CSV Format (`<name> organized/`)
- **Encoding:** UTF-8 **without BOM** (matches Exportify's native output).
- **Columns:** Exact same header and column order as the source CSVs.
- **Quoting:** RFC 4180 compliant — quote text fields (`Track Name`, `Album Name`, `Artist Name(s)`, `Genres`, `Record Label`, and any field containing `,`, `"`, or newlines), escaping internal double quotes as `""`.

### Ready-to-Paste CSV Format (`<name> ready-to-paste/`)
- **Encoding:** UTF-8 **without BOM**.
- **Content:** **No header row**, no quotes, no commas — strictly one `Track URI` per line (`spotify:track:...`), in the exact same sorted order as the corresponding full `.csv`.

### Summary File (`<name> organized/SUMMARY.md`)
Include:
- High-level stats (playlist count before/after, excluded external playlists, `Liked_Songs` coverage).
- **Recommended Spotify folder tree:** Disk subfolder → Spotify folder name mapping (folder-only emojis, no default playlist emojis) plus placement notes for untouched external/collaborative playlists.
- Table of all generated playlists with track counts and deltas vs. input.
- Per-playlist changelog (added, moved, removed duplicates) so the user can also perform targeted manual edits in Spotify if preferred.
- Full tracklists of any newly created or heavily split/rebalanced playlists.

---

## 6. Post-Generation Verification Checklist

Run an automated verification script over both output folders before reporting completion:

- [ ] Every full `.csv` parses cleanly back into the exact original column count.
- [ ] Zero internal duplicate `ISRC` or `Track URI` values inside any playlist.
- [ ] Zero unsupported non-track or empty-URI rows remaining (only `spotify:track:...` rows).
- [ ] Exact 1:1 file-path and row-count match between `<name> organized/` and `<name> ready-to-paste/`.
- [ ] Every line in `<name> ready-to-paste/**/*.csv` matches `^spotify:track:[A-Za-z0-9]+$`.
- [ ] Track conservation checked: every removed row is explicitly accounted for (duplicate, unsupported non-track row, excluded external playlist, or user-approved removal — zero silently dropped tracks).
- [ ] Full coverage audit of `Liked_Songs.csv` (and any unpacked inbox) confirming **0 unexplained orphans**.
