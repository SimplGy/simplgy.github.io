---
shortName: open-file-by-magic-date
title: Open File by Magic Date
summary: "Obsidian Plugin: Open a file by its date pattern"
colorName: purple
mainImg: open-file-by-magic-date/magic-date-screenshot.png
technologies:
  - title: TypeScript
  - title: Obsidian Plugin API
  - title: moment.js
  - title: Rollup
links:
- title: Obsidian Plugin Directory
  url: https://community.obsidian.md/plugins/obsidian-open-file-by-magic-date
- title: GitHub Repo
  url: https://github.com/simplgy/obsidian-open-file-by-magic-date
isObsidianPlugin: true
---

An Obsidian plugin that opens a file matching a date pattern, so a daily, weekly, or monthly note is always one keystroke away.

You give it a hotkey and a filename pattern with moment.js date stamps in it. The plugin resolves the pattern against today's date and opens the file, creating it if it isn't there yet.

## Features

1. Open a file by any date pattern, e.g. `Daily Notes/{YYYY-MM-DD}.md`
2. One hotkey per file, so daily, weekly, and monthly notes each get their own
3. Anchor on a day of the week, e.g. "most recent Monday" with `weekly notes/{mon: YYYY-MM-DD} week.md`
4. Works on desktop and mobile

## Challenges

An important use case is supporting the `{mon:...}` form, which has to be resolved against different dates (the most recent Monday) before the rest of the pattern is filled in.

## How Can I Get it?

Search for **Open File by Magic Date** in Obsidian's Settings → Community plugins.
