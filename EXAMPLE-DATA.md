# Example data, synthetic and optional

Everything in this file is invented for testing. It is not any real person's work. Use it to test the board, then delete the synthetic cards, or start empty instead.

Use your own area names if these do not match your board. The point is two areas, several stages, and wording you will recognise after a sync.

## Synthetic cards

1. Title: Synthetic test: queued card
   - Area: Personal
   - Stage: Queue
   - Where it stands: Saved with Save queued. Nothing should have started.
   - Details: Details belong in the pop-out only. If you can read this sentence on the board card, the build needs an edit.
   - Next step: Check the Queue count, then reload and check the card is still here.

2. Title: Synthetic test: second queued card
   - Area: Personal
   - Stage: Queue
   - Where it stands: Here so the position indicator and swipes can be tested.
   - Details: Swipe up and down between queued cards. Swiping must not move any card.
   - Next step: With All selected and no search, check the position reads like 2 of 3.

3. Title: Synthetic test: third queued card
   - Area: Work
   - Stage: Queue
   - Where it stands: In a different area, for filter tests.
   - Details: Selecting one area should filter cards and chat together.
   - Next step: Switch areas, then back to All.

4. Title: Synthetic test: blocked card
   - Area: Work
   - Stage: Blocked
   - Where it stands: Blocked on purpose. No real task is waiting.
   - Details: Ask to move this to Done with no checked result. The board should not fake a result.
   - Next step: Run the move check test.

5. Title: Synthetic test: attachment card
   - Area: Personal
   - Stage: Reqs you
   - Where it stands: Waiting for a harmless test file.
   - Details: Attach a synthetic text file with nothing personal in it, then ask what was read.
   - Next step: Test the paperclip on your real device and note what menu appears.

## Synthetic chat

- General message in Personal: "Synthetic test message for the Personal area."
- General message in Work: "Synthetic test message for the Work area."
- Card message tied to the attachment card: "Synthetic test: which exact card is this message tied to?"

## Synthetic attachment text

If you need a harmless text file, use this wording:

```text
Synthetic Kanban test file. The test number is 4242. Nothing personal is in this file.
```

Ask in that card's chat what number was read. A correct answer is evidence for that file type on your setup. It is not evidence for every file type.

## Clearing up

Delete the synthetic cards, chat if your Space allows it, and test attachments when you are done. If chat cannot be deleted, leave the synthetic messages clearly labelled or ask your Muse for a supported edit. Do not delete the whole Space to clear test data unless you truly want to start again, because deleting a Space is permanent.
