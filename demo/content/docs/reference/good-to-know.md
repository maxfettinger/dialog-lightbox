---
title: "Good to know"
weight: 2
lead: "CSS resets, the two images of a slide, the tap highlight on iOS and browser support."
---

- A CSS reset doesn't need undoing. Slide images, videos and their wrapper get `max-width: none` inline, so rules like
  `img { max-inline-size: 100% }` don't stop the zoom.
- The current slide holds two images, the thumbnail as a placeholder and, once it has loaded, the large one on top.
  `[data-dlb-current] img:last-of-type` is the large one.
- iOS draws a grey box where a tap lands, on the thumbnails and in the box. `html { -webkit-tap-highlight-color:
  transparent; }` in your CSS turns it off, as on this site.
- Overlay copies are `div[data-dlb-overlay]`; the template has the attribute too.
- Browsers: Safari 17.4, Chrome and Edge 122, Firefox 132 and later (Baseline 2024).

The [examples](../../../examples/) show these parts at work. The
[README](https://github.com/maxfettinger/dialog-lightbox#compared-with-other-lightboxes) compares dialog-lightbox with
other lightboxes.
