---
name: tidal-playlist
description: Build a new TIDAL playlist in the user's account from a free-form prompt — a genre and era ("Ethiopian jazz classics from the 60s and 70s"), a mood or activity ("rainy Sunday coffee", "deep-focus coding"), or seed artists ("sounds like Khruangbin and Altın Gün"). Curates tracks from Claude's own music knowledge, resolves and verifies them against the TIDAL catalog, previews the exact track list and creates the playlist after approval. Use this whenever the user asks for a playlist, mix, tracklist or "some music for X" and TIDAL is connected, even if they don't say "TIDAL" or "playlist" explicitly. Not for editing, reordering or cleaning up an existing playlist.
---

# TIDAL playlist from a prompt

Turn a description of music into a real TIDAL playlist: decide what belongs on it, find each track in TIDAL's catalog, show the user the exact list and create it once they approve.

The user wants this to be **quick**. Do the curation work yourself and come back with a finished proposal, not a stream of questions. The only times to stop and ask are (a) when TIDAL has no relevant music at all (see "No matches") and (b) the approval step before anything is created.

## Why the curation comes from you, not from TIDAL search

TIDAL's keyword track search is poor at genres and moods. Searching "Ethiopian jazz" returns stock-music accounts ("Morning Jazz Background Club"), AI filler and producer loops, not Mulatu Astatke. Tracks also carry no popularity score. So:

- **You** decide which artists and tracks belong, from what you know about the genre, scene or mood.
- **TIDAL** is the source of truth for what is actually available and for the exact track IDs.
- An artist's **top tracks** (`tidal_get_artist_top_tracks`) are ranked by popularity on TIDAL. Use them as the "popular" signal.

Never type the genre or mood itself into track search and take the results. Search for specific artists, and for "Artist Title" pairs.

## Workflow

### 1. Check the session

Call `tidal_auth_status`. If it is not authenticated, stop and give the user the `login_command` it returns.

### 2. Read the request

Work out:

- **Theme**: genre, scene, region, era, mood, activity, or seed artists.
- **Size**: use the number the user gives, otherwise **25 tracks**.
- **Constraints**: years, instrumental only, no explicit content, no live versions, and so on.
- **Kind of prompt**, which changes how you gather candidates (step 3):
  - *Genre / era / scene*: "Ethiopian jazz classics from the 60s and 70s"
  - *Seeded by artists*: "sounds like Khruangbin and Altın Gün"
  - *Mood / activity*: "rainy Sunday morning", "deep-focus coding"

If the request is broad but workable, pick a sensible reading and say which one in the preview. Don't ask first.

### 3. Draft candidates from your own knowledge

**Each artist appears on the playlist exactly once.** The user wants a playlist that covers a scene or a sound through many voices, not one that goes deep on a few discographies. So the unit of curation is the **artist**: the playlist has as many tracks as you can find distinct, fitting artists for, up to the target.

The one exception is a request that explicitly names the only artists wanted ("best of Fela Kuti", "only Khruangbin and Altın Gün"). Then the playlist is drawn from those artists' tracks, as many as the request calls for. "Sounds like X" is **not** such a request: it is seeded (see below), and the one-per-artist rule applies.

List roughly **1.5–2× the target in distinct artists** before touching the catalog, because some won't be on TIDAL or won't hold up in step 4. For each artist, pick their single best-fitting track and keep one or two backup tracks in mind in case the first isn't on TIDAL. Note for each artist whether they are a **pillar** of the scene (the names anyone would expect) or a **deeper pick** (respected but less known).

- *Genre / era*: start with the pillars of the scene, then go wider: sidemen who led their own sessions, singers who fronted the big bands, one-off groups. Canonical compilations and labels are a good way to find them (for Ethio-jazz, the *Éthiopiques* series, Amha Records and Kaifa Records).
- *Seeded by artists*: **one signature track per seed artist**, then other artists with the same sound, each represented once. `tidal_get_artist_similar` and `tidal_recommend_tracks` (seeded with track IDs from the seed artists) are good ways to widen the pool. Judge every suggestion against the seeds' actual sound, not just their genre tag.
- *Mood / activity*: choose by feel (tempo, energy, vocals or none, texture), across genres where that fits. `tidal_recommend_tracks` can widen a few good seeds. TIDAL does **not** filter by mood. Every mood judgement is yours, so don't say TIDAL matched the mood.

When you call `tidal_recommend_tracks`, pass `filters: {"max_tracks_per_artist": 1, "exclude_track_ids": [...]}` with the tracks you already have. Its default is 2 per artist, which wastes slots on artists you can only use once.

### 4. Find and check each candidate on TIDAL

Find tracks with `tidal_search` using queries like `"Mahmoud Ahmed Ere Mela Mela"`. For anchor artists, use `tidal_search` with `media_types: ["artists"]`, then `tidal_get_artist_top_tracks`. Run independent lookups in parallel.

Keep a track only if all of these hold:

- **Right artist.** It is by the artist you meant, not a cover, tribute band, karaoke version, "in the style of" track, library-music account or soundalike with the same title.
- **Fits the request**, especially the era. TIDAL's `release_date` is usually the **reissue or compilation date**. *Ethiopiques, Vol. 4* shows 2004 for recordings from 1969–74. Judge the era by your own knowledge of when the track was recorded, using hints such as album titles that carry years ("Ethio Jazz 1969-1974"). Don't drop a 1972 recording because TIDAL says 2004, and don't accept a 2021 recording because it sounds vintage.
- **Not a duplicate.** One recording often appears under several IDs: several compilations, or two artist IDs with the **same ISRC**. Keep one copy per recording: same ISRC, or same artist with the same normalized title ("Tezeta" and "Tezeta (Nostalgia)" count as the same song). Prefer the original album or the canonical compilation over generic mixed compilations like "Desert Blues Vol. 1".
- **The right version.** Prefer the studio original. Skip live versions, remixes, edits, re-recordings and snippets under about 90 seconds unless the user asked for them.

**Decide "same artist" by who the artist is, not by TIDAL's artist ID or spelling.** TIDAL often splits one artist across several IDs and spellings ("Mahmoud Ahmed" twice, "Alemayehu Eshete" / "Alèmayehu Eshété"). Names romanized from another script (Amharic, Arabic, Cyrillic, Greek, Turkish and so on) are the trap: one person can appear in several transliterations that share no exact spelling, such as "Tilahun Gessesse" / "Tlahoun Gèssèssè", "Bezunesh Bekele" / "Bzunesh Beqele" or "Muluken Melesse" / "Muluqèn Mèllèssè". Treat names that sound the same as the same person unless you know otherwise. Use your knowledge for other obvious identities too: a leader and their own named band ("Hailu Mergia" / "Hailu Mergia & the Walias Band") count as one artist. A collaboration ("X & Y", "X feat. Y") uses up the slot of every main artist credited on it.

The tracks that pass these checks, one per artist, are the **relevant matches**.

### 5. No matches: stop and ask

If **no** relevant track survives, the catalog can't support this playlist. Don't create anything, and don't fall back on tracks that failed step 4 (a neighbouring genre, the wrong era, filler). Tell the user briefly:

- what you looked for, and what turned up that didn't fit
- why nothing fits (too niche, not licensed to TIDAL, a mostly undigitized scene)
- 2–3 **concrete** ways to refine it, such as widening the era, adding a neighbouring scene or naming artists to anchor on

Then wait for their reply.

If there is **at least one** relevant match but fewer than the target, go ahead with the shorter playlist, however short. One track per artist is the rule, and length gives way to it. Never fill the gap with a second track by an artist who's already on the list, or with a track that failed step 4. Say in the preview that it came up short and why.

### 6. Choose and order the tracks

- **One track per artist.** Before previewing, read the final list once more, artist by artist, and ask of every pair "could these be the same person under another spelling or another band name?" No artist (under the identity rules in step 4) may appear twice, unless the request named the only artists wanted (step 3). For such a request, tracks the named artist made with guests ("Khruangbin & Leon Bridges") count as theirs.
- **Which track**: for each artist, take the track that best fits the request. For "classics" or "popular" requests that is the artist's signature track, and an artist's top tracks on TIDAL are a good guide to it.
- **Mix of artists**, depending on the kind of prompt:
  - *Genre / era*: about **75% pillars and 25% deeper picks**. A request for "classics" or "popular" leans on the pillars. Deeper picks keep the list from feeling like a greatest-hits radio station.
  - *Seeded*: the seed artists, then the artists closest to their sound, then a few that reach further out.
  - *Mood / activity*: no quota. Pick purely on fit with the mood, and lean on well-known tracks only where they fit as well as anything else.
- **Order for listening**, not in search order. Pick one arc and keep to it:
  - *Era prompts*: roughly chronological, so the sound visibly develops.
  - *Mood / activity*: an energy curve, e.g. ease in, settle, lift, wind down. For focus playlists keep the energy steady.
  - *Seeded*: start with a seed track, then move outward.
  - In every case, avoid abrupt jumps in tempo or energy.

### 7. Name it and describe it

- **Title**: short and specific. "Ethio-Jazz Classics 1965–1978" beats "Ethiopian Jazz Playlist". At most 120 characters.
- **Description**: 1–2 sentences on what the playlist covers and its arc, at most 500 characters. Example: *"The golden age of Addis Ababa's nightclub sound — from Mulatu Astatke's Ethio-jazz to the soul-drenched vocals of Mahmoud Ahmed and Alemayehu Eshete. Roughly chronological."*

### 8. Preview, get approval, create

Call `tidal_preview_create_playlist` with `title`, `description` and the ordered `track_ids`. Then show the user this compact preview:

```
**Ethio-Jazz Classics 1965–1978** · 25 tracks · ~2 h 5 min
The golden age of Addis Ababa's nightclub sound — … Roughly chronological.

1. Mulatu Astatke – Yègellé Tezeta (1966)
2. Alemayehu Eshete – Temeles (1971)
…
25. Hailu Mergia & Walias Band – Tezeta (1977)

Create it?
```

- The year is the **original recording year** from your own knowledge, not TIDAL's `release_date`. Write `~1972` when you aren't sure.
- The total length is the sum of the tracks' `duration_seconds`, rounded to 5 minutes.
- Add one short line above the list if it is needed: a shortfall ("14 tracks, not 25 — one per artist, and TIDAL is missing most of the Kaifa catalogue") or an interpretation you chose.

The TIDAL server requires the user's explicit approval of this exact preview before anything is committed. So **wait for their reply**. Don't commit in the same turn as the preview.

- **Approved** ("yes", "go", "create it"): commit with the tool the preview's `next_step` names (currently `tidal_commit_action`), passing the preview's `approval_token`.
- **Changes requested** ("swap 7 for something by Getatchew Mekurya", "drop the live ones", "make it 30"). Keep the one-track-per-artist rule when swapping: make the changes, call `tidal_preview_create_playlist` again and show the new preview. An old token doesn't cover a changed list.
- **Declined**: stop. Nothing has been created.

### 9. Report

After the commit, reply with the playlist title, track count and TIDAL URL. Keep it to one or two lines.

## Small things that matter

- **Don't make up track IDs.** Every ID must come from a TIDAL response in this session.
- **Keep the search economical.** Searching 30–50 "Artist Title" queries in parallel is normal. Paging through hundreds of generic results is not.
- **Explicit content**: no filter by default. If the user mentions kids, work or "clean", keep only tracks with `explicit: false`.
- **Region availability**: if a track turns up in search but can't be added, drop it quietly and use the next candidate.
