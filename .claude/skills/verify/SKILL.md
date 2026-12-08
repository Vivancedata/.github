---
name: verify
description: Re-renders the VivanceData brand assets from profile/assets/source with Playwright and checks the nine PNGs come out as committed.
---

# Verify the brand assets render

This repo is Markdown plus one script: `profile/assets/source/render.mjs` screenshots the HTML
sources into the PNGs in `profile/assets/`. There is no `package.json` here, so there is no
install step in this repo. The script takes Playwright from the directory it is run in.

1. Needs a checkout that already has Playwright and its Chromium installed. The site repo
   (`Vivancedata/vivancedata`, after `npm ci`) is one. Do not add a `package.json` here for it.
2. From that checkout, with this repo beside it:

   ```bash
   node ../.github/profile/assets/source/render.mjs
   ```

3. Expect nine file names printed, `avatar.png` first and `linkedin-cover.png` last, and exit 0.
   It throws `font did not load: <family>` if a font in `source/fonts/` is missing: that is a
   real failure, not something to retry.
4. In this repo run `git status --short profile/assets`.
   - Sources untouched: no output. The render is byte-for-byte what is committed.
   - Sources changed: only the PNGs your change should affect are listed. Open each one and look
     at it before committing; commit the PNGs with the source change.

Nothing to stop. For a Markdown-only change there is nothing to run: read the rendered file on
the branch instead.
