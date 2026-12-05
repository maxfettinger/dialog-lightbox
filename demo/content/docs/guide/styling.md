---
title: "Styling"
weight: 4
lead: "The library reports its state as attributes and custom properties."
---

`dialog-lightbox.css` only does layout, in the cascade layer `dialog-lightbox`, so your styles win without fighting
specificity. It also stops the page from scrolling while the box is open. Everything you see comes from your CSS.

## On the dialog

| Attribute | Set when |
|---|---|
| `data-dlb-type` | `image` or `video`, for the current slide |
| `data-dlb-first`, `data-dlb-last` | At either end |
| `data-dlb-loading`, `data-dlb-error` | The large file is loading or failed |
| `data-dlb-zoomable`, `data-dlb-zoomed` | The photo can zoom, or is zoomed |
| `data-dlb-ui-hidden` | After a tap on a photo, to hide your buttons |
| `data-dlb-paused`, `data-dlb-muted`, `data-dlb-noaudio` | The video's state |
| `data-dlb-animating` | During the opening and closing zoom and the drag down |
| `data-dlb-moving` | While anything moves: opening, closing, a swipe, a zoom or a drag |

The current slide has `data-dlb-current`, so overlay copies in the neighbouring slides can look different, and the
other slides are `inert`.

## Custom properties

| Custom property | |
|---|---|
| `--dlb-opacity` | From 0 to 1 while the box opens, and back while it closes or is dragged down, for the backdrop |
| `--dlb-progress` | On progress bars, from 0 to 1 |
| `--dlb-media-x`, `-y`, `-width`, `-height` | The rectangle where the current photo or video rests, in pixels from the viewport's corner |

The media rectangle is written as soon as its place is known, so during an animation it already holds the end values.
Wait for `data-dlb-moving` to go away if you need the media to be there.

## Example

```css {file="style.css"}
dialog[data-dlb] {
  background: transparent;
  color: white;
}

dialog[data-dlb]::backdrop {
  background: rgb(0 0 0 / var(--dlb-opacity));
}

/* Room for the buttons above and the caption below the photo */
[data-dlb-viewport] {
  padding: 3.5rem 0 5.5rem;
}

/* The buttons fade out after a tap on a photo, and while it zooms open or closed or is dragged down */
dialog[data-dlb] > :not([data-dlb-viewport]) {
  transition: opacity 0.15s;
}

dialog:is([data-dlb-ui-hidden], [data-dlb-animating]) > :not([data-dlb-viewport]) {
  opacity: 0;
  pointer-events: none;
}

[data-dlb-progress] {
  height: 3px;
  background:
    linear-gradient(white, white) left / calc(var(--dlb-progress, 0) * 100%) 100% no-repeat,
    rgb(255 255 255 / 0.3);
}

/* On touch screens people drag down to close. Hide the button only visually, so screen readers still reach it. */
@media (pointer: coarse) {
  [data-dlb-close] {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
  }
}
```

The [shared dialog](../../../examples/) of the examples has a complete stylesheet, and the
[buttons example](../../../examples/buttons/) one with icons.
