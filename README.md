# Nero & Co. — studio website 🐈‍⬛

Landing page for Nero & Co.: games after dark, websites by day.
Pure HTML/CSS/JS — no build step, no dependencies.

Two editions:

- **After Dark** (`index.html`) — the main site. One fixed screen with scene navigation and project links.
  Seven scenes recompose live around Nero (wheel / swipe / arrow keys / paw dots),
  email is a copy-to-clipboard chip, fireflies included.
  Scene 1 is **the games**: Periapsis and Emberflow fill the screen, side by side (stacked on
  phones). Scene 2 is **Shelfie**, our Android app. Scene 3 introduces the day job,
  websites. Scene 4 is **the Shapeshifter**: a 3D carousel of seven styled browser windows
  (bakery, law firm, festival, e-shop, kindergarten, SaaS, restaurant) queued left
  and right of center. Spin it by dragging/flicking, clicking a neighbour, the ‹ ›
  arrows, ← → keys, sideways trackpad scroll, or the "spin it" chip — it also idles
  through styles every ~4.6s and pauses while hovered.
  Themes live in the `themes` array in `night.js` + `[data-theme]` blocks in `night.css`.
- **Day** (`day.html`) — classic scrolling landing page, cream & amber

## Files

- `index.html` / `night.css` / `night.js` — the after-dark edition (main)
- `day.html` / `styles.css` / `script.js` — the day edition

## Interactive details

- **Nero's eyes follow your cursor** and he blinks on his own schedule
- **Click Nero** — he answers (9 different responses)
- **Click anywhere in the hero** — paw prints appear
- **Click the logo 5× fast** — it rains cats 🐈‍⬛🧶🐾
- Sections reveal on scroll; whiskers and ears twitch on hover
- Respects `prefers-reduced-motion`

## Run locally

```
npx serve .
```

## Deploy to Netlify

Drag this folder into https://app.netlify.com/drop, or:

```
netlify deploy --prod --dir .
```

## Recent work

Both editions showcase the same projects: Hector Sport Centre (`hector.bokovka.cz`,
a preview until its April 2027 relaunch), Open Tennis Academy / TK Neridé (`neride.bokovka.cz`), Moje první brigáda (`mojeprvnibrigada.cz`) and Moje první pomsta
(`mojeprvnipomsta.cz`). In After Dark they are links in scene 5 (`.feature__card`s in
`index.html`); in Day they are link cards in `#work` (`.work__card`s in `day.html`).

Our own games lead After Dark (scene 1, `.world`s in `index.html`) and have a second grid in Day's
`#work`: Periapsis (`periapsis.bokovka.cz`) and Emberflow (`crust.bokovka.cz`, repo name Emberward).
Shelfie (Android, in private testing, so no link yet) is scene 2 (`.scene__box--app`) and a card in the same Day grid.
Art is in `assets/`.

## Editing

- Contact email lives in `day.html` (search for `mailto:`) and as a copy chip in `index.html`
- Colors are CSS variables at the top of `styles.css` / `night.css`
- Nero's vocabulary is the `meows` array in `script.js` / `night.js`
