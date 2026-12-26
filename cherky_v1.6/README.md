# cherky | Watch your mind

The existing Cherky application — its board, cards, folders and languages — with the requested updates to the **Settings** drop-down.

## How the Settings drop-down works now

- **Opens well below the round buttons.** The first row starts **28 px** under the dark / light button and the gear / cross (it was 10 px). The round buttons, and the panel button at the top left, **stay exactly where they were** — only the rows moved down.
- **A shade that follows the theme, and is well blurred (8 px).**
  - *Light page:* a paler, **lighter** veil (white at 76 %) — the board and the panel go bright and soft behind the rows.
  - *Dark page:* a deeper, **darker** veil (near-black at 80 %).
- **Dark lines on the light page.** On the light page the words, the icons, the frames, the thin divider, the switches, the gear / cross and the dark / light button are all drawn in the app's dark colour (`#171719`). On the dark page they are the pale card colour (`#D8D5CC`). No button has a fill of its own (the colour circles have no frame at all).
- **More room between the buttons.** The rows are **16 px** apart (it was 12), and the dark / light button and the gear are 14 px apart (it was 12).
- **Softer, a little slower motion.**
  - The shade fades in over 0.36 s on an ease-in-out curve, and its blur grows from 0 to 8 px with it.
  - Each row glides in (0.34 s), one after another, 30 ms apart.
  - When it is put away, the drop-down and its shade **fade out** (0.3 s) instead of vanishing; they leave the page only once they are gone.
  - The gear and the cross turn into one another; the switches and the colour circles change in 0.3 s; the round buttons, rows and lines change colour softly when the theme is switched (0.3 s).
  - With *reduce motion* switched on in the system, all of this is reduced to a near-instant change.
- **Stays open for a minute** (60 s of quiet; every touch starts the count again), and **a tap anywhere that is not one of its own buttons puts it away** — as before.

## Tests

`npx playwright test` — rows, order, words, framing, colours and spacing at 320, 390, 768 and 1440 px; that the round buttons and the panel never move; the transparent fills and the dark / pale lines; the colours with nothing drawn around them; the backdrop on the light and on the dark page; the soft entrance and exit; saved preferences; one-tap reset; the Farsi wording; folder management; the minute of quiet (with a faked clock); taps anywhere else; and first-visit setup.

## Applying the changes to your own copy

`cherky-settings.patch` holds only the application-source changes (all the updates so far, measured against your repository), with paths relative to the project folder. Apply it from the `cherky_v1.5` folder of your repository:

```sh
git apply cherky-settings.patch
```
