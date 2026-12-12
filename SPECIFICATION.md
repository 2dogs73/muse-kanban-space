# Specification

This file describes the Space to build. It is written so a Muse builder can implement it with the supported Space storage and actions available in the owner's Muse environment. Operation names below describe responsibilities. They are not a promise that any particular internal name, path or interface exists. The builder should use supported routes only and say plainly if a part cannot be built as described.

## 1. Kind of Space

- An interactive Space with stored data. Not a static page.
- Data stored in the Space itself: cards, chat messages, attachments, theme choice, view state and sync status.
- No left navigation bar inside the Space.
- No explanatory filler text taking space from the cards.
- One board. No swimlanes.

## 2. Stages

Five stages, in this order:

1. Queue
2. Running
3. Reqs you
4. Blocked
5. Done

Stage pills sit on one line where the width allows. Each pill shows a coloured live count first, then the stage name. The count takes the place of a coloured dot. Do not show both a dot and a trailing number.

Counts must be live and must reflect the selected area and any active search: they change when cards are added, moved, removed or filtered. All shows counts for every area. Choice the owner may change before the build: counts for all areas at all times, if the interface labels that clearly and the tests are changed to match.

Search is required, not optional. A search box filters cards by title, where it stands, Details and Next step, within the selected area. Clearing search restores the area view. Search text is part of view state and survives refresh and reload.

## 3. Areas

- Each card has one area label.
- Area pills or filters include All plus the owner's areas.
- Selecting an area filters the cards and the chat together. For example, a selected area shows only that area's cards and only that area's chat.
- All shows every area.

Choice the owner may change: the area names. Sensible starting areas might be Home, Work, Money and Personal, but the owner should choose their own before the build, or ask Muse to make areas editable. Do not copy another person's areas as if they were facts.

## 4. Card display

- One card fills the whole card section for the selected stage, in both portrait and landscape.
- A position indicator shows where you are, such as 3 of 5.
- Swipe up or down to go to the previous or next card in that stage.
- Swipe left to go to the stage on the right, and swipe right to go back, with the card animating with the finger where the platform allows.
- Swiping is navigation only. It never moves a card to another stage.
- Filters reset the visible card to a sensible first card for the new view.
- An empty stage shows a plain empty state, not a broken card.

A board card shows:

- The title.
- The area label.
- Where the work stands, in plain words.
- Next step.
- A link or reference button, to tie chat to this card.
- A separate Open side chat button, shown only when the card has a linked side chat. This sits alongside the reference button. It never replaces it.
- A paperclip attachment button.

A board card does not show the Details text. Details stay in the pop-out.

Clicking or tapping a card opens a pop-out with the full record: title, area, stage, where it stands, Details, Next step, result if there is one, history, and attachments. Pop-ups have clear boundaries and sit over a dimmed and blurred board.

## 5. Layout

Portrait:

- Board and card information in the top two thirds.
- Chat fixed in the bottom third, always in view.
- No scrolling up and down to reach the chat.

Landscape:

- Card stages and the card on the left.
- Permanent chat on the right.
- Separate scrolling for the card side and the chat side where scrolling is needed at all.

Both orientations:

- Only a small chat header in the top left of the chat card, so chat text can use the space up to the top of its card.
- The top bar stays pinned at the top of the Space.
- No permanent updated-at text stealing toolbar space. Sync status can be shown when it matters, such as after a refresh or a failure.
- A light and dark toggle, in line with the other toolbar controls. The choice is stored.
- Clear card boundaries in light and dark, especially for pop-ups.

Honest limit: exact sizes depend on the device, the Muse app view and the keyboard. A title bar or navigation drawn by the Muse app itself is not part of the Space, and this kit does not claim a Space setting can hide app chrome. Test on the real device.

## 6. Chat

- A chat log tied to the board, filtered by the selected area.
- A message can be tied to one exact card, or be a general message for an area.
- When a card is visible or referenced, a chip above the chat box shows the target card, for example "About: Example card title".
- The draft stays locked to that card even if the owner changes stage or area while typing, until the owner clears the chip or sends the message.
- Clearing the chip makes the message a general area message.
- Sending saves the message first, then starts Muse answering it and doing what was asked, within normal approvals.
- Replies are saved back into the chat log, with any card update the work honestly caused.
- If answering fails or is still running, the chat should say so plainly. It must not invent a reply.

Chat can answer questions and act. It is not a comments box only. But normal approvals still apply: spending, booking, posting and sending to other people need the owner's approval under their usual rules. A card title or a chat message is not a blank cheque.

### Side chat backlink

Credit: this idea came from rosetta67p in r/MuseAgent, who added a backlink from a card to its side chat using the chat UUID and a hatch schema trick.

- Keep both links. The reference button ties a board chat message to the exact card, as above. The backlink opens the side chat where that work lives.
- A card may store the identity of one linked side chat in the owner's own Muse environment. Cards with no linked side chat show no Open side chat button.
- Tapping Open side chat should take the owner straight to that side chat, where their Muse environment provides a supported route for doing so.
- This kit does not document an exact internal link format. The builder must check the routes actually available in the owner's environment, use a supported route only, and say plainly if the backlink cannot be built. It must not invent a URL, a schema or a guarantee, and it must not leave a button that looks as if it works when it does not.
- Treat a stored chat identity as personal board data. Never put a real chat identity in example data, a public repository, a screenshot or a shared specification. Sync must not guess a side chat from a similar title. If the link is uncertain, leave the card unlinked and let the owner choose.
- The owner can clear or change a card's linked side chat without losing the card, its board chat or its attachments.

## 7. Refresh and view state

Sending a message, syncing, or refreshing must not throw the owner back to All.

Update only the parts of the screen whose data changed, where the platform allows. Preserve:

- Selected area.
- Selected stage.
- Visible card, if it still exists in the view.
- Search text.
- Unsent draft.
- The card the draft is locked to.

Store view state in the Space so a reload can restore the owner's place. If the visible card no longer exists, fall back to the nearest sensible card and say nothing dramatic about it.

## 8. Adding and editing cards

- The owner can add their own card with a title, area, Details and Next step.
- New cards start now by default: saving the card starts real Muse work on it straight away.
- Save queued is the explicit alternative. A queued card is saved in Queue and nothing starts.
- The owner can edit a card's title, area, Details or Next step.
- The owner can remove a card they added themselves.
- A synced card follows its real record instead of being quietly deleted from the board only.
- The owner can start work on an existing card now.

Choice the owner may change: whether new cards start now by default. This specification says start now unless Save queued, because that is the design being copied. If you want the safer default, say so in the prompt before the build.

Approvals still apply to started work. Starting a card about a purchase is not approval to buy.

## 9. Moves and Done

- Asking to move a card starts a check of the real task first.
- The card moves only if the real task supports the move, unless the owner explicitly confirms the outcome is complete for Done.
- If the move is not supported, the card stays where it is and the plain reason is shown on the card.
- Dragging alone never makes a card Done.
- Done needs a checked result, in plain words, not just a stage change.

## 10. Sync

- Sync re-reads the owner's real open work from sources their Muse can actually read, such as goals, tracked items and notes, and writes true cards back.
- Synced cards are updated in place by a stable record identity, so the same work does not duplicate every sync.
- New open work is added. Synced cards the records no longer support are taken off, or marked plainly if removal would hide a problem.
- Cards the owner added themselves are never overwritten or removed by sync.
- Open work only by default. No housekeeping routines by default.
- A Refresh button runs sync on request. A schedule is optional and is the owner's choice.
- Sync status is honest: when it last ran, whether it landed, and any failure. A sync that has not landed must not be described as up to date.

Choice the owner may change: start empty, start with synthetic example cards, or seed current open work on first load. Seeding should be one-time, verified, and do nothing after the first run. If in doubt, start empty and sync after testing.

## 11. Attachments

- Every card has a paperclip button.
- The aim is that tapping it goes straight to the device system menu, such as photo library, take photo, or choose files, with no separate Space attachment window first.
- An attachment belongs to one exact card and is stored in the Space in the owner's Muse environment.
- Where the platform allows, photos and plain text files are read at upload time so Muse can use them in that card's chat later.
- Removing an attachment needs the owner's confirmation and deletes the stored file.

Honest limits:

- The exact system menu behaviour is platform dependent and must be tested on the real device.
- Some file types may be stored and openable by the owner but not readable by Muse from the Space. The Space should say "stored, not read" rather than pretend.
- Attachments are personal records. Do not attach secrets, and do not share board screenshots without checking them.

## 12. Data model

Suggested records. The builder may adapt field names, but not drop the behaviour.

Card:

- Stable id.
- Title.
- Area.
- Stage.
- Where it stands, in plain words.
- Details.
- Next step.
- Result, empty until there is a checked result.
- History entries with dates.
- Origin: added by the owner, or synced.
- Stable source identity for synced cards, empty for the owner's own cards.
- Linked side chat identity in the owner's own Muse environment, or empty. Personal board data, never example or public data.
- Created and updated times.

Chat message:

- Stable id.
- Area.
- Card id, or empty for a general area message.
- Who wrote it: owner or Muse.
- Text.
- Time.
- State if needed, such as waiting for a reply or failed.

Attachment:

- Stable id.
- Card id.
- File name and type.
- Stored file reference inside the Space.
- What was read from it, or a plain note that it could not be read.
- Upload time.

View state:

- Selected area and stage.
- Visible card id.
- Search text.
- Unsent draft and its locked card id.
- Theme choice.

Sync status:

- Last attempt time.
- Last successful landing time.
- Plain failure reason, if any.

## 13. Operations the builder should provide

Names may differ. Responsibilities should not.

- Read the whole board: cards, chat and sync status.
- Add a card, with start now or Save queued.
- Edit a card, without changing stage except through a checked move.
- Remove a card the owner added.
- Start work on an existing card.
- Report card work back: honest outcome, stage, where it stands, Next step and checked result.
- Request a move, and save the move check result.
- Send chat, and save the reply with any honest card update.
- Link, change or clear a card's side chat backlink, without changing its board chat reference behaviour.
- Sync the board, and save sync results without touching the owner's own cards.
- Add, read and remove an attachment for one exact card.
- Save view state and theme.
- Optional one-time seed, only if the owner asked for it, doing nothing after the first run.

## 14. Wording rules

- Plain words. No filler, no fake progress.
- A card says where the work stands and the Next step. It does not claim work is done, sent, booked or paid for unless that was checked.
- Failures are shown as failures, with the next step.
- Counts, dates and totals come from the stored data, not from memory.
