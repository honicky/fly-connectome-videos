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

### Tried 2026-12-03 - and the blocker looks sandbox-specific, not global

**Read this first.** The same day's launchd run added `sosa-fly-optics-part-2` with three working LinkedIn
permalinks (`urn:li:activity:7532851180939620352`, `...7533214167873531904`, `...7533289055384584193`). All
three pass the snowflake guard: they decode to 2026-11-29, 11-30 and 11-30 against stated ages of 3d, 2d and
2d, so they are genuine, not mis-paired. The launchd run therefore has a working extraction path that the
Cowork sandbox run does not - most likely the local session's clipboard, i.e. the `...` menu -> "Copy link to
post" route that both earlier entries list as untried.

So this open item is probably mis-stated. It is not "LinkedIn permalinks cannot be extracted"; it is "the
Cowork sandbox run cannot extract them, and the launchd run can". Since launchd is the intended runner and
the sandbox task is redundant anyway (see the next section), this may not be worth fixing at all - deleting
the Cowork task would close it. Worth confirming how the launchd run gets the ids before closing it, and
recording that method here.

The rest of this section is what the sandbox run ruled out, which still stands for the sandbox:


Three approaches ruled out, and one earlier finding no longer holds:

- **The content-search page no longer carries its own post ids.** The 12-02 note says a post body on
  `search/results/content/` sat 356 chars from its own `urn:li:activity:` id and that pairing there was
  sound. That is no longer true. The whole page holds only **6** unique urns (3 activity + 3 share), and
  the snowflake guard decodes them to 2026-11-28, 11-29 and 11-30 while the three posts wanted were 4h,
  19h and 2d old. The nearest urn to each post body was 164k-256k chars away. The content search feed is
  now client-rendered like `/recent-activity/all/`, so both pages fail the same way.
- **React props and fiber walk.** Reading `__reactProps$*` / `__reactFiber$*` off each post container and
  walking up 14 ancestors yields urns only at `up:8`, and the same 6 wrong ids for all three posts.
- **The same walk with the fiber graph blocked** (`return`, `child`, `sibling`, `stateNode`, `alternate`,
  `_owner`, ...) so the scan cannot escape into shared state: unchanged, same 6 ids. The per-post activity
  id is genuinely not in the props, not merely hidden behind a bad traversal.
- The snowflake guard from 12-02 earned its keep, catching all three false pairings. Any candidate id whose
  decoded time does not match the post's visible age is the wrong id; check before trusting one.

Still untried, unchanged from 12-02: the post's `...` menu -> "Copy link to post" plus a clipboard read,
and the voyager API from the signed-in page session.

Candidates lost this run (discovery only, no permalink), all from
`search/results/content/?keywords=fly connectome&datePosted="past-week"`:

- **ELEKS** (company page, 4h) - 10,000 neurons and 180,000 directed connections taken from a fruit fly
  connectome and used as the backbone of an edge AI model for a pasteurisation line: under 4 MB, ~21 ms
  predictions, each sensor reporting on its own clock with no shared time grid. Explained by Volodymyr
  Getmanskyi, their Head of AI Office. The most interesting non-game application seen so far.
- **Sergey Lyakh / Сергей Лях** (director, 19h) - "From Topology to Traversal v3.0.0": two embodied
  agents, Adam and Eva, combining a 166,700-neuron fruit fly connectome, active inference and a 16 KB 3D
  voxel planner in Rust, run for more than 16M steps in a live Minecraft testbed with zero LLM calls. Claims
  learned macro-skills cut late beam-search expansions by 74.1% and counterfactual credit assignment cut
  upstream belief drift 27.5-fold; the first locked LEGO EV3 test went 0 for 10, was kept in the record, and
  went 10 for 10 after a coordinate-frame fix. Streams the agents live on Kick, so there is playable video.
- **Yechuan Wei** (2d) - the Turku UAS driving-simulator thesis, first seen 2026-12-01 and still the
  strongest LinkedIn item; see the 12-01 entry above for its details.

### RESOLVED 2026-12-03 (launchd run) — "Copy link to post" works

The untried `...` menu route works, and no clipboard read is needed. On the content search
page, in Claude in Chrome:

1. Wrap `navigator.clipboard.writeText` so each call also pushes its argument onto
   `window.__clip`.
2. For each post, click `button[aria-label="Open control menu for post by <author>"]`, then the
   menu entry whose text is exactly `Copy link to post`. Plain JS `.click()` is enough.
3. `window.__clip` now holds a short link, `https://lnkd.in/p/<code>`.
4. Fetch that link with `python3` (urllib, browser User-Agent, no login). It redirects to the
   public `/posts/...` page, whose HTML has `data-activity-urn="urn:li:activity:<id>"` on the
   main post. Use that id, not the `share-`/`ugcPost-` number in the redirected URL: they
   differ, and `build.py` matches `activity`.

The snowflake guard passed for all four posts tried (Wei, ELEKS, Lyakh, Sosa). The public post
page also says whether the post has native video (`feed-native-video-content`) or only an image
(`feed-images-content`), and lists the author's other recent posts with their activity ids.

The "candidates lost" lists above are partly stale: Yechuan Wei
(`malecns-driving-simulator-thesis`), Eeshan Agarwal (`hackwestern-flyswatter-game`) and Sosa's
part 1 (`sosa-eye-to-optic-lobe`) were already in `data/items.json`. ELEKS and Lyakh were
checked and left out on purpose: neither post has a video (an image plus an article link, and
text plus a Kick stream link).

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


### 2026-12-11 - the Cowork sandbox CAN get LinkedIn permalinks, and a urn trap

Two corrections to the "Open 2026-12-01" item above, both found from the Cowork sandbox run.

- **The "Copy link to post" route works from Claude in Chrome**, not only from the launchd run's
  local session. Wrapping `navigator.clipboard.writeText` in a page variable, clicking
  `Open control menu for post by <author>` and then the `Copy link to post` menu item returns
  `https://lnkd.in/p/<code>` as the wrapper's recorded argument. Two notes: the menu item is a
  `div[role="menuitem"]`, so match it by text and click the nearest clickable ancestor rather
  than by exact `innerText`; and the write lands asynchronously, so read the page variable back
  in a *separate* `javascript_tool` call, not in the one that clicks.
- **Resolve the short link in the browser, not with python3.** COLLECTING.md section 3 says to
  fetch `lnkd.in` with `python3` and read `data-activity-urn`. That cannot work here -
  linkedin.com is off the egress allowlist from both the sandbox and the cloud container. It is
  also unnecessary: navigating Chrome to the short link lands on
  `/posts/<slug>-(ugcPost|share|activity)-<id>-<code>/`, and `document.location.pathname` carries
  the id directly. The public post page itself had **no** `urn:li:activity:` string in its HTML,
  so `data-activity-urn` would not have been readable anyway.
- **The trap: "Copy link to post" returns the ugcPost/share urn, not the activity urn, and they
  are different numbers for the same post.** ack3's Solidity-fuzzing post resolved to
  `ugcPost:7536437296468844544`, while the same post is already indexed as
  `activity:7536437297442004993` - about 232 ms apart by snowflake, same post. Because
  `build.py:LI_ACTIVITY` only matches `activity[-:](\d+)`, a ugcPost url gets the `url:` fallback
  canonical and will **not** dedup against the activity url of the same post. So before adding any
  LinkedIn item found this way, grep items.json for the author/project, not just for the id.
  This run caught two that way (ack3, Sugirov) that would otherwise have been duplicates.

The snowflake guard still earns its keep: all four ids resolved this run decoded to within a
minute of the post's stated age.

### 2026-12-12 - launchd is alive but fired late, and the two runs turn out to be complementary

- **The LaunchAgent fired at 15:29:08Z**, 6-9 minutes later than its historical 15:19-15:23Z window, and
  published both yesterday's uncommitted backlog and 7 clusters of its own (252 -> 262, commit `12c2788`).
  Yesterday's miss therefore looks like a one-off, not a dead agent, and no manual recovery was needed.
  **Note for future sandbox runs:** waiting only to ~15:26Z and concluding "launchd did not fire" is wrong -
  this run did exactly that and was about to treat a late run as a failure. Wait to at least 15:35Z.
- **The sandbox run is not simply redundant.** The launchd run took 7 clusters, all from YouTube; this run
  added 6 the launchd run did not - 3 from X, 2 from LinkedIn, 1 from YouTube. In practice the two runs
  cover different platforms, so the "delete the Cowork task" recommendation under "Open 2026-12-01" is worth
  reconsidering: as a pure duplicate it was pointless, but as the X/LinkedIn half of the day it is not.
- **Dead link in the index:** `bad-apple-fly-brain`'s YouTube item (`8Ot1Ft0sZMs`, patient zero) now returns
  playabilityStatus ERROR, "This video is unavailable". The cluster's X item still resolves. Left unchanged,
  because a routine run does not edit existing clusters - RJ may want to drop that url or note the takedown.
- **Copy-link-to-post still works from the sandbox**, confirming the 2026-12-11 entry, and still returns the
  `ugcPost` urn rather than `activity`: OBI -> `ugcPost:7536778880376913920`, SuperFly64 ->
  `ugcPost:7535825385704546304`. Both passed the snowflake guard (2.1 d and 4.7 d against stated 2d and 4d).
  Checking by author/project before adding caught no collisions this run.
- `yt_search.py` still 403s here (youtube.com off the device egress allowlist); the browser-pane innertube
  fallback returned 76 hits, 23 unseen, 1 kept.

### 2026-12-13 - merge before the launchd window, and a third LinkedIn urn form

- **Merging before launchd, not after, is the right order.** The 12-11 and 12-12 sandbox runs merged after launchd had
  already published, so their clusters sat uncommitted for a day. This run merged at 15:12Z, launchd fired at 15:30:05Z,
  and the 2 sandbox clusters went out the same day alongside the 8 launchd found. The runs composed cleanly - 0 duplicate
  urls, 0 duplicate cluster ids - and launchd's own `malecnsfly-optogenetic-remote` commentary cites this run's
  `malecnsfly-optogenetic-escape-jump`, so it read the merged file rather than clobbering it.
- **The write can be made atomic.** `os.replace()` succeeds in the mount even though `rm` returns "Operation not
  permitted" (rename over an existing path needs no unlink the sandbox blocks). So write the new items.json to a temp
  file beside it and `os.replace` onto it; there is then no window in which a concurrent `publish-local.sh` could read a
  half-written file. This is what makes merging ahead of the window safe.
- **launchd's window has moved later.** 15:30:05Z today, 15:29:08Z on 12-12, against the historical 15:19-15:23Z. The
  12-12 note says wait to at least 15:35Z before calling it a failure; on this evidence 15:40Z is the safer bound.
- **"Copy link to post" returned a third urn form: `share-`.** The 12-11 note records `ugcPost` where COLLECTING.md
  expects `activity`. Today Kushagra Agarwal's post resolved to `/posts/...-share-7535319408915935232-6_Ac/`. So all
  three forms are in play, and since `build.py:LI_ACTIVITY` matches only `activity[-:](\d+)`, both `ugcPost` and `share`
  urls fall back to the `url:` canonical and will not dedup against the same post's activity url. Keep grepping
  items.json by author/project before adding any LinkedIn item, not by id.
- **Resolving the short link in the browser still beats python3**, as 12-11 found: linkedin.com is off the sandbox
  egress allowlist. `document.location.pathname` after navigating to the `lnkd.in/p/<code>` link carries the id.
  On the signed-in page `data-activity-urn` is absent; to tell video from image, read the logged-in DOM markers
  (`update-components-video` vs `update-components-image`) instead of the public page's `feed-native-video-content`.
- **github.io is reachable from the browser pane** even though it is off the egress allowlist from both the sandbox and
  the cloud container. That is a simpler end-to-end check of the published site than the Pages API route the 12-10 run used.

### 2026-12-15 - nothing new, and one substantive candidate excluded by the video rule

All three platforms worked from the sandbox; 0 new clusters and 0 new platform copies. YouTube
browser-pane innertube returned 80 hits / 22 unseen / 0 kept (older recaps, off-topic Bad Apple
and human-connectome matches, or the AI-slop profile: 14-666 views, generic hype titles). X via
Chrome: the TapeOut / fruitfly_world "50-gate NAND brain" campaign is now being pushed by at
least five accounts (onvex_eth, mdtoukib34567, Ankon_boss, PowerArko, plus banknotes_btc's
"FLY VISION" NFT listing and flydotai's trading-bot posts) - all skipped per the crypto-mint
rule. LinkedIn discovery returned 9 posts over the two runbook queries; the 5 on-topic ones were
already indexed (ack3, Corey Gallon, Clematis Workshop 1, MD ALI ASHRAF's NeuroOS, Angelic
Charles's ConnectomeToBehaviour - whose YouTube explainer EQUII5BMLlA is already the cluster's
third item, checked rather than assumed).

**The judgment call RJ may want to overrule.** Gadila Sai prashanth reddy (Shiv Nadar University),
posted ~11 h before this run, is the most substantive new fly-connectome item of the day and was
left out **only** because it carries a static summary image rather than a video:

- Reproduced the feeding and grooming circuits of Shiu et al. (Nature 2024) on the 138,639-neuron
  FlyWire connectome, ported to sparse PyTorch; he reports it matches the Brian2 reference spike
  for spike (Jaccard 1.0000 on 17,193 spikes) and runs 28x faster.
- He then tested the viral "the wiring learns" claim against his own pre-set gate - the fly wiring
  must beat both a random network and an echo-state network over 5 seeds. On CartPole it beat
  random (p = 0.004) but not the echo-state network (p = 0.075); he then reports finding a flaw in
  his own method that made the task unable to separate networks at all, and a harder odour-plume
  task failed its gate too. Project paused, posted as a negative result.
- Write-up: https://gadilasaiprashanth.com/projects/fly-brain/ (no video there either; the page
  redirects to the site root and has no embed).

Excluded per the standing rule and the three precedents for it (ELEKS and Lyakh, "RESOLVED
2026-12-03"; Kushagra Agarwal's Sekiro post, 2026-12-13): a post with no video is not indexed.
Noted rather than dropped silently because the rule and the data model disagree here - section 6
says fetch_media.py caches video-less posts as `novideo` and they "stay text cards", so the
renderer supports exactly this item, and section 4 defines a cluster as "one underlying video **or
the same specific artifact**". If RJ wants video-less science artifacts in, this is the post to
start from; an unattended run should not change the inclusion rule on its own.

### 2026-12-16 - launchd missed a SECOND consecutive day, and this time content is stranded

- **No launchd run again.** Polled HEAD every 15 s from 15:13Z to 15:41:41Z: HEAD and `origin/main` both
  stayed `82c8ac4` ("Publish 2026-12-14: 282 entries"), no new `publish.log` line, and no write anywhere in
  the repo in the preceding 30 min except this run's own `items.json`/`index.html`. Same signature as
  2026-12-11 and 2026-12-15: the agent does not start at all rather than starting and dying. It fired
  15:29:04-15:30:05Z on 12-12/12-13/12-14, so the 15:40Z bound from the 12-13 entry was cleared with margin.
  Three misses in six days, two of them consecutive. `~/Library/LaunchAgents` and
  `~/Library/Logs/fly-connectome/` are outside the connected folder, so neither the plist nor the agent's
  own log can be read from the sandbox - **this one needs RJ.**
- **The "delete the Cowork task" recommendation under "Open 2026-12-01" is now clearly wrong.** With launchd
  down two days running, the sandbox run is the only thing still collecting. It cannot push, but merging into
  the working tree means the next launchd run that *does* fire publishes the backlog automatically - which is
  exactly what happened on 12-12 for 12-11's clusters.
- **A third form of the proximity trap**, this time for video detection rather than urns. Walking up from a
  post's text to find `update-components-video` matches the *neighbouring* post: Hetvi Solanki's video-less
  "Connecto Explorer" post reported `video:true` at `up:8` because that ancestor had swallowed Akash Thakur's
  post, which does have video. Scope each post by its own
  `button[aria-label^="Open control menu for post by <author>"]` container instead; that gave the correct
  answer for all six posts on the page. Worth adding to COLLECTING.md section 3 alongside the urn caveats.
- **f=top alone is not enough for a daily run.** `min_faves:30` with `f=top` returned 66 posts of which only
  ONE was newer than 2026-11-20: engagement ranking surfaces the all-time September wave, which is already
  fully indexed. Both of today's X candidates came from a second `f=live&filter:videos` pass. The task prompt
  says to rank by engagement and not recency; in practice a daily run needs the recency pass to *find*
  candidates and engagement only to *rank* them once found.
- Copy-link-to-post returned `ugcPost` again (`ugcPost:7538140989882863616`); the activity urn
  (`activity:7538141040965378048`, 22 occurrences vs 30) came from regexing the signed-in post page's
  embedded JSON, as the 12-14 entry describes. Both snowflake-decode to 2026-12-14T07:21Z against a stated
  2d age.

### 2026-12-17 - launchd recovered; the LaunchAgent log is blocked by policy, not just scope

- **launchd fired at 15:26:35Z** after missing 12-15 and 12-16, published `cef6a91` (293 entries / 372 posts)
  and cleared the stranded backlog. Misses now run 3 of the last 7 days (12-11, 12-15, 12-16), all of them
  silent no-starts rather than runs that died. It is intermittent, not dead, so a sandbox run that merges
  before the window is still the right hedge.
- **The agent's own log cannot be read from a sandbox run, by policy.** A read-only
  `device_request_folder_access` for `~/Library/Logs/fly-connectome` and `~/Library/LaunchAgents` was refused
  by the auto-mode classifier, not by folder scoping. Earlier entries (12-11, 12-15, 12-16) assumed the log was
  merely outside the connected folder and implied a future run might reach it. It cannot. Diagnosing the misses
  needs RJ at the Mac: `launchctl print gui/$UID/local.fly-connectome-daily` and
  `~/Library/Logs/fly-connectome/`. Future runs should not spend a call on the request.
- **`f=top` with `min_faves:` is now effectively dead for this topic.** `min_faves:25 since:2026-12-09` returned
  exactly one post, and it was off topic. The 12-16 note called this out; a second day confirms it. The
  engagement-ranked pass is still worth one call as a cheap check, but `f=live` with `filter:videos` is the pass
  that finds material, and the stored task prompt's "rank by engagement using min_faves:, not by recency" is now
  misleading guidance that costs a call and returns nothing.
- **Copy-link-to-post returned `ugcPost` again** (`ugcPost:7538384370340929537`), activity urn recovered from the
  signed-in page's embedded JSON (`activity:7538384397654286336`, 30 occurrences vs 15). Three for three on the
  ugcPost form since 12-14; `activity` from the short link is now the exception, not the rule.
- **Borderline inclusion call, excluded, flagged for RJ:** `@gillbatess`
  (`x:2133264927066566775`, 2026-12-17, video, 11 likes) - "the fly can feel bitcoin now - every block falls at
  its brain. 165,122 neurons, and the ones that mean *jump* decide what the body does; the robot here is still a
  drawing", with an SDK promised. It is **not** a mint, a token or an NFT, so the crypto-mint rule does not
  squarely cover it, and unlike the TapeOut/fruitfly_world campaign it is one person's own build. It was excluded
  because feeding block arrivals to jump neurons demonstrates nothing about the connectome - the same standard
  that keeps out @malecnsfly's mood clips. If RJ disagrees, the rule to write down is "a build must demonstrate
  something about the wiring, not merely be driven by an arbitrary signal", which would also retire several
  existing borderline entries.
- **The video-only rule now has a sharper edge.** `dabkowicz-malecns-f1-braking` went in today: a *negative*
  result (a rewired control beat the real wiring) that qualifies only because it has a video. Gadila Sai prashanth
  reddy's negative result, text plus one image, has now been excluded three runs running (12-15, 12-16, 12-17).
  The index therefore publishes one honest null result and hides another on format alone. Still not an unattended
  run's call to change - see the 12-15 note - but it is getting harder to defend.

### 2026-12-18 - nothing new; X engagement ranking is now a crypto feed, and a near-miss cluster pair

Cowork sandbox run, all three platforms collected, **0 new clusters and 0 new platform
copies**, so `data/items.json` was not touched. Second no-op day after 2026-12-15.

**X `f=top` is now actively misleading, not merely empty.** `("fly brain" OR "fly
connectome" OR MaleCNS) min_faves:20 since:2026-12-11` with `f=top` returned 5 posts and
**4 of them are crypto**: @onvex_eth's on-chain fruitfly_world (already a standing skip),
@Jackker123's "fly.ai ... neuroscience, AI, and blockchain", @nxt3d's "Trader Fly ... a
real fruit-fly connectome that trades on Robinhood Chain", plus @ymatias's off-topic
Google Research year-in-review. The fifth was @sciam's images-of-the-year listicle (no
video). The 12-16 and 12-17 notes said engagement ranking had stopped surfacing new
material; it is now worse than that - the engagement on this topic belongs to token
promotion, so `f=top` costs a call and returns a skip list. `f=live filter:videos`
remains the only pass that has produced a keep in the last week. The stored task prompt
still says "Rank by engagement using min_faves:, not by recency", which is now the wrong
instruction for this topic; it is run anyway each day, and each day it yields nothing.

**Near-miss worth recording so a future run does not merge them.** The YouTube sweep
surfaced `2aL0qffE-ZM` (makerATL, "Simulating a fruit fly's whole brain: 138,639 neurons
making decisions"), which is ALREADY indexed as `makeratl-flywire-decision-engine`
(first_seen 2026-11-25). It resembles Gadila Sai prashanth reddy's excluded LinkedIn
negative result closely enough to invite a merge - both reproduce Shiu et al. 2024 over
all 138,639 FlyWire neurons, both pre-register predictions, both report honest negative
findings - but the specifics differ (makerATL: smell-to-decision engine, home-made fish
and tunnel bodies, retina and decoder; Gadila: sparse PyTorch reproduction, Jaccard
1.0000 on 17,193 spikes, 28x speedup, CartPole beating random p=0.004 but not an
echo-state network p=0.075). None of the section 4 "same thing" signals is confirmed -
different titles, no shared handle, neither links the other - so they stay separate. An
unattended run should not merge on resemblance alone. If RJ knows these are the same
person, that is a one-line fix and the LinkedIn post becomes a platform copy of an
already-indexed video, which would also dissolve the video-rule question below for this
case.

**Video-rule backlog grew by one.** New this week and excluded for having no video:
siavash shirzadeh's "AI agents can edit a simulated brain connectome" preprint
announcement (2d, LinkedIn, text only). It joins Gadila's negative result (now 3d and
surfacing in both LinkedIn queries for the fourth consecutive run), Yervand Azatian's
dense-core-vesicle preprint, and the Ferhat Dilman / Aftab Ahmad Chattha article shares.
The 12-15 note is still the place to settle whether a video-less post can ever be a
cluster; nothing about it changed today and no unattended run should change it.

**Stored Cowork prompt is still stale on three points**, unchanged since 12-09:
`publish.sh pull|push` and the `$HOME/fly-work` clone are obsolete per COLLECTING.md
section 6, and the mount is `$HOME/mnt/fly-connectome-videos`, so the prompt's
`$HOME/mnt/personal/...` cat of the runbook still fails as the run's first command.
Following the prompt's STEP 2/STEP 5 literally would push from a second clone and put
origin ahead of the Mac's clone, which `publish-local.sh` refuses - turning one stale day
into a blocked pipeline. This run did what 12-13/12-14/12-17 did instead: collect, and
leave publishing to launchd.

### 2026-12-18 (addendum) - the sandbox's YouTube fallback has materially worse recall than yt_search.py

launchd fired at 15:23:49Z (commit `ca8246d`, 295 entries / 375 posts, pushed, tree
clean, no new `.git/*.lock`) - back for a second consecutive day after the 12-15 and
12-16 misses. It added 2 YouTube clusters that this run's sweep, 15 minutes earlier,
did not surface at all:

- `glowydev-flybrain-geometry-dash` - "Can I get a fly to play Geometry Dash?"
- `sayers-claude-opus-flywire-body` - "Claude Opus in the FlyWire connectome - full demo,
  walking and navigation" (+ a second video)

**This is not a query-set difference.** TASK-PROMPT.md sends the launchd run at the same
COLLECTING.md section 1 queries this run used. The difference is the method: launchd runs
`tools/yt_search.py`, which parses `ytInitialData` off the public search page, while the
sandbox cannot reach youtube.com from `device_bash` (egress allowlist) and must use the
in-page innertube fallback in the browser pane.

The second title settles it. `sayers-claude-opus-flywire-body` has **"FlyWire connectome"
literally in its title**, and "flywire connectome" is one of the eight runbook queries.
That query returned 14 results through innertube this run and this video was not among
them; `yt_search.py` found it 15 minutes later. So the fallback is not an equivalent
substitute for the primary method - it silently returns a narrower, more
established-channel-weighted result set.

**Consequence RJ should weigh.** On the three days in the last week when launchd did not
fire (12-11, 12-15, 12-16) the sandbox run was the only collector, and on 12-13, 12-14,
12-15 and 12-17 it reported "0 kept" from YouTube. Some of those zeros are now suspect:
they may have been recall failures rather than genuinely empty days. The index is
unlikely to have lost anything permanently, because a later launchd run re-searches the
same queries and the keep window extends to roughly two weeks - but a video that drops
out of search ranking inside that window could have been missed for good.

Worth trying, cheapest first: pass `sp` sort/filter params (upload date) to the innertube
call so the fallback is recency-ordered rather than relevance-ordered, which is the most
likely cause of the gap and would also better match the "last two weeks" keep rule. Until
that is tested, treat a sandbox-only YouTube result of "0 kept" as weak evidence, and do
not let it stand in for a launchd run.

### 2026-12-19 - the 12-18 innertube fix does NOT work, and three candidates excluded

Cowork sandbox run, all three platforms collected, **0 new clusters and 0 new platform copies**, so
`data/items.json` was not touched (byte-identical to HEAD `ca8246d`, 295 clusters / 375 posts). Third
no-op day after 12-15 and 12-18. Collection finished ~15:09Z, before the launchd window, so nothing
was stranded and there was no race.

**The 12-18 addendum's suggested fix was tested and it does not work.** That note proposed passing
upload-date sort/filter `sp` params to the innertube call so the sandbox fallback is recency-ordered.
Implemented as `params: "CAI="` (sort-by-upload-date) on `/youtubei/v1/search`, run as a second pass
over the same eight runbook queries. **The sort did not take effect.** The date pass returned
`IKXDyKWXBhk` (3y), `2Ni13dnAbSA` (2y) and `bVLwYa46Cf0` (2y) among its hits and overlapped almost
entirely with the relevance pass - if the sort had applied, the oldest results could not outrank
9-day-old uploads. Both passes together: 245 hits (vs ~65 for relevance alone), 19 unseen, 0 kept.
So the recall gap the 12-18 addendum found is still open, and `params:"CAI="` is not the answer. The
next thing to try is the full filter protobuf rather than the bare sort field, or the `sp` value
copied from a real `/results?search_query=...&sp=CAI%253D` page load; until one of them is verified
to reorder results, a sandbox-only "0 kept" from YouTube remains weak evidence per 12-18.

**Three candidates checked and excluded.**

- **@copcopopt** (`x:2134151509952823721`, 2026-12-18T23:20Z) - "I PORTED THE FLY BRAIN SIMULATION INTO
  FORSAKEN". Excluded: it is a bare text **reply** inside @Caramelic0's Roblox thread with no media of
  its own, 1 like / 45 views. The search listing made it look like a standalone build post; only
  opening the status page showed article[0] was the parent and the reply itself carries no video.
  Worth re-checking - if this person posts an actual clip, a fly brain sim driving a Forsaken (Roblox)
  character is a viral-track item.
- **@frontpostglobal** (`x:2134211917665411217`, 2026-12-19T08:59Z, video, 1 like / 77 views) -
  "FrontPost 19/12 | Can one frozen fly brain pilot four robots? Researchers kept the 138,584-neuron
  connectome fixed and trained only its sensory and motor interfaces. Robot results are simulations."
  Excluded as a dated daily-digest aggregator repackaging someone else's work, per the
  DailyAIObserver / rishabhxAi / CheckThisOut precedents: hashtag-stuffed, no outbound link, and it
  credits no researcher. **But it is a pointer worth keeping.** The work it describes resembles the
  already-indexed `thakur-malecns-car-pong-odour` (wiring frozen, only the readout trained, four
  tasks) except for the neuron count: 138,584 is FlyWire-sized (138,639), not Thakur's MaleCNS
  167,106. It may be a distinct paper this index does not have. It could not be resolved from here
  because the post links nothing; if RJ wants it chased, the search term is the 138,584 figure.
- **Hibi Verse** (`VmOqWW_pc2I`, 11d, 563 views, 7:52) - "Scientists Recreated a Fly's Brain in a
  Computer. Then It Walked." **This one nearly got through on the stated rule and is worth recording
  as a method note.** The slop test in COLLECTING.md section 1 is "generic titles, sub-500 views, no
  specific claim, channel posts nothing else on the topic". It has 563 views (over the threshold) and
  its description makes a specific, checkable claim - it says it tests three claims about brain
  uploading and gives each a verdict, and it cites The Register. What settled it was the channel
  check: **7 subscribers**, and its only other video is "The Week Money Disappeared: Beans, Barter and
  the First Bank Run" (21 views) - a generic AI-narrated explainer channel working through unrelated
  topics. So the view threshold is the weakest of the four slop signals and the channel check is the
  strongest; a future run should check the channel before trusting a view count.

**LinkedIn returned fewer posts than usual**: 3 per query over the two runbook queries, against 8-9
on 12-16/12-17/12-18. All were already indexed or standing exclusions (Akash Thakur
`thakur-malecns-car-pong-odour`, Maciej Dabkowicz `dabkowicz-malecns-f1-braking`; Yervand Azatian's
dense-core-vesicle preprint video-less; Dipanjan Roy off topic), so nothing was lost, and
Copy-link-to-post was not needed. Whether the drop is LinkedIn thinning the past-week window or the
feed under-rendering is not established from one day - worth watching rather than acting on.

**`f=top` with `min_faves:` yielded nothing for the third consecutive day.** `min_faves:20
since:2026-12-12` returned 6 results: @ymatias, @Google and @NewsFromGoogle year-in-review posts, an
ad with no status id, @sciam's images-of-the-year listicle (no video) and @flydotai's trading-bot
post. The 12-16, 12-17 and 12-18 notes all said this pass is spent; this is the fourth day of the
same result. Everything checked today came from `f=live`. The stored prompt's "Rank by engagement
using min_faves:, not by recency" has now cost a call a day for four days and returned nothing.

Gadila Sai prashanth reddy's negative result did not resurface in either LinkedIn query today, for
the first time in five runs. The video-rule question from the 12-15 note is unchanged and still RJ's
to settle.

#### 2026-12-19 addendum - the YouTube recall gap is total, not partial

launchd fired at 15:27:01Z, committed `7517439` "Publish 2026-12-19: 303 entries", pushed,
local==origin, tree clean, no new `.git/*.lock`, 0 duplicate cluster ids and 0 duplicate urls. It
picked up both this run's PIPELINE-BLOCKED.md note and yesterday's stranded addendum in the same
commit. 295 -> 303 clusters / 375 -> 386 posts.

**All 8 clusters it added are YouTube, and this run's innertube sweep surfaced none of them** 18
minutes earlier, over the same eight runbook queries, across both the relevance and the
(ineffective) date-sorted pass - 245 hits, 19 unseen, and not one of these among them:

| video | cluster |
|---|---|
| `h2nOmP4I4D4` | xtreme-fly-gilla-vr |
| `2kTMdPg79rY` | senzu-rocket-league-two-flies |
| `HXPpYLzMrXc` | rnk-roblox-parallel-parking |
| `OMQAehqpz5s` | alfayadh-fly-traffic-lights |
| `VnJKoAjawX8` | chimera-flyvis-virtual-drone |
| `6JXJZtlZva4` | mel-geometry-dash-stream |
| `gEP7sjEcFp8` | waish-minecraft-fly-persian |
| `7514RLiOkxg` | memory-connectome-decoding-meetup-2026 |

The 12-18 addendum inferred the gap from 2 missed videos and called the fallback "narrower" and
"established-channel-weighted". Today's number is 8 of 8. That is not a weighting difference, it is
a different corpus: the in-page innertube call and `yt_search.py`'s parse of `ytInitialData` on the
public search page are returning substantially disjoint result sets for identical queries, and the
sandbox's set appears to contain almost no fresh uploads - every one of this run's 19 unseen hits
was either months old or an off-topic/slop match.

**Consequence.** The sandbox YouTube pass should now be treated as non-functional for new material,
not merely low-recall. Its "0 kept" on 12-13, 12-14, 12-15, 12-17, 12-18 and today carries no
information about whether anything was there. On the three days launchd did not fire (12-11, 12-15,
12-16) the sandbox was the only collector, so those days may have lost YouTube items permanently if
anything dropped out of the keep window before the next launchd run. The sandbox run's real value is
X and LinkedIn, which launchd does not cover (per 12-12) - and that is now the honest description of
the division of labour.

Worth trying next, in order: copy the `sp` value out of a real
`/results?search_query=...&sp=CAI%253D` page load and pass that exact string (the bare `CAI=` tried
today did not reorder anything); or drop innertube entirely and have the pane fetch
`https://www.youtube.com/results?search_query=...` and parse `ytInitialData` out of the HTML, which
is what `yt_search.py` does and is the only method known to work - the pane can reach youtube.com
even though `device_bash` cannot.


### 2026-12-20 - the 12-19 ytInitialData fix was tested: it works, and it does NOT close the recall gap

Cowork sandbox run, all three platforms collected, **0 new clusters and 0 new platform copies**, so
`data/items.json` was not touched. Collection finished ~15:18Z. Nothing was at risk from the launchd
window because there was nothing to merge.

**The 12-19 note's recommended next step was implemented and it is not the answer.** That note said
to "drop innertube entirely and have the pane fetch `https://www.youtube.com/results?search_query=...`
and parse `ytInitialData` out of the HTML, which is what `yt_search.py` does and is the only method
known to work". The pane *can* reach youtube.com and the parse *does* work: 8 runbook queries, 19/14/17/19/10/11/15/15
hits, **64 unique videos**, 15 unseen, 0 kept.

But the diagnostic is unambiguous. Of the **8 YouTube clusters launchd added yesterday**, this method
surfaced **0 of 8** - the same score the innertube fallback got on 12-19:

    launchd 12-19 ids present in index:        8/8
    launchd 12-19 ids surfaced by this sweep:  0/8

**This rules out the hypothesis the 12-18 and 12-19 notes were built on.** Those notes assumed the gap
was innertube-vs-`ytInitialData` - two different APIs returning disjoint corpora. It is not: the sandbox
now uses `yt_search.py`'s exact method, against the same host, from the same Mac, logged out, and still
returns essentially no fresh uploads. All 15 unseen hits were months-old or the standing skip profile
(Ave Coders, Primetime Unscripted, Clear Tech, Science Unbound, BioniChaos, g Fun Facts, the Bad Apple
originals, CheckThisOut's re-upload compilation, World Science Festival, Sabine Hossenfelder, Compound
Gains, ExoSci, Gabriel Torch, SubSpace 10d/19 views).

**What is left as the difference.** Method, host, machine and login state are now controlled for. The
remaining variable is session state: the pane is a *persistent* browser profile carrying YouTube
visitor cookies and consent state accumulated across sessions, whereas `yt_search.py` is a cold,
cookieless HTTP GET every time. A warmed visitor profile being served a more popular/older result set
is the only hypothesis still standing, and it is consistent with every observation since 12-18.

**Recommendation: stop trying to fix the sandbox YouTube pass.** Three methods have now been tried and
failed (innertube relevance, innertube `params:"CAI="`, pane `ytInitialData`). The division of labour
from the 12-19 addendum should be treated as settled rather than provisional: **launchd owns YouTube,
the sandbox run owns X and LinkedIn.** A sandbox-only "0 kept" from YouTube continues to carry no
information, and today's is reported on that basis.

**X and LinkedIn, which is what this run is actually for.** Both signed in via Chrome, both worked.

- X `f=live filter:videos`: 5 posts, 0 kept - @JUNKERKlNG (Overwatch rant using "fruit fly brain scans"
  as an insult), @it_belkin's OpenElegans (a *C. elegans* simulator with an editable connectome - a real
  build, but the wrong organism for this index), @frontpostglobal (the aggregator already excluded
  12-19), @Ibnishaq108 (human MGH-UCLA Connectome Scanner image), @OxMatrix27 FLY COIN (crypto rule).
- X second `f=live` query: 6 posts, **none with video**, 0 kept - @Zhoushu9763 list post, @ykamit
  commentary ("videos like 'a fly plays a game' were a hot topic a while back", 33 likes, no artifact),
  @devon72495 x2 (Grok-bot game-animal self-promo), @black_goo_who reply, @SlopCash commentary.
- X `f=top min_faves:20 since:2026-12-13`: 5 results, 0 usable - **fifth consecutive day**. Google
  year-in-review, an off-topic print-books post, @onvex_eth's on-chain fruitfly_world (crypto rule),
  @ykamit again, and @Eric_Betzig's personal tribute to Harald Hess. The stored prompt's "rank by
  engagement using min_faves:" has now cost a call a day for five days and returned nothing; the
  12-16/17/18/19 notes all said the same. This should be dropped from the prompt.
- LinkedIn, both runbook queries via Chrome: 6 posts each, 0 kept, so Copy-link-to-post was not needed.
  Already indexed: Akash Thakur, Maciej Dabkowicz. Video-less standing exclusions: Yervand Azatian's
  dense-core-vesicle preprint, **Gadila Sai prashanth reddy's negative result (resurfaced, 5d)**, and
  Science Magazine's article share. Off topic: Dipanjan Roy, Anusha Vennapusa, Deanna Greene, Elaine L.
  LinkedIn returned 6 per query, up from 12-19's 3 and back in the 12-16/17/18 range of 8-9 - so the
  12-19 drop was a blip, not LinkedIn thinning the past-week window.

The 12-15 video-rule question is unchanged and still RJ's to settle; Gadila's negative result has now
been excluded on that rule in six of the last seven runs while Dabkowicz's negative result sits in the
index because his came with a video.

#### 2026-12-20 addendum - CORRECTION to this run's own note, and to the 12-19 "division of labour"

launchd fired 15:30:46Z (its latest start yet; the 12-17/18/19 runs began 15:23-15:27), committed
`5777f2d` "Publish 2026-12-20: 327 entries", pushed, local==origin, tree clean, no new `.git/*.lock`,
0 duplicate urls and 0 duplicate cluster ids. It picked up this run's note above in the same commit.
303 -> 327 clusters / 386 -> 426 posts. Live site verified from the pane: "327 entries 426 posts 3
platforms", with `strangersolemn-fly-brain-techno` and the shogi entries rendered.

**The note above is wrong where it says "launchd owns YouTube, the sandbox owns X and LinkedIn", and
so is the 12-19 addendum that first claimed launchd "does not cover" X.** Of the 24 clusters launchd
added today, **14 are YouTube and 10 are X**. My sweep surfaced 0 of those 10.

**But the X number does not mean what the YouTube number means, and the two should not be reported
the same way.** Decoding the snowflakes:

| posted | handle | in my sweep's reach? |
|---|---|---|
| 2026-09-08 .. 2026-09-19 (9 posts) | kurogedelic, lukarizzi, 4noha_, s0s0x00, zigengezidasu, ishiki_emo, HirokiTaniai, mazzo, SausageLegend | **No - structurally** |
| 2026-12-20 13:21Z (1 post) | strangersolemn | **Yes - genuine miss** |

Nine of the ten are **September back-fill** of the original viral wave, not new material. A `f=live`
pass returns ~5 recent posts and my `f=top` pass was bounded `since:2026-12-13`, so neither could
ever have returned a September post. That is a coverage difference, not a recall failure, and it is
worth knowing that launchd periodically back-fills: several are Japanese-language posts (shogi, karate
club, rice vote), which suggests the old wave still has untouched non-English material.

Only **@strangersolemn** is a true miss: posted 13:21Z, about **1h45m before** my 15:06Z `f=live
filter:videos` pass, which returned 5 posts topping out at 07:10Z that morning and should have had it
first. So X in the sandbox has *a* recall gap, but a far narrower one than YouTube's 0-of-8 twice over
- and it may simply be that the post does not match the two runbook query strings, which was not
checked. Worth one cheap test next run: re-run the same `f=live` query and see whether
`2134640422819693048` appears now that it is older.

**Revised division of labour, stated honestly:** launchd covers all three platforms and is the only
reliable YouTube collector; the sandbox run adds LinkedIn (which launchd has not contributed to in any
recent run) and same-day X, with a known miss rate above zero. The sandbox's YouTube pass remains
non-functional for new material after three attempted fixes.


---

## 2026-12-21 (Cowork sandbox run) - YouTube recall gap: CAUSE FOUND, and the X gap re-diagnosed

Nothing new was collected today (0 new clusters, 0 new platform copies, `data/items.json` untouched),
but two of the open questions in this file now have answers.

### 1. The YouTube recall gap is a FILTER problem, not a parser problem

Four fixes have been tried: innertube API (12-18), innertube with `params:"CAI="` (12-19), pane fetches
`youtube.com/results` + ytInitialData parse (12-20), and today the rendered search DOM in RJ's
signed-in Chrome. The first three all failed the same way. Today's run found why, in two parts.

**(a) The `sp` parameter never survives `navigate`.** Navigating to `...&sp=CAI%3D` or `...&sp=CAI=`
lands on a URL whose query reads `sp=CAI%253D` - the `=` gets percent-encoded a second time, so
YouTube receives the literal string `CAI%3D`, not `CAI=`, and silently ignores it. Both the 12-19 and
12-20 attempts set the sort this way, so **neither of them was ever actually sorting by upload date.**
The conclusion those runs drew ("the date sort does not reorder results") was measuring a URL-encoding
bug, not YouTube's behaviour.

**(b) Clicking YouTube's own "Recently uploaded" chip works, and closes the gap.** `find` for
"Recently uploaded chip", then `computer`/`left_click` on it. Query `fly brain simulation`, 13 organic
results, ages 6h / 19h / 1d / 2d / 5d / 7d / 8d / 10d - i.e. actual fresh uploads, which no previous
sandbox method returned at all.

The proof it closes the gap: the chip run surfaced four videos that **are already in the index, all
added by launchd, none ever surfaced by a sandbox pass** -

| id | cluster | first_seen |
|---|---|---|
| `iVV3K4Kckdc` | infographics-show-fly-brain-torment | 2026-12-11 |
| `ULJIZ5brCSs` | freyasfallacy-flysim-qwen-embodiment | 2026-12-13 |
| `Jv_PLVPWOSQ` | overcomputed-seven-fly-experiments | 2026-12-17 |
| `EKd-JVjf1Ng` | ammar-malik-flywire-flapping-game | 2026-12-17 |

**Honest caveat:** this test changed two variables at once - the chip AND the browser (RJ's signed-in
Chrome, where the failing attempts used the logged-out pane). The URL double-encoding in (a) is
separately verified and is enough on its own to explain why the URL route failed, but whether the chip
alone is sufficient *in the pane* has not been tested. Next run should try the chip in the pane to
isolate it.

**Suggested runbook change (section 1):** replace the sandbox fallback with - navigate to
`youtube.com/results?search_query=<q>`, `find` the "Recently uploaded" chip, click it, then read the
rendered DOM. Do not try to set `sp` in the URL from this harness.

### 2. The 12-20 X "genuine miss" was a query-coverage gap, not a recall failure

The 12-20 note asked for one cheap test: re-run the runbook `f=live` query and see whether
@strangersolemn `2134640422819693048` shows up once it is older. **Tested today: it does not.** It is
absent from both runbook queries a full day later.

The reason is visible in its own text - "Ever wondered what kind of techno a **fly's brain** would
make? 139,255 neurons. 4 million synapses. I fed it a kick drum." There is no `connectome`, no
`MaleCNS`, and `"fly brain"` is a quoted *exact phrase* that **"fly's brain" does not match.** So the
sandbox could never have found this post with the current queries, at any hour. That removes the one
piece of evidence for an X recall gap: X coverage is a query-string problem, and the fix is additive -
add `"fly's brain"` and `"fruit fly brain"` as query terms.

### 3. Today's candidates, all excluded

X query 1 returned one unseen post, @stocktrader `2134743327366947302` (12-20, video, 13 likes): a
long essay-style description of a clip it does not credit, quoting neurons 139,255 / synapses
4,155,883 / tempo 125. Those are @strangersolemn's figures - it is an **uncredited re-upload of the
already-indexed `strangersolemn-fly-brain-techno`**, so it was skipped per the
DailyAIObserver/frontpostglobal/CheckThisOut precedent rather than added as a platform copy.

The five unseen YouTube ids from the chip pass were all skipped under the section 1 slop rule
(sub-500 views, generic title, no specific claim):

- `CBHApKl9tGc` (0 views, 6h, DaVarietyFilms) - title is a verbatim copy of the 1.5M-view
  `KOwsVDogscY`; recap re-upload.
- `QEli6pzdDO8` (2 views, 19h, "The Infographics Information") - channel name imitates The
  Infographics Show, whose real video is already indexed; recap of other people's clips.
- `sB9QwXAt3aU` (44 views, 1d, RootKash) - explainer/recap of the whole phenomenon. Closest to
  legitimate of the five; re-check if the channel grows.
- `oTLfIHb49jI` (22 views, 7d, The Middle of Everywhere) - **excluded on its own description, not the
  view count**: "Made it into an animation so that it's easier to comprehend what's going on, but it
  is based on real data!" An animation of a fly brain playing Clicker Heroes is not a fly brain
  playing Clicker Heroes, and section 5 forbids asserting a simulation shows what it does not.
- `L6cNKKnteg4` (322 views, 6d, AstroEdSpace) - "Scientists Put a Living Brain Inside a Computer",
  framed as human mind-uploading; sensationalised, no specific claim.

LinkedIn: 6 posts per query over both runbook queries, 0 kept, Copy-link-to-post not needed - Thakur
and Dabkowicz already indexed; Azatian and Gadila video-less (the 12-15 video-rule question is
unchanged and still RJ's call); Roy, Greene, Kononelos, Elaine L. and Le Binh Duong off topic.

### 4. Addendum - the chip method over a second query, and a false positive worth remembering

The chip pass was also run on `flywire connectome` (13 organic results, fresh ages again). It
surfaced `Jv_PLVPWOSQ`, `EKd-JVjf1Ng` and `3PaJZss77-M`, all already indexed - further confirmation
the method reaches launchd's material. Six unseen ids, all excluded: `Obp2f5TJ14Q` (AVERO, 13 views,
mind-uploading explainer), `QzsD1i6G8xs` (Curiosity, 8 views, 20-watt-brain explainer),
`wWh6W-bEUXQ`, `7SbuPqNLXhI`, `FZA5Rhf_Iz8` (all human mind-upload / memory explainers, single-digit
to double-digit views, off topic).

**The one that nearly got through:** `PTrYfzuL5as` "I Built A Fruit Fly That Makes Music" (Dora
Strelko, **34K views, 21h old**) - it clears the view threshold by a wide margin, the title reads as
a build, it is fresh, and it sits in the middle of this index's established fly-music family
(`buggy-music-sugar-circuit`, `mazzo-music-on-the-fly`, `kurogedelic-flymusic`,
`strangersolemn-fly-brain-techno`). Opening the video shows it is a **physical maker project** - a
3D-printed fly built for the Kids Invent Stuff "Maker Secret Santa", with a Formlabs printer
affiliate section and collabs with LOOKMUMNOCOMPUTER and alispagnola. No connectome, no simulation;
it matched `flywire connectome` only incidentally.

Worth keeping as a standing caution: **the view-count and title heuristics point the wrong way here.**
Every other filter in section 1 is tuned to catch low-view slop, and this is the opposite failure - a
high-view, well-made video on an adjacent topic. The check that caught it was opening the description,
which is cheap and should be done before writing commentary for any new cluster, not after.

## 2026-12-22 (Cowork sandbox run) - chip method holds, X query fix validated, and a correction to 12-21

Merged 1 new cluster (`obi-webinar-fly-brain-modelling-4`) before the launchd window. 329 -> 330
clusters / 430 -> 431 posts, unit tests 14/14 OK, build.py 0 dup warnings, `os.replace` atomic write.

### 1. The YouTube "Recently uploaded" chip still works from the sandbox - second confirmation

Two queries (`fly brain simulation`, `flywire connectome`), chip clicked via `find` -> `left_click`,
rendered DOM read with a narrow per-`ytd-video-renderer` extractor. Ages returned: 4h / 1d / 1d / 2d /
3d / 4d / 6d - fresh uploads again, not the months-old set every pre-12-21 method returned. This is
now verified on two consecutive days, so the 12-21 "suggested runbook change" to section 1 should be
made: **drop the innertube fallback, use the chip.** Do not set `sp` in the URL (12-21 part (a)).

Caveat from 12-21 is still open: both runs used RJ's signed-in Chrome, so chip-in-the-pane is still
untested. Not worth a call until someone needs the pane specifically.

### 2. CORRECTION to the 12-21 note on `PTrYfzuL5as` (Dora Strelko)

The 12-21 entry recorded this as "No connectome, no simulation; it matched `flywire connectome` only
incidentally." **That is partly wrong, and the video has since been retitled.**

- Title 12-21: "I Built A Fruit Fly That Makes Music" (34K views). Title today: **"I Turned The Fruit
  Fly Conntecome Into A MIDI Keyboard"** [sic, misspelled] (50K views, 1d).
- Its description *does* carry connectome material: a Google Research article, the Nature paper, and
  "FlyWire AI virtual brain map visualization tool", plus a chapter **"2:03 - fly connectome
  explanation"** and a SENSE / THINK / ACT three-part structure.
- What has not changed, and is why it stays excluded: the artifact is a **physical 3D-printed fly-
  shaped MIDI controller** (Hidalgo Lab print files, an Arduino MIDI board, built as a Kids Invent
  Stuff "Maker Secret Santa" gift). FlyWire is cited as something he looked at, not something he ran.
  No neuron count, no synapse count, no simulation anywhere in the description.

**EXCLUDED again, on the corrected basis.** Flagged for RJ because the 12-21 reasoning understated it:
this index already contains pure explainers with no build at all (`infographics-show-fly-brain-
torment`), so "has a connectome-explanation chapter but the build isn't connectome-driven" is a nearer
call than 12-21 made it sound. An unattended run should not widen the inclusion rule, so it stays out
until RJ says otherwise. Note also the standing 12-21 caution held up in reverse: **a description can
change under a stable video id**, so a prior run's exclusion is not permanently safe to trust.

### 3. The 12-21 X query fix is implemented and VALIDATED

Added as a third pass: `("fly's brain" OR "fruit fly brain") filter:videos` with `f=live`. It returned
**@strangersolemn `2134640422819693048`** - precisely the post the 12-21 note proved the two runbook
queries can never reach, because its text says "fly's brain" and the runbook query uses `"fly brain"`
as a quoted exact phrase. The post is already indexed (`strangersolemn-fly-brain-techno`, added by
launchd), so it produced no new material, but it is direct proof the additive fix reaches posts the
current queries structurally cannot. **Recommend adding both terms to COLLECTING.md section 2.**

0 new X items today. Query 1 (5 posts): @stocktrader, @it_belkin OpenElegans (C. elegans, not fly),
@frontpostglobal aggregator and the MGH-UCLA human scanner image are all standing exclusions; the one
unseen id, @Ronald_vanLoon `2135152360468926767`, is a **second** re-share of already-indexed ZentrixHQ
material by an account already present on `zentrix-robot-cat`, so it was skipped rather than added as a
platform copy. Query 3 also surfaced @Xan63Yuno's TapeFly on-chain NAND post (crypto-mint rule).

### 4. `f=top` + `min_faves:` - sixth consecutive dead day

`("fly brain" OR "fruit fly brain" OR connectome OR MaleCNS) min_faves:20 since:2026-12-15`, `f=top`:
5 results, 0 usable - @Ronald_vanLoon (dup), @getflyk (ad), @ymatias (Google year-in-review),
@useqbrain ("qbrain is a living connectome: 512 neurons", a product promo, not fly), @MedinYasser
(human, no video). The stored Cowork prompt still instructs ranking by engagement with `min_faves:`;
on this topic that pass has produced nothing for six straight days and should be dropped from the
prompt.

### 5. LinkedIn - both runbook queries are now mostly off-topic noise

`fly connectome` + past-week returned 6 posts of which **4 were false matches on "fly"/"connect"**:
flydubai cargo (Rashed Al Ansari), Venn Telecom vessel connectivity (Satyanarayan Killekar), async-FIFO
VLSI timing (Diksha Malhotra), Joby eVTOL air taxi (Giuliano Di Paola). The remaining two were the
standing Gadila exclusion and Marija Ilic's MaleCNS sexual-dimorphism summary (Berg et al., Cell 2026 -
text + paper link, no video). `connectome fly brain` returned 6: Gadila again, siavash shirzadeh's
AI-agents-edit-a-connectome preprint (now 6d, still video-less), Elaine L.'s Project Reminisce (a call
for collaborators to build a Beat Saber Alzheimer's demo - no artifact yet, no video), Chay Carter's
Open Loop podcast with Narayanan Kasthuri (neurotech recruitment, fly maps mentioned in passing),
Shakeel Ahmed (human EEG edge AI) and IRIS (mouse brain, 25,000 neurons). **0 kept**, Copy-link-to-post
not needed. Consider tightening query 1 to exclude the aviation/telecom senses of "fly".

**DOM note:** the per-post container walk via `.update-components-text` /
`.feed-shared-update-v2__description` no longer matches - it returned 6 correct author names with empty
text and `vid:false` for every post. `get_page_text` still works and was used instead. Anything that
needs per-post video detection (the 12-16 proximity trap) will need a new container selector first.

### 6. Other YouTube candidates checked and excluded

`CBHApKl9tGc` (25 views, 1d), `sB9QwXAt3aU` (44, 2d), `QEli6pzdDO8` (2, 1d) - all three carried over
from the 12-21 slop exclusions, unchanged. New this run: `k6WxiL3NIqI` (1 view, 4h) and `lLivhdK2SM4`
(1 view, 3d), both from "Amazing Scientific Paper", a channel posting repeatedly on the topic at 1 view
per video - the slop profile exactly. `T7yEKN2eIHI` (57K, 2d) and `3PaJZss77-M` looked like big misses
but are already indexed (`tasarimci-dayi-flywire-vector`, `leetzerzz-pokemon-firered-pi5`).
Mind-upload explainers `Obp2f5TJ14Q`, `QzsD1i6G8xs`, `7SbuPqNLXhI`, `FZA5Rhf_Iz8` unchanged from 12-21.

### 7. Addendum - launchd published at 15:20:54Z, and the two YouTube passes were complementary

launchd fired 15:20:54Z, committed `a974fca` "Publish 2026-12-22: 333 entries", pushed; local ==
origin/main == `a974fca`, working tree clean, no new `.git/*.lock`, 0 duplicate cluster ids and 0
duplicate urls. It picked up this run's cluster and its own section 1-6 note in the same commit. Live
site verified from Chrome: "333 entries / 434 posts / 3 platforms / updated 22 Dec 2026, 15:20 UTC"
with `obi-webinar-fly-brain-modelling-4` rendered and linked. 330 -> 333 clusters / 431 -> 434 posts.

The four new clusters split cleanly between the two runs, in both directions:

| cluster | video | age | found by |
|---|---|---|---|
| obi-webinar-fly-brain-modelling-4 | `hxjiAMfqXcc` | 4d | sandbox chip pass only |
| unmapped-ep3-sugar-dead-fly-brain | `u-KtWR_TfTE` | 14h | launchd only |
| quantflow-fly-brain-stock-trading | `eCqG-IilcTk` | 18h | launchd only |
| rabdullah-flywire-flygym-body | `nRvt8P-1WyY` | 2mo | launchd only |

**Do not read this as a method gap.** The honest caveat is that this run executed only **2 of the 8
runbook queries** (`fly brain simulation`, `flywire connectome`) because the launchd window was close,
while `yt_search.py` runs all eight. The three launchd-only titles ("We Fed Sugar to a Dead Fly's
Brain", "I Let a Fruit Fly Brain Trade the Stock Market", "I Downloaded a Fly's Brain to My Computer")
are all plausible misses for those two query strings - and note that two of them use **"fly's brain"**
again, the same possessive that section 3 above shows breaking the X queries. The next run should
try the chip across all eight queries before drawing any conclusion about recall, and should consider
adding `"fly's brain"` to the YouTube query list as well as the X one.

What this run does establish is narrower and still useful: **the chip pass found a real cluster that
launchd's own sweep missed**, so the sandbox YouTube pass is no longer the dead weight the 12-19 and
12-20 notes concluded it was. It earns its place again once section 1's runbook change is made.

## 2026-12-23 (Cowork sandbox run) - three harness facts corrected, and a LinkedIn video-detection fix

### 1. `javascript_tool` now DOES support top-level `await`

COLLECTING.md section 2's first gotcha ("`javascript_tool` cannot return a promise. No `async`
wrapper") is **out of date**. The loaded tool description now states REPL semantics with top-level
`await`, and this run used `await new Promise(r=>setTimeout(r,4000))` followed by a synchronous
extractor in a single call, repeatedly, on both X and YouTube. It works. This collapses the old
navigate / wait / extract three-call pattern into two calls per query.

Unchanged and re-confirmed: page variables still do not survive a `navigate`, and the content filter
still fires. Returning an object containing `location.search` produced
`[BLOCKED: Cookie/query string data]` and discarded the result - exactly the documented trap. Select
specific DOM facts; never include the URL in the returned payload.

### 2. The `sp` double-encoding is NOT the navigate tool's fault alone

12-21 found that `navigate` double-encodes `sp=CAI%3D` into `sp=CAI%253D`. The obvious fix - bypass
the tool and set `location.href` from page JS - was tested this run and **also fails**: the chip cloud
still reported `All` selected afterwards. So the sp route cannot be rescued from this harness by
either path, and 12-21's recommendation stands unconditionally: **never set `sp` in the URL; click the
chip**.

### 3. The chip needs a REAL click, not `element.click()`

New detail for the 12-21 chip method. Calling `.click()` on the `yt-chip-cloud-chip-renderer` from JS
reports success and does nothing - the chip cloud stayed on `All` and the results stayed
relevance-ordered (1y / 3y / 7mo ages). Only `find` -> `computer`/`left_click` on the chip ref
actually applies it, after which `selected` moves to `Recently uploaded` and ages drop to 9h / 22h /
1d / 2d. YouTube's custom element evidently ignores synthetic clicks. Anyone re-testing the chip must
use the real click or they will wrongly conclude the chip has stopped working.

### 4. LinkedIn video detection - walk UP from the video, not down from the post

The 12-22 DOM note (per-post container walk via `.update-components-text` /
`.feed-shared-update-v2__description` no longer matches) is confirmed: scoping by
`button[aria-label^="Open control menu for post by"]` and walking up returned `found:false` for all
three posts on query 1, i.e. no container at all, which would have been read as "no video" for every
post. A page-wide count disproved that - 2 `<video>` elements across 3 posts.

**Working method:** for each `video` / `.video-js` element, walk UP until the first ancestor whose
subtree contains **exactly one** `button[aria-label^="Open control menu for post by"]`, and attribute
the video to that author. It resolved at depth 4-5 with no ambiguity on both queries, and it is what
caught Ramiro Pluss's post having video (the thing that made it includable). This is the inverse of
the 12-16 proximity trap: walking up from *text* hits the neighbouring post, walking up from *media*
to a uniqueness test does not.

### 5. Merge-before-the-window worked again (third time)

Merged 15:21Z, launchd fired 15:22:45Z and committed `d1f3583 "Publish 2026-12-23: 339 entries"`,
which contains both of this run's clusters. Tree clean afterwards, 0 dup warnings, local==origin.
A tighter margin than 12-13/12-22 (~90 s) because the stale prompt path cost the first command again.

### 6. Inclusion-bar divergence between the two runs, for RJ

launchd added `tiny-matters-connectome-upload-episode` (`XNdfxpF4UwQ`, Tiny Matters, 9h old, 15
views, "Could we upload the human mind? The science of connectomes"). This run surfaced the same
video in the same minute and **excluded** it under the standing "human mind-upload explainer" skip
profile that 12-15 through 12-21 applied to Sabine Hossenfelder, World Science Festival, AVERO and
Curiosity items. One of the two bars is wrong and only RJ can say which. Note the asymmetry is not
about quality: Tiny Matters is a reputable podcast, but so is World Science Festival, which the
standing profile excludes.

### 7. Candidates excluded this run

- **Kaspersky / Securelist "How I taught a fly to detect vishing emails"** - a Drosophila
  connectome-based reservoir model classifying vishing emails, pushed on 12-22 by @ghostrodeo0,
  @TweetThreatNews and @TheCyberSecHub. **All three posts are video-less**, and the underlying
  artifact is a blog post plus an algorithm, so it is excluded per the standing video rule and the
  "index of videos, not of posts about videos" rule. Flagged because it is the most novel *applied*
  use of the fly connectome to appear so far, and it lands on exactly the question the 12-15 Gadila
  note still has open. If RJ settles that question yes, this is the first thing to add.
- `PTrYfzuL5as` (Dora Strelko) **retitled a second time**, now "I Turned The Fruit Fly Connectome Into
  A Musical Instrument", 58K views (was "...Conntecome Into A MIDI Keyboard" at 50K on 12-22, and
  "I Built A Fruit Fly That Makes Music" at 34K on 12-21). Still excluded on the 12-22 corrected
  basis: the artifact is a physical 3D-printed MIDI controller, not a connectome model. Three titles
  in three days under one video id - the 12-22 lesson about descriptions changing applies to titles
  too.
- Slop profile, all sub-500 views with generic hype titles: `CBHApKl9tGc` (179, a verbatim retitle of
  the 1.5M `KOwsVDogscY`), `lLivhdK2SM4` (2), `k6WxiL3NIqI` (1), `QEli6pzdDO8` (2),
  `N4EJXePoRcA` (BioniChaos, 5mo), `_2A7ZoULoqM` (Nobel Discoveries, 184, 1mo). `sB9QwXAt3aU`
  (RootKash) is now 59 views, up from 44 on 12-21 - still the closest to legitimate, still under the
  threshold, recheck if it grows.
- Off-topic false matches worth naming so they are not re-checked: `v1rUD596X_Q` (Northernlion VOD),
  `1GpMd1LOIqw` (Amazon Books author interview about a novel titled *Fruit Fly*), `ae_G36bu4KM`
  (Deltarune story video), and on X the @FNF_Developers / @fortnitexancake Friday Night Funkin thread,
  which matches on the insult "fly brain ass fans" and carries 43K likes, so it will keep topping any
  engagement-ranked pass.
- Standing exclusions re-confirmed: @Ronald_vanLoon (aggregator re-share), @stocktrader (uncredited
  re-upload of the indexed strangersolemn techno post), @it_belkin (OpenElegans - C. elegans, not
  fly), @Xan63Yuno (TapeFly on-chain NAND, crypto rule), Elaine L. (Project Reminisce - still a call
  for collaborators with no artifact; her post credits Lyra Bubbles and the Fly Saber demos, both
  already indexed), Chay Carter (Open Loop podcast).

### 8. `f=top` + `min_faves:` - seventh day, but not quite dead

`("fly brain" OR "fruit fly brain" OR connectome OR MaleCNS) min_faves:20 since:2026-12-16`, `f=top`:
4 results, **0 new** - but unlike 12-16 through 12-22 it was not useless: it independently surfaced
@kurtbuhler, this run's one X find, which the `f=live filter:videos` pass had already caught. So the
honest statement is "corroborates, never originates". The recommendation to drop it from the stored
prompt stands, but on the grounds that it is redundant with `f=live`, not that it returns nothing.

### 9. Stored prompt - twelfth consecutive run, and it cost the first command again

`$HOME/mnt/personal/fly-connectome-videos` still does not exist (the mount is
`$HOME/mnt/fly-connectome-videos`), and `publish.sh pull|push` plus the `$HOME/fly-work` clone are
still obsolete per COLLECTING.md section 6. Following step 2/5 as written would have pushed from a
second clone and put origin ahead of the Mac's clone, which `publish-local.sh` refuses - converting
one day into a blocked pipeline. This run again ignored them and followed the runbook.

### 10. Suggested COLLECTING.md edits, accumulated and still unapplied

1. Section 1: replace the innertube fallback with the chip method, and state that the chip needs a
   real click and that `sp` must never be set in the URL (12-21, 12-22, and 3 above).
2. Section 2: delete the "cannot return a promise" gotcha (1 above); add `"fly's brain"` and
   `"fruit fly brain"` as search terms (12-21, 12-22); note that `f=top`/`min_faves` only
   corroborates (8 above).
3. Section 3: add the walk-up-from-video method for video detection (4 above).

## 2026-12-24 (Cowork sandbox run) - chip method earns its keep, and an inclusion-bar question answered from the data

### 1. The YouTube chip method found material launchd's own sweep had not

Four of the eight runbook queries were run with the 12-21 "Recently uploaded" chip method
(`fly connectome`, `fruit fly brain simulation`, `flywire connectome`, `MaleCNS fly brain`), plus
`fruit fly brain video game`. Third confirmation that the chip works: ages ranged from **8 minutes**
to 22 hours, where every pre-12-21 sandbox method returned only months-old material. Both of this
run's YouTube finds came from it, and `f9WxXJ2Bw5A` was 8 minutes old when first seen - the freshest
item this index has ever caught. The chip still needs a REAL click (`find` -> `computer.left_click`
on the `tab "Recently uploaded"` ref); `sp` must still never be set in a URL. **COLLECTING.md
section 1 should finally be updated to the chip method** - this is the fourth run recommending it.

### 2. The explainer inclusion bar: settled from the index's own contents, not by a new rule

The 12-23 note left open which of two bars is right, after launchd included
`tiny-matters-connectome-upload-episode` while the sandbox run excluded the same video under the
standing human-mind-upload-explainer profile. This run checked the index itself rather than guessing:
**24 science-track clusters are explainer-type**, and they include
`first-animal-brain-uploaded-explainer` (which "asks whether a human brain could be treated the same
way") and `theresanaiforthat-first-brain-uploaded`. The index's actual bar is therefore the inclusive
one, and the sandbox runs' standing exclusion profile has been the stricter outlier since 12-15.
Acted on accordingly: @CosmosEuropa was INCLUDED as a science explainer. Note this resolves the
*fly-specific* explainer case only - items excluded for being about the **human or mouse** connectome
(Sabine Hossenfelder, World Science Festival, AVERO, Curiosity, and today's `AP2qYz8aXoo`,
Daniel A. Gutierrez and Bill Carrington) were excluded as OFF TOPIC, which is a different and still
correct reason. RJ may still want to overrule this.

### 3. New this run (4 clusters)

- `cosmoseuropa-flywire-proofreading-explainer` (science, `x:2136069384716349681`, today, 4 likes /
  374 views) - explainer on how the FlyWire map was traced and proofread. His figures: 139,255
  neurons, 50M+ connections, ~33 person-years of proofreading against an estimated ~50,000 without
  the AI tracing. Included per 2 above.
- `britto-fly-brain-app-opus-audio` (viral, `x:2135814642936995935`, 23 Dec, 13 views) - Shawn
  Britto's own fly brain app upgraded with Opus 5.6 and set to a Kanye track. Very low engagement,
  but it is HIS OWN artifact and a continuing project ("my old fly brain app"), which is what
  separates it from the aggregator/re-upload exclusions; the slop profile's view threshold has never
  been a standalone bar. He states no neuron count or data source, and the commentary says so.
- `codingwalaxd-cpp-fly-swatter` (viral, `youtube f9WxXJ2Bw5A`, today, 9.13K-subscriber channel) -
  own C++ implementation of neurons and eyes over the published male wiring (his figure: 166,700
  neurons, credited to Janelia/Cambridge/Google), then swatter swings to find which it escapes. The
  escape result is his own experiment, not a published finding; commentary states that.
- `drosophila-io-singularity-short-film` (viral, `youtube TXF-fCxirAU`, 23 Dec, 155 views) - 4K art
  short film from the fly's point of view. Included on the `mindseed-flywire-visual-worlds`
  precedent: real geometry, honestly labelled. The author states exactly which parts are MaleCNS
  v1.0 data and which are drawn, which is better disclosure than most entries in the index.

### 4. FOR RJ - three judgement calls

- **`TAeX9j0r8As`** "I PLAYED CHESS AGAINST A FRUIT FLY, AGAIN!" (The vita_saiyan, 159 subs, 19 Dec,
  912 views) - EXCLUDED, but not on the slop profile: it clears the view threshold and the channel
  has a prior video on the topic. It was excluded because **the description is empty** - no engine
  named, no data source, no connectome reference anywhere - so there is no verifiable basis on which
  to write commentary, and asserting a connectome link would be inventing one. It may well be the
  already-indexed Fruit Fly Labs browser chess fly, in which case it belongs as a reaction cluster
  alongside `gothamchess-plays-the-fly`. Worth 30 seconds of RJ's time to check.
- **Kaspersky vishing detector - the author has now posted it himself.** Roman Dedenok (Spam Analysis
  Expert at Kaspersky Lab) posted "How I taught a fly to detect vishing emails" to LinkedIn 15h ago.
  The 12-23 note flagged this when it was only being pushed by three third-party X accounts; it is
  now first-party. **Still video-less**, so still excluded under the standing video rule. This is the
  third consecutive run flagging it and it remains the strongest case for the 12-15 Gadila question.
- **`CBHApKl9tGc` (DaVarietyFilms) is now 812 views**, up from 179 on 12-23, so it has crossed the
  sub-500 slop threshold. It stays excluded because the actual reason was always that it is a
  **verbatim retitled re-upload** of the 1.5M `KOwsVDogscY`, not its view count. Recording this so a
  future run does not let it through on the numbers alone.

### 5. Platform notes

- **X via Chrome OK** (logged in). Query 1 (`"fly brain" OR connectome filter:videos`, `f=live`): 5
  posts, 2 kept. Query 2 (`"fly connectome" OR MaleCNS`, `f=live`): 7 posts, only ONE with video
  (Britto, already caught by query 1); the rest were the Kaspersky cluster, @BryceWeiner's
  video-less crypto-trading claim and two one-line comments. Query 3 (the 12-21 additive
  `"fly's brain" OR "fruit fly brain"` fix): 5 posts, all standing exclusions. `f=top`/`min_faves`
  was NOT run this time - eight days of "corroborates, never originates" is enough, and query 1
  found both X items on its own.
- **EXCLUDED on X**: @ThasanTaha (20 views, emoji summary of the AI-agents-edit-a-connectome preprint,
  credits nobody - DailyAIObserver/frontpostglobal precedent). Worth knowing that **the underlying
  work keeps resurfacing across platforms** (siavash shirzadeh's preprint, 12-18 LinkedIn, video-less;
  now this X summary, video present but not the author's). If the author ever posts it with video it
  is a clear include.
- **LinkedIn via Chrome OK.** Query 1: 6 posts, 2 videos, both Ramiro Plüss (indexed yesterday).
  Query 2: 6 posts, 8 video elements across 4 authors - Gutierrez (human diffusion MRI, 1,065
  subjects, off topic), Elaine L. (still a call for collaborators; her video is the already-indexed
  Fly Saber demo), Chay Carter (Open Loop podcast, standing exclusion), Plüss. 0 kept.
  The 12-23 walk-up-from-video method worked first time on both queries.
- **`fetch_media.py` NOT run** (x.com/youtube.com off the egress allowlist here); media.json left
  untouched so the launchd run resolves the 2 new X posts properly instead of caching failures.
- **No git write commands in the mount** - deletion is still blocked (`rm` -> Operation not
  permitted), so a commit would leave undeletable `.git/*.lock` files and break launchd. Read-only
  git only.

### 6. Stored prompt - thirteenth consecutive run

`$HOME/mnt/personal/fly-connectome-videos` still does not exist and cost the first command again;
`publish.sh pull|push` and the `$HOME/fly-work` clone are still obsolete per COLLECTING.md section 6.
Following step 2/5 as written would push from a second clone, put origin ahead of the Mac's clone and
make `publish-local.sh` refuse to publish. The prompt also still names the browser pane for X and
LinkedIn (both need Chrome) and still instructs ranking by `min_faves:` (dead for eight days).

---

## 2026-12-25 (Cowork sandbox run)

Nothing new on any platform: 0 new clusters, 0 new platform copies. `data/items.json` untouched,
tree byte-identical to HEAD `e05214a`, 345 clusters / 446 posts. Collection finished 15:10Z, well
before the launchd window, so no race and nothing stranded.

### 1. A real artifact this index is missing - ESP32-S3 fly brain

`ziyouzhixu` x:2136328331759140951 (today 05:09, video, Chinese) describes an **ESP32-S3
microcontroller (~¥30-40, no GPU, offline) running part of the MaleCNS connectome to dodge spiders**,
and the same board separately running a 28.9M-parameter LLM at ~9.9 tok/s after 4-bit quantization
(14.9 MB) using Gemma-3n-style layered lookup across flash/PSRAM/SRAM.

EXCLUDED as a post: the text says "the author pulled off a particularly sneaky three-tier staggered
scheduling trick" and quotes a README, so this is a third-party explainer, not the builder - the
DailyAIObserver / frontpostglobal / ThasanTaha precedent.

**But the underlying build is squarely in scope and is not in the index.** The post links
`github.com/slvDev/esp32-ai...` (truncated in the DOM, two t.co links:
`https://t.co/NEtVrJFRDP`, `https://t.co/7cwK4oFNmF`). Same shape as the 12-19 frontpostglobal note:
an aggregator pointing at work worth chasing. **Suggested for RJ or a future run: resolve the slvDev
repo and look for the author's own video.** Connectome-on-a-microcontroller would be a first for
this index.

### 2. Highest-engagement exclusion so far - useful precedent datapoint

`Kaos_Vs_Control` x:2136251662100787663 (today 00:04, video, **1,294 likes**) - "An AI drew every
cell in a fly's brain. Then people fixed its mistakes 3 million times", linking codex.flywire.ai.
190 characters, credits nobody, no artifact of its own, and it retells the same FlyWire proofreading
story already indexed as `cosmoseuropa-flywire-proofreading-explainer` (12-24). The account is a
general political-humour account ("Devin Nunes' Cattle Dog").

EXCLUDED per the aggregator rule. Worth recording because **it is roughly 25x the engagement of
anything the index has accepted recently** and the rule held anyway - consistent with 12-16 excluding
@codewithimanshu at 45 likes. Engagement is not evidence of an artifact.

### 3. Possible lead - research behind an indexed film

`pokingneurons` x:2136396631151100321 (today 09:40, **no video**) - "The work in the film. Fly wiring
`richardjeevash.com/research-fly-whole-brain-nulls.html`". Video-less so excluded by the standing
rule, but "the film" plausibly refers to `drosophila-io-singularity-short-film` (indexed 12-24) and
a whole-brain-nulls page would be the methods behind it. **Worth 60 seconds of RJ's time** - if it is
the same project it is a same-artifact platform copy under section 4, not a new cluster.

### 4. The slop stream has thickened - four channels in three days

New this run, all excluded on the standing profile, all with sensational titles and no specific
verifiable claim:

- `QEli6pzdDO8` "They Made a Fly's Brain Play DOOM - But It Isn't Alive" (The Infographics
  **Information** - a channel imitating The Infographics Show, whose real `iVV3K4Kckdc` is indexed),
  2 views, 4d
- `k6WxiL3NIqI` "We Mapped a Fly's Brain. Can We Predict What It Does?" (Amazing Scientific Papers),
  1 view, 3d
- `5OzEPIOb3jk` "Scientists Copied a Fly's Brain. It Walked. Is Your World Next?" (Scientifically
  Suspicious), 9 views, 3h
- `sB9QwXAt3aU` (RootKash) rechecked per the 12-21 note's "recheck if the channel grows": 44 -> 60
  views in four days is not growth. Stays excluded.

Note the imitation pattern specifically: a slop channel named to be mistaken for an indexed
legitimate one. A future run matching on channel name alone could be fooled.

### 5. Two standing exclusions moved again

- **`PTrYfzuL5as` (Dora Strelko) retitled a THIRD time** - now "I Turned The Fruit Fly Connectome
  Into A Musical Instrument", 66K views (was 58K on 12-23, 50K on 12-22). Stays excluded on the
  12-22 corrected basis: the artifact is a physical 3D-printed MIDI controller, not a connectome
  simulation. Three titles under one id in four days.
- **`CBHApKl9tGc` (DaVarietyFilms) now 839 views** (812 on 12-24, 179 on 12-23). Stays excluded -
  the reason was always that it is a verbatim retitled re-upload of the 1.5M `KOwsVDogscY`, never
  its view count.

### 6. Method notes

- **YouTube "Recently uploaded" chip: third consecutive confirmation.** Three queries
  (`fly connectome`, `fruit fly brain simulation`, `fruit fly brain video game`) returned ages
  3h/1d/2d/3d/4d/5d/6d/7d. The chip needs a real `computer` click on the `tab "Recently uploaded"`
  ref from `find`; `sp` must never be set in the URL (navigate double-encodes it). HONEST LIMIT:
  only 3 of the 8 runbook queries were run, so no recall conclusion should be drawn from this run.
- **`javascript_tool` top-level await confirmed working again** (12-23 finding); the wait+extract
  pattern is one call. COLLECTING.md section 2's "cannot return a promise" gotcha is still out of
  date and should be removed.
- **X string cap:** returning post text at 400 chars/field hits the harness's 1,000-char-per-string
  truncation and discards the tail. Slice text to ~80-105 chars for listing passes and fetch full
  text only for the one or two candidates worth it.
- X: query 1 (`"fly brain" OR connectome filter:videos`, f=live) 5 posts; query 2
  (`"fly connectome" OR MaleCNS`, f=live) 8 posts, only ONE with video; query 3 (the 12-21 additive
  `"fly's brain" OR "fruit fly brain"` fix) 5 posts. `f=top`/`min_faves` NOT run - nine days of
  "corroborates, never originates".
- LinkedIn: 6 posts per query over both runbook queries. Only Ramiro Plüss had video (indexed
  12-23); the 12-23 walk-up-from-video method worked first time. Query 2 was entirely human/mouse
  imaging (Bill Carrington mouse BICCN, Gutierrez human dMRI, Colleen Cardiet myelin, Jaedong Hwang
  EEG-to-fMRI) plus Chay Carter's podcast - **query 2 returned no fly artifact at all this run.**
- `fetch_media.py` NOT run (no new posts). **No git write commands in the mount** - deletion is
  still blocked (`rm` -> Operation not permitted), so a commit would leave undeletable
  `.git/*.lock` files and break launchd. Read-only git only.

### 7. Stored prompt - fourteenth consecutive run

`$HOME/mnt/personal/fly-connectome-videos` still does not exist and cost the first command again
(the mount is `$HOME/mnt/fly-connectome-videos`). `publish.sh pull|push` and the `$HOME/fly-work`
clone are still obsolete per COLLECTING.md section 6; following step 2/5 as written would push from
a second clone, put origin ahead of the Mac's clone and make `publish-local.sh` refuse to publish.
The prompt also still names the browser pane for YouTube (the pane is low-recall; Chrome + the chip
is the working route) and still instructs ranking by `min_faves:`.

**Not redundant any more.** The 12-07..12-10 "recommend deleting this task" advice is superseded:
since 12-11 this run has contributed clusters launchd never surfaced on 12-11, 12-12, 12-13, 12-16,
12-17, 12-22 and 12-23, and launchd's yt_search.py covers YouTube while this run covers X and
LinkedIn. Today it contributed nothing because there was nothing to contribute.

### 2026-12-25 addendum - section 1 lead RESOLVED the same day by launchd

launchd fired 15:24:47Z, committed `e575cb5` "Publish 2026-12-25: 348 entries", pushed,
local==origin==`e575cb5`, tree clean, 0 duplicate ids/urls, no new `.git/*.lock`. It picked up this
run's note in the same commit. 345 -> 348 clusters / 446 -> 452 posts.

**All three clusters it added are @slvDev - the builder this run's section 1 said to go and find.**

- `slvdev-esp32-connectome-spider` (x:2102393534498177193) - "Part of the fly connectome running
  untrained on an ESP32-S3", his count 48,311 neurons / 9.46M connections, the escape subgraph from
  his open-source `esp32-ai` project. **This is the exact artifact the `ziyouzhixu` explainer was
  describing**, so the lead is closed - a future run should NOT spend calls resolving the slvDev repo.
- `slvdev-fly-atlas-3d` (x:2098506303064674742) - FLY ATLAS browser viewer, 139,662 neurons.
- `slvdev-fly-labyrinth-learning` (x:2098739865508626644) - fly model tilting a ball labyrinth.

Note these are May/June-2026 status ids, i.e. **back-fill of an author's older work**, not
same-window posts - the same pattern as the 12-20 September X back-fill. A `f=live` pass with a
recency bound structurally cannot reach them, which is why this run's three X queries did not.

**`ziyouzhixu` x:2136328331759140951 stays EXCLUDED** and should not be revisited as a platform copy
now that the first-party post is indexed: it is an uncredited third-party explainer of
`slvdev-esp32-connectome-spider`, which is the 12-21 `stocktrader` disposition exactly (skip, do not
add as a platform copy). Recording the disposition so a later run does not relitigate it.

The index already contained `fit-predict-esp32-escape`, a virtual-body build reusing slvDev's escape
subgraph, so the ESP32 family was partly indexed before today - this run's section 1 claim that
"connectome-on-a-microcontroller would be a first for this index" was **wrong on that point**; what
was genuinely missing was slvDev's own first-party post, and that is what launchd added.

## 2026-12-26 (Cowork sandbox run)

Collected all three platforms before the launchd window and merged **2 new clusters + 1
platform copy** (348 -> 350 clusters, 452 -> 455 posts); unit tests 14/14 OK, build.py 0 dup
warnings, 0 duplicate cluster ids / urls, `os.replace` atomic writes.

**New:** `webxos-drosophila-navier-strokes` (viral, x:2136722384841527315, today, 324 views) -
an itch.io "dual-panel instrument" the author says lets "a living fruit-fly connectome conduct
a real-time Navier-Stokes field". First-party ("I made this"), but the post names no neuron
count, no connectome release and no code, so commentary states the connectome's role is his
characterisation rather than anything the piece demonstrates.
`vita-saiyan-chess-vs-fly-again` - see the judgement call below.

**New platform copy:** `core-memory-andregg-eon-interview` += x:2136832074438824172
(@ashleevance, today, 3,154 views). Verified rather than assumed to be the same artifact: the
post's own timestamp list contains "00:22:34 Mapping a Fruit Fly's Brain" and "00:46:46 Did Eon
Upload a Fly?", matching the indexed YouTube episode erX-7wXPHj4. first_seen and commentary
untouched.

**JUDGEMENT CALL FOR RJ (a) - vita_saiyan, included on a thin basis.** `TAeX9j0r8As` "I PLAYED
CHESS AGAINST A FRUIT FLY, AGAIN!" (The vita_saiyan, 159 subs, 913 views, 12 likes, 19 Dec,
2:21). It clears every numeric filter (>500 views) and the channel has a prior video on the same
topic, so it is not the slop profile. But the video page has NO description at all - only
YouTube's auto-generated Ask/Quizzes/Music scaffolding - so the opponent engine is never
identified and nothing about a connectome is asserted by the creator. It was INCLUDED because
this index already carries playthroughs of someone else's fly chess bot as their own clusters
(gothamchess-plays-the-fly, gothamchess-martin-vs-fly) and section 4 keeps distinct creators
separate, and the commentary says plainly that the connectome link rests on the title and the
timing rather than on anything stated. If RJ's bar is "the creator must identify the artifact",
this one should come out.

**JUDGEMENT CALL FOR RJ (b) - TensorTantrum, excluded on a thin basis.** `x:2136672774617976919`
(@TensorTantrum / AstralTrash, today, video, 17 views): "Fruit fly brain simulation +
chromatophor simulation + 3 video signals =". First-party and not slop, crypto or an aggregator
repost - it looks like a genuine small visual experiment, part of a series (the preceding status
2136672505116921866 is also video). EXCLUDED because the post establishes no connectome basis at
all: "fruit fly brain simulation" names no substrate, no neuron count, no source and no code, and
17 views gives nothing to corroborate it with. Note the asymmetry with (a): vita_saiyan is in on
genre precedent while this is out on substrate, and both turn on what the creator failed to say.

**Standing exclusions re-confirmed this run.** X: Ronald_vanLoon 2136827140830085596 (third
ZentrixHQ re-share, aggregator rule), Kaos_Vs_Control 2136251662100787663 and CosmosEuropa
2136069384716349681 (already dispositioned 12-25), EMPEROR158519 TapeOut (crypto rule). Query 2
("fly connectome" OR MaleCNS) has turned almost entirely crypto: 3 of its 4 posts were the
BryceWeiner-led "fruit fly brain wired into a market-making system" token push (chadpatrick,
HappyNappyCakes, plus Larpcheckbot's narrative-check bot replying to it), all video-less.
YouTube: CBHApKl9tGc (DaVarietyFilms re-upload of KOwsVDogscY) now 843 views, still excluded on
substance not views; QEli6pzdDO8 (The Infographics Information, the channel imitating the
indexed-legitimate The Infographics Show) 3 views; sB9QwXAt3aU (RootKash) rechecked per the
12-21 note for a third time - 44 -> 60 -> 59 views, so still no growth; PTrYfzuL5as (Dora
Strelko) now 68K, unchanged title this time, stays excluded on the 12-22 corrected basis.

**Method: nothing newly broken.** The "Recently uploaded" chip worked on all three queries run
(fourth consecutive run) and returned 1d-8d uploads. The 12-21 rules still hold: never set `sp`
in the URL, and the chip needs a REAL click (`find` -> `computer` left_click). `javascript_tool`
top-level await confirmed again. One new harness nit: `#info-container`/`h1` can be undefined
early on a watch page, so a naive `e.innerText.replace()` helper throws - guard with
`e && (e.innerText || e.textContent)`. LinkedIn's per-post container walk works when scoped to
`button[aria-label^="Open control menu for post by"]`, and the 12-23 walk-up-from-video method
again resolved owners cleanly at depth 4. Copy-link-to-post was not needed: 0 LinkedIn items kept.

**LinkedIn: 0 kept.** 6 posts per query over both runbook queries. Query 1 had exactly ONE video
on the whole page and it was Ramiro Pluss (indexed 12-23); the rest were false matches on
"fly"/"connections" (Benedikt Kubatzki aviation, Rizel Scarlett voice-AI Diner Dash) or the
video-less Marija Ilic MaleCNS summary. Query 2 had 2 videos: Pluss again and Daniel A.
Gutierrez, whose post is human prefrontal-cortex diffusion MRI averaged over 1,065 people - off
topic, same disposition as 12-25. Bill Carrington (mouse), Colleen Cardiet (myelin), Hamid
Karimi-Rouzbahani and Calvin Howard were video-less and/or off topic.

**HONEST LIMIT:** only 3 of the 8 runbook YouTube queries were run (fly connectome, fruit fly
brain simulation, fruit fly brain video game), so no recall conclusion should be drawn from this
run's YouTube numbers. `f=top`/`min_faves` was not run at all - tenth day of "corroborates, never
originates".

**Stored Cowork prompt still stale, fifteenth consecutive run.** `$HOME/mnt/personal/fly-connectome-videos`
does not exist (the mount is `$HOME/mnt/fly-connectome-videos`), so the prompt's step-1 `cat` of
the runbook failed as this run's first command again; `publish.sh pull|push` and the
`$HOME/fly-work` clone remain obsolete per COLLECTING.md section 6 and were not used - following
step 2/5 as written would push from a second clone and put origin ahead of the Mac's clone, which
publish-local.sh refuses. Did NOT run `tools/fetch_media.py` (x.com off the egress allowlist here;
leaving media.json untouched lets launchd's own publish-local.sh resolve the new X post). Did NOT
run git write commands in the mount: file deletion is still blocked (`rm` -> Operation not
permitted), so a commit would leave undeletable `.git/*.lock` files and break launchd; read-only
git only. Pre-existing stale `.git/objects/maintenance.lock` dated 2026-11-22 still there, still
harmless, only RJ can remove it.

---

## 2026-12-27 (Cowork sandbox run)

### 1. THE TWO PIPELINES NOW OVERLAP - launchd fired 15:59Z, and this run nearly built on a stale snapshot

launchd did **not** miss today. It fired at **15:59:47Z**, committed `579e32d`
"Publish 2026-12-27: 362 entries" and pushed - roughly **29 minutes later than the
15:17-15:30Z window** it has used since 12-17. This run was scheduled for 15:00Z but the
Cowork scheduler only fired it at **15:54:29Z**, so for the first time the two pipelines
ran *concurrently* rather than sandbox-then-launchd.

Consequences, both of which future runs must handle:

- **A mid-run "launchd missed today" conclusion is now unsafe.** At 15:55-15:57Z this run
  checked HEAD, `publish.log`, `FETCH_HEAD`, the reflog and `find -newermt`, and every
  signal said no run had started (only the `.git` *directory* mtime had moved, at 15:38,
  with no file inside it newer than 12-26). Four minutes later launchd had published ten
  clusters. Do not report a miss before ~16:10Z.
- **The dedup snapshot went stale inside the run.** `seen.json` was built at ~15:58Z from
  the 12-26 `items.json`; launchd rewrote the file at 15:59Z. A candidate
  (`x:2137192478079889715`, @connectomx3d) therefore came back UNSEEN when it had in fact
  just been indexed as `connectomx-passive-cable-compartments`. It was caught only because
  the author was already known to the index, which prompted a re-read. **Rebuild the seen
  index immediately before merging, not once at the start.** The merge script itself was
  safe because it re-reads `items.json` at merge time, but the judgement step was not.

### 2. Agreement datapoint on the contested explainer bar (settles part of the 12-23 question)

This run independently selected two YouTube keepers before discovering launchd had already
run, and **launchd chose the same two**: `kfw-yj9hbvA` (now
`interface-illusion-two-lines-of-code`) and `X5uCyn5decc` (now `moss-booted-dead-brain`).
Two independent judgements converging is the first real evidence on the inclusion bar the
12-23 entry flagged as unsettled (launchd included Tiny Matters while the sandbox excluded
it the same minute).

What the agreement implies about the bar: Moss is a 723-subscriber channel with a
sensationalised title ("Scientists Booted a Dead Brain") and an escalation to the human
86-billion-neuron framing, and it was still included - so **neither a small channel nor a
sensational title is disqualifying**. The operative test is closer to *substantial, and it
credits its sources*: Moss names Eon Systems and the 139,255-neuron / 50M-synapse FlyWire
release explicitly, which is exactly what the excluded aggregators (DailyAIObserver,
frontpostglobal, CheckThisOut) do not do. View count is not the bar in either direction -
Tiny Matters got in at 45 views.

### 3. A cleaner exclusion basis than view count: the 1-of-5 hook

`5OzEPIOb3jk` "Scientists Copied a Fly's Brain. It Walked. Is Your World Next?"
(Scientifically Suspicious, 11K subs, 515 views, 2d) was EXCLUDED, and not on views or
channel quality. Its own description lists five subjects - FlyWire, Bostrom's simulation
argument, superdeterminism, Google's Willow chip, holographic-universe black-hole maths -
so the fly connectome is a **hook for a simulation-theory video**, not its subject. That is
a sharper and more defensible line than the view-count and slop-profile tests, and it also
covers the human mind-upload explainers excluded since 12-15 (`BjkBisxZFsg`, `AP2qYz8aXoo`,
`H1JOtvN2Sh4`, `aBVcdNKT2Ac` all surfaced again today and all fail it). Recommend adopting
"is the connectome the subject or the hook?" as the stated test in COLLECTING.md section 5.

### 4. The one new cluster, and where the crypto line actually falls

**NEW:** `klaudar-fly-pump-or-dump-game` (viral, `x:2137154909002752239`, @klaudar_agent,
today 11:53Z, 37 views, video). A free browser game on `klaudar.trade/brain/` in which the
player and the model each call pump or dump on replayed historical prices.

It was kept despite 37 views and a trading frame because **the crypto-mint rule does not
reach it**: no token, no ticker, no contract address, and the post itself says "Real past
prices, pretend money. Not financial advice" and credits the substrate as "MaleCNS v1.0,
CC BY 4.0". Contrast the same day's genuine token pushes, all skipped: `@ZecBrain`
(2136895653775290805, "256 neurons", publishes a `CA:` contract address), `@swatarena`
(2136870169540464963, 40 likes, "we wired a real fruit fly brain to the market"),
`@mmape_x`/`@mmbull_x`/`$FMM`. Precedent for keeping a low-view first-party build with a
named substrate: `quantflow-fly-brain-stock-trading` (17 views) and
`webxos-drosophila-navier-strokes` (324 views, and it named *no* neuron count, so this post
is the stronger case). Commentary states plainly that no accuracy figure and no account of
how the model's call is derived is given.

**NEW PLATFORM COPY:** `brainy-fly-eurusd` += `urn:li:activity:7542828643467554818`
(Ciprian Mandache / `psyb0t`). VERIFIED, not assumed: his LinkedIn post embeds the YouTube
video `0KGDwQEwtXE` by title, which is section 4's "one explicitly links to the other"
signal. `first_seen` and `commentary` untouched. Note the post is video-less in itself -
the standing video rule governs whether something earns its *own* entry, not whether a
platform copy may join a cluster whose primary is a video.

`@MemeOSHQ` (2137139249262522375, today, video, "Someone is teaching a fly how to trade
memecoins") is an uncredited third-party re-share of what is most likely klaudar's game and
was skipped per the 12-21 stocktrader / 12-25 ziyouzhixu disposition - index the
first-party post, not the re-share.

### 5. Method notes - four browser findings, one of them a runbook correction

1. **RUNBOOK CORRECTION, section 3.** The documented permalink step "fetch it with
   `python3` (no login needed)" **cannot be done from either shell**: `lnkd.in` is off the
   egress allowlist for `device_bash` *and* for the cloud container, where `curl` fails
   `connect_rejected, HTTP 403`. Resolve the short link by **navigating to it in Chrome**
   and regexing the activity urn out of the loaded post page instead. That worked first
   time today.
2. **The chip guard can silently read empty.** "Recently uploaded" is rendered as
   `yt-chip-cloud-chip-renderer[selected]` on some result pages and
   `tp-yt-paper-tab[aria-selected="true"]` on others. A guard testing only one selector
   returns `""` on a page where the chip *is* applied, which would make a future run
   wrongly conclude the chip method had died (the same failure shape as 12-23's
   `element.click()` trap). **Test both selectors.**
3. **"Recently uploaded" is a loose boost, not a strict sort.** With the chip applied, DOM
   order on `MaleCNS fly brain` ran 6d, 5d, 3mo, 3mo, 3mo, 3mo, 3d, 2mo, 3mo, 3d, 2d, 1d.
   Do not stop reading at the first old result.
4. **`find` refs do not survive a `navigate`** - `ref_75` returned "No element found" on
   the next query - so one `find` per query is mandatory and cannot be optimised away.
   Coordinate clicks are *not* a substitute: `computer left_click` with `coordinate` is
   refused by the auto-mode classifier ("Cannot be checked ... no screenshot of that
   screen") while a `ref` click from `find` passes, so find->click is both the cheap and
   the only unblocked path.
5. **LinkedIn content filter, new surface.** Reading
   `button[aria-label^="Open control menu for post by"]`'s aria-label now returns
   `[BLOCKED: Sensitive key]` for every post. The 12-23 walk-up container method still
   works; just take the author from the container's body text rather than the aria-label.
6. The short link resolved to the **share** id in the URL
   (`...-share-7542828642570035200-LBHH`) while the activity urn came from the page JSON at
   31 occurrences - 214 ms apart, both snowflake-decoding to 2026-12-27T05:48Z against a
   stated 10h age, so the guard passes. Third consecutive run where the URL id and the
   activity urn differ.
7. On a vague query the recency chip **degrades**: `fly brain bad apple` returned James
   Bond, Smosh, astrology and Star Wars reaction uploads, because YouTube relaxes topical
   matching to satisfy recency. Keep the chip for specific queries.

### 6. Coverage, and the eleventh dead engagement pass

**First full-coverage sandbox YouTube sweep: all 8 runbook queries were run**, not the 2-3
of 12-22/12-23/12-25/12-26 - because launchd's window had already been missed-or-passed
when collection started, so there was no race to beat. 0 kept beyond the two above. The
standing skip profile accounted for everything else, and `PTrYfzuL5as` (Dora Strelko) has
now been **retitled a fourth time, back to its original** "I Built A Fruit Fly That Makes
Music" at 71K; still excluded on the 12-22 corrected basis.

`f=top`/`min_faves:20 since:2026-12-20`: 5 results, 0 usable (two Ronald_vanLoon ZentrixHQ
re-shares, an injected PolarBrowser ad, and the two token pushes above). **Eleventh
consecutive dead day** - the stored prompt's `min_faves` instruction should be dropped.

### 7. NOT PUBLISHED - deliberately, and the content is not at risk

The merge (363 clusters / 472 posts, 14/14 unit tests, `build.py` 0 dup warnings) is sitting
**uncommitted** in the working tree for the next launchd run to pick up, exactly as on
12-16 -> 12-17.

This was a choice, not a blocker, and the deciding reason is **not** the lock-file problem:
`tools/publish-local.sh` also runs `tools/fetch_media.py`, and both `x.com` and
`linkedin.com` are off this sandbox's egress allowlist, so publishing from here would try
to resolve today's new X post and new LinkedIn post over a network that cannot reach them.
Letting tomorrow's launchd run publish instead resolves both into playable cards rather
than caching fetch failures. A one-day delay buys a strictly better artifact, and it is
self-healing.

File deletion in the mount is **still** blocked (`rm .__deltest_today` ->
`Operation not permitted`, tested on a pre-existing probe file so this run added no new
litter), so read-only git only, and no new `.git/*.lock`. The four stale `.__deltest*`
probe files and `.git/objects/maintenance.lock` are all still there; only RJ can remove
them. A `device_request_delete_permission` call was considered and **not** made, because
with publishing deferred for the egress reason above there is nothing it would unblock this
run, and it would have put a permission prompt in front of RJ for no gain.

### 8. Stored prompt - sixteenth consecutive run

Unchanged on all three points, and the cost is no longer only the wasted first command:

- `$HOME/mnt/personal/fly-connectome-videos` still does not exist (the mount is
  `$HOME/mnt/fly-connectome-videos`), so step 1's `cat` of the runbook failed as this run's
  first command for the sixteenth time.
- `publish.sh pull` / `push` and the `$HOME/fly-work` clone are obsolete per COLLECTING.md
  section 6. Following step 2/5 as written today would have pushed from a second clone while
  launchd was mid-publish, putting origin ahead of the Mac's clone - which publish-local.sh
  then refuses - and that is now a *live* hazard rather than a theoretical one, because the
  two pipelines overlapped for the first time (section 1).
- Step 3's YouTube method (browser-pane innertube) is the one the 12-19/12-20 entries proved
  non-functional for fresh uploads; the working method is the Chrome "Recently uploaded"
  chip. Step 3's LinkedIn method (`/recent-activity/all/`) has been broken since 12-01.
- Step 3's `min_faves` ranking instruction is now eleven days dead.

## 2026-12-28 (Cowork sandbox run)

Collected all three platforms and merged **2 new clusters** at 15:14:54Z, before the
launchd window (363 -> 365 clusters, 472 -> 474 posts; `os.replace` atomic write,
unit tests 14/14 OK, `build.py` 0 dup warnings, 0 duplicate cluster ids / urls).
The working tree also still carried yesterday's deliberately-unpublished
`klaudar-fly-pump-or-dump-game`, so whenever launchd next fires it publishes three
items at once. As of 15:17:53Z launchd had not yet fired; per the 12-27 note no
"launchd missed today" conclusion is drawn before ~16:10Z.

**NEW CLUSTERS (both science, both YouTube, both posted 12-26):**

- `explimoo-virtual-embodied-fly-explainer` — `_rBQq0429QY`, Explimoo, 63 subs,
  817 views, 6:35. Sensationalised title ("Scientists Put a Fly's Brain Inside a
  Computer") in the same family as `L6cNKKnteg4`, which 12-21 excluded, but it
  passes the 12-27 operative test decisively: it is substantial AND credits its
  sources in full — a RESEARCH & SOURCES block naming Dorkenwald et al. 2024,
  Shiu et al. 2024, Zheng et al. 2018, NeuroMechFly v1/v2 and Eon Systems, plus
  visual credits for Flybody (DeepMind/Janelia, Apache 2.0) and EPFL footage under
  CC BY 4.0. Decisively, it labels its own banana-grooming sequence "a visual
  reconstruction of the Eon Systems experiment" and its closing memory question "a
  hypothetical scenario", which is exactly what section 5 asks of commentary. The
  Moss precedent (723 subs, sensational title, included 12-27) governs the channel
  size.
- `compass-connectome-prior-embodied-control` — `KKukCSg-_PQ`, AI時代の羅針盤
  (@compassinai), 14.1K subs, 919 views, 15:32. A walkthrough of **arXiv 2612.27285,
  "A Drosophila connectome prior enables adaptable embodied control"** (Siyu Yu,
  Kanglei Zhou, Hongwei Yan, Xinyi Wang, Sen Song, Bo Hong, Liyuan Wang; Tsinghua).
  **The paper itself was absent from this index** — grep found no 2612.27285, no
  "connectome prior", none of the authors — so this is new material, not a restatement.
  Commentary attributes every figure to the paper as relayed by the video (parameter
  count close to the MLP baseline, higher six-leg obstacle clearance, 44.6% less total
  change in motor commands when turning, scores above the MLP across bipedal/tripedal/
  quadrupedal/hexapod bodies, largest gap +0.271 on biped standing time) and carries
  the video's own caveat that the effect is in simulation and real-machine transfer
  is unestablished. A third-party explainer, but it credits paper, authors,
  affiliation and arXiv link, so the aggregator rule does not reach it.

**FOR RJ — THE BIGGEST GAP FOUND SO FAR: YouTube Shorts have never been collected.**
The `drosophila connectome visualization` query under the chip returned
`ytd-video-renderer` = 0 and the runbook extractor reported **zero results**, which a
future run would read as "nothing new". The page in fact held 10+ Shorts, and
`data/items.json` contains **0 items with a `/shorts/` URL** out of 474 — all ten were
UNSEEN. So this is a systematic format blind spot, not a day's new material, and the
extractor fails **silently**, which is worse than failing loudly. Two of the ten are
authoritative sources that section 1 explicitly says to keep even when older:

| id | channel | views | age |
|---|---|---|---|
| `OvpeEDU1EOA` | HHMI's Janelia Research Campus | 3,448 | — |
| `PT0Q2YkVwzc` | Science Magazine | 3,271 | 1mo |
| `XhPmZgXh68E` | Drosophila (same channel as indexed `TXF-fCxirAU`) | 924 | 7d |
| `dFHjV2rJ9Qs` | Science Of AI | 799 | 11d |
| `iiqeC9liOd4` | Curiosity Unframed | 228 | 2w |
| `Dz6EFyZflsc` / `Hko92TiR-pU` / `HyJAUCUCpmw` / `D4_TsZDTXxo` / `2N8qw7JHEfk` | mixed, incl. slop profile | 101–1.1K | 2mo |

**NOT ADDED, deliberately — this is RJ's call, two questions:** (a) does this index
carry Shorts at all? and (b) if so, what `first_seen` do months-old back-fill items
get, given section 5 makes `first_seen` drive ordering, so importing ten at today's
date would put Science Magazine's 1-month-old Short at the top of the page? Adding
even the two authoritative ones would set the precedent unattended and embed this
run's bar for which Shorts qualify. If RJ says yes, the fix is additive and small:
`yt_search.py` and the chip extractor both need to accept `a[href*="/shorts/"]`
alongside `/watch?v=`.

**METHOD NOTES**

- The chip method works for a **sixth** consecutive run (ages 1d–8d where present).
  Chip selector verified as applied on every query via the two-selector guard.
- **NEW NIT: sponsored ad slots pollute the extractor.** On `fruit fly brain simulation`
  three of sixteen "results" were Indeed, Pandora and Genesis ads, which arrive with
  empty channel/meta and would read as mystery videos. Added
  `ytd-ad-slot-renderer` / `/Sponsored/i` filtering; recommend folding it into the
  runbook extractor.
- **Harness truncation is tighter than 12-25 recorded.** A single returned string stops
  at 1,000 characters, which cut the very first X extraction mid-record. The reliable
  pattern is to stash the full result in a page variable and read it back in slices
  (`window.__x`, `window.__yt`) — slicing fields to ~80-105 chars, as 12-25 advised,
  is not sufficient on an 11-post listing.
- `javascript_tool` top-level `await` confirmed working again (12-23 finding), and
  same-origin `fetch('/watch?v=...')` from a YouTube tab is a cheap way to get channel
  handle, duration, viewCount and author for several ids in ONE call — better than a
  navigate per video.
- LinkedIn: Copy-link-to-post worked first time (`lnkd.in/p/g9VZqPN8`), and resolving it
  by navigating in Chrome worked, per the 12-27 runbook correction. Contra the 12-27
  note, `find` still resolves "Open control menu for post by <author>" by name even
  though reading that aria-label from page JS returns `[BLOCKED: Sensitive key]` — so
  use `find`, not JS, for that button.

**X — 3 queries, 0 kept.** Query 1 (`"fly brain" OR connectome filter:videos`, f=live)
11 posts: five accounts of one Solana market-making token family (`mmwhale_x` $WMM,
`mmape_x`, `mmbull_x`, `mmgirl_x`, plus `EMPEROR158519` TapeOut) per the crypto rule;
`slash_acc` is a human mind-upload explainer where the fly is background, i.e. the
12-27 "hook, not subject" test; `Ronald_vanLoon` a fourth ZentrixHQ re-share per the
aggregator rule; the rest already indexed. Query 2 (`"fly connectome" OR MaleCNS`)
10 posts, only 2 with video and both indexed — **the 12-26 observation holds and has
worsened: this query is now mostly the BryceWeiner token push** (`Larpcheckbot` x4,
`chadpatrick`, `HappyNappyCakes`, and third-party promo `MemeOSHQ`), all video-less.
Query 3 (the 12-21 additive fix) 9 posts, all standing exclusions. `f=top`/`min_faves`
not run at all — twelfth day of "corroborates, never originates".

**ONE UNVERIFIED CROSS-PLATFORM LEAD, left out on purpose.** X `@hiconcep`
(`x:2137139...`, video-less) carries Jihoon Jeong's "Interface Illusion" argument
nearly verbatim ("Put a 138,000-neuron fruit fly connectome inside a simulated insect…
Then a generic 2-line software rule matches its task success rate"). If `@hiconcep`
IS Jihoon Jeong it is a first-party platform copy of
`interface-illusion-two-lines-of-code`; if not, it is an uncredited restatement and
excluded per the 12-21 `stocktrader` disposition. The post links no video and I could
not verify identity, so per the 12-26 "verify, never assume" rule nothing was added —
but it is 30 seconds of RJ's time to settle.

**LinkedIn — 2 queries, 0 kept, and a near-miss avoided by checking.** Jihoon Jeong's
post looked like a clean new platform copy (it links `kfw-yj9hbvA` outright, satisfying
section 4's "one explicitly links to the other") — but `interface-illusion-two-lines-of-code`
**already carried the identical urn** `7542857499712995329`, added by launchd yesterday.
Resolving the permalink before checking the index cost four calls; future runs should
check the index first and resolve the permalink only for genuine candidates. Ciprian
Mandache's `brainy-fly` post is likewise already indexed as a 12-27 platform copy. The
other four were off-topic human neuroscience (Gutierrez prefrontal dMRI over 1,065
people, Karimi-Rouzbahani seizure propagation, Calvin Howard memory network,
Kubatzki aviation) plus the standing video-less exclusions (Marija Ilic's MaleCNS
dimorphism summary, imbros.ai's Synapse Dispatch).

**HOUSEKEEPING.** Did not run `tools/fetch_media.py` (both new items are YouTube, so
nothing to resolve; x.com/linkedin.com remain off this sandbox's egress allowlist) and
ran no git write commands in the mount — deletion is still blocked here, so a commit
would leave undeletable `.git/*.lock` files and break launchd. Read-only git only; no
new `.git/*.lock`.

**STORED PROMPT STALE FOR THE SEVENTEENTH CONSECUTIVE RUN**, and its first command
failed again: the mount is `$HOME/mnt/fly-connectome-videos`, not
`$HOME/mnt/personal/fly-connectome-videos`. Its step 2/5 (`publish.sh pull|push` into
`$HOME/fly-work`) remains obsolete per COLLECTING.md section 6 and remains a live
hazard, not merely a wasted call. It also still instructs ranking X by `min_faves:`,
dead for twelve days, and still sends YouTube to the browser pane and LinkedIn
permalinks to the activity-page extractor, both superseded. Three of its six steps are
now wrong.

---

## 2026-12-29 (Cowork sandbox run)

Collected all three platforms and merged **3 new clusters** (365 -> 368 clusters,
474 -> 477 posts) at 15:10Z and 15:12Z, before the launchd window, with `os.replace`
atomic writes. Unit tests 14/14 OK via `unittest`; `build.py` 0 dup warnings.

**NEW CLUSTERS**

- `curtmadethis-fly-cartpole` — viral, `x:2137927394967404572`, @curtmadethis
  (Curt Park), posted 15:03:06Z, i.e. **90 seconds before this run's X sweep found
  it**. 5,459 neurons from a fruit fly connectome wired to CartPole, browser demo at
  his own domain. Commentary attributes the neuron count, the "five sensory gains
  tuned" and "not a single connection touched" claims to him, and states that the
  post names no source dataset, no success rate and no shuffled-wiring or
  simple-baseline control — which matters here more than usual, because
  `interface-illusion-two-lines-of-code` and `dabkowicz-malecns-f1-braking` are both
  in this index arguing precisely that a connectome demo without null controls shows
  nothing about the wiring. **No CartPole item existed in the index before today**
  (grep: 0 hits), so this is not a copy of Gadila Sai prashanth reddy's excluded
  CartPole negative result; different person, different build, and his stays out on
  the video rule.
- `saha-drosophila-connectome-analysis` — science, linkedin
  `urn:li:activity:7542648830039863296`, Dr. Rahul Saha, with video. Sets the 1986
  C. elegans reconstruction against FlyWire, citing Dorkenwald 2024 (139,255 neurons,
  ~54.5M chemical synapses, ~2.7M neuron-to-neuron connections) and Schlegel 2024
  (8,453 cell types), and states its own limits — chemical synapses only, transmitter
  identity predicted not measured, ~45% of postsynapses on proofread neurons, one
  female brain. Six papers cited with journal and volume.
- `gelastinta-talk-three-fly-papers` — science, youtube `UwAZF05dtp8`, 6:06, **2 views,
  19-subscriber channel**. See the judgement call below.

**JUDGEMENT CALL FOR RJ — the lowest-reach item this index has ever accepted.**
`UwAZF05dtp8` has 2 views and 19 subscribers, which is deep inside the numeric slop
profile that has excluded dozens of videos since 12-13. It was included anyway because
the 12-27 operative test is "substantial AND credits its sources", and it passes that
test more completely than most items already in the index: the description cites
Dorkenwald et al. 2024, Shiu et al. 2024 and Berg et al. 2026 with journal, volume,
pages and DOIs, links a written version of the talk, and frames the whole thing as
"what can a wiring map explain, and what can it not?" — which is what section 5 asks of
commentary. The Moss precedent (723 subs, sensational title, included 12-27) and
Explimoo (63 subs, included 12-28) govern channel size. **If RJ's bar is reach rather
than sourcing, delete this cluster** — it is the cleanest test case yet of which of the
two the index actually uses, and the 12-23 disagreement between the two pipelines over
the explainer bar is still the underlying unsettled question.

**STANDING EXCLUSIONS RE-CONFIRMED.** The Kaspersky vishing-detector work resurfaced,
and this time as the **first-party post** — Roman Dedenok, Spam Analysis Expert at
Kaspersky Lab, writing "the idea to write an article about the connectome came to me
spontaneously" and linking his own Securelist article. It is still video-less, so it
stays out on the standing rule, but the 12-23 flag now has a sharper form: the most
novel applied use of the fly connectome in this index's reach is excluded by a
format rule while a 2-view talk is in. That is the 12-15 Gadila question and it is
still RJ's to settle. Other exclusions: `lE5QFM1Zydk` (Musumeci Online, 1 view, fly is
not the subject), `k6WxiL3NIqI` (Amazing Scientific Papers, 7 subs — note its
description makes a *specific and carefully hedged* claim, 91% of 164 sugar-reach
predictions, measured vs inferred distinguished, so it is the next-best case after
GelasTinta if RJ lowers the bar), `1-vFT5qgRaA` (SciCon EXPLORE, mind-upload framing),
`5OzEPIOb3jk` (hook-not-subject, per 12-27).

**YOUTUBE SHORTS: UNCHANGED AND STILL UNCOLLECTED.** The `fly connectome` query under
the chip returned 16 video results **and 15 Shorts**. The 12-28 finding stands exactly
as written; nothing was added, because (a) whether this index carries Shorts and (b)
what `first_seen` months-old back-fill gets are both still RJ's calls, and importing
them unattended would set the precedent. One day of drift: the Shorts count on this
query went 10+ -> 15.

**METHOD NOTES**

- Chip method works a **seventh** consecutive run; chip verified applied via the
  two-selector guard on both queries. Same-origin `fetch('/watch?v=...')` resolved
  channel, subscriber count, duration and full description for four ids in ONE call,
  and it is what settled the GelasTinta call — the listing metadata alone would have
  binned it on view count.
- **Content filter, two new shapes.** Returning X engagement counts tripped
  `[BLOCKED: Cookie/query string data]` (the post text carries `t.co` links), and
  returning LinkedIn urn digit strings tripped `[BLOCKED: Base64 encoded data]`.
  Workaround that works: break the digits with a separator before returning them
  (`id.replace(/(\d{5})/g,'$1-')`). Worth adding to COLLECTING.md section 2.
- LinkedIn Copy-link-to-post worked first time (`lnkd.in/p/gCvTGupV`), resolved by
  navigating in Chrome per the 12-27 correction. The short link again landed on a URL
  carrying the **ugcPost** id (`7542648774641434624`) while the activity urn had to be
  regexed from the signed-in page's embedded JSON (`7542648830039863296`, 26
  occurrences vs 20). Both snowflake-decode to 2026-12-26T17:53Z against a stated 2d
  age, so the guard passes. `find` still resolves the control-menu button by author
  name (12-28 finding holds).
- The clipboard wrapper must be installed **before** opening the menu, and the menu
  item is `menuitem "Copy link to post"` — the `find` query has to say "inside the open
  dropdown" or it returns only the control-menu buttons.
- **Clock note for whoever reads these timings:** browser calls in this harness are
  much faster than they feel. This run reached its first merge at 15:10Z having
  believed, from counting calls, that it was already 15:18Z. Check `date -u` before
  deciding the launchd window has closed — the 12-27 lesson about not concluding
  "launchd missed today" too early has a mirror image.

**HONEST LIMITS.** Only 2 of the 8 runbook YouTube queries were run, so no recall
conclusion should be drawn from this run's YouTube results. X `f=top`/`min_faves` was
not run at all — thirteenth consecutive dead day. `tools/fetch_media.py` was not run
(x.com and linkedin.com are off this sandbox's egress allowlist, so it would cache
fetch failures for today's new X and LinkedIn posts instead of resolving them;
launchd's own `publish-local.sh` will resolve both). No git write commands were run in
the mount — deletion is still blocked here (`rm` -> Operation not permitted), so a
commit would leave undeletable `.git/*.lock` files and break launchd. Read-only git
only.

**STORED COWORK PROMPT: STALE FOR THE EIGHTEENTH CONSECUTIVE RUN.** Its first command
failed again — the mount is `$HOME/mnt/fly-connectome-videos`, not
`$HOME/mnt/personal/fly-connectome-videos`. Three of its six steps remain wrong:
step 2/5 (`publish.sh pull|push` into a `$HOME/fly-work` clone) is obsolete per
COLLECTING.md section 6 and is a live hazard — on 12-27 it would have pushed from a
second clone while launchd was mid-publish; the `min_faves` ranking instruction is
thirteen days dead; and it still routes YouTube to the browser pane and LinkedIn
permalinks to the activity-page extractor, both superseded. **The prompt is now the
single largest recurring cost in this pipeline and RJ should either fix it or delete
the task.**

## 2026-12-30 — an empty YouTube description is not evidence of no sourcing

**Method correction, and the most actionable thing in this note.** This run applied the
12-27 operative test ("substantial AND credits its sources") by reading only YouTube's
`shortDescription` field, via the same-origin `fetch('/watch?v=...')` trick from 12-28/12-29.
Three videos were excluded today on the grounds that the field was empty, i.e. "credits
nothing". Launchd then INCLUDED one of them in the same window: `drjV3psO2YU`
(Blueprint of Intelligence, 53 views at sweep time, 1d) is now
`blueprint-doom-fly-learned`, and its commentary states that it credits the DOOMFLY,
Fly Hero and Connectocopter projects and cites work on individual wiring differences.
So the sourcing is carried in the video itself — on-screen credits or narration — and
the description field is silent about it.

Consequences:

1. **An empty `shortDescription` must stop being treated as "credits nothing".** It is
   evidence of nothing at all. A future run that wants to apply the 12-27 test to a
   no-description video has to look at the video, not the metadata.
2. **One exclusion today is now doubtful and needs settling:** `_2A7ZoULoqM`
   ("Nobel Discoveries", *166,700 Neurons to Vi…*, 184 views, 1mo, 604 s, no description,
   channel absent from the index). 166,700 is MaleCNS-sized. It was excluded only because
   the description was empty plus the numeric slop profile. It was NOT added here, because
   "my test was weak" is not positive evidence that it credits anything, and adding it
   unattended would be a guess. 60 seconds of RJ's time, or one future run opening the video.
3. `Zxadr-OiKFM` (Synapse ONE Games, *The Fly – Housefly Simulator v1.2 trailer*, 45 s,
   53 views, no description) STAYS excluded on grounds independent of the description:
   it is a life-sim game trailer that asserts no connectome substrate at all.

**Third inter-pipeline disagreement on the inclusion bar** (after tiny-matters on 12-23 and
the GelasTinta 2-view call on 12-29), and the cleanest one yet, because the two pipelines
judged the *same video in the same minute* and the disagreement traces to a mechanical
difference in what each one read, not to a difference in taste. That is fixable; the
underlying 12-15/12-23 question about what the bar actually is still is not, and is RJ's.

**Content filter, a new shape.** Returning the result list for the `MaleCNS fly brain`
query tripped `[BLOCKED: Cookie/query string data]` and discarded it. The cause is a video
TITLE whose punctuation reads as query-string syntax (the page carried
"I Uploaded A Fruit Fly Brain To Reply To My Emails"). Stripping `[?&=@.]` from titles
before returning fixed it first time. Belongs in COLLECTING.md section 2 beside the
12-29 t.co and base64 shapes. Note the earlier chip extractions on four other queries
returned fine, so this is title-dependent, not query-dependent.

**New cluster and why back-fill was allowed.** `flywire-codex-explorer-demo`
(`YQoXg_UA-ZY`, FlyWire Princeton, *Codex (Connectome Data Explorer) Demo*, 703 views,
4 years old, 4:10). This is a 4-year-old video and section 5 makes `first_seen` drive
ordering, so it is exactly the back-fill question 12-28 left open for Shorts. It was added
anyway because the precedent is directly on point rather than inferred: the index already
carries two sibling videos from the same channel and era — `flywire-cave-workshop`
(`B5EeqVlOqjk`, 3y) and `flywire-interactive-visualizations` (`nfNpraTEY5o`, 3y) — both
back-filled with `first_seen` 2026-10-04, i.e. the date seen, not the publish date. Kept
as its own cluster rather than folded into `flywire-interactive-visualizations` (whose
commentary already mentions Codex) because section 4 keeps distinct videos separate.
If RJ's view is that 4-year-old back-fill should not take a top-of-page slot, the fix is
to `first_seen` policy generally, not to this cluster.

**Shorts: unchanged.** Every YouTube query this run carried 29–31 `/shorts/` links;
`items.json` still has 0 `/shorts/` URLs out of 504. Both 12-28 questions (does the index
carry Shorts, and what `first_seen` does months-old back-fill get) are still RJ's.

**Stored Cowork prompt: stale for the NINETEENTH consecutive run**, and its
`$HOME/mnt/personal/...` path cost the first command again. Three of its six steps are
wrong: `publish.sh pull|push` into a `$HOME/fly-work` clone (obsolete per COLLECTING.md
section 6, and a live hazard per 12-27), the `min_faves` ranking (f=top not run at all
today, fourteenth dead day), and the browser-pane-YouTube / activity-page-LinkedIn methods.

## 2026-12-31 (cowork sandbox run)

Merged 2 new clusters at 15:11:16Z, before the launchd window. 388 -> 390 clusters,
504 -> 506 posts. Unit tests 14/14 OK, build.py 0 dup warnings.

**NEW: guardabrazo-every-neuron-malecns** (science, x:2138638335463571835).
Federico Guardabrazo's browser explorer of the male fly nervous system. Figures
attributed to the webgpu.com showcase write-up: 22,691 cells drawn (one per type
plus bilateral twin) out of the 166,000+ in the September 2026 male brain/nerve-cord
map, ~4.4M camera-facing flat strips shaded to look round, HHMI Janelia public data,
Google Research AI first pass then human proofreading. Renders measured anatomy
only - no activity, no simulation.

**JUDGEMENT CALL FOR RJ - third-party post as a cluster's PRIMARY item.** This is a
first for the index. The artifact is a *website*, and canonical_url only understands
youtube/x/linkedin, so the only indexable item is the WebGL/WebGPU showcase account's
post. That account is NOT the excluded-aggregator profile: it credits Guardabrazo by
name and links the piece, unlike DailyAIObserver / frontpostglobal / CheckThisOut /
stocktrader / Kaos_Vs_Control, which re-share uncredited. Searched for a first-party
post and found none: `from:guardabrazo` returns 0 posts, and a `"every neuron"
(fly OR "fruit fly")` sweep found the showcase post as the only one about the piece.
Precedent tension: 12-25 ziyouzhixu was EXCLUDED as a third-party explainer and
launchd indexed slvDev's own post the next day - but there a first-party post existed.
Commentary states plainly whose post is indexed and whose build it is. If RJ's rule is
that the primary item must be the builder's own post, delete this cluster.

**NEW: byun-living-network-browser-robot** (science, linkedin
urn:li:activity:7544225555836100608). DJ Byun (Technical Artist and Engineer at Apple),
posted 02:18Z today. Real-time browser robot whose perception, memory and steering run
on a network rather than an if-else tree or frozen pre-trained weights; neuron
positions, wiring and regions from public FlyWire and BANC mapped into a GPU particle
system with plasticity rules from published papers; physiological constants found with
a closed loop ("BrainLoop") pairing a deterministic verifier with AI diagnostics; core
circuits then cut down to a small robot brain with innate/learned memory, forgetting,
octopamine slowing decay and an arousal pacemaker. Commentary records that the only
stated outcome is "measurable gains in accuracy and search efficiency" with NO figures,
NO baseline and NO shuffled-wiring control - the exact comparison that
interface-illusion-two-lines-of-code, indexed four days earlier and surfaced by the same
LinkedIn query today, argues these demos need.

**METHOD CORRECTION, section 3 - the urn occurrence-count heuristic is NOT reliable.**
Runs on 12-14, 12-16, 12-17, 12-23 and 12-29 all picked the activity urn because it
appeared MORE often than the ugcPost id in the signed-in post page's embedded JSON
(22 vs 15, 30 vs 15, 26 vs 20...). Today that reversed: ugcPost:7544225457072906240
appeared 40 times and activity:7544225555836100608 only 12. Picking "most occurrences"
would have built a wrong feed/update link. Select by urn TYPE, never by count; use the
snowflake decode as the guard (both ids here decode to 2026-12-31T02:18Z against a
stated 12h age, so both belong to this post). Copy-link-to-post returned
lnkd.in/p/gviWAxcV and resolving it by navigating in Chrome worked first time, per the
12-27 correction.

**BORDERLINE, EXCLUDED, flagged:** @sixstepfly x:2138633840113418453 (today 13:50Z,
video) "Introducing sixstep: a neurological research platform founded by a team of
three 2018 MCM winners... how can we incentivise new research into the study of the
brain... let everyday people connect their own [truncated]". First-party and not
crypto/slop/aggregator, but it is a platform launch announcement that establishes no
connectome artifact, states no neuron count and demonstrates nothing - excluded on the
TensorTantrum (12-26) basis. The "incentivise" framing plus a truncated body means it
may be worth 60 seconds of RJ's time if sixstep ships something.

**TWO UNINDEXED LEADS, not chased (out of the runbook queries, found incidentally).**
A `"every neuron" (fly OR "fruit fly")` sweep surfaced @SterlingCooley
(2026-11-28, video) and @Inm23 (2026-11-27, video), neither indexed and neither matching
any of the three runbook X queries. Both are ~5 weeks old so they are back-fill, not
same-window material, and section 5's first_seen rule makes back-fill dating RJ's open
question (see 12-28 Shorts note). Left for a later run.

**SHORTS: unchanged, nineteenth day.** The fly connectome query returned 31 /shorts/
links; items.json still has 0 /shorts/ URLs out of 506. Both 12-28 questions (does the
index carry Shorts, and what first_seen does months-old back-fill get) are still RJ's.

Collection: X via Chrome OK (logged in), all three runbook queries + two ad-hoc. Query 1
(9 posts) gave guardabrazo; the rest were the TapeOut/fruitfly_world on-chain NAND
campaign (mefta_, Arisetushar, naimulislam) per the crypto rule, stocktrader and
Ronald_vanLoon (fifth ZentrixHQ re-share) per the aggregator rule, STACCoverflow
(C. elegans, off topic per the it_belkin precedent), 0xqinshi (general AI tooling), and
_macki, a third-party explainer quoting the already-indexed Core Memory Eon interview.
Query 2 ("fly connectome" OR MaleCNS) 13 posts, only 2 with video and both already
indexed (klaudar, webxos); the other 11 video-less, mostly the BryceWeiner token push
(Larpcheckbot x3, chadpatrick, HappyNappyCakes) plus the still-unverified hiconcep lead
from 12-28. Query 3 (the 12-21 additive fix) 10 posts, gave sixstepfly and otherwise
standing exclusions. f=top/min_faves NOT run - FIFTEENTH consecutive dead day.
LinkedIn via Chrome OK, both runbook queries, 9 posts each. Query 1 had 2 videos (Saha
already indexed, Byun kept); the 12-23 walk-up-from-video owner method resolved both at
depth 5 first time. Query 2 had 2 videos (Byun again, and Dr. Prateek Meena's rabies
neuropathology post - a false match). Video-less or off topic: Jihoon Jeong (already
indexed, urn 7542857499712995329), imbros.ai newsletter, Hakimeh Mazaheri's
Persian-language explainer of the Kaspersky vishing work (third-party AND video-less,
so doubly out - the 12-15 Gadila/Kaspersky video-rule question is unchanged and still
RJ's), plus false matches on fly/connect (ProofWork AI, LinkedIn scraping write-up,
PIVOT aviation, Verilog internship). YouTube: the "Recently uploaded" chip works a
NINTH consecutive run, verified applied via the two-selector guard on both queries;
0 kept, every result already indexed or a standing exclusion (lE5QFM1Zydk now 3 views,
5OzEPIOb3jk hook-not-subject). HONEST LIMIT: only 2 of the 8 runbook YouTube queries
were run, so draw no recall conclusion.

Did NOT run tools/fetch_media.py (x.com and linkedin.com are off this sandbox's egress
allowlist; leaving media.json untouched lets launchd's own publish-local.sh resolve
today's new X and LinkedIn posts into playable cards instead of caching failures). Ran
NO git write commands in the mount - deletion is still blocked here, so a commit would
leave undeletable .git/*.lock files and break launchd; read-only git only.

**STORED COWORK PROMPT STALE FOR THE TWENTIETH CONSECUTIVE RUN.** Its first command
still fails ($HOME/mnt/personal/... does not exist; the mount is
$HOME/mnt/fly-connectome-videos). Three of its six steps remain wrong: steps 2 and 5
(publish.sh pull|push into a $HOME/fly-work clone) are obsolete per COLLECTING.md
section 6 and a live hazard - following them would push from a second clone and put
origin ahead of the Mac's clone, which publish-local.sh then refuses; the min_faves
ranking instruction is fifteen days dead; and its browser-pane YouTube / activity-page
LinkedIn methods are both superseded. RJ should fix the prompt or delete the task.

### 2026-12-31 addendum

launchd fired 15:24:17Z, committed 4c3deef "Publish 2026-12-31: 398 entries", pushed,
local==origin==4c3deef, working tree clean, no new .git/*.lock, 0 duplicate cluster ids
and 0 duplicate urls. Both of this run's clusters are in that commit. 390 -> 398
clusters / 506 -> 514 posts; launchd added 8 of its own (ice-days-bokeh-fly-prey,
keskiner-drosophila-mancalae, nazir-silenced-descending-neurons,
magboo-internet-fly-brain-map, shinya-ai-cyborg-fly-zundamon, abvx-wiring-make-it-walk,
decoded-meaning-virtual-fly-grooming, zundamon-ikimono-fly-wiring-switch).

**NEW FINDING - a LINKEDIN recall gap, the first evidence of one.** Two of launchd's 8
are LinkedIn (keskiner-drosophila-mancalae, nazir-silenced-descending-neurons) and this
run's LinkedIn sweep surfaced NEITHER, despite running both runbook queries and getting
a healthy 9 posts each. Every prior inter-pipeline gap has been on YouTube; LinkedIn has
been treated as this run's solid ground since 12-11, and the 12-19 and 12-25 notes
explicitly rest on "launchd covers YouTube, this run covers X and LinkedIn". That
division is now doubtful. Worth checking next run whether the cause is the
`datePosted="past-week"` bound, the two fixed keyword strings (the 12-21 X fix was
exactly this - a query-string gap, not a recall failure, fixed additively), or the feed
under-rendering below the ~9 posts both queries return. Note the keywords: "mancalae"
and "silenced descending neurons" would not match either runbook query's literal terms,
which points at the query strings rather than at recall - the same diagnosis as 12-21.

MEDIA, self-healing: fetch_media.py resolved the Byun LinkedIn post to status ok with a
poster, so that is a playable card, but cached x:2138638335463571835 as "error". Per the
script's own header "error" entries are retried next run while "novideo" is not, so
tomorrow's launchd run should resolve the guardabrazo card automatically; media.json was
correctly left unedited by hand. Same pattern as 12-26 and 12-29.

## 2027-01-01 (cowork sandbox run)

**Merged 1 new cluster at 15:08:35Z, before the launchd window.** 398->399 clusters,
514->515 posts, os.replace atomic write, unit tests 14/14 OK, build.py 0 dup warnings,
0 duplicate cluster ids / urls. Read-only git only; deletion still blocked in the mount,
so launchd publishes.

NEW: `tidyowl-claude-odour-sabotage-flythrough` (science, x:2138768412214235219, posted
2026-12-31T22:45Z, verified on the post's own page per the unreliable-listing-dates rule).
A Blender flythrough of ~19,000 of the 166,000+ MaleCNS v1.0 neurons (Janelia/Google, CC)
that the author had Claude generate from code, illustrating a preprint he relays. Commentary
attributes every figure to that study (11 of 13 Claude instances ruined a learned odour
preference; at most 733 of ~110,000 connections changed; weights only turned up/down/off,
never added; random-rewiring control 0 for 16; only 7 of 13 left other odours intact; all 3
zero-shot runs failed) and records the limits he states himself: no live fly, simplified
model, no peer review, Claude helped design the study, body is flybody (a female scan, so
two flies), and the walking, turning, red light and floating dots are his additions, since
the study measured cell firing only. One of the best-caveated posts this index has taken.

**X crypto pressure has escalated into new-year launch posts.** Two NEW handles, both with
video, both skipped per the crypto rule: `flymarketmaking` x:2138980169956126977 ("Self-
Replicating Fly (SRF)", SRF reads as a ticker, handle is literally market-making, same
family as the standing BryceWeiner push) and `obrainarc` x:2138842315498381354 ("we put a
fruit fly's brain on Arc, 169,088 neurons in smart contracts... new contracts paying
creators 80% of trading fees"). Note obrainarc cites a real MaleCNS-sized neuron count, so
a future run matching on neuron counts alone would be fooled - the tell is the fee/contract
language, not the number.

**LEAD CLOSED, no future run should spend calls on it:** the 12-31 Ronald_vanLoon re-share
"Scientists Bring a Digital Fly Brain Into the Real World With AR **by pt_pavlo**" is a
sixth re-share of material ALREADY INDEXED - pt_pavlo appears 3x in items.json with an
augmented-reality cluster. Correctly skipped per the aggregator rule; the credit line is
what identified it.

**LINKEDIN METHOD, do not regress:** selecting the post container by "first ancestor with
innerText > 200 chars" reports `video:false` for EVERY post on a page that demonstrably has
video - it returned 0/6 on query 1 where the 12-23 walk-up-from-video method found Saha's.
This is the 12-22/12-23 warning reconfirmed from the opposite direction. Use walk-up-from-
video (resolved at depth 5 again); the innerText heuristic is only safe for author/age triage.

**YouTube chip works a TENTH consecutive run**, verified applied via the two-selector guard
on both queries. HONEST LIMIT: only 2 of 8 runbook queries run, so draw no recall conclusion.
0 kept. Same-origin `fetch('/watch?v=...')` resolved title, channel, subs, views and duration
for 6 ids in ONE call.

TWO JUDGEMENT CALLS LEFT FOR RJ:
- (a) `0QZXgV0FAjs` "Quorumetrix Studio: 2026 Year in Review. Homage to open data" (2.81K subs,
  198 views, 1:40) EXCLUDED as a multi-dataset studio showreel rather than a fly-connectome
  video - the connectome is one segment, not the subject (12-27 test). Honest caveat: the
  flywire:10 / drosophila:5 / mouse:64 counts behind that call are whole-page HTML matches,
  including related videos and channel chrome, so they are weak evidence of content, not a
  measurement. Quorumetrix is a legitimate dataviz studio and section 1 says to keep lab
  channels even when older, so if RJ wants studio showreels with FlyWire segments, this is
  the candidate.
- (b) `DH5kLPuQDsw` "What 139,255 Fruit Fly Neurons Sound Like on a Rainy Night (Rainy Pier
  Nocturne 0001)" (Synaptic Symphony, 3 subs, 1 view, 3:03, no description) EXCLUDED. It
  cites the exact FlyWire neuron count and sits in this index's fly-music family
  (strangersolemn-fly-brain-techno), but "0001" marks it as episode one of a generative
  ambient series and nothing on the page establishes a connectome artifact beyond the number
  in the title. Per 12-30 an empty description is evidence of nothing, so this rests on the
  series-name slop profile, not on the missing description. Closest call of the run.

SHORTS UNCHANGED, TWENTIETH DAY: 41 `/shorts/` links on the fly-connectome query, items.json
still 0 of 515. Both 12-28 questions (does the index carry Shorts, and what `first_seen` does
months-old back-fill get) remain RJ's and were not decided unattended.

f=top/min_faves NOT run - SIXTEENTH consecutive dead day.

**STORED COWORK PROMPT STALE FOR THE TWENTY-FIRST CONSECUTIVE RUN.** Its
`$HOME/mnt/personal/...` path cost the first command again (mount is
`$HOME/mnt/fly-connectome-videos`); steps 2 and 5 (`publish.sh pull|push` into a
`$HOME/fly-work` clone) remain a live hazard per COLLECTING.md section 6 and were NOT run;
the min_faves instruction is sixteen days dead; and its browser-pane-YouTube and
activity-page-LinkedIn methods are both superseded. RJ should fix the prompt or delete the task.
