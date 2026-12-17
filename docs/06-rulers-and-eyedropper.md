---
title: Rulers and eyedropper
nav_order: 7
description: "Pixel rulers and a color eyedropper for the Unreal Engine viewport: read pixel position, float, 8-bit and hex colors, before or after tonemapping."
---

# Rulers and eyedropper

## Rulers

**Rulers** (Alt+Shift+U) adds rulers along the top and left of the image, in render pixels.

- The origin (0, 0) is the top-left corner of the image.
- The ticks follow zoom and pan.
- A marker follows the cursor.
- Rulers are off by default. Your choice is saved.

If the camera's aspect ratio differs from W x H, the rulers span the full render frame, and Unreal adds side bars around the camera image inside that frame.

![Rulers on, zoomed image, cursor marker visible](images/rulers.png)

## Eyedropper

The **Eyedropper** (Alt+Shift+E) reads the pixel under the cursor, about 10 times per second. It is off by default, because each reading makes the editor wait for the GPU.

While it is on, the color info appears under the image, starting with a square of the color:

```
X   960  Y   540 | R  0.502  G  0.545  B  0.620 | 128 139 158 | #808B9E   After tonemapping
```

| Field | Content |
|---|---|
| Position | Render pixel, with 0, 0 at the top-left |
| Float | Color as decimal numbers |
| 8-bit | Color from 0 to 255 |
| Hex | The same color as a hex code |
| Button | Reads colors [before or after tonemapping](#before-or-after-tonemapping) |

<video src="images/eyedropper.mp4" autoplay loop muted playsinline preload="metadata" aria-label="Eyedropper reading colors on hover, keeping one on click, then switching to before tonemapping and back" style="max-width:100%"><a href="images/eyedropper.mp4">Eyedropper reading colors on hover, keeping one on click, then switching to before tonemapping and back</a></video>

### Keep a value

Click the image while the eyedropper is on. CineViewPlus keeps that pixel's value on screen and turns the eyedropper off. The click does not select anything. Clicking outside the image behaves normally.

To hide the color info again, turn the eyedropper on and off. To keep it on screen all the time, turn on **Always Show Color Info** in [Settings](07-settings.md).

### Copy a value

Click a field to copy it, for example `0.502, 0.545, 0.620` or `#808B9E`.

### Before or after tonemapping

Click the button at the end of the color info to switch. Each viewport remembers its choice.

- **After tonemapping** (default): the color you see on screen, including any buffer or channel view. Float goes from 0 to 1.
- **Before tonemapping**: the scene's linear light, with the camera exposure applied. Float can go above 1. The square, 8-bit and hex show the same color converted to sRGB, limited to 1.

Values before tonemapping do not include bloom or color grading, which Unreal adds later. Because the exposure is applied, they match a linear EXR only if it was rendered with the same exposure.

Unlit and some debug views have no tonemapping step. **Before tonemapping** then shows dashes.

**Before tonemapping** keeps one extra copy of the image in GPU memory, about 16 MB at 1080p and 66 MB at 4K.

Alpha is not shown, because the viewport's alpha channel is not meaningful.

The readout keeps its last value when the cursor leaves the image, or while you drag or zoom.
