# Editing guide

Your Space was rebuilt by your Muse, so the normal way to change it is to ask your Muse to edit the Space. You do not need to edit storage, databases or internal files, and this kit does not ask you to. If an instruction from anywhere else tells you to do that, stop and ask your Muse for a supported route.

## How to ask for a change

Give four things:

1. The Space name.
2. What you see now, with the exact steps and device orientation.
3. What you want instead.
4. What must not change, especially stored cards, chat and attachments.

Example:

```text
Edit my Kanban Space. In portrait on my phone, the chat takes half the screen when the keyboard is closed. I want chat fixed in the bottom third and the board in the top two thirds, as in SPECIFICATION.md section 5. Keep every card, chat message, attachment, area, theme choice and view state. Do not change stages, filters or sync. When you are done, tell me what you checked and what I still need to test on my phone.
```

One clear change at a time is easier to test than five changes in one message. If you have a list, say you are going to list changes and ask your Muse to wait until you say you are finished.

## Safe editing rules

- Say "keep my stored data" in every edit request. Cards, chat, attachments and view state should survive a layout change.
- Test with synthetic cards first if the change touches adding, moving, syncing, chat attribution or attachments.
- Never test approvals with a real purchase, booking, post or message to another person. Use a synthetic card that would need approval, and check that Muse asks first.
- If an edit goes wrong, tell your Muse exactly what changed and ask what supported restore or repair route exists. Do not delete the Space to fix a layout problem. Deleting a Space is permanent and removes its data.
- Keep this kit. Pointing at a section number is clearer than describing the whole board again.

## Common changes and how to word them

Areas:

```text
Edit my Kanban Space. Rename the area [old] to [new], and move its existing cards and chat with it. Do not lose or duplicate any card. Show me the counts before and after.
```

Default for new cards:

```text
Edit my Kanban Space. New cards should Save queued by default, with Start now as the explicit choice. Keep all existing cards and chat. Test it with a synthetic card and prove nothing started.
```

Stage names:

```text
Edit my Kanban Space. Rename [stage] to [new name] everywhere, including pills, pop-outs and history wording from now on. Keep the five stages in the same order and keep every card in its current stage.
```

Think before renaming Reqs you or Done. Short names save pill space, and Done should still mean a checked result.

Sync:

```text
Edit my Kanban Space. Sync should also read [source you know your Muse can read]. Update synced cards in place by a stable identity, never overwrite cards I added myself, and report plainly if the source cannot be read. Test with my synthetic card still on the board and prove it is unchanged word for word.
```

Layout:

```text
Edit my Kanban Space. In landscape, give chat more width and the card side less, but keep stages and card on the left and chat on the right. Keep one card filling the card section, the position indicator, and all stored data. I will test the exact size on my device.
```

Attachments:

```text
Edit my Kanban Space. When a file can be stored but not read by you, label it "stored, not read" on the card and in chat. Do not claim you read it. Keep existing attachments.
```

## Changes that need extra care

- Anything that starts work automatically.
- Anything that sends, posts, books or spends.
- Sync sources and duplicate detection.
- Deleting cards, chat or attachments.
- Moving cards to Done without a checked result.
- Sharing the board or screenshots of it.

For these, ask your Muse to state the plan and the test first, use synthetic data, and keep normal approvals in place. A board is a good place to see work. It should not become a way to bypass your own approvals.

## After every edit

Rerun the tests in [SETUP-AND-TESTING.md](SETUP-AND-TESTING.md) that touch the part you changed, plus test 6, refresh keeps your place. Refresh regressions are easy to miss and annoying to live with.

Believe the board in front of you over a summary. If your Muse says a test passed, ask which test, on what data, and what is still unproved on your device.
