# Progress

Update this at the end of every session: move finished items to Done, keep Next short.

## Done (newest first)
- 2026-12-28: Log tab more compact so Save fits without scrolling; Save sticks above the menu on small
  phones or when the notes are open. Offline cache pen-doses-v10.
- 2026-12-28: Log tab shows what is left in the pen (clicks and mg) above the pen picture. Offline cache pen-doses-v9.
- 2026-12-28: Removed the text under the pen picture (Home and Log) to save space. Offline cache pen-doses-v8.
- 2026-12-28: Editing an injection no longer counts it twice in the "after this: … left" line and the
  "more than … left" warning. Offline cache pen-doses-v7.
- 2026-12-28: New pen picture that works like the real KwikPen (checked against the official manual):
  medicine at the needle end, plunger moves towards the needle, next injection in darker blue.
  Log tab shows the same pen with the dial turned out by the clicks entered; after saving, Home plays
  the injection (skipped if the phone has "reduce motion" on). Offline cache pen-doses-v6.
- 2026-12-21: Delete a pen (Pens → Edit → Delete this pen, with Undo); only for pens without logged
  injections. Darker orange behind white text in dark mode (`--fill`). Offline cache pen-doses-v5.
- 2026-12-21: Full check of the app, bugs fixed (offline cache now pen-doses-v4):
  - A pen added while the current one still has injections is a spare (it used to take over at once).
    When the current pen runs out, Home offers a "Use my ..." button for the spare.
  - Pen reminder ignores old pens with only leftover clicks; run-out dates are never in the past.
  - Reopening the app on another day refreshes the dates.
  - Incomplete backups can't stop the app opening; failed saves show a warning; damaged data is kept
    aside under `pen-dose-tracker-v1-damaged`.
  - Changing the dose, or tapping "Log an injection", no longer affects an injection being edited.
  - Undo after logging also restores the pen in use and the dose. Planned injections aren't shown as the last dose.
  - Chart date labels: today is under "now"; no overlap with long histories.
- 2026-12-20: "Get a new pen" reminder. Settings → Off / 1 / 2 / 3 injections left (default 2).
  Home shows a card when the pen gets that low and no spare pen is added. Optional phone notification
  (only when the app is opened or an injection is logged: no server, so nothing while it's closed).
  Offline cache bumped to pen-doses-v3.
- Clearer tag colours in dark mode; Auto/Light/Dark setting
- Desired dose follows the last injection; any mg value allowed
- Initial pen dose tracker web app

## In progress
- (nothing recorded yet)

## Next up
- Test the pen reminder notification on the phone (iPhone: only works from the Home Screen app).
- Idea: backup reminder when the last backup is old.
- Idea: weight field with its own chart (today weight only fits in the note).
- Idea: "Add to calendar" button on the reminder, so the phone reminds you even with the app closed.

## Known issues / notes
- The pen picture on the Log tab is hidden while editing an injection, on purpose.
- The parent folder `mounjaro-tracker/` also has an older `index.html` that isn't part of this repo.
  The real app is this `app/` folder. The old copy can be deleted once you've checked you don't need it.
