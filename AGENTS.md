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

