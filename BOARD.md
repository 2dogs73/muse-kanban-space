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
