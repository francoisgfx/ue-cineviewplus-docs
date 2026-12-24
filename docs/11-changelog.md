---
title: Changelog
nav_order: 12
description: "What is new and fixed in each CineViewPlus release for Unreal Engine 5.6 to 5.9: snapshot A/B, wipe, buffer and channel views, eyedropper values."
---

# Changelog

## 1.1

Supports Unreal Engine 5.6, 5.7, 5.8 and 5.9, on Windows and macOS.

### New

**Unreal Engine 5.9**
- CineViewPlus now runs on UE 5.9, in addition to 5.6, 5.7 and 5.8.

**[Snapshot A/B](10-snapshot-and-buffers.md#compare-with-a-snapshot)**
- **Take snapshot** (Alt+Shift+S) keeps the image on screen, including any buffer or channel view.
- Hold **Compare** (Alt+Shift+C) to show the snapshot in place of the live image, at the same zoom
  and pan, with the same safe frames and overlays. Release to go back.
- One snapshot for the whole session, shared by every viewport. It stays in GPU memory only and is
  never saved to disk.
- Compare is unavailable while the render size or format differs from the snapshot's.

**[Wipe](10-snapshot-and-buffers.md)**
- **Wipe** (Alt+Shift+W) shows the live image (A) on one side of a line and the snapshot (B) on the
  other, with A and B tags.
- A handle on the image moves the line, slides it, rotates it (Shift snaps to 45°) and blends the
  two images. A double-click on the handle resets it: centered, vertical, B on the right, 100% mix.
- Each viewport keeps its own wipe for the session, through Play In Editor and CineVP off/on.
- Holding Compare shows the whole snapshot, and the wipe returns on release. While the render size
  differs from the snapshot's, the wipe hides and comes back when the sizes match again.

**[Buffer and channel views](10-snapshot-and-buffers.md)**
- A **buffer menu** opens Unreal's buffer, Lumen and Nanite views in one click. It uses the same
  view modes as Unreal's View Mode menu, and CineVP off brings back the mode from before.
- A **channel menu** shows red, green, blue or alpha alone (UE 5.8 and 5.9). The snapshot follows
  the chosen channel in Compare, Wipe and the eyedropper.

**[Color info and eyedropper](06-rulers-and-eyedropper.md)**
- The color info has its own black bar under the image: color square, pixel position, float, 8-bit
  and hex. Click a field to copy it. The bar shows only while the eyedropper is on or holds a
  clicked color, unless **Always Show Color Info** is on.
- Values are shown in red, green and blue, without R, G, B letters.
- The eyedropper reads colors **before or after tonemapping**, per viewport and saved. Before
  tonemapping gives scene-linear values in the project's working color space (for example ACEScg),
  also while paused, on a held color and on the snapshot.
- In buffer, Lumen and Nanite views both modes give the buffer's own value. The float undoes the
  display gamma, as Pixel Inspector does, and the 8-bit and hex are the float x 255, so an upward
  normal reads about 0.5, 0.5, 1. The square stays the color on screen.
- With Wipe on, the eyedropper reads the image shown under the cursor (A or B).
- A clicked color is kept through Play In Editor and CineVP off/on.

**[Settings](07-settings.md)** (Editor Preferences > Plugins > CineViewPlus)
- **Always Show Color Info** (off): keep the color info bar visible.
- **Linear Float Values** (on): the eyedropper float without the display gamma. Off: the value on
  screen.
- **Include Exposure Before Tonemapping** (on): off removes the camera exposure from values read
  before tonemapping, to match Pixel Inspector's Scene Color Before Tonemap.

**[Keyboard shortcuts](08-keyboard-shortcuts.md)** (rebindable in Editor Preferences > Keyboard Shortcuts)
- Alt+Shift+S: take snapshot
- Alt+Shift+C (hold): compare with the snapshot
- Alt+Shift+W: toggle Wipe

### Changed
- The controls bar has a new group for Snapshot, Compare and Wipe, then the buffer and channel
  menus. The resolution readout stays at the end of the controls bar.
- The color info bar is right-aligned, and switching between before and after tonemapping never
  moves its buttons.

### Fixed
- Ruler labels no longer overlap at the end of the rulers.
- Before tonemapping, the color square, 8-bit and hex no longer look desaturated or hue-shifted in
  projects with a working color space other than sRGB (for example ACEScg).

### Performance
- Snapshot and pixel-exact zoom share one GPU copy. The snapshot costs one copy of the image in GPU
  memory, plus one per channel or filter actually used.
- Wipe costs under 0.1 ms of GPU time at 4K (measured on an RTX A4500, UE 5.9).
- Reading colors before tonemapping keeps one extra copy of the image, about 16 MB at 1080p and
  66 MB at 4K, only for viewports set to Before.

## 1.0

First release, for Unreal Engine 5.6, 5.7 and 5.8, on Windows and macOS: fixed render resolution, 2D zoom and pan, pixel-exact zoom, downrez, rulers and eyedropper in the Cinematic Viewport.
