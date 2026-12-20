# Raindrop Sweep

[![Install Userscript](https://img.shields.io/badge/Install-Userscript-brightgreen)](https://raw.githubusercontent.com/oooooooo/raindrop-sweep/main/raindrop-sweep.user.js)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](./LICENSE)

Open 16 Raindrop bookmarks in new tabs and delete them — one click.

> Unofficial userscript. Not affiliated with Raindrop.io.

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) (Chrome) or
   [Violentmonkey](https://violentmonkey.github.io/) in your browser
2. Open the extension dashboard and create a new script
3. Paste the contents of
   [`raindrop-sweep.user.js`](./raindrop-sweep.user.js) and save

## Usage

1. Navigate to `https://app.raindrop.io/` and open any bookmark list page
2. Wait for the **"Open & Sweep (N)"** button to appear in the
   bottom-right corner with a bookmark count
3. Click the button
4. The first 16 bookmarks open in new tabs, then are deleted from Raindrop

> **Allow popups for `app.raindrop.io`.**  
> Click the icon in the address bar and permit popups for this site.

## Notes

- Up to **16 bookmarks** are processed per click (configurable via the
  `OPEN_LIMIT` constant).
- May break if Raindrop.io changes its DOM structure.

## License

[ISC License](./LICENSE)
