---
title: Quick start
nav_order: 3
description: "Get started with CineViewPlus: open a Cinematic Viewport in Unreal Engine, set a fixed render resolution, then zoom and pan the image in 2D."
---

# Quick start

## 1. Open a Cinematic Viewport

In the level viewport, open the **Perspective** dropdown. Under **Viewport Type**, choose **Cinematic Viewport**.

![Viewport Type section of the Perspective menu](images/viewport-type-menu.png)

CineViewPlus activates by itself within a moment and adds a controls bar under the viewport toolbar.

![Cinematic Viewport just after activation, controls bar visible, image at Fit](images/activated.png)

## 2. Set your resolution

Type your render size in the **W** and **H** fields of the controls bar and press Enter. The default is 1920 x 1080. The image now renders at that size, whatever the size of the panel.

## 3. Navigate the image

| Action | Input |
|---|---|
| Zoom toward the cursor | Scroll wheel |
| Pan | Middle mouse drag, or Alt + left mouse drag |
| Fit and recenter | Home or Alt+Shift+F |
| Zoom to 100% | Alt+Shift+T |

<video src="images/zoom-pan.mp4" autoplay loop muted playsinline preload="metadata" aria-label="Wheel zoom on a detail, middle-mouse pan, then Fit" style="max-width:100%"><a href="images/zoom-pan.mp4">Wheel zoom on a detail, middle-mouse pan, then Fit</a></video>

The camera never moves. You are only moving your view of the finished image.

## 4. Turn it off

Click the **CineVP** icon in that viewport's main toolbar. That viewport returns to standard Unreal behavior, with no CineViewPlus overhead. Click it again to turn it back on.

Next: [the controls bar](03-controls-bar.md).
