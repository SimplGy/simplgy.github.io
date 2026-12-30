---
shortName: highlight-todays-date
title: Highlight Todays Date
summary: "Obisdian Plugin: Identify and highlight the current date"
colorName: purple
mainImg: highlight-todays-date/dark-reading.png
technologies:
  - title: TypeScript
  - title: Obsidian Plugin API
  - title: CodeMirror 6
  - title: esbuild
links:
- title: Obsidian Plugin Directory
  url: https://community.obsidian.md/plugins/highlight-todays-date
- title: GitHub Repo
  url: https://github.com/simplgy/obsidian-highlight-todays-date
isObsidianPlugin: true
---

An Obsidian plugin that highlights every occurrence of today's date in your notes, so the current day stands out in daily notes, task lists, logs, and meeting notes.

Simple by design: all it does is highlight today's date, and nothing else.

## Features

1. Highlights today's date in Live Preview, Source mode, and Reading mode
2. Configurable date format, any moment.js format string (the default is `YYYY-MM-DD`)
3. The date is computed at render time, so the highlight moves to the new day on its own
4. Works on desktop and mobile

## Challenges

Obsidian has two separate rendering paths, and each one needs its own way to find and mark the date: a CodeMirror 6 view plugin for the editor (Live Preview and Source mode), and a markdown post-processor for Reading mode.

## How Can I Get it?

Ssearch for **Highlight Todays Date** in Obsidian's Settings → Community plugins.
