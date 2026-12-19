---
title: "Guide: fixed viewport resolution"
nav_order: 14
description: "How to set the Unreal Engine editor viewport to an exact resolution such as 1920x1080 or 4K, independent of the window size, and how it differs from r.ScreenPercentage."
---

# Set a fixed viewport resolution in Unreal Engine

In a standard Unreal Engine viewport, the render size follows the size of the panel. Resize the panel, dock a window or change monitor, and the same shot renders with a different number of pixels.

## Why Screen Percentage is not enough

`r.ScreenPercentage` and the viewport's Screen Percentage slider scale the render relative to the panel. At 100%, a panel of 1440 x 810 renders 1440 x 810. To reach 1920 x 1080, you would have to work out the right percentage, then again each time the panel changes size.

## Set an exact resolution with CineViewPlus

[CineViewPlus](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e) renders the Cinematic Viewport at exactly the width and height you type, in Unreal Engine 5.6, 5.7, 5.8 and 5.9.

1. [Install and enable CineViewPlus](../docs/01-installation.md).
2. In the level viewport, open the **Perspective** dropdown and choose **Cinematic Viewport**.
3. Type the size in the **W** and **H** fields and press Enter.

![CineViewPlus controls bar with the W and H resolution fields in an Unreal Engine viewport](../docs/images/controls-bar-annotated.png)

The readout shows the render size, then the size on your screen, for example `1920x1080 → 1440x810`.

| Format | W x H |
|---|---|
| Full HD | 1920 x 1080 |
| 2K scope | 2048 x 858 |
| UHD 4K | 3840 x 2160 |
| Vertical | 1080 x 1920 |

Values up to 16384 can be typed. Each Cinematic Viewport keeps its own resolution.

## View a 4K render on a smaller monitor

The render can be larger than the panel. Use [2D Pan/Zoom](2d-pan-zoom-unreal-engine.md) to see the whole image with **Home**, or its real pixels at 100% with **Alt+Shift+T**.

## Keep it fast

A higher resolution costs more GPU time. [Downrez](../docs/04-resolution-and-quality.md#downrez) renders the scene at a half, a third or a quarter of the fixed resolution and upscales it into the same image size.

## Common questions

### Does it change the Movie Render Queue output size?

No. Movie Render Queue uses its own output settings.

### Does it work in Play In Editor?

No. CineViewPlus stands down while Play In Editor runs in the viewport, then reactivates.

**[Get CineViewPlus on Fab](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e)** or read the full [resolution and quality reference](../docs/04-resolution-and-quality.md).
