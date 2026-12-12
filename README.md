# Kanban Space for Muse: rebuild kit

A kit for asking your own Muse to build you a personal Kanban Space: one board for open work, with area filters, a chat that can be tied to a specific card, attachments, and refresh behaviour that keeps your place.

## What this is, and what it is not

This is a rebuild kit. It contains a specification, a copy-paste prompt, setup and testing instructions, and an editing guide.

It is not exported source code. It is not a one-click import. It will not produce a byte for byte identical copy of anyone else's Space.

That limit is real, not a choice made by this kit. In Muse, an interactive Space stores its own data. Only static Spaces can be published or exported as a single static file. An interactive Space with stored cards, chat and attachments cannot be handed over that way. So the route this kit uses is: your Muse reads the specification and builds a new interactive Space in your own Muse environment, with your own empty or chosen starting data.

No one else's cards, chat messages, attachments or personal details are in this kit. The only example content is clearly synthetic and optional. See [EXAMPLE-DATA.md](EXAMPLE-DATA.md).

## What you get if the build follows the specification

- One simple board, with no swimlanes.
- Five stages: Queue, Running, Reqs you, Blocked and Done.
- Area labels and filters that filter the cards and the chat together.
- One card filling the card section at a time, with a position such as 3 of 5.
- Swipe up or down through cards in a stage, and left or right between stages. Swiping is navigation only. It never moves a card.
- A board card that, apart from title, area and controls, shows where the work stands and the Next step only. Details live in the pop-out.
- A link or reference button on each card, so a chat message can be tied to that exact card.
- A separate Open side chat backlink on a card that has a linked side chat, where your Muse environment provides a supported route. This idea came from rosetta67p in r/MuseAgent. It sits alongside the reference button and does not replace it.
- A paperclip attachment button on each card.
- Chat fixed in the bottom third in portrait, and on the right in landscape, with only a small chat header.
- A light and dark toggle, clear card boundaries, and pop-ups over a dimmed and blurred board.
- A chip above the chat box showing which card a draft is locked to. You can clear it to send a general message for the selected area.
- In-place refresh that preserves your area, stage, visible card, search and unsent draft.
- New cards you add start now, unless you choose Save queued.
- Normal approvals still apply. A card or a chat message never authorises spending, booking, posting or sending on its own.
- Card moves checked against the real task first. Dragging alone never makes a card Done.
- Open work only by default, with no housekeeping routines, and sync that must not overwrite cards you added yourself.

## How to use this kit

1. Read [SETUP-AND-TESTING.md](SETUP-AND-TESTING.md) first. It gives the plain routes and the tests to run afterwards.
2. Give your Muse either the link to this repository, if your Muse can read it, or attach these kit files directly. Attaching the files is the fallback if a link cannot be read.
3. Paste the prompt in [PROMPT.md](PROMPT.md), after changing the choices marked as yours to change.
4. Ask for an interactive Space with stored data, not a static page.
5. Test it with synthetic cards before you rely on it. The tests in [SETUP-AND-TESTING.md](SETUP-AND-TESTING.md) avoid real spending and real sending.
6. Use [EDITING-GUIDE.md](EDITING-GUIDE.md) when you want changes later.

## Files

- [SPECIFICATION.md](SPECIFICATION.md): the complete design, data model, operations and behaviour rules.
- [PROMPT.md](PROMPT.md): the exact prompt to copy and paste to your Muse.
- [SETUP-AND-TESTING.md](SETUP-AND-TESTING.md): how to get it built, and acceptance tests.
- [EDITING-GUIDE.md](EDITING-GUIDE.md): how to ask for changes safely after it exists.
- [EXAMPLE-DATA.md](EXAMPLE-DATA.md): optional synthetic cards for a first test. Delete them when you are done, or start empty.

## Honest limits

- Your Muse rebuilds this from words, so layout details, spacing and wording may differ from another person's build. Use the acceptance tests and ask for edits.
- Exact behaviour on your exact device size is not guaranteed by this kit. Test portrait, landscape and the on-screen keyboard on the device you will actually use.
- Whether a paperclip opens your device system menu straight away, with no extra window first, depends on the Muse app and your device. Test it. Do not assume it.
- Which attachment file types your Muse can read back from a Space may vary. Photos and plain text may be readable while other documents may only be stored and openable by you. Test with a harmless file and believe the test, not this kit.
- Whether a recipient Space can start Muse work from board chat, card creation, a Refresh button or a schedule depends on the supported routes in that Muse environment. The builder must say plainly if any of those cannot be built, and the synthetic tests must prove them before you rely on them.
- Syncing the board with your real open work depends on what your Muse can actually read in your environment. If a source cannot be read, the board should say so plainly rather than invent cards.
- A Space is in your Library or your sidebar. Only the latest Muse apps and web app show the spaces section. On an older version, look in the Library.

## Privacy note

Your board will hold whatever you put on it. Treat cards, chat and attachments as personal records. Do not put passwords, payment details or other secrets on a card or in board chat. If you share screenshots of your board, check them first.

## Licence

MIT. See [LICENSE](LICENSE). The side chat backlink idea is credited to rosetta67p in r/MuseAgent in the specification.
