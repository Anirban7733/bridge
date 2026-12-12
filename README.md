# Bridge practice

Interactive bridge card-play practice by Anirban Nath, one technique per page: a short explanation, worked
examples, and hands you play out yourself against a computer defence that sees all four hands.

Live at <https://anirban7733.github.io/bridge/>, linked from the
[Other interests](https://anirban7733.github.io/interests.html) page of my website.

I am an intermediate player, and these pages are my own understanding of the techniques. If you spot a mistake,
please email me at an3145@columbia.edu.

## Files

- `index.html`: the list of pages.
- `trump-coup.html`: the trump coup.
- `surrounding-play.html`: the surrounding play (defence).
- `ruff-and-sluff.html`: the ruff and sluff (elimination and throw-in).
- `bridge.js`: the card table, a small double-dummy solver, and the widgets (diagram, step-through replay,
  question story, play-it-out exercise). In a play-it-out exercise you play North-South, or one defender with
  `"you": "E"`.
- `bridge.css`: styles for the card table and the bridge pages.

The pages are plain HTML with no build step. They share the main website's stylesheet and dark-mode script
(`/style.css`, `/theme.js`, from the
[anirban7733.github.io](https://github.com/Anirban7733/anirban7733.github.io) repository), so they look like
the rest of the site. Because of these root-relative paths, the pages only display properly when served from
anirban7733.github.io. When the website's `style.css?v=` number changes, change it here too.

## Adding a page

Each widget is a `<div class="bt" data-kind="diagram|replay|story|play" data-src="ID">` followed by a
`<script type="application/json" id="ID">` holding its data. Deals are in PBN (`"N:hand hand hand hand"`,
suits in the order S.H.D.C, `T` for the ten). `trump-coup.html` has an example of every kind.

## Credits

The look of the card table is inspired by the online interface of [The Bridge World](https://bridgeworld.com/).
