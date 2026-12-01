# CLAUDE.md: Mangia Farms

Read automatically by Claude Code in this repo. Built and maintained by El Valle Marketing (Daniel Williams-Lopez). Domain setup history is in `README.md`.

## The client

Mangia Farms, Skylar's farm. Slow food, grown and made by hand. Brand and shop site.

## How changes ship (house rules)

`main` is the live site (`mangiafarms.com`). Netlify publishes every push to `main` within about a minute, so nothing goes to `main` directly. This replaces the old "always commit and push" instruction.

1. **Branch first.** Never commit or push to `main`.
   - Client-facing work (copy, design, photos, products, new pages): use the preview branch `mangia`. Bring it up to date first: `git fetch origin && git checkout mangia && git merge origin/main`. Then commit and push. Skylar sees it at https://mangia.preview.elvallemarketing.com about a minute later.
   - Internal fixes (typo, broken link, small tweak): a short-lived branch off `main` is fine.
2. **Review before main.** Run `/code-review` on the change and fix what it finds before opening or merging a pull request into `main`.
3. **Client sign-off, then merge.** Open a pull request into `main` and merge it only after Daniel confirms the client approved (or, for internal fixes, after Daniel approves). Merging publishes the live site.
4. No Netlify Drop or manual deploys. They skip review and the next push overwrites them.

## Content and design rules

- **Never invent facts.** No made-up prices, products, market dates, hours, addresses, stats or testimonials. If a value is missing, leave a visible `TODO: <what is needed>` placeholder and list it in `GAPS.md` (create it if it does not exist).
- **Brand tokens are locked.** Use the values below exactly. Never approximate a color or swap a font silently. If you need a token that is not listed, stop and ask.
- **Real photos only** (`img/`). No stock or AI-generated food, people or farm scenes. Resize new photos to 1600px wide and compress (about 300 KB) before committing.
- **No em-dashes** in copy or code comments.
- **Copy:** plain verbs, warm and simple, no filler.
- **Quality floor:** works at 360px wide, visible keyboard focus, WCAG AA contrast, respects `prefers-reduced-motion`, Lighthouse performance 95+ on mobile.
- **Forms** use Netlify Forms. Keep `data-netlify="true"`, the form `name`, and the honeypot field. The contact form posts to `thanks.html`.

## Brand tokens (`styles.css`, active scheme: blue + burgundy)

Variable names are legacy: `--moss`/`--navy` hold the blues and `--wine` holds the burgundy. The other schemes in the file are commented-out alternatives; do not switch without Daniel's go-ahead.

- Cream `#f7eecf` (page background), `#eee2b5`, bone `#fbf6e2`
- Sky blue `#1b95e0` (headings, brand structure), deep blue `#105f99` (markets band, footer)
- Burgundy `#6d1a14` (accent: eyebrows, italics, prices, buttons), deep `#4a0f0b` (hover)
- Honey gold `#d4aa63` (accents on the blue footer)
- Dusty burgundy `#b5675f`, `#a34a42` (supporting, card tags)
- Ink `#1a1f2e` (body text), soft `#4b5260`
- Type: Fraunces (serif), Inter (sans). Burgundy MF monogram logo.

## How the site is built

Vanilla HTML, one shared `styles.css`, photos in `img/`. No framework, no build step. Netlify publishes the repo root; `_redirects` hides `CLAUDE.md` and `README.md`, so add any new non-web file there too. Security headers are in `_headers`.

- `index.html` home, `shop.html` pantry, `events.html`, `about.html` (Skylar's story), `contact.html`, `thanks.html` (form success)
- `type-options.html`: internal typography test page, not linked from the site
