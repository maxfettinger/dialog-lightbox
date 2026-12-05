---
title: dialog-lightbox
lead: dialog-lightbox is a lightweight lightbox on the native `<dialog>`, about 9.6 kB gzipped with no dependencies. It shows the photos and videos you link to, with swipe and zoom, and the markup and CSS stay yours.
install: npm install dialog-lightbox
actions:
  - { label: Get started, url: docs/getting-started/ }
  - { label: Examples, url: examples/ }
---

## Try it

Click or tap a photo. Swipe or use the arrow keys, zoom with a click or double tap, close with a drag down, Escape or
the back button.

{{< example name="try" code="false" >}}

{{< example name="dialog" frame="false" >}}

## What it does

- Opens with a zoom out of the thumbnail, also when CSS crops it, and closes back into it.
- Swipe or drag between slides, drag down to close, click or double-tap to zoom, drag to pan.
- Plays short videos muted and inline, with your own play, sound and fullscreen buttons.
- The back button closes it, and a `#dlb=<id>` link opens a slide.
- It's a modal dialog: focus stays inside, Escape closes it, and the page behind is inert.
- It has no look of its own. You write the buttons and the CSS, and the library reports its state as attributes.

It comes with TypeScript types, runs in Baseline 2024 browsers and is MIT licensed.

The [examples](examples/) show one feature each, running live next to their code. The [docs](docs/) list every
attribute, option and state.
