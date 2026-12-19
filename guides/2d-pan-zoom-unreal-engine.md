---
title: "Guide: 2D Pan/Zoom in the viewport"
nav_order: 13
description: "How to zoom and pan in the Unreal Engine viewport without moving the camera or changing its focal length, like 2D Pan/Zoom in Maya."
---

# 2D Pan/Zoom in the Unreal Engine viewport

You are looking through a shot camera and want to inspect or adjust a small detail. Moving the camera breaks the framing, and changing the focal length changes the shot. You need a magnifying glass on the image, like 2D Pan/Zoom in Maya.

[CineViewPlus](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e) adds this to the Cinematic Viewport in Unreal Engine 5.6, 5.7, 5.8 and 5.9.

<video src="../docs/images/zoom-pan.mp4" autoplay loop muted playsinline preload="metadata" aria-label="2D zoom on a detail in the Unreal Engine viewport, pan, then fit, with the camera unchanged" style="max-width:100%"><a href="../docs/images/zoom-pan.mp4">2D zoom on a detail in the Unreal Engine viewport, pan, then fit, with the camera unchanged</a></video>

## Zoom without moving the camera

1. [Install and enable CineViewPlus](../docs/01-installation.md).
2. In the level viewport, open the **Perspective** dropdown and choose **Cinematic Viewport**.
3. Look through your camera.
4. Scroll to zoom toward the cursor. Drag with the middle mouse button to pan.
5. Press **Home** to fit the whole image again.

The camera position, rotation and focal length never change. No keys are added in Sequencer.

## Zoom in a locked camera view

When the viewport is locked to a camera, Unreal's own navigation moves the camera itself. CineViewPlus zooms the same way whether the view is free, piloting a camera or locked to Sequencer's camera cuts, and the zoom stays in place when the shot cuts to another camera.

## Image zoom, not camera zoom

CineViewPlus scales the finished image after rendering, like the viewer of a compositing application. Because the camera is never touched:

- the perspective stays exactly that of the shot, with no distortion at any zoom level
- safe frames, grids and letterbox masks stay aligned with the image
- 100% shows one render pixel per physical screen pixel
- zooming and panning cost no GPU time

## Move objects while zoomed in

Clicking objects, box selection and gizmos work normally at any zoom and pan. You can place an object precisely against the frame of a locked camera, directly in the zoomed view.

## Get more detail when zoomed in

CineViewPlus magnifies the rendered image. It does not render a narrower view. This keeps the perspective identical and shows the real pixels of the frame, so you can judge aliasing, noise and edges.

To see more detail at the same zoom, raise the render size in the **W** and **H** fields, for example to 3840 x 2160. See [how to set a fixed viewport resolution](fixed-viewport-resolution-unreal-engine.md).

## Common questions

### Does 2D Pan/Zoom affect my renders?

No. It only changes your view in the editor. Movie Render Queue is independent of CineViewPlus.

### Can I go back to exactly 100%?

Yes, with **Alt+Shift+T**. One render pixel then covers one physical screen pixel, including on high-DPI displays.

### Which viewports and Unreal Engine versions does it work in?

The Cinematic Viewport, in Unreal Engine 5.6, 5.7, 5.8 and 5.9, on Windows and macOS. Default viewports are never affected.

### Does it work without a mouse wheel or middle button?

Yes. The [Pan and Zoom tools](../docs/05-zoom-and-pan.md#pan-and-zoom-tools) use a left drag, which suits trackpads.

**[Get CineViewPlus on Fab](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e)** or read the full [zoom and pan reference](../docs/05-zoom-and-pan.md).
