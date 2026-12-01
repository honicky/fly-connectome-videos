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

