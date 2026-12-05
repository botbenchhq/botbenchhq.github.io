# Botbench website

> **Historical project — maintenance ended 5 December 2026.** These pages preserve Botbench's product documentation, examples and recordings. Current work continues in [LangSpan](https://langspan.dev/) and [LangSpan Skills](https://github.com/Langspan/skills).

The pages at https://botbenchhq.github.io/. Plain HTML, CSS and JavaScript, served by GitHub Pages from the top folder of `main`. Nothing to install to read or change a page.

## Change a page

The pages are written by one script, so the header, the footer and the wording stay the same everywhere. Edit `tools/build.mjs`, then:

```sh
node tools/build.mjs          # writes the .html files
node tools/check-links.mjs    # every link and asset resolves
```

Commit the script and the pages it wrote together.

## Check it in a browser

```sh
npm install
npx playwright install chromium
node tools/check-browser.mjs
```

It opens every page at 358, 390, 768, 1280 and 1440 wide in both themes, saves screenshots to `shots/`, runs an accessibility scan (axe), does a keyboard pass over the menu, the tabs, the filter and the copy buttons, checks the coordination scene's playback and reduced-motion frame, and checks the rules below that a browser can see: the closing band only on the overview, Workbench, Coordination and Evidence, no text set in capitals, one name for the Evidence page, and Claude Code never offered as an alternative to Codex.

`BOTBENCH_DIR=../botbench node tools/check-links.mjs --online` also checks that every repository path the site links to exists in a checkout, and asks each outside address.

## The coordination scene

An authored illustration, "Before the second pull request", on the home and Coordination pages. Its source is `scene/coordination.tsx` and `scene/coordination.css`, built with the Stageshow kit in `third_party/stageshow/` (MIT, pinned revision in that folder's README). The bundled files under `assets/` are committed, so the pages need no build to be served:

```sh
npm ci
node tools/build-scene.mjs    # writes assets/scene-coordination.{js,css} and assets/kit/stageshow.css
node tools/build.mjs
```

Every word inside its windows is Botbench's own, copied from the code the scene's source names; the captions under it are the site's. Film it with Stageshow's own tools, against a local server of this folder:

```sh
node third_party/stageshow/scripts/film.mjs "http://127.0.0.1:8765/coordination.html" --select ".bb-stage" --width 1280 --every 1000 --count 20 --gate --out shots/scene.png
```

`scene/REHEARSAL.md` records the last rehearsal.

## Product pictures and recordings

They are made in the Botbench repository (`npm run media` there) and copied here unchanged:

```sh
BOTBENCH_DIR=../botbench node tools/copy-media.mjs   # copies into assets/media and updates PROVENANCE.md
```

## README product card

`assets/cards/` holds the animated card the Botbench README shows, an illustration in the product's own words (see `PROVENANCE.md`). It is built from `tools/cards/build.mjs` with the ChanMeng product-card kit in `tools/cards/lib/`:

```sh
npm install
BOTBENCH_DIR=../botbench DS_DIR=../design-system npm run build:cards   # checks the words and colours against those checkouts when they are there
npm run check:cards                                                     # rebuilt the same, the kit's static gate, and an <img> in Chromium, WebKit and Firefox
npm run check:cards -- --frames=shots/cards                             # also the kit's timed captures and a contact sheet per card
```

## Rules for what the pages say

- Every claim comes from the Botbench README. Change the README first.
- Each capability is Available, Early or Planned, and Planned means not built.
- Real screens and recordings are the evidence, listed in `PROVENANCE.md` with the commit they came from. An authored illustration is allowed only for shipped behaviour, uses the product's own words, is labelled as an illustration where it is shown, and sits beside real media.
- Wording follows `docs/product/voice.md` in the Botbench repository.
- Claude Code is required (it plans every run); Codex is optional. Say so wherever the agents are named.
- Each page has one purpose and one primary action, written in a comment above it in `tools/build.mjs`. No label in capitals above a heading, and a state tag only on what is Early or Planned.
- No cookies and no tracking.
