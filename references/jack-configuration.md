# Jack's reference configuration

Historical handover setup reported on 2026-10-19, with current filing guidance below. This file is not proof of live scheduler or tool behavior.
New agents: copy this pattern and substitute your own platform access and
destinations. IDs below are Jack's — do not reuse them for another
principal.

Keep these tools, IDs, commands and workarounds: Jack explicitly wants this
handover reference preserved so another agent can take over without starting
again. They are implementation knowledge, not a claim that every agent or
platform has the same access. Verify tools, account, schema and destinations
before use. Adapt when verified capabilities differ; retain the useful history.
No live re-test of Mary's setup was performed during Cody's shared-skill edit.

## Current ZedBiz Filing Guidance

Read [Mary-Daily-Operations](https://app.notion.com/p/42aa3e33d581802fb96fda5e1ad0c5d1) for the current reported setup and the live Record SOP for filing policy. The older commands, IDs and workarounds below are handover context; verify them before execution.

- The current reported watch is hourly and includes authorized unfiltered All-saves intake as well as Mary-Muse collections. Do not create a second watcher or change its schedule from this reference.
- Quick-Swipes codes are optional indefinitely; existing codes stay. Saved source examples use Reference; discovery pulls use Review. Never write Needs Review merely from the historical configuration.
- Compare the normalized source permalink, not savable_id alone. Trailing-slash normalization must preserve meaningful source identity.
- Use the approved browser fallback for substantive comments missing from the API, or report the gap.
- Three or more distinct entries about a verified subject trigger searching for and reusing or creating a useful subject record under the common SOP. That substantive record gets a code or Edith handoff; the original swipes do not require codes.
- Copy authorized material into Knowledge-Library collections with source links and preserve original swipes. No automatic synchronization, sign-up, database rename or fleet deployment is implied.

## Inboxes (rule 1 intake)

| Platform | Inbox | How it's checked |
|---|---|---|
| Facebook | "Mary-Muse" saves collection (`10166201774963939`) | `facebook-cli saved list --collection-id`, diff `savable_id` |
| Instagram | "Mary-Muse" saved collection (`1908821377191493`) on marketingjackz (`17841426345262753`) | `instagram-cli saved-posts --collection-id`, diff media IDs |

Historical cron (`mary-muse-collection-watch`, reported every 4h in October) ran the full workflow on
both inboxes. State file tracks handled IDs:
`.../hidden_files/saves/mary-muse-state.json`.

## Destinations

- **Knowledge base:** Notion database Marketing-Swipes
  (`collection://cf9da23e-8817-4c26-ae51-73e1e727e456`).
  Platform = where posted, Source = Social-Media. Inbox items file as
  Reference; raw pulls now use Review from the live schema, not the old Needs Review label.
- **Personal notes:** Evernote notebook Jack-Personal
  (`1d07b1a2-7361-441d-8749-b93983b86b3d`). One inbox notebook; the
  existing tag system (`!`-time, `.`-category, `@`-place) does the sorting.
- **Video homes:** Google Drive Shared Drives on jack@zbiz.work —
  `Saved-Social-Videos` (`0AIVQeteOQSkwUk9PVA`) for business/marketing,
  `Saved-Personal-Social-Videos` (`0AKow9wvG7XyvUk9PVA`) for personal.
  Uploads need the direct Drive API with `supportsAllDrives:true`; the
  `+upload` helper doesn't do shared drives.

## Dedupe

- URL pass: query Marketing-Swipes for the Source-Link.
- Content pass: `scripts/dedupe.py` (Jaccard word-set similarity, 0.85
  threshold; normalization: case folding, whitespace collapse and Unicode
  normalization). Flags potential reposts within saved entries and a batch.
  Revised output is advisory: inspect text/media before rejecting a match.
  Existing callers must handle `review-match` and `inspect-content`; do not
  map them to skip. URLs are retained because different linked resources matter.

## Video pipeline (Mary's reported successful setup, 2026-10-19)

- Tools: `yt-dlp` + `faster-whisper` in `~/workspace/.venv-whisper`
  (base model cached). Gotcha: faster-whisper 1.2.1 calls
  `av.open(..., metadata_errors="ignore")` but av≥14 removed that kwarg —
  patch `av.open` in-script to pop it. pip needs TMPDIR off the 512M
  `/tmp` tmpfs.
- Talking videos → transcript → summary. Music-only → frame-watch
  (~6 frames via ffmpeg) → visual summary.
- The shared workflow now also checks important visuals in talking videos
  and expands frame sampling where needed. Keep the historical recipe above
  as context; apply [the current video instructions](video-pipeline.md).
- The version-specific `av.open` workaround above is historical advice.
  Inspect the installed versions and reproduce the exact error before using
  it; do not patch a working environment automatically.
- Pipeline intermediates live under the goal's `hidden_files/saves/`,
  never /tmp (a restart wiped /tmp mid-run once).

## People records (Notion)

Author linking uses the People database; records must exist first and are
created only within Jack's authorization, including the approved three-or-more related entries workflow when identity and useful facts are verified. Known: Jeff J Hunter
(`3fda3e33-d581-8102-981e-c3ba0cc6a915`), Jonathan Mast
(`3fda3e33-d581-819c-9ffc-c4b48a471f8b`).

## Topic lanes (categorization)

AI agents, marketing, prompts, AI tools, automation, GHL/GoHighLevel.
Extend only with Jack's OK. Lanes tag and categorize; they don't decide
worthiness (see [worthiness](worthiness.md)).

Requested discovery subjects still restrict a pull. These default lanes must
not cause unrelated posts to be saved. Store any new agreed categories in the
existing system rather than creating a parallel taxonomy.

## Filing and handover checks

Reconcile the recorded video homes with the current folder map and Files &
Folders Guide before new writes. Preserve these IDs and existing archives;
do not move or rename them merely because this reference is being reviewed.
If authority or personal-data access is unclear, hold that affected write.
Use client, venture, assignment or concept terminology; “project” means an
Asana project only. A new operator verifies these connections in their own
runtime before taking over the existing schedule; avoid two active watchers.
