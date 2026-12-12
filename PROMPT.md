# Copy-paste prompt

Change the bracketed choices first. Then give your Muse the kit files, or a repository link your Muse can read, and paste everything inside the block below.

If your Muse cannot read the link, attach README.md, SPECIFICATION.md, SETUP-AND-TESTING.md, EDITING-GUIDE.md and EXAMPLE-DATA.md directly and paste the same prompt.

```text
Build me an interactive Kanban Space with stored data, following the attached or linked rebuild kit, especially SPECIFICATION.md.

This is a rebuild from a specification, not an import of someone else's code or data. Do not invent an import button, an internal path or a guarantee. Use the supported Space storage and actions in my Muse environment. If a part cannot be built as described, tell me plainly which part and what you built instead.

My choices:
- Areas: [write your areas here, for example Home, Work, Money, Personal]
- Starting data: [start empty / use the synthetic example cards in EXAMPLE-DATA.md / seed my current open work once, verified]
- New cards: [start now unless I choose Save queued / always Save queued unless I say start]
- Sync schedule: [Refresh button only / Refresh button plus a schedule we agree first]

Build exactly this behaviour:
- One board, no swimlanes, no left navigation bar inside the Space, and no explanatory filler text taking space from the cards.
- Five stages in one line where width allows: Queue, Running, Reqs you, Blocked, Done. Each stage pill shows a coloured live count first, then the name, with no separate dot and no trailing number. Counts reflect the selected area and active search. Search is required: it filters title, where it stands, Details and Next step within the selected area, and its text survives refresh.
- Area filters, including All, that filter the cards and the chat together.
- One card filling the whole card section for the selected stage, with a position such as 3 of 5. Swipe up or down through cards, and left or right between stages. Swiping is navigation only and never moves a card.
- A board card shows the title, area, where the work stands and the Next step only, plus a link or reference button and a paperclip attachment button. Details stay in the pop-out, with history, result and attachments.
- Keep that reference button, and add the separate side chat backlink in SPECIFICATION.md, credited to rosetta67p in r/MuseAgent. A card with a linked side chat in my own Muse environment gets an Open side chat button. Use a supported route only, do not invent an internal link format, and tell me plainly if it cannot be built. Never guess a side chat from a similar title, and never put a real chat identity in example or public data.
- Portrait: board in the top two thirds, chat fixed in the bottom third and always in view. Landscape: stages and card on the left, permanent chat on the right. Only a small chat header in the top left of the chat card.
- Light and dark toggle with the choice stored, clear card boundaries in both, and pop-ups over a dimmed and blurred board.
- A chip above the chat box showing which card my draft is locked to. The lock survives changing stage or area while typing. I can clear the chip to send a general area message.
- In-place refresh after sending, syncing or reloading, preserving my area, stage, visible card, search, unsent draft and its locked card. Never throw me back to All.
- I can add, edit and remove my own cards, and start work on an existing card. Normal approvals still apply: a card or chat message never authorises spending, booking, posting or sending on its own.
- Board chat can answer questions and do what I ask, within those approvals, and replies are saved back into the chat log. If a reply fails or is still running, say so plainly.
- Moves are checked against the real task first. Dragging alone never makes a card Done. Done needs a checked result, unless I explicitly confirm the outcome is complete.
- Sync reads my real open work from sources you can actually read, updates synced cards in place by a stable identity, and never overwrites or removes cards I added myself. Open work only by default, and no housekeeping routines. If a source cannot be read, or a sync has not landed, say so plainly instead of inventing cards or claiming the board is up to date.
- Attachments belong to one exact card and are stored in the Space in my Muse environment. Aim for the paperclip to go straight to my device system menu with no extra Space window first, but tell me honestly if the platform does something else. If a file type can be stored but not read by you, label it stored, not read.

Do not put any other person's cards, chat, attachments or personal details in my Space. Do not put passwords, payment details or secrets on cards.

When the build is finished, do not just say it is ready. Check it against SETUP-AND-TESTING.md, tell me which tests you actually ran, which ones only I can run on my device, and anything that is unproved, especially starting work from chat, card creation, Refresh or a schedule, exact device sizes, the keyboard, the system attachment menu and which file types you can read back.
```

## After you paste it

Your Muse may ask questions before building. That is fine. Answer the choices above and keep the behaviour list intact unless you want a different board.

If the first build is close but not right, use [EDITING-GUIDE.md](EDITING-GUIDE.md). Ask for one clear change at a time and retest the part you changed.
