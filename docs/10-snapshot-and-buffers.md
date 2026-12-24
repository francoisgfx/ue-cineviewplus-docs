---
title: Snapshots and buffers
nav_order: 8
description: "Compare two versions of a shot in the Unreal Engine viewport with A/B snapshots and a movable wipe, and view buffers, Lumen, Nanite and single color channels."
---

# Snapshots and buffers

## Compare with a snapshot

Use a snapshot to see exactly what a change did to your image, such as a light, a material or a quality setting.

1. Wait until the image has settled. TSR and Lumen need a moment after any change.
2. Click **Take snapshot** (Alt+Shift+S).
3. Make your change, and let the image settle again.
4. Hold **Compare** (hold Alt+Shift+C) to see the snapshot. Release to see the live image.

The snapshot follows your current zoom and pan, so you can compare a small detail up close.

- There is one snapshot. Taking another one replaces it.
- Every Cinematic Viewport shares it.
- It stays in GPU memory until you close Unreal, and is never saved to disk.
- **Compare** is only available when the snapshot and the viewport have the same render size. With Fixed Resolution on, that means the same W x H.

Pausing is not needed. If you pause before your change, the live image cannot update to show it.

## Wipe between the live image and the snapshot

**Wipe** (Alt+Shift+W) shows both images at once: the live image (**A**) on one side of a line and the snapshot (**B**) on the other. It is available as soon as **Compare** is.

![Wipe on: the live image with a recolored sphere and cube on the left (A), the snapshot on the right (B), with the handle on the line](images/wipe.png)

When you turn it on, the line is vertical through the center of the image, with A on the left and B on the right. Drag the handle on the line to change it:

| Drag | Result |
|---|---|
| The ring in the center | Moves the line anywhere on the image |
| The line itself | Slides the line sideways, keeping its angle |
| The arm and its knob | Rotates the line. Hold Shift to snap to 45 degrees |
| The arc and its knob | Blends B over A: 100% at the top end, 0% at the bottom |

Double-click any part of the handle to reset the line: centered, vertical, B on the right, at 100%.

<video src="images/wipe.mp4" autoplay loop muted playsinline preload="metadata" aria-label="Wipe handle: moving the line, blending B over A, rotating the line" style="max-width:100%"><a href="images/wipe.mp4">Wipe handle: moving the line, blending B over A, rotating the line</a></video>

- The line, handle and A/B tags follow your zoom and pan, so you can wipe across a small detail up close. The handle keeps its size on screen.
- Dragging the handle never selects anything in the scene. Clicks anywhere else work as usual.
- Hold **Compare** to see the whole snapshot. The wipe comes back when you release it.
- Each viewport has its own wipe. It stays where you left it until you close Unreal.
- If the render size changes, the wipe disappears but its button stays on. It comes back when the sizes match again, for example when you set the same W x H.
- When you hide Unreal's viewport UI, the split image stays and the handle and tags disappear, for a clean capture.

## View a buffer

The **buffer** menu shows **Final** by default, which is the finished image. You can switch to:

| Group | Content |
|---|---|
| **Buffers** | Base color, roughness, world normal, scene depth and Unreal's other buffers |
| **Lumen** | Unreal's Lumen views |
| **Nanite** | Unreal's Nanite views |

![Buffer menu open on the Buffers list, with Overview, Base Color, Roughness, World Normal and the other Unreal buffers](images/buffer-menu.png)

This is the same choice as Unreal's own View Mode menu, so both always agree. When you turn CineViewPlus off, the view mode you had before comes back.

Unreal remembers the view of each viewport. If you close the editor while a buffer is shown, that viewport reopens on it. Pick **Final** to return to the finished image.

## View one channel

In UE 5.8 and 5.9, the **channel** menu next to it shows the red, green, blue or alpha channel alone. Pick the active channel again, or **RGB**, to go back to the full image.

UE 5.6 and 5.7 have no channel display, so the menu does not appear there.

## Snapshots and the eyedropper use what is on screen

The snapshot and the [eyedropper](06-rulers-and-eyedropper.md#eyedropper) work on the displayed image, including any buffer or channel view. For example, you can take a snapshot of **World Normal**, go back to **Final**, and compare the two.

While you hold Compare with the keyboard, the eyedropper reads the snapshot's pixels. With the wipe on, it reads the snapshot on the B side when the blend is 50% or more, and the live image everywhere else. To read them [before tonemapping](06-rulers-and-eyedropper.md#before-or-after-tonemapping), that option must already be on when you take the snapshot. Otherwise it shows dashes.
