---
shortName: quick-open-file
title: Quick Open File
summary: A Local-First PWA for Simply Opening a Text File From Dropbox
colorName: blue
mainImg: quick-open-file/demo.gif
technologies:
  - title: TypeScript
  - title: PWA (iOS Home Screen install)
  - title: Dropbox API
  - title: OAuth + PKCE
links:
- title: Quick Open File - Live App
  url: https://www.simple.gy/quick-open-file/
- title: GitHub Repo
  url: https://github.com/SimplGy/quick-open-file
useIphoneFrame: true
---

This app only does one thing: it opens the text file you're looking for.

It's a personal, local-first PWA, made to be installed to the iOS Home Screen, and the files come from Dropbox. No backend of its own, no accounts, no database.

It's a good pair for someone who uses Obsidian or other text-based note taking systems.

## Features

1. Open a text file from your Dropbox account quickly
2. Remembers recent searches and text files for easy re-opening (remembered locally, on your device only)


## Challenges

Because it's a PWA, the interesting part is keeping the login and the user's data alive on the iOS device.

The Dropbox API (especially auth) also had some surprising behaviors.

## How Can I Get it?

It's running at [simple.gy/quick-open-file](https://www.simple.gy/quick-open-file/). Navigate there with your iOS device, then follow your device instructions to add it to your home screen (Do this before logging in to Dropbox for longer login persistence).
