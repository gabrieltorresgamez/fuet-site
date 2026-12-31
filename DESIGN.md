# Design System: fuet.ch

fuet.ch uses **Torres, Mediterranean Monograph**. The spec is the source of truth for colours, type, themes, shapes and motion. Where this file and Torres differ, Torres wins.

- Foundation: https://github.com/gabrieltorresgamez/TORRES./blob/main/FOUNDATION.md
- System: https://github.com/gabrieltorresgamez/TORRES./tree/main/systems/mediterranean-monograph

## Vendored files

`src/styles/torres/` holds `foundation.css`, `tokens.css` and the fonts, copied unchanged from TORRES. commit dcae558. Do not edit them here; change them upstream and copy again. Font licences are in `public/licenses/`. `public/favicon.svg` is the system's `fuet-mark.svg`.

## Site layout (`src/styles/global.css`)

**North star: "Only the Post".** The page is the post. No cards, no shadows, flat grounds.

- A 72rem frame (`--page`) for masthead, lists and post header; a 40rem reading column (`--measure`) for text.
- Masthead: `FUET ed.` wordmark (uppercase FUET, italic Oxblood "ed."), Portfolio link, theme select, over a `3px double` ink rule.
- Lists: posts grouped by year, the year in the accent colour, sticky in its own column from 62rem. Covers sit beside rows, never as tiles.
- Post: the title opens the page, no kicker; author, date and reading time below. From 62rem the cover sits beside the title and a contents list beside the text.
- Quotes: square plates with an ink top rule and a hairline bottom rule, italic serif.
- Images and covers have square corners. Code uses the system radii.
- High contrast outlines quotes and code (`--panel-outline`).
- No marginalia rail yet: no post has notes to put in it.
