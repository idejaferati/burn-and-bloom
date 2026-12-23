# Burn & Bloom

**Write it. Burn it. Bloom.**

The prelaunch website for Burn & Bloom, a release journal and ritual kit. You answer a question in the journal, burn the page if it holds something you're done carrying, then scatter the ashes over soil with flower seeds.

**Live site:** https://burned-to-bloom.netlify.app  
**Instagram:** [@burned_to_bloom](https://www.instagram.com/burned_to_bloom/)  
**TikTok:** [@burned_to_bloom](https://www.tiktok.com/@burned_to_bloom)

## What's on the site

- **A page that burns.** Visitors write on a journal page and burn it on screen. The ashes fall into a vase and a flower grows. What they write is never saved or sent.
- **The ritual**, in five illustrated steps.
- **What's inside the kit:** release journal, matches, flower seeds, vase, burn vessel and coloring pencils.
- **Journal questions** from each of the ten chapters.
- **The waitlist**, through Instagram DMs.
- **A footer garden** where every click plants a flower.

Animations are switched off for visitors whose device asks for reduced motion.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: content, styles and code |
| `favicon.svg` | The browser tab icon |
| `google-sheet-setup.txt` | How to collect waitlist emails in a Google Sheet (optional) |

It's plain HTML, CSS and JavaScript, with nothing to install or build. The fonts, Cormorant Garamond and DM Sans, load from Google Fonts.

## Run it on your computer

Download the files and open `index.html` in a browser.

## How the waitlist works

The button copies a ready-made message and opens the Burn & Bloom chat on Instagram. The visitor pastes it and presses send. The site stores nothing.

To collect emails instead, follow `google-sheet-setup.txt` and paste your link into `SHEET_URL` in `index.html`. An email form then appears and saves signups to your own Google Sheet.

## Publish changes

The site is hosted on Netlify and connected to this repository. Every change pushed to `main` goes live automatically.

## Rights

© 2026 Burn & Bloom. The name, logo, journal questions and artwork belong to Burn & Bloom. Please don't reuse them without permission.
