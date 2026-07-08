### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** In `flask shell`, set a user's `listening_streak` to 12 and
`last_listened_at` to a Saturday (2026-07-04). Called `update_listening_streak()` with
`now` set to the following Sunday (2026-07-05). Streak dropped to 1 instead of
incrementing to 13, matching kenji's report.

**How I found the root cause:** Traced `record_listening_event()` → `update_listening_streak()`
in `services/streak_service.py`. The increment branch is
`elif days_since_last == 1 and today.weekday() != 6`. Since `days_since_last == 1` was
true, the only way to reach the `else` (reset) was the second condition failing.

**The root cause:** Python's `datetime.weekday()` returns 6 for Sunday. The condition
`today.weekday() != 6` evaluates to False on any Sunday, so even when a user listened
on consecutive days, the increment branch was skipped and the streak fell through to
the reset branch (`streak = 1`) whenever the second day happened to be a Sunday.

**My fix and side-effect check:** Removed the `and today.weekday() != 6` clause, leaving
`elif days_since_last == 1:` as the sole condition for incrementing. This is the correct
condition on its own — "exactly one day since last listen" is what should trigger an
increment, regardless of which weekday it falls on. Re-ran the reproduction case (streak
now correctly goes 12 → 13) and also tested non-Sunday day transitions and the
skip-a-day reset case (`days_since_last > 1`) to confirm those paths were untouched.

### Issue #2 — The last song in a playlist never shows up

**How I reproduced it:** Called `get_playlist_songs()` in `flask shell` for a playlist
with a known song count and compared the returned list length to the actual number of
entries in `playlist_entries` for that playlist — the returned list was always one
short, and it was always the most-recently-added (highest position) song missing.

**How I found the root cause:** Traced `GET /playlists/<id>/songs` → `routes/playlists.py`
→ `playlist_service.get_playlist_songs()`. The SQL query itself is correct: it joins
`playlist_entries` to `Song` and orders by `position` ascending, so all songs are
fetched in the right order. The bug is in the return statement.

**The root cause:** The final line is `[song.to_dict() for song in songs[:-1]]`. The
`songs[:-1]` slice drops the last element of the already-correctly-ordered list before
returning it. Since the list is sorted ascending by position, the last element is
always the most recently added song — so it's silently dropped every time, regardless
of playlist size. The docstring even claims the function "returns all songs in the
playlist," which is inconsistent with what the code does.

**My fix and side-effect check:** Removed the `[:-1]` slice so the full ordered list is
returned. Re-ran the reproduction case and confirmed the returned count now matches the
actual entry count, with the newest song included. Also checked `get_playlist()` and
`get_user_playlists()` in the same file — neither touches song lists, so they were
unaffected. Confirmed playlists with only 1 song now correctly return that song instead
of an empty list, which was a related edge case this bug also caused.

### Issue #3 — The same song keeps showing up twice in search

**How I reproduced it:** Called `search_songs("Anthem")` in `flask shell`. "Crown Heights
Anthem," which has 3 associated tags (rap, hip-hop, boom bap), returned 3 identical
entries in the results list.

**How I found the root cause:** Read `search_service.py`. The query joins `song_tags` to
`Song`, but the `WHERE` clause only filters on `Song.title` and `Song.artist` — the tag
columns from the join are never referenced in the filter. That was the signal: a join
with no purpose in the filter logic is a red flag for unintended row multiplication.

**The root cause:** `outerjoin(song_tags, ...)` produces one result row per matching
(song, tag) pair. Songs with zero or one tag return a single row and appear correct.
Songs with multiple tags return one duplicate row per tag — so a song with 3 tags
appears 3 times, exactly matching simone's report. The join was unnecessary in the
first place, since tags are loaded separately via the `Song.tags` relationship in
`to_dict()`.

**My fix and side-effect check:** Removed the `outerjoin` on `song_tags` entirely,
since it wasn't used for filtering. Re-ran the reproduction case: "Crown Heights Anthem"
now returns exactly once. Confirmed tags still appear correctly in the response (loaded
via the separate relationship, untouched by this change). Also checked songs with 0 and
1 tags to confirm no regression — both still return single results.