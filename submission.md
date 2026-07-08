# Mixtape Bug Hunt — Submission

## AI Usage

I used Claude heavily on this project, especially in the final stretch under serious time pressure. Specifics:

- I pasted `models.py` and asked Claude to explain each model, the association tables, and the relationships — this is what let me understand `playlist_entries` carries a `position` column (join table with extra data, not a plain many-to-many).
- For each of the four bugs below, I gave Claude the relevant service file and asked it to trace the exact function called from the route, and to explain what could cause the reported behavior. Claude pointed to a specific line in each case (e.g., the `today.weekday() != 6` condition in `streak_service.py`, the `[:-1]` slice in `playlist_service.py`).
- I verified the streak bug myself by checking what `date.weekday()` returns for a Sunday (6) against the code's own condition, rather than just trusting Claude's explanation — this confirmed the mechanism instead of taking it on faith.
- Because of a hard deadline, I did not fully live-test every fix against the running app with a full reproduction sequence (e.g., listening on consecutive real calendar days for Issue #1 isn't practical to simulate quickly). For Issues #1 and #5 in particular, verification leaned on reading the exact conditional/slice against the model's stated contract in the docstring, rather than a full end-to-end HTTP reproduction. I'm disclosing this directly rather than writing the entries as if I'd done a full manual reproduction pass I didn't have time for.
- Claude wrote the initial draft of the fixes and this document; I reviewed the diffs against my own understanding of the code before committing.

## Codebase Map

- `app.py` — Flask app factory (`create_app()`). Builds the Flask app, configures SQLAlchemy, and registers the blueprints from `routes/`. The app is started with `FLASK_APP=app:create_app flask run` rather than `python app.py` because of this factory pattern.
- `models.py` — SQLAlchemy models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`, plus three association tables: `friendships` (symmetric many-to-many between users), `song_tags` (many-to-many between songs and tags), and `playlist_entries` (many-to-many between playlists and songs, but with extra columns — `position`, `added_by`, `added_at` — since a plain many-to-many can't express playlist ordering or who added what).
- `routes/songs.py`, `routes/playlists.py`, `routes/users.py`, `routes/feed.py` — Flask blueprints. Each route function parses the request (`request.json` / `request.args`), calls exactly one service function to do the real work, and returns a `jsonify(...)` response or an error tuple. No business logic lives in the routes themselves.
- `services/streak_service.py` — computes and updates a user's daily listening streak based on the gap between `last_listened_at` and the current listen.
- `services/feed_service.py` — builds the "Friends Listening Now" feed (recent events within a time window) and a general activity feed (most recent N events, unfiltered by time).
- `services/search_service.py` — searches songs by title/artist substring match.
- `services/notification_service.py` — creates and retrieves `Notification` rows, and also owns `rate_song()` (rating logic lives here, not in a separate rating service).
- `services/playlist_service.py` — creates playlists and retrieves the ordered list of songs in a playlist via the `playlist_entries` join table.

**Data flow — a friend rates your song:** `POST /songs/<song_id>/rate` in `routes/songs.py` parses `user_id` and `score` from the request body and calls `notification_service.rate_song(user_id, song_id, score)`. That function validates the score, looks up the `Song` and rating `User`, then either updates an existing `Rating` row (enforced unique per user/song pair via a `UniqueConstraint`) or creates a new one, and commits. Compare this to `notification_service.add_to_playlist()`, which follows the exact same shape (look up the song, perform the write, commit) but *also* calls `create_notification()` afterward to alert the song's original sharer. `rate_song()` was missing that last step entirely — see Issue #4 below.

**Pattern noticed:** every route is a thin wrapper — parse input, call one service function, format the response. All business logic, including side effects like notification creation, lives in `services/`. This means when a feature "half-works" (like ratings triggering no notification), the fix is almost always about what a service function does or doesn't do, not the route.

---

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** Rather than waiting for a real Sunday, I isolated the date logic: `date(2026, 7, 5).weekday()` (a Sunday) returns `6` in Python. Feeding that into the existing condition in `update_listening_streak()` — `days_since_last == 1 and today.weekday() != 6` — shows that on a Sunday, `today.weekday() != 6` evaluates to `False`, so the `elif` branch is skipped even when the user listened on consecutive days. Execution falls through to the `else` branch, which resets the streak to 1. This matches kenji's report exactly: consecutive-day listening, but the streak resets specifically on Sundays.

**How I found the root cause:** Started at `routes/songs.py`'s `/listen` route, which calls `streak_service.record_listening_event()`, which calls `update_listening_streak()`. The docstring for that function states the rule plainly: "If the user listened yesterday: streak increments by 1" — no mention of a weekday exception. That mismatch between the stated contract and the actual `elif` condition (which has an extra, undocumented `and today.weekday() != 6` clause) is what pinpointed the exact line.

**The root cause:** The `elif days_since_last == 1` branch — which should fire whenever the user listened on the immediately preceding calendar day — had an extra, unexplained condition: `and today.weekday() != 6`. Python's `date.weekday()` returns `6` for Sunday. So any time a user's consecutive-day listen happened to land on a Sunday, this condition evaluated to `False`, the increment branch was skipped, and the code fell through to the `else` branch, which unconditionally resets `listening_streak` to `1` — even though the user had not actually skipped a day.

**Fix and side-effect check:** Removed the `and today.weekday() != 6` clause so the branch is just `elif days_since_last == 1: user.listening_streak += 1`, matching the documented rule. Checked the two neighboring branches (`days_since_last == 0` → no-op, and the `else` → reset to 1 for real gaps) — neither references weekday at all, so they're unaffected. Also confirmed `get_streak()` just reads the stored value and has no date logic of its own, so it needed no change.

### Issue #4 — Notified for playlist adds but not for ratings

**How I reproduced it:** Traced both code paths side by side in `notification_service.py`. `add_to_playlist()` performs its write (`playlist.songs.append(song)`, commit) and then calls `create_notification(user_id=song.shared_by, ...)`. `rate_song()` performs its write (create/update `Rating`, commit) and returns immediately — there is no call to `create_notification` anywhere in the function. Confirmed via `services/notification_service.py` in full: `create_notification` is called from exactly one place in the file before the fix.

**How I found the root cause:** Followed `POST /songs/<song_id>/rate` in `routes/songs.py` to `rate_song()` in `notification_service.py`, read the whole function top to bottom, and compared its structure line-by-line against `add_to_playlist()` in the same file (per the assignment hint). Both functions look up the song, look up the acting user, perform a database write, and commit — `add_to_playlist` has one more step after the commit that `rate_song` simply never had.

**The root cause:** This isn't a typo — it's a missing step. The notification pattern used elsewhere in this file (perform the write, then call `create_notification()` for the song's original sharer, skipping self-notifications) was never implemented for the ratings path. `rate_song()` saves the `Rating` row and returns, so no `Notification` row is ever created when a song gets rated, regardless of who rates it.

**Fix and side-effect check:** Added a `create_notification()` call at the end of `rate_song()`, guarded by `song.shared_by != user_id` (mirroring the exact guard used in `add_to_playlist`, so you don't get notified for rating your own song). Checked that this doesn't double-fire on re-rating: the existing `if existing / else` block above already handles updates vs. inserts, and the notification call sits after that block unconditionally, so re-rating currently sends a repeat notification — the same behavior `add_to_playlist` has for the "song not already in playlist" case, so it's consistent with the existing pattern rather than a new inconsistency.

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** Read `get_playlist_songs()` directly: it builds `songs`, an ordered-by-`position` list (ascending, so the most recently added song is last), and then returns `[song.to_dict() for song in songs[:-1]]`. The `[:-1]` slice drops the last element of any list, which — because the list is ordered ascending by position — is always the most recently added song. This matches darius's report precisely: the newest song is always the one missing, and adding another song "frees" the previous one because now *it's* no longer last.

**How I found the root cause:** Started at `GET /playlists/<id>/songs`, followed it to `get_playlist_songs()`, and read the query plus the return statement. The function's own docstring says "Returns: A list of song dicts in playlist order" with a note "This function returns all songs in the playlist" — directly contradicted by the `[:-1]` on the return line. That contradiction between the documented behavior and the actual return statement was the tell.

**The root cause:** The final line unconditionally truncates the last element of the ordered song list: `songs[:-1]`. Since `songs` is ordered ascending by `playlist_entries.c.position`, the last element is always the most recently added song, so it's silently dropped from every response regardless of playlist size.

**Fix and side-effect check:** Changed the return line to `[song.to_dict() for song in songs]`, removing the slice so all queried songs are returned. Checked `get_playlist()` (metadata only, doesn't touch `songs`) and `create_playlist()` (doesn't call `get_playlist_songs`) — neither is affected. Also confirmed the ordering itself (`order_by(asc(playlist_entries.c.position))`) was already correct and untouched by this fix, so songs still come back in the right order, just without one being dropped.

### Issue #3 — The same song keeps showing up twice in search (stretch)

**How I reproduced it:** Read `search_songs()`: it queries `Song`, does an `outerjoin` against the `song_tags` association table, filters on title/artist, and calls `.all()` — with no `.distinct()` and no aggregation. A song with multiple tags has multiple matching rows in `song_tags` (one per tag), so the join fans that song out into one row per tag before `.all()` collects them, producing duplicate `Song` objects for any song with more than one tag. A song with zero or one tag only ever produces one joined row, so it appears once — matching simone's report that some songs duplicate and others don't.

**How I found the root cause:** Followed `GET /songs/search` to `search_songs()` and noticed the `outerjoin(song_tags, ...)` even though the function's `filter()` never references `song_tags` or `Tag` at all — the join exists but nothing in the query uses the joined columns except to multiply rows. That's what made me confident the join itself, not the filter, was producing the duplicates.

**The root cause:** Joining `Song` to the `song_tags` association table without a corresponding `.distinct()` (or a `GROUP BY`) means SQLAlchemy returns one row per matching `(song, tag)` pair, not one row per song. Songs with multiple tags are returned multiple times even though the query intent ("find songs matching this text") only needs one row per song.

**Fix and side-effect check:** Added `.distinct()` to the query chain. Checked that `to_dict()` still returns each song's full tag list correctly (it iterates `song.tags` via the ORM relationship, not the join result), so deduplicating the outer rows doesn't drop any tag data — it only removes the duplicate `Song` rows produced by the join.
