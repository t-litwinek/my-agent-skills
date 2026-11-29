# Exportify & Spotify Desktop Guide

## 1. How to Export Playlists with Exportify

If the user has not exported their Spotify library yet, guide them through these steps:

1. Open **Exportify** (`exportify.app` or the open-source Exportify web app) and log in with Spotify.
2. Click **Export All** to download a `.zip` archive containing `Liked_Songs.csv`, `Saved_Albums.csv`, and accessible playlists as flat `.csv` files — or click individual **Export** buttons if the user only wants specific playlists.
   - No extra configuration is needed in Exportify; it automatically exports its standard columns and flattens any existing Spotify playlist folders (folder structure will be suggested or rebuilt later). Due to Spotify's November 2024 API restrictions, Exportify may not export Spotify-owned editorial/algorithmic playlists.
3. Unzip all `.csv` files into a dedicated dated folder (e.g., `YYYY-MM-DD/`), keeping the flat structure intact.
4. Note that `Saved_Albums.csv` (or empty playlists) may contain 0 tracks or duplicate a full-album playlist — inspect and skip/deduplicate during Phase 1.

---

## 2. Exportify CSV Schema & Known Pitfalls

A full Exportify export typically contains **up to 25 columns** (some Exportify instances or Spotify API limitations may omit Audio Features or `Genres` — always preserve the exact columns present in the user's input CSVs and fall back gracefully when optional columns are missing):

| Category | Columns | Categorization Role |
| :--- | :--- | :--- |
| **Core Identity & Metadata** | `Track URI`, `ISRC`, `Track Name`, `Album Name`, `Artist Name(s)` | Strongest signals. `Artist Name(s)` (semicolon-separated) maps tracks to existing artist/genre homes. `Album Name` often resolves missing genres (e.g., `(Original Video Game Soundtrack)`, `Sleep Sounds`, `Christmas Jazz`). `ISRC` detects duplicate recordings across different editions/remasters. |
| **Ownership & Context** | `Added By`, `Added At`, `Popularity` | `Added By` separates own playlists from followed external/public playlists (other users' or artist-curated playlists) and collaborative playlists. `Added At` preserves discovery history. |
| **Genre & Era** | `Genres`, `Release Date` | Useful broad buckets (`classical`, `soundtrack`, `metal`, `pop`, `lo-fi`), but **never rely on them blindly** — see pitfalls below. |
| **Audio Features (Vibe)** | `Energy`, `Valence`, `Danceability`, `Acousticness`, `Instrumentalness`, `Speechiness`, `Loudness`, `Tempo` | Essential for separating mood/vibe within the same genre or artist (e.g., heavy tracks vs. calm ballads, ambient vs. energetic soundtrack, vocal vs. instrumental). |
| **Secondary / Rarely Needed** | `Key`, `Mode`, `Time Signature`, `Liveness`, `Explicit`, `Duration (ms)`, `Record Label` | Occasionally useful (`Speechiness` for podcasts/spoken word, `Liveness > 0.8` for live recordings, `Record Label` for game/classical labels). |

### Critical Data Pitfalls (Always Guard Against These)

1. **Misleading `Release Date` on classic/retro tracks:** Spotify stores the release date of the *remaster, deluxe edition, or Greatest Hits compilation*, not the original song release year. Many older catalog tracks (e.g., 1950s–1980s) appear with 2000s–2020s dates in CSVs. Never split retro playlists into eras using raw `Release Date` alone — use actual musical era + audio features (`Acousticness`, `Energy`, `Danceability`, when present) + `Genres`.
2. **Missing `Genres`:** It is common for a substantial share of tracks to have an empty `Genres` column (Spotify assigns genres at the artist level and often leaves newer, niche, or soundtrack artists blank). Fall back to `Album Name`, `Artist Name(s)`, and Audio Features (when present).
3. **Artist-level `Genres` bleed across unrelated tracks:** Because Spotify assigns `Genres` per artist rather than per track, an artist who has recorded multiple styles or released a holiday album can carry tags (such as `christmas`) onto unrelated non-holiday songs. Always verify track and album titles before classifying tracks by `Genres` alone — especially for seasonal/holiday playlists.
4. **Unsupported non-track rows (out of scope):** This skill supports Spotify catalog music tracks (`spotify:track:...`) only; podcasts and local files are not supported. If a music playlist CSV contains non-track rows (`Track URI` not starting with `spotify:track:`, such as `spotify:episode:`, `spotify:local:`, or blank URIs), flag and exclude them during cleanup.
5. **Same song, different `Track URI` and `ISRC`:** Single edits, remasters, and compilations of the same song may carry distinct `ISRC` values. Match normalized `(MainArtist, BaseTitle)` in addition to `ISRC` to catch near-duplicates.

---

## 3. Spotify Audio Features & Metadata Glossary

Use this concise reference if the user asks what the `.csv` columns mean:

- **`Energy` (`0.0–1.0`):** Perceived intensity and activity (loudness, timbre density, distortion, dynamic drive). Metal/EDM sits near `0.8–0.98`; ambient/solo piano sits near `0.05–0.30`.
- **`Valence` (`0.0–1.0`):** Musical positiveness/cheerfulness (computed from audio, **not lyrics**). High = upbeat/euphoric; low = sad, dark, melancholic, or angry.
- **`Danceability` (`0.0–1.0`):** Suitability for dancing based on tempo stability, beat strength, and rhythmic regularity.
- **`Acousticness` (`0.0–1.0`):** Confidence that the track uses acoustic instruments rather than amplified/electronic production.
- **`Instrumentalness` (`0.0–1.0`):** Confidence that a track has **no vocals** (`> 0.5` likely instrumental; `0.85+` high confidence). Wordless "ooh/aah" sounds count as instrumental, while singing/opera/rap pulls the score near `0.0`.
- **`Speechiness` (`0.0–1.0`):** Presence of spoken words (`< 0.33` music, `0.33–0.66` rap/spoken-word mix, `> 0.66` podcasts/audiobooks).
- **`Liveness` (`0.0–1.0`):** Presence of a live audience (`> 0.8` almost certainly a live recording).
- **`Loudness` (dB, typically `-60` to `0`):** Average mastered loudness. Modern heavy/pop mastering sits around `-2` to `-6 dB`; classical orchestras (`-18` to `-22 dB`) and sleep noise (`-30` dB or lower) are much quieter.
- **`Tempo` (BPM):** Estimated beats per minute (algorithms occasionally detect half-time or double-time).
- **`Key` (`0–11`, `-1` unknown) & `Mode` (`1` major / `0` minor):** Musical pitch class (`0=C, 1=C#, 2=D, ..., 9=A, 10=A#, 11=B`). E.g., `Key=9, Mode=0` is A minor.
- **`Time Signature`:** Beats per bar (e.g., `4` for 4/4, `3` for 3/4 waltz).
- **`ISRC`:** International Standard Recording Code — unique fingerprint of a specific studio recording (2-letter country + 3-char registrant + 2-digit year + 5-digit ID).
- **`Popularity` (`0–100`):** Recent streaming popularity of **that specific release/URI** (not all-time fame; an obscure remaster of a world-famous hit can score `< 10`).

---

## 4. Applying Results in Spotify Desktop

### Designing & Creating the Spotify Folder Hierarchy

Because **Exportify flattens a user's Spotify library into a single directory of `.csv` files**, any existing Spotify playlist folders are lost in the export. Whenever a library has enough playlists to benefit from grouping (typically ~8+ playlists), proactively propose a clean folder hierarchy so the user can rebuild or upgrade their Spotify layout. For small libraries, keep playlists flat at the root.

#### Structure & Grouping Rules
1. **Keep the hierarchy shallow (1 level of folders by default):** Avoid nested subfolders so mobile browsing stays effortless, all folders fit cleanly on screen, and the disk mirror stays simple. Only introduce a second nesting level if the user explicitly wants one (for example, to group 3+ dedicated playlists under a single franchise or theme).
2. **Group by listening context, mood, and genre** (not alphabetically) — and respect the **folder shuffle rule**: playing a folder in Spotify Desktop shuffles all playlists inside it. Keep musically compatible playlists together.
3. **Keep utility and single-playlist categories outside folders:** Place standalone functional playlists (e.g., *Sleep / White Noise*, so noise never interrupts music shuffle) and 1-playlist categories (e.g., standalone *Classical*) at the root (pinned if used frequently) instead of wrapping a single playlist in a 1-item folder.
4. **Isolate shared and seasonal zones:** Consider a dedicated folder for collaborative/shared playlists and another for seasonal playlists (e.g., *Holiday / Christmas*) placed at the bottom of *Custom order*.

#### Emoji Policy — Folders Only (Visual Identification)
- **Do NOT suggest emojis for playlists by default** (including standalone playlists outside folders). Spotify playlists already support custom cover images (or album-art grids) for visual identification. Only suggest emojis for playlist names if the user explicitly asks for them.
- **DO suggest a leading emoji for every Spotify folder**, because **Spotify currently does not allow setting custom cover images for folders** — every folder shares the same generic folder icon in *Your Library*, so the emoji acts as its primary visual anchor.
- **Maximize color uniqueness across all folders:** Treat the full folder list as a color palette and assign each folder a **distinct dominant color** (and recognizable silhouette) so adjacent or nearby folders never visually blend together in the sidebar. Avoid repeating dominant hues across folders (e.g., never pair two yellow hand emojis like `🤘` and `🤝`, or stack multiple dark monochrome icons when distinct colored icons fit).
- **Match the character and spirit of the playlists inside:** Pick expressive icons whose motif and mood genuinely reflect the folder's music rather than generic colored dots/squares (e.g., red `🎸` for Rock, deep indigo/violet `🌌` for Ambient, green `🎄` for Holiday, blue-gray `👥` or purple `💜` for Shared/Collaborative, silver/white-accented `🎬` or bright `🎮` for Soundtracks & Games — always re-checking color uniqueness across the entire folder set whenever folders are added or swapped).
- **Offer 2–3 color-checked alternatives** if a folder has a subjective vibe or the user wants a different feel, ensuring every alternative stays color-distinct from the other folders.
- **Keep filesystem folder names emoji-free:** Use clean numbered paths on disk (`01 Metal/`, `02 Rock/`) and reserve emojis for the Spotify UI folder tree and `SUMMARY.md`.

#### Creating Folders in Spotify Desktop
1. Playlist folders can be created in the **Spotify Desktop app** (Windows/macOS) or **Web Player**: right-click in *Your Library* → **Create folder** (changes sync automatically to mobile).
2. Set *Your Library* sorting to **Custom order** so folders stay in the user's preferred priority order (e.g., daily genres at the top, seasonal folders at the bottom).

### Fast Import via `ready-to-paste/` Files
Bulk track pasting from `spotify:track:...` URI lines requires the **Spotify Desktop app** (it is unreliable or unsupported in the Web Player and mobile apps):

1. Open the target `.csv` file inside `<name> ready-to-paste/` in any plain-text editor (Notepad, VS Code, TextEdit).
2. Press `Ctrl+A` → `Ctrl+C` (or `Cmd+A` → `Cmd+C` on macOS).
3. In Spotify Desktop, open the destination playlist:
   - If updating an existing playlist to apply the new order/deduplication: click any track → `Ctrl+A` → `Delete` first.
   - Click the empty playlist area and press `Ctrl+V` (`Cmd+V`).
4. All tracks appear immediately in the exact sorted order.
   - *Very large playlists (hundreds of tracks):* if Spotify Desktop lags, freezes, or fails to add all tracks on a single paste, paste in smaller batches (avoiding trailing blank lines) or use an alternative CSV import tool below.
   - *Collaborative playlists:* warn the user that clearing and re-pasting resets the **"Added by"** attribution on every track to the user. If preserving collaborator attribution matters, advise manually deleting only the flagged duplicates inside Spotify instead of replacing the whole playlist.
   - *Alternative import:* the full-column Exportify `.csv` files in `<name> organized/` can also be imported via third-party tools (Soundiiz, TuneMyMusic) since they preserve exact `Track URI` and `ISRC`.

### What to Do With `Liked Songs` Afterwards
When the user asks whether to clear `Liked Songs` to use it as an empty inbox buffer:

- **Option A — Keep `Liked Songs` intact (cutoff-date buffer):** Sort `Liked Songs` by *Date added (newest first)* and treat today's date as the cutoff line. Anything liked later appears at the top as a natural 1-click buffer while preserving discovery timestamps (`Added At`) and Spotify's recommendation signals (*Discover Weekly*, *Release Radar*, *Daily Mix*).
- **Option B — Clear `Liked Songs` (true Inbox Zero):** Convenient for a clean zero-counter inbox, **only after** verifying all target playlists are imported into Spotify and saving the exported `Liked_Songs.csv` backup. Explicitly warn if any liked tracks live **only** inside an external followed playlist (if that curator edits/deletes their playlist later, those likes would be lost unless backed up).
