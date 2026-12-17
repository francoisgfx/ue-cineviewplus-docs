---
title: Snapshots and buffers
nav_order: 8
description: "Compare two versions of a shot in the Unreal Engine viewport with A/B snapshots, and view buffers, Lumen, Nanite and single color channels."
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

While you hold Compare with the keyboard, the eyedropper reads the snapshot's pixels. To read them [before tonemapping](06-rulers-and-eyedropper.md#before-or-after-tonemapping), that option must already be on when you take the snapshot. Otherwise it shows dashes.
