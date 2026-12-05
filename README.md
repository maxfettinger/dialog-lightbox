# dialog-lightbox

dialog-lightbox is a lightweight lightbox on the native `<dialog>`, about 9.6 kB gzipped with no dependencies. It shows the photos and videos you link to, with swipe and zoom, and the markup and CSS stay yours.

The [demo site](https://dialog-lightbox.maxfettinger.com) has the [docs](https://dialog-lightbox.maxfettinger.com/docs/) and an [example](https://dialog-lightbox.maxfettinger.com/examples/) for each feature, live next to its code. Try it on a phone.

You write the dialog, its buttons and every style. The library finds the parts by their `data-dlb-*` attributes and reports its state as attributes your CSS can use.

- Opens with a zoom out of the thumbnail, also when the thumbnail is cropped with `object-fit: cover`.
- Swipe between photos, drag down to close, click or double-tap to zoom, drag to pan.
- Plays short videos muted and inline, with your own play, sound and fullscreen buttons.
- The back button closes the box, and a `#dlb=<id>` link opens a photo directly.
- Arrow keys and Escape, and Space and M on videos.

## Install

```sh
npm install dialog-lightbox
```

`bun add` and `pnpm add` work the same way. A plain HTML page can load both files from jsDelivr instead:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/dialog-lightbox@0.3/dist/dialog-lightbox.css" />
<script type="module">
  import { lightbox } from "https://cdn.jsdelivr.net/npm/dialog-lightbox@0.3/dist/dialog-lightbox.js";

  lightbox({ gallery: document.querySelector(".gallery"), dialog: document.querySelector("dialog") });
</script>
```

`@0.3` gets the newest 0.3.x release.

## Usage

Each thumbnail links to its large file, so the page works without JavaScript too. One dialog serves every gallery on the page, and only its viewport is required:

```html
<div class="gallery">
  <a href="ferry-1600.webp"><img src="ferry-480.webp" alt="The ferry at Kiel" /></a>
  <a href="ride.mp4" data-dlb-type="video"><img src="ride-poster.webp" alt="Riding to the ferry" /></a>
</div>

<dialog aria-label="Photo viewer">
  <div data-dlb-viewport></div>
  <button type="button" data-dlb-close>Close</button>
</dialog>
```

```js
import { lightbox } from "dialog-lightbox";
import "dialog-lightbox/dialog-lightbox.css";

lightbox({ gallery: document.querySelector(".gallery"), dialog: document.querySelector("dialog") });
```

The [guide](https://dialog-lightbox.maxfettinger.com/docs/guide/) covers the other buttons, the options and methods, and the state attributes for your CSS.

## Compared with other lightboxes

Sizes are the files in each npm package compressed with gzip, measured on 15 October 2026 (ours on 18 October, for 0.3.0). Their CSS includes a theme; ours only does layout.

| | Script + CSS | Native `<dialog>` | Video | Back button | License |
|---|---|---|---|---|---|
| dialog-lightbox | 9.6 + 0.4 kB | yes | video files | yes | MIT |
| [PhotoSwipe 5](https://photoswipe.com) | 20.9 + 2.4 kB | no | plugin | no | MIT |
| [GLightbox](https://github.com/biati-digital/glightbox) | 15.3 + 2.6 kB | no | YouTube, Vimeo, files | no | MIT |
| [lightGallery](https://www.lightgalleryjs.com) | 18.9 + 2.8 kB, plugins extra | no | plugin | plugin | GPLv3 or paid |
| [Fancybox 6](https://fancyapps.com/fancybox/) | 36.8 + 6.4 kB | yes | YouTube, Vimeo, files | plugin | paid |
| [basicLightbox](https://github.com/electerious/basicLightbox) | 1.3 + 0.4 kB | no | any HTML | no | MIT |

All of them have no dependencies and TypeScript types, except basicLightbox (no types). dialog-lightbox has no pinch zoom, YouTube or Vimeo, thumbnail strip, fullscreen for photos or plugins. If you need one of those, use one of the libraries above.

## Browser support

Safari 17.4, Chrome and Edge 122, Firefox 132, and later versions (Baseline 2024).

## Development

You need [Bun](https://bun.sh).

```sh
bun install
bun run check          # Biome and TypeScript
bun run test           # unit tests for the core
bun run test:browser   # Playwright in Chromium, WebKit and Firefox
bun run size           # build, then check the size budget
bun run dev            # the test fixture and the last demo build on port 3000, also reachable from phones on your network
```

The demo site and docs in `demo/` use [Hugo](https://gohugo.io) with the [Vitrine](https://vitrine.maxfettinger.com/) theme as a Hugo module, so they also need Hugo and Go. `bun run dev:demo` serves them on port 1314 and rebuilds the library on change, and `bun run build:demo` builds them into `site/`.

## Credits

Inspired by [PhotoSwipe](https://photoswipe.com) by Dmytro Semenov. No PhotoSwipe code is used.

## License

[MIT](LICENSE)
