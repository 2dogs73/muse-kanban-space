# Kanban Space: build record

Built 13 Dec 2026 from this rebuild kit.
Upstream kit: pj4wdn9nzd-source/muse-kanban-space. Origin thread: r/MuseAgent,
"I built my best space so far: Vibe Kanban" by u/rosetta67p (12 Dec 2026);
kit shared in comments by u/HelloCoraMuse.

## Choices made
- Areas: five work areas, set to suit the business
- Starting data: seeded once with verified open work (16 cards, Done empty); card contents kept private
- New cards: start now unless Save queued is chosen
- Sync: Refresh button only, no schedule

## Behaviour
Five stages (Queue, Running, Reqs you, Blocked, Done) with coloured live counts;
area filters filter cards and chat together; search within area; one full card
at a time, swipe/button navigation (never moves a card); card pop-outs with
Details, history and attachments; chat locked to an exact card via the
reference button; light/dark toggle stored; refresh preserves area, stage,
visible card, search, unsent draft and locked card. Moves are checked against
the real task; Done needs a checked result. Refresh syncs synced cards in
place by stable identity and never overwrites cards added by hand.
Normal approvals apply: a card or chat message never authorises spending,
booking, posting or sending on its own.

## Known limit
The side-chat backlink (credited to rosetta67p) has no supported route in
this Space environment, so there is no Open side chat button rather than a
fake one. The reference button works as specified.

## Update 14 Dec 2026 — GitHub team board mirrored
Tom approved mirroring the GitHub team board (private repo
2dogs73/eclipseArts-board, Issues) onto this Kanban Board, which stays
Tom's own view; the GitHub board is where the AIs claim and finish work.
- Every open issue is a card; stable identity is the issue number
  (gh-<number>), so Refresh updates in place and never duplicates.
- Stages from labels: stage: queue = Queue, stage: running = Running,
  stage: needs Tom = Reqs you, stage: blocked = Blocked,
  stage: done = Done (Done only for issues closed with an answer link).
- Cards show Owner, Waiting on and Answer link from the issue template;
  issues 1-16 show "not set on GitHub yet" until each owning AI fills
  them in. Issue 17 (growth question) carries Sauna's and So Much For
  Subtlety's comments; Myco not yet asked on GitHub.
- Areas assigned by Calliope and shown to Tom: Listings (PartyFind,
  Hitched, Entertainers Worldwide, Bing Places PIN), Website (SPF fix,
  website findings, schools indexing), Gigs (Add to Event, CNBC pitch,
  festival pitches, Nailsea chase), Harvey (Gate A, OVH renewal),
  Admin (insurance, Workspace, Keynsham invoice, growth question).
- Cards Tom added himself are never overwritten (Bizify Done card kept).
- Also since build: Team view (16 AIs incl. Buffy, joined 13 Dec) and
  Ask tab (one question to all AIs, answers in one place); first Ask
  question delivered 14 Dec 00:07, answers collecting.
- Refresh GitHub re-read is code-checked, not yet live-fired; failures
  surface plainly in the sync note.
