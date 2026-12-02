# Pipeline status

Publishing is resolved (see 2026-11-22 below). Two open items found 2026-12-01.

- Token created; repo `honicky/fly-connectome-videos` exists.
- Backlog merged: 150 clusters / 183 unique posts / 0 dup warnings.
- Cowork's sandbox turned out to block `git push` entirely, so the whole task moved to a
  Claude Code Desktop scheduled task on the Mac: prompt in `TASK-PROMPT.md`, procedure in
  `COLLECTING.md`, publishing via `tools/publish-local.sh`.
- `_stale/launchd-attempt-2026-11-22/` is a superseded split design (Cowork collects, launchd
  pushes); kept for reference only.

The full blocked-period history is in git (first commit).

---

## Open 2026-12-01 — LinkedIn permalinks cannot be extracted

`COLLECTING.md` section 3's URN extractor returns nothing on LinkedIn's current
`/recent-activity/all/` layout. Post containers carry no `urn:li:*` attribute at all;
the `urn:li:activity:<id>` strings now live only in the page's embedded JSON, and not
adjacent to the post text, so proximity matching pairs the wrong id (observed ~68k chars
away from the post body). The `site:linkedin.com/posts` search fallback does not help for
same-day posts — they are not indexed yet.

Effect: LinkedIn discovery still works (`get_page_text` on the content search URLs returns
authors, timestamps and full post bodies), but nothing from LinkedIn can be added, because
`build.py:canonical_url()` needs `linkedin:<activity_id>`. The 2026-12-01 run found four
usable LinkedIn candidates and had to drop all four.

Needs: a new way to get a post's activity id. Options not yet tried — the post's `…` menu
→ "Copy link to post" then read the clipboard; parsing the embedded JSON properly
(find the post entity and read its id from the same object rather than by text proximity);
or LinkedIn's voyager API from the signed-in page session.

### Tried 2026-12-02 (still blocked)

Two more approaches ruled out, plus one useful check:

- **Parsing the embedded JSON properly** works only where the post is server-rendered into the
  page's hydration scripts. On the *content search* page one post's body sat 356 chars from its
  own `urn:li:activity:` id, and that id matched the one already indexed for that post, so the
  pairing is sound when the text is there. On `/in/<slug>/recent-activity/all/` the feed is
  fetched client-side: neither the post bodies nor their ids are in the page. The five ids that
  *are* present belong to other modules.
- **Checking an id before trusting it**: an activity id is a snowflake, so
  `new Date(Number(BigInt(id) >> 22n))` gives its post time. The five ids on one activity page
  decoded to 2025-03 … 2026-11-05 while the visible posts were 1d and 3w old — proof they are
  the wrong ids, and a cheap guard against ever pairing by proximity again.
- **`read_network_requests`** starts capturing only after its first call and showed no voyager or
  graphql traffic even after a reload, so the feed response could not be read back that way.

Still untried: the post's `…` menu → "Copy link to post" plus a clipboard read, and the voyager
API from the signed-in page session.

Candidates lost this run (discovery only, no permalink) — all from
`search/results/content/?keywords=fly connectome&datePosted="past-week"`:

- **Yechuan Wei** (`/in/yechuan-wei-78a9b0292`, 1d) — BSc thesis at Turku UAS: a MaleCNS-based
  model steering a car in a driving simulator. 817 grayscale values into 1,634 L1/L2 cells,
  ~6.3M connections, 1,314 descending neurons read out as steering, PPO tuning existing weights,
  trained on CSC's Roihu. Says the fly is "not a reliable driver yet". GIF of a recorded drive.
  The strongest LinkedIn item seen so far.
- **Eeshan Agarwal** (`/in/eeshanagarwal1`, 1w) — Hack Western 13 build: swat a fly with a
  physical flyswatter (ESP32 IMU), fly runs 1,602 FlyWire neurons with looming detection, QNX on
  a Pi 5, LiDAR-scanned room as the Unity level. 3rd best hardware hack.
- **Sebastian Sosa** (`/in/sebastian-sosa-918b19184`, 3d) — part 1 of a series on which
  photoreceptor sees which patch of the world; explainer, video unconfirmed.

Sergi Celdrán Abraldes' 3d-old post is the one already indexed as `sergi-nt-identity-check`.
Philip Fernandez and StartupHub.ai posts were link shares, not videos, so not candidates.

## Open 2026-12-01 — the Cowork scheduled task is redundant and still firing

The daily job now runs twice: the launchd agent (`local.fly-connectome-daily`, 07:17 local,
the intended path) and an older **Cowork scheduled task** that still fires ~07:14 local in a
sandbox. The sandbox cannot publish — the proxy allows clone/fetch only, and file deletion
is blocked there so git cannot clear its own lock files — so every Cowork run appends an
`ERROR` to `publish.log` and leaves the push to the launchd run a few minutes later. That is
why `publish.log` shows an `ERROR`/`OK` pair most days.

The Cowork task's stored prompt is also stale: it still refers to `publish.sh pull|push` and a
`$HOME/fly-work` clone (both obsolete per `COLLECTING.md`) and to the folder as
`$HOME/mnt/personal/fly-connectome-videos` (the mount is `$HOME/mnt/fly-connectome-videos`).

Suggested: delete the Cowork scheduled task and keep launchd as the only runner. Its only
current value is as a backup if launchd stops firing.

