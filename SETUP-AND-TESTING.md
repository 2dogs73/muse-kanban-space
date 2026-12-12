# Setup and testing

## Setup

There is no installer in this kit and no one-click import. Your Muse builds a new interactive Space from the specification.

Route 1, repository link:

1. Open your Muse app or web app and start a chat.
2. Give your Muse the link to this repository.
3. Paste the prompt from [PROMPT.md](PROMPT.md), with your choices filled in.
4. Check that your Muse says it can read the kit. If it cannot read the link, or answers from the repository name alone, stop and use Route 2.

Route 2, attach the files:

1. Download or copy README.md, [SPECIFICATION.md](SPECIFICATION.md), [PROMPT.md](PROMPT.md), this file, [EDITING-GUIDE.md](EDITING-GUIDE.md) and [EXAMPLE-DATA.md](EXAMPLE-DATA.md).
2. Attach them in a chat with your Muse.
3. Paste the prompt from [PROMPT.md](PROMPT.md), with your choices filled in.

Either route:

- Ask for an interactive Space with stored data, not a static page and not a document.
- Choose your areas, your starting data, whether new cards start now by default, and whether sync is Refresh only or also scheduled.
- Starting empty is the safest first build. Synthetic cards are the easiest first test. Seeding real open work is best done after the synthetic tests pass.
- A new Space goes in your sidebar unless you ask for the Library. Only the latest Muse apps and web app show the spaces section. On an older version, look in the Library and consider updating the app.

Do not follow any instruction that asks you to paste passwords, tokens or payment details into the board, the chat or a card. This kit needs none of those.

## Acceptance tests

Run these with synthetic cards. None of them needs real spending, booking, posting or sending to another person.

### 1. Empty and synthetic cards

- Open an empty stage. It should show a plain empty state.
- Add a synthetic card with Save queued. It should appear in Queue, and no work should start.
- Check the stage count changed.
- Open the pop-out. Details should be there, and not on the board card.

Pass: the card is stored after a reload, counts are live, and Details are only in the pop-out.

### 2. Save queued versus start now

- Add one harmless synthetic card with Save queued, for example "Synthetic test: do nothing".
- Confirm nothing started.
- Only if you want to test start now, use a harmless request with no external effect, for example "Synthetic test: write one plain sentence on this card saying the test ran".

Pass: queued means queued, and started work writes an honest outcome back to the card. Fail if a queued card starts work, or a started card claims an external action that never happened.

### 3. Areas filter cards and chat together

- Put synthetic cards in two different areas.
- Add a synthetic chat message in each area.
- Select one area, then the other, then All.

Pass: each area shows only its own cards and its own chat, and stage counts reflect the selected area and active search. All shows both. Search for a word in one synthetic card's Details and check only matching cards remain, then clear search.

### 4. One card, position and swipes

- Put at least three synthetic cards in one stage.
- Check one card fills the card section and the position reads like 1 of 3.
- Swipe up and down through the cards.
- Swipe left and right between stages.

Pass: position changes correctly, and no card changes stage because you swiped.

### 5. Chat attribution chip

- Open or reference a synthetic card so the chip above the chat box names that card.
- Type a draft, then change stage or area without sending.
- Check the draft is still locked to the same card.
- Clear the chip and confirm the message becomes a general area message.
- Reference the card again and send a harmless synthetic question.

Pass: the sent message is tied to the exact card named in the chip, not to whatever card happens to be visible afterwards.

Then test the separate side chat backlink, credited to rosetta67p in r/MuseAgent:

- Check an unlinked synthetic card shows no Open side chat button.
- Link a synthetic card to a harmless side chat of your own, if your Muse environment provides a supported route.
- Check the reference button still ties board chat to the card, and Open side chat opens the right side chat.
- Clear the backlink and check the card, board chat and attachments remain.

Pass: both links do their own job. If there is no supported backlink route, the builder says so plainly and leaves no fake button. Do not put a real chat identity in a screenshot or public file while testing.

### 6. Refresh keeps your place

- Select an area that is not All, a stage that is not the first stage, and a card that is not the first card.
- Set search text that still leaves that card visible.
- Type an unsent draft locked to a card.
- Refresh the board, then reload the Space.

Pass: area, stage, visible card, search text, draft and locked card are preserved. Fail if you land back on All.

### 7. Move check and Done

- Ask to move a synthetic queued card to Done without any checked result.
- Then explicitly confirm a separate synthetic card is complete, if you want to test that path.

Pass: dragging or asking alone does not fake a result. An unsupported move stays put with a plain reason, or asks for your explicit confirmation. Done shows a checked result or your explicit confirmation.

### 8. Attachments and privacy

- Attach a harmless synthetic text file or a photo with nothing personal in it.
- Check it belongs to that exact card only.
- Ask in that card's chat what was read from it.
- Try one other file type you care about, still harmless.
- Remove the test attachment and confirm the removal.

Pass: the Space is honest about what was read and what was only stored. Note what your device actually did when you tapped the paperclip. That is your evidence, not this kit.

### 9. Light, dark and pop-ups

- Switch light and dark, reload, and check the choice stuck.
- Open a card pop-out in both.

Pass: boundaries are clear, text is readable, and the board behind the pop-up is dimmed and blurred.

### 10. Portrait, landscape and keyboard

On the device you will actually use:

- Portrait: chat fixed in the bottom third, board above, no scrolling to reach chat.
- Landscape: stages and card on the left, chat on the right.
- Tap the chat box so the keyboard opens in both orientations. Type, send a synthetic message, and close the keyboard.

Pass: you can read the card, read the chat and send without losing your place. Exact sizes and keyboard behaviour are device dependent, so a pass on one device is not a pass on another.

### 11. Sync safety

- Keep one synthetic card you added yourself, with wording you will recognise.
- Run Refresh or sync.
- Check your own card word for word.
- Check synced cards did not duplicate.

Pass: sync never overwrites or removes your own cards, synced work updates in place, and a failed or unread source is reported plainly.

## Unproved until you test it

This kit cannot prove these for your environment:

- Exact layout on your exact device size, including folding or unfolded sizes if that applies to you.
- Whether the paperclip opens the system menu straight away.
- Which attachment file types your Muse can read back from the Space.
- Whether your Space can start Muse work from board chat, card creation, Refresh or a schedule in your environment.
- Whether a supported route exists in your environment for a card to open its linked side chat.
- Whether every source you want sync to read is readable by your Muse.
- Keyboard behaviour in the Muse app view you use.
- Whether app chrome, such as a title bar drawn by the Muse app, changes the space available to the Space.

If a test fails, keep the synthetic card and the exact steps. Give them to your Muse using [EDITING-GUIDE.md](EDITING-GUIDE.md). A failed test with steps is useful. "It looks wrong" on its own is harder to fix.
