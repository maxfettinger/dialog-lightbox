---
title: "Buttons"
weight: 7
lead: "The library never draws a button, so they can be icons, text or nothing at all."
---

## Icons

Each button holds a [Feather](https://feathericons.com) icon as inline SVG, and its `aria-label` names it for screen
readers. A toggle holds two icons, and the CSS shows the one that matches its `aria-pressed`: pause while the video
plays, the crossed-out speaker while it's muted, zoom out while the photo is zoomed. The buttons fade out as soon as you
drag a photo down.

{{< example name="icons" title="Icon buttons" >}}

## No buttons

A dialog with only the viewport still does everything by gesture and key: swipe or use the arrow keys, drag down, tap
beside the photo or press Escape to close, and tap a video to pause it. On a real page, keep a close button for screen
reader users, hidden visually if you like, as the [styling guide](../../docs/guide/styling/#example) shows.

{{< example name="bare" title="No buttons" >}}
