---
title: "The dialog"
weight: 2
lead: "One dialog serves every gallery on a page."
---

Only the viewport is required. Leave out any part you don't need; gestures and keys still work.

## Markup

```html {file="index.html"}
<dialog aria-label="Photo viewer">
  <div data-dlb-viewport></div>
  <p><span data-dlb-counter></span> / <span data-dlb-total></span></p>
  <button type="button" data-dlb-zoom aria-label="Zoom">…</button>
  <button type="button" data-dlb-close aria-label="Close">…</button>
  <button type="button" data-dlb-prev aria-label="Previous">…</button>
  <button type="button" data-dlb-next aria-label="Next">…</button>
  <template data-dlb-overlay="video">
    <button type="button" data-dlb-play aria-label="Play">…</button>
    <button type="button" data-dlb-mute aria-label="Sound off">…</button>
    <button type="button" data-dlb-fullscreen aria-label="Fullscreen">…</button>
    <span data-dlb-progress></span>
  </template>
</dialog>
```

## Parts

| Element | |
|---|---|
| `[data-dlb-viewport]` | The slides go here and gestures start here. Its padding is the room the photo leaves free for your buttons and caption |
| `[data-dlb-close]`, `[data-dlb-prev]`, `[data-dlb-next]`, `[data-dlb-zoom]` | Buttons; disabled where they can't act |
| `[data-dlb-counter]`, `[data-dlb-total]` | The counter gets the slide's number, "3", and the total gets the number of slides, "16" |
| `[data-dlb-play]`, `[data-dlb-mute]` | Video buttons. `aria-pressed` is true while playing or muted, so label them "Play" and "Sound off" |
| `[data-dlb-fullscreen]` | Opens the video in the browser's own fullscreen player with native controls, which is Apple's player on iPhone. Time, pause and sound carry over both ways. Disabled on photos |
| `[data-dlb-progress]` | Gets `--dlb-progress` from 0 to 1 while a video plays |
| `<template data-dlb-overlay>` | Copied over each slide's photo or video as `<div data-dlb-overlay>`, which covers exactly the media and moves, swipes and shrinks with it. `="video"` or `="image"` limits it to one type, and you can have one template of each |

Buttons and progress bars work in the dialog and inside an overlay alike. The library's CSS fades an overlay out while
the media zoom from or to the thumbnail, are dragged down or are zoomed in.
