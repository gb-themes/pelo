# Changelog

Notable changes to Pelo. Versions follow [semantic versioning](https://semver.org/); below 1.0, a minor version may include breaking changes, marked **Breaking**.

## 0.3.3

- README: points to Pelo Admin, the admin theme in the same look

## 0.3.2

- Components: five example blocks without a title are plain `div`s instead of `section`s, which clears the HTML checker's "Section lacks heading" warnings

## 0.3.1

Fixes for what the benchmarks of the first public release found.

- The dark feature band also carries a plain background colour: it is painted with `border-image`, which contrast checkers do not read, so they reported light text on the page colour
- The top bar's "Log in" button and the sample logo names are a shade darker (4.4:1 before, now above 4.5:1)
- Green and red status colours are deeper, so success and error text, badges, buttons and progress bars pass AA contrast (the brighter Bootstrap defaults gave 2.8:1 to 4.4:1)
- Carousel dots sit 12px apart, which gives each one the room a touch target needs
- Components: the hidden loading skeleton no longer repeats `aria-hidden`

## 0.3.0

- **Breaking, new look:** Pelo now stands apart from the other themes.
  - Content sits straight on the page: `gb-open` on a `gb-panel` drops the card; its title is ruled above and below and led by a small leaf (`gb-ruled` does the same for a lone heading)
  - Titles are set in Exo, one 22 kB font file in `assets/fonts` (the theme shipped no font before); `<b>` no longer adds weight in a heading
  - Glossy, mixed-case buttons; the main button (`gb-btn-dark`) takes the link colour
  - Blog and home page: a card mosaic (`gb-mosaic`, tags in `gb-tagrow`) under filter chips (`gb-chips`), with a wide button (`gb-more`) over the dark band; the blog has no sidebar
  - Home page: a pale hero band with a bold headline and a tilted picture, tabs on a white panel with a short FAQ beside them, and a strip of logos (`gb-logos`); the sidebar and the three boxes are gone from it
  - Preset 1 is now Teal with a warm dark brown; the former blue and coral preset moved to place 6 (Ocean), so a saved preset 1 or 6 shows other colours
  - Filter chips are small dark labels, the current one in the accent; cards are centred with a framed picture, tags in the accent, and no button over the picture
  - Section badges are dark; ruled titles run out into a hatch; the bar under the footer is dark with an accent "Back to top" button; open FAQ arrows sit in an accent circle
  - Sidebar (`gb-side`): flat modules, titles running into a hatch, link rows ending in a round arrow; the login box is no longer dark
  - A thin accent line on top of every page; sub-menu, contact and previous/next links are at least 24 px tall
- App page: nine phone screens instead of four (new: sign in, task details, inbox, projects, your page)
- **Breaking:** `typography.html`, `blocks.html` and `states.html` are merged into a new Components page (`components.html`: `#type`, `#boxes`, `#presets`, `#states`), which also shows every Bootstrap 6 element live, with the code to copy and motion examples.
- **Breaking:** the three hero animations and `assets/media/` are gone; the hero shows still pictures, and its pause button went with them.
- New logo mark, drawn by hand: a leaf in two halves on a soft square. Favicon and home-screen icon follow.
- New pages: newsletter, blog page 2, RSS feed; every link in the demo now leads somewhere
- Demo notice in the corner (`<html data-gb-demo>`; remove the attribute on a real site) and the cookie banner switched on
- Footer credit line links to the source on GitHub
- "Read more", "Learn more" and "Tell me more" links name their subject for screen readers and search engines
- Smaller photo copies for small screens and small slots (640 px, about 40 % of the weight)
- Archive and search no longer show page numbers that led nowhere
- **Breaking:** the unused `assets/images/members/member-08.svg` to `member-14.svg` drawings are removed

## 0.2.2

- Motion: reading bar, button and picture motion, staggered reveals; off for people who ask for less
- Photos, hero loops with a pause button, a new logo mark and a brand page
- Legal, team, products and app pages; euros and German number format by default

## 0.2.1

- Favicons, search and sharing tags
- Colour-mode switch moved to a strip on the right edge
- Theme-neutral CSS moved into the shared `gb-base.css`

## 0.1.0

- First release
