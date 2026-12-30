# Rules

## SCSS: never nest

**Applies to:** SCSS files (`*.scss`) only.

NEVER nest selectors in SCSS. Every selector gets its own flat, top-level rule block — no selector block may appear inside another selector block, and do not use the `&` parent-reference syntax (it requires nesting).

Do **not** do this:

```scss
body {
  margin: 0;

  main {
    display: grid;
  }
}
```

Do this instead:

```scss
body {
  margin: 0;
}

main {
  display: grid;
}
```

If you need the specificity of a descendant selector, write the full selector flat at the top level (for example, `.sidebar .nav-item { ... }`).

## CSS: use the minimum selector needed

**Applies to:** stylesheets (`*.scss`, `*.css`) only.

NEVER add redundant scoping. Use the shortest selector that unambiguously targets the element you intend to style. Do not prepend obvious ancestors like `body`, `html`, or wrapper elements, and do not add qualifiers that aren't needed.

Do **not** do this:

```scss
body main {
  display: grid;
}

body h1 {
  color: $accent;
}
```

Do this instead:

```scss
main {
  display: grid;
}

h1 {
  color: $accent;
}
```

## CSS: never use IDs for styling

**Applies to:** stylesheets (`*.scss`, `*.css`) only.

NEVER target elements by ID in CSS. Use the native element selector if that is specific enough, otherwise add a CSS class name in the HTML and style that class. IDs are for JS hooks (`document.querySelector('#...')`), not for styling.

Do **not** do this:

```scss
#status {
  margin: 0;
}
```

Do this instead:

```scss
.status {
  margin: 0;
}
```

## CSS: style the element, not its outer position

**Applies to:** stylesheets (`*.scss`, `*.css`, `*.sass`) only.

A component's class styles the element itself and its own contents only. NEVER set its outer position from that block: no `position`, no `top`/`right`/`bottom`/`left`, no `z-index`, no outer `margin`. Where an element sits on the page is the parent's business, not the component's.

Position from the outside with a **position atom** instead. The atoms live under `atoms` in `css/main.sass`: `.pos-tr`, `.pos-tl`, `.pos-br`, `.pos-bl` (absolutely positioned 8px off the named corner of the nearest positioned ancestor). Add a new atom there if you need a different placement, rather than putting position back into the component.

Do **not** do this:

```sass
.obsidian-lockup
  position: absolute
  right: 8px
  bottom: 8px
```

Do this instead:

```html
<i class="obsidian-lockup s pos-br"><img src="/gfx/obsidian-logo.svg" alt="Obsidian plugin"></i>
```

## README: keep it high-level

**Applies to:** `README.md` only.

Never update the README file without the user explicitly asking you to. 

## Mode switches: act mode is permission, not instruction

**Applies to:** every task, all files.

Switching from Plan mode to Act mode is NOT a go-ahead. Do NOT treat "the user approved switching to act mode" as approval to start executing a plan or to continue the previous conversation's plan. Act mode only means edits and commands are *allowed* — it does not mean any should begin.

After a Plan -> Act switch, stop and wait. Do not run commands, edit files, commit, push, or otherwise start doing anything until the user sends an explicit instruction telling you what to do (for example: "go ahead", "do it", "make that change"). If it is unclear what they want next, ask a short question instead of acting.

## Animated GIFs: use the `images-to-gif` skill

**Applies to:** any task that produces an animated GIF (`*.gif`) from static images.

When you need an animated GIF, use the global Cline skill `images-to-gif` (`~/.cline/skills/images-to-gif/SKILL.md`) instead of improvising ffmpeg flags. It carries the palette-optimized two-pass recipe, the concat-list gotchas (repeat the last file, all inputs the same size, `-loop 0`) and a tested helper script:

```bash
~/.cline/skills/images-to-gif/scripts/images-to-gif.sh <out.gif> <seconds-per-image> <image> [image...]

# e.g. 1.6s per screenshot
~/.cline/skills/images-to-gif/scripts/images-to-gif.sh demo.gif 1.6 recent.png search.png file-view.png
```

The script reports the result's size, dimensions, frame count and duration — check those, and confirm the GIF actually animates on the page (two screenshots a few seconds apart, then `cmp` them).

Where things go in this repo: hero images live in `projects/mainImg/` (a `.gif` is fine as the `mainImg` front matter value) and body images in `projects/img/<shortName>/`. Adding the `iphoneFrame` class puts an image in the fake phone bezel.

## Visual work: screenshot and look, every time

**Applies to:** any change that affects layout, styling, color, or visible DOM (`*.scss`, `*.css`, `index.html`, element structure/copy in `main.ts`).

ALWAYS verify visual changes by rendering the page, taking a screenshot with headless Chrome, and viewing the resulting PNG yourself — then iterate (edit -> screenshot -> look -> adjust) until it matches what the user asked for. Do not claim a visual change looks right without having looked at it.

Use headless Chrome against the dev server via the `shot` script (`scripts/shot.mjs`, which drives the installed Chrome over the DevTools protocol and sets a real 390x844 @2x phone viewport):

```bash
npm run shot                                    # -> /tmp/qof-shot.png at 390x844 @2x
npm run shot -- <url> <out.png> [width] [height]
```

Then view the PNG (read the image file). Do NOT use Chrome's `--headless --screenshot --window-size=390,844` one-liner for phone widths: Chrome clamps the window to a 500 CSS px minimum on macOS, so the layout is 500 wide and the PNG is silently cropped. If the user's dev server is not running on 5173, start one with `npx vite --port 5174 --bypass-lock` and pass that URL to the script.

## Publishing a project: the steps

**Applies to:** adding a new entry to the `projects/` portfolio (`projects/_posts/`).

1. Pick a `shortName` (kebab-case). It names the card art (`projects/card/<shortName>.jpg` + `<shortName>@2x.jpg`) and is referenced from front matter.
2. Create `projects/_posts/YYYY-MM-DD-<shortName>.md` using today's date. That folder puts it in the `projects` category, `_config.yml` gives it `layout: project`, and the filename slug becomes the URL: `/projects/<filename-slug>/` (every existing post keeps these the same as `shortName`; note the URL always follows the filename, not the `title`). New posts sort to the top of `/projects/` automatically.
3. Front matter — the layout needs `title`, `summary`, `mainImg`; the card list needs `shortName`; `colorName` picks the card accent:

   ```yaml
   ---
   shortName: quick-open-file
   title: Quick Open File
   summary: Open a Dropbox Text File (PWA)   # one short line: card subtitle + hero h2
   colorName: blue                           # green, blue, yellow, orange, red, purple, black
   mainImg: quick-open-file/demo.gif         # relative to projects/mainImg/
   technologies:
     - title: TypeScript
   links:
   - title: Live App
     url: https://www.simple.gy/quick-open-file/
   useIphoneFrame: true                      # optional: wrap mainImg in the fake phone bezel
   ---
   ```

   Other optional keys: `animation` (gif in `projects/animation/`, fades in over `mainImg`), `mainImgBgColor`, `invertedTitle`, `appStore`, `files` (gist links), `isPrivate`.
4. Art: hero image in `projects/mainImg/` (a subfolder like `projects/mainImg/<shortName>/` is fine, and a `.gif` is fine for `mainImg`), card art in `projects/card/` at **400x170** and **800x340** (`@2x`), body screenshots in `projects/img/<shortName>/`. A missing file renders as a broken hero or a blank card, so check.
5. Verify on the dev server (`bundle exec jekyll serve -w`, port 4000): the post should return 200, and screenshot both the post and `/projects` with `node scripts/shot.mjs <url> <out.png> 390 844` then look at them (hero, card, list position).
6. Spellcheck.

## Writing a project post: keep it brief

**Applies to:** the body of `projects/_posts/*.md`.

- The title and `summary` already sit in the hero — do not restate them as a heading. Open with 1-3 short first-person paragraphs.
- Aim for ~40 lines total including front matter (existing posts run 27-85). Two or three `##` sections is plenty.
- The shape that works: a couple of intro paragraphs, `## Features` (2-4 numbered points), `## Challenges` (one or two sentences naming the interesting problem), `## How Can I Get it?` (one paragraph with the live link).
- NEVER paste the README in. Deep technical material (auth state machines, storage design, test layout, icon generation) belongs in the project's own repo, not the site post — name the challenge in a sentence or two and link out.
- Keep `summary` to one short line; it is the card subtitle and the hero `h2`, and long ones wrap to three lines.
- Put links in the `links:` front matter (rendered in the aside) and/or inline in the closing paragraph. Body images use `/projects/img/<shortName>/...`; adding the `iphoneFrame` class frames one in the phone bezel.

