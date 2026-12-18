# Calendar: design option A (parked)

Dip picked **option B** for the calendar on 2026-12-18 (an agenda drawer from the right and a `calendar.add(...)` event cell)
and asked to keep **option A** so the calendar can be switched to it later. This folder is that copy. Nothing in the app uses it.

![month sheet, light](calendar-light.png)
![new event form, dark](new-event-dark.png)

Also: `calendar-dark.png`, `new-event-light.png`, and `option-a.html`, a standalone page with option A's full CSS and markup
(open it in a browser, there's a theme toggle in the corner).

## What option A is

- **Calendar:** a big centred sheet (up to 1120 × 760) over a blurred backdrop. A month grid on the left, with up to two
  event chips per day (time in mono, then the title), `+N more`, a dot for days with a journal entry, today in an accent
  badge and the chosen day tinted. A side column on the right shows the chosen day's agenda (time column, title, place,
  note, the next event outlined in accent), that day's journal entries as links, and `+ event on <day>`. The header has
  `daycell.calendar()`, the month name, a month / week / agenda switch (only month was mocked), today, ‹ ›, and `+ new event`.
- **New event:** a 480px dialog headed `calendar.add()`: a big title field, then labelled rows for when (date, from → to,
  an all-day switch), quick picks (today, tonight, tomorrow, a weekday, next week), where, repeat, and note. Footer:
  "calendar only, not the notebook", cancel, `add to calendar ⇧↵`.

## Switching to it later

The data side doesn't change: events stay in the `# Calendar` section of the .md file (see `docs/file-format.md`) and in
`state.events`. Only the UI swaps:

1. Replace `renderCalendar()` / `agendaHtml()` and the `.cal*` CSS in `daycell.html` with option A's sheet (`.cA` in
   `option-a.html`), keeping `openCalendar`, `closeCalendar` and the `data-cday` / `data-cact` click handling.
2. Either keep the event cell or swap `eventCellHtml()` for option A's dialog (`.nA`). `newEvent`, `commitEvent`,
   `draftFromDom` and `sizeEventInputs` read fields by `data-ek`, so give the dialog's inputs the same `data-ek` names.
3. Repeat and the quick picks were mock-ups only: repeat needs a new `repeat::` line in the file format first.
