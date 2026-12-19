---
title: Troubleshooting and FAQ
nav_order: 10
description: "Fix common CineViewPlus issues in Unreal Engine: missing controls bar, shortcuts, selection, blurry zoom, performance, Movie Render Queue and Play In Editor."
---

# Troubleshooting and FAQ

## The controls bar does not appear

- Check that the viewport type is **Cinematic Viewport**. CineViewPlus never activates on a Default viewport.
- Check that the **CineVP** button in the viewport toolbar is on.
- Check that the plugin is enabled in **Edit > Plugins**, and that you restarted the editor.

If the bar still does not appear, the same controls may be in the main viewport toolbar. Please [report it](../SUPPORT.md) with your engine version.

## A keyboard shortcut does nothing

- Click the image first, so the viewport has keyboard focus.
- Check for a conflict in the [Keyboard Shortcuts page](08-keyboard-shortcuts.md#change-a-shortcut).
- If your operating system uses Alt+Shift, for example to switch keyboard layout on Windows, [rebind the shortcut](08-keyboard-shortcuts.md#change-a-shortcut).

## Left click does not select objects

The Pan tool, the Zoom tool or the eyedropper is probably on. Turn it off in the controls bar. Only one of the three can be on at a time.

## Alt + left drag does not orbit the camera

This is intended: in an active Cinematic Viewport, it pans the image. Turn CineViewPlus off to orbit with Alt + left drag.

## The image does not update

Check that **Pause** is off.

## The viewport feels slow

- Turn off the **eyedropper** when you do not need it.
- Lower the resolution, or use **Downrez**.
- Lower the **Scalability** level.
- Turn off **Pixel-Exact Zoom** in [Settings](07-settings.md).

## The zoomed image looks blurry

Check that Fixed Resolution and **Pixel-Exact Zoom** are both on. If **Downrez** is below 1:1, the image is upscaled, so its pixels no longer match the scene's.

## The color values differ from Nuke

The eyedropper reads [display-referred values](06-rulers-and-eyedropper.md#what-the-values-mean), after tone mapping. Scene-linear values are not available.

## Why can't Downrez go below 1:4?

Unreal limits the preview screen percentage to 25 to 200%.

## Can I zoom in the viewport without changing the camera or its focal length?

Yes. CineViewPlus zooms the rendered image, not the camera. See [2D Pan/Zoom in the Unreal Engine viewport](../guides/2d-pan-zoom-unreal-engine.md).

## Can I set the editor viewport to an exact resolution?

Yes, in a Cinematic Viewport. See [Set a fixed viewport resolution in Unreal Engine](../guides/fixed-viewport-resolution-unreal-engine.md).

## Does it affect Movie Render Queue?

No. Movie Render Queue is independent of CineViewPlus.

## Does it affect Play In Editor?

CineViewPlus stands down while Play In Editor runs in the viewport, then reactivates when it ends. The zoom resets at that point.

## Can each viewport have its own resolution?

Yes. Each Cinematic Viewport keeps its own W x H, Downrez, rulers and on/off state. Only Pixel-Exact Zoom and the engine scalability level are shared.

## Is the plugin included in my packaged game?

No. CineViewPlus is an editor-only plugin.

## Known limitations

- Downrez stops at 25%.
- Color values are display-referred.
- Activation can take up to half a second after switching viewport type.
