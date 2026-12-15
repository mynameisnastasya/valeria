# Valeria — career coach landing page

Bilingual (EN/RU) one-page site. Everything is in `index.html`.

- Texts: the `CONTENT` object near the top of the script (`en` and `ru`).
- Photos, booking link, email, socials, digital products: the `CONFIG` object just above it.
- Animation: GSAP + ScrollTrigger + SplitText and Lenis from jsDelivr; the hero "silk" is a small WebGL shader. With reduced motion or no WebGL the page shows a static version.
- The contact form is a demo and sends nothing yet; connect it to a form service or booking calendar before launch.
- Legal texts (Mentions légales, CGV, privacy, cookies) are placeholders.

## Design variants

Three design directions with the same content, for the client to compare:

- `/` — variant 1, burgundy silk (main site)
- `/variant-2/` — variant 2, light editorial
- `/variant-3/` — variant 3, graphite with a side panel
- `/variants/` — comparison page with links to all three

Each variant keeps its own copy of `CONFIG` and `CONTENT`, so text edits go into each file, or only into the chosen one.
