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
X   960  Y   540 |  0.216   0.259   0.344 | 127 138 157 | #7F8A9D   After tonemapping
```

| Field | Content |
|---|---|
| Position | Render pixel, with 0, 0 at the top-left |
| Float | Color as decimal numbers, in red, green and blue |
| 8-bit | Color from 0 to 255, in red, green and blue |
| Hex | The same color as a hex code |
| Button | Reads colors [before or after tonemapping](#before-or-after-tonemapping) |

<video src="images/eyedropper.mp4" autoplay loop muted playsinline preload="metadata" aria-label="Eyedropper reading colors on hover, keeping one on click, then switching to before tonemapping and back" style="max-width:100%"><a href="images/eyedropper.mp4">Eyedropper reading colors on hover, keeping one on click, then switching to before tonemapping and back</a></video>

### Keep a value

Click the image while the eyedropper is on. CineViewPlus keeps that pixel's value on screen and turns the eyedropper off. The click does not select anything. Clicking outside the image behaves normally.

To hide the color info again, turn the eyedropper on and off. To keep it on screen all the time, turn on **Always Show Color Info** in [Settings](07-settings.md).

### Copy a value

Click a field to copy it, for example `0.216, 0.259, 0.344` or `#7F8A9D`.

### Before or after tonemapping

Click the button at the end of the color info to switch. Each viewport remembers its choice.

- **After tonemapping** (default): the final color, as shown on screen, including any channel view.
- **Before tonemapping**: the scene's light, before Unreal's tone curve, bloom and color grading. Float can go above 1. The square, 8-bit and hex show the same color converted to sRGB, limited to 1.

Buffer, Lumen and Nanite views have no tonemapping, so both choices give the same value there. Unlit and some debug views have no tonemapping step: **Before tonemapping** then shows dashes.

**Before tonemapping** keeps one extra copy of the image in GPU memory, about 16 MB at 1080p and 66 MB at 4K.

### Which value do I need?

A pixel has more than one correct value. Screens need brightened numbers (gamma), while renderers and materials work with linear ones. For example, a linear 0.5 is shown on screen as 0.73, or 186 in 8-bit.

| I want to... | View | Button | Read |
|---|---|---|---|
| Reuse a surface color in a material's Base Color | **Base Color** buffer | Either | Float |
| Match the color I see, for example in Photoshop | Final | After | 8-bit or hex |
| Compare with a linear EXR in Nuke | Final | Before | Float |
| Check a normal, roughness or other data | That buffer | Either | Float, 8-bit or hex |

Do not pick a Base Color from the Final image: it includes the lighting, so the material would be lit twice.

To compare with an EXR, render it with the same exposure and without the tone curve.

### Change what the float shows

Two options in [Settings](07-settings.md) change the float. On the Final image, the square, 8-bit and hex stay the color on screen.

In a buffer view (World Normal, Base Color, Roughness and the like), the 8-bit and hex are the float times 255, so all three give the value the buffer holds: an upward normal reads about 0.5, 0.5, 1, which is 127 127 255 and #7F7FFF. Only the square stays the color on screen.

- **Linear Float Values** (on): turn it off to get the on-screen value, which is the color on screen in 8-bit divided by 255. In buffer views the 8-bit and hex change with it. Views that Unreal shows without gamma, such as Lumen and Nanite, do not change.
- **Include Exposure Before Tonemapping** (on): turn it off to remove the camera exposure from the values before tonemapping.

### Compared with other tools

| Tool | What it shows | Same in CineViewPlus |
|---|---|---|
| Unreal Pixel Inspector, **Final Color** | Final color, linear | After, float |
| Unreal Pixel Inspector, **Scene Color Before Tonemap** | Scene light, exposure removed | Before, float, with **Include Exposure Before Tonemapping** off |
| Nuke, viewer color bar | The image's own values, not the viewer's display transform | Before, float, for a linear EXR |
| Natron, color picker | Linear or on-screen, set by its **Linear color pickers** preference | Float, with **Linear Float Values** on or off |
| Photoshop, 8-bit image | The file's values, from 0 to 255 | After, 8-bit |

With auto exposure, the image keeps changing. Pixel Inspector follows it, while a color you clicked is kept, so use a fixed exposure to compare them.

Alpha is not shown, because the viewport's alpha channel is not meaningful.

The readout keeps its last value when the cursor leaves the image, or while you drag or zoom.
