# aaa628 — Portfolio

A static, single-page portfolio site: HTML, CSS and vanilla JavaScript. No build step and no dependencies.

The layout follows a "Welcome to my Portfolio" reference design: a grey grid with crosshair marks, flipping wide type over a red bar, and a fan of cards spinning around a dashed ring. It has two themes:

- **Light** (default): grey + red-orange, as in the reference
- **Dark**: matte near-black + cyan (toggle in the header; the choice is remembered)

## Fonts

Archivo and JetBrains Mono (SIL Open Font License, latin subset) are embedded in `index.html` as base64, so they load anywhere, including in htmlpreview.github.io and on networks that block raw.githubusercontent.com.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Live at **https://aaa628.fishing**, served by GitHub Pages from this repository.

- `CNAME` holds the custom domain; `.nojekyll` makes Pages serve the files as they are.
- GitHub: Settings → Pages → *Deploy from a branch*, branch **`main`**, folder `/ (root)`. `main` is also the repository's default branch.
- Porkbun DNS for `aaa628.fishing`: four `A` records on the bare domain to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and `CNAME www → aaa628.github.io`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Hero, card wheel and index, then one `<dialog>` pop-up per section (`id="m-about"`, `m-flare`, …), plus the shared SVG artwork |
| `css/style.css` | Design tokens (both themes), layout, cards, responsive rules |
| `js/main.js` | Flipping title, card wheel (auto-spin, drag), pop-ups, theme toggle, menu |
| `assets/favicon.svg` | Site icon (the fish logo) |

## Visitor counter

The eye badge in the footer (and the Visitors row in the menu) counts unique devices using [Abacus](https://abacus.jasoncameron.dev), a free counter API with no account. A browser's first visit to aaa628.fishing adds 1 and stores `aaa628-counted` in localStorage; later visits only read the number. Other hosts (local copies, previews) only read it. The service is free and sometimes slow, so the site caches the last number it saw (`aaa628-visits` in localStorage) and shows it straight away, gives every request a timeout, retries a failed read, then falls back to the `/info` endpoint. It never shows a placeholder 0, and the badge stays hidden only if no number has ever loaded. Counter key: `aaa628-fishing/visitors`. The live total is at https://abacus.jasoncameron.dev/info/aaa628-fishing/visitors. Abacus deletes a key after about six months with no visits; every visit resets that clock.

## Profile-card avatars

The GitHub, X and Discord hover cards show `assets/avatar-github.jpg`, `assets/avatar-x.jpg` and `assets/avatar-discord.jpg` when those files exist (square images, about 200 × 200 px, cropped to a circle automatically). Without them the cards fall back to the fish logo. To use an image hosted elsewhere, change the `src` of the `<img>` inside each `.pcard__avatar` in `index.html`.

The X card's banner is `assets/banner-x.jpg` (4:1, 584 × 144 px, i.e. 2× the 292 × 72 banner), an `<img>` inside its `.pcard__banner` in `index.html`; if the file is missing, the card's grid pattern shows instead. Keep the bottom-left corner unimportant: the avatar covers it.

The Discord card's banner has no image file either: a fishing bobber on still water in falling snow, drawn in SVG inside `.pcard--discord` in `index.html`, with its styles under "Discord card banner" in `css/style.css` (the bobber bobs, ripples spread, and every few seconds it dips for a bite).

The GitHub card's banner has no image file: it is an animated space scene drawn in SVG inside `.pcard--github` in `index.html` (stars, a ringed planet with an orbiting satellite, a git graph drawn as a constellation, and a terminal line that types itself). Its styles are under "GitHub card" in `css/style.css`. The looping parts only run while the card is open, and everything stands still with reduced motion.

## Placeholders to replace

Search `index.html` for `TODO`:

- **`TODO(links)`**: the Flare AI live site, source code and demo video buttons (`data-todo="flare-…"`), plus email, GitHub and LinkedIn in Contact
- **`TODO(photo)`**: the "Me" card in the wheel. Replace its contents with `<img src="assets/portrait.jpg" alt="…">` (both copies, `--i:2` and `--i:9`)

## Pop-ups

Any link to `#name` opens the pop-up `<dialog id="m-name">` instead of scrolling: the wheel cards, the index list and the menu all use this. To add a section, copy one `<dialog class="modal">` block and give it a new `m-…` id.

## Editing the wheel

The ring holds 15 cards: 5 real links (Projects, Me, Capabilities, Research, Contact), then the same 5 repeated twice (`aria-hidden`) to fill the circle. Each card's `style="--i:N"` sets its position and `--n` on `.wheel__spin` is the total. If you change a card, change its repeats too. `data-label` is the text shown under the ▲ pointer when that card is at the top.

## Projects

The Projects card opens `m-projects`, an index of every project. Each row opens that project's own pop-up (`m-flare`, `m-studio`, `m-project-0`, `m-himonide`, `m-avionics`, `m-ai-lab`), which has a "← Projects" button back to the index. To add a project, add a row to the index and copy one project `<dialog>`.

Motion respects the visitor's "reduce motion" setting: auto-spin, the letter flip and the marquee all stop.
