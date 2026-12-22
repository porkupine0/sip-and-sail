# Sip & Sail
An offline cruise drink companion: 535 whiskey-free recipes, a mood quiz, bartender cards, a drink-package tracker and Create with Claude.

## Never edit the built files
`index.html`, `Sip-and-Sail.html`, `sw.js`, `manifest.webmanifest` and `vendor/` in the root are output. Edit `source/`:
- `source/src/app.js` (the app, sectioned with `// ---------- NAME ----------`), `core.js` (the recipe parser, shared with Node), `style.css`, `body.html`
- `source/data/*.txt`, one drink per line: `Name|tags|glass|method|ingredients|garnish|note`. Ingredient keys are in `00-ingredients.txt`.

## Build, test, ship
```
cd source
mkdir -p dist/web test/shots && cp ../*.png dist/web/     # the build embeds the icons; dist/ isn't in git
node validate.js
SITE_URL="https://porkupine0.github.io/sip-and-sail/" node build.js
(cd dist/web && python3 -m http.server 8080 &)            # the web and make tests need it
NODE_PATH=$(npm root -g) node test/make.js                # Create with Claude, API stubbed; also web, overflow, sandbox
cp -r dist/web/. .. && cp dist/Sip-and-Sail.html ..
git push origin main main:gh-pages                        # the live site is gh-pages: push both
```
Without the icons in `dist/web`, the single-file version builds with no icon and doesn't complain. `test/make.js` tries a bad key on purpose, so one 401 in its output is expected.

## Rules that must hold
- **No whiskey or scotch**, ever, in the data or from Claude. `NO_WHISKEY` in `app.js` also refuses to save one.
- A drink's id comes from its name, and favorites, ratings and notes are saved by id. Renaming a drink loses them for everyone.
- Everything works offline. Only the web build can call Claude (`SIPSAIL_AI`); the single file matches by keywords.
- Everything Claude returns goes back through `parseRecipe` before it's shown or saved.
- Saved keys start with `sipsail.`. The API key stays on the phone and out of backup codes.
- It's unofficial: no claim that a cruise line serves or approves anything.
- Sip Log takes its drink names from this catalog. After changing recipes, rebuild Sip Log if the names should match.
