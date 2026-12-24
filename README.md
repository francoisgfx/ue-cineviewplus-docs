---
title: 2D Pan/Zoom and Fixed Resolution Viewport
nav_order: 1
permalink: /
description: "Unreal Engine 5 plugin: 2D pan/zoom in the editor viewport without moving the camera or changing its focal length, at a fixed render resolution. UE 5.6 to 5.9."
---

# CineViewPlus: 2D Pan/Zoom and fixed resolution for the Unreal Engine viewport

CineViewPlus is an editor plugin for Unreal Engine 5.6, 5.7, 5.8 and 5.9 that adds **2D pan/zoom** and a **fixed render resolution** to the Cinematic Viewport. Zoom into a detail of your shot without moving the camera or changing its focal length, and render the viewport at an exact size such as 1920x1080, whatever the size of the panel.

If you know 2D Pan/Zoom in Maya or the viewer of a compositing application, it will feel familiar. It works in a view locked to a camera or to Sequencer's camera cuts, and object selection and gizmos keep working at any zoom level.

**[Get CineViewPlus on Fab](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e)**

![Unreal Engine Cinematic Viewport zoomed in 2D on a detail with CineViewPlus, pixel rulers on](docs/images/hero.png)

## Features

- **Fixed render resolution**, independent of the panel size
- **2D pan/zoom** on the rendered image, with no camera or focal length change
- **Selection and gizmos** that work at any zoom, pan and resolution
- **Pixel-true zoom**, where 100% shows one render pixel per physical screen pixel
- **Hard square pixels** when zoomed above 100%
- **Rulers** in render pixels
- **Eyedropper** with position, float, 8-bit and hex colors, before or after tonemapping
- **Snapshot A/B**: hold a button to compare the live image with a saved one
- **Buffer, Lumen and Nanite views**, and single color channels in UE 5.8 and 5.9
- **Downrez** and engine scalability controls in the viewport
- **Pause** that also works while Sequencer is open
- **Rebindable keyboard shortcuts**

Default viewports are never affected. CineViewPlus only activates on Cinematic Viewports, and each one keeps its own settings.

## Guides

- [2D Pan/Zoom in the Unreal Engine viewport](guides/2d-pan-zoom-unreal-engine.md)
- [Set a fixed viewport resolution in Unreal Engine](guides/fixed-viewport-resolution-unreal-engine.md)

## Documentation

1. [Installation](docs/01-installation.md)
2. [Quick start](docs/02-quick-start.md)
3. [The controls bar](docs/03-controls-bar.md)
4. [Viewport resolution and quality](docs/04-resolution-and-quality.md)
5. [2D zoom and pan](docs/05-zoom-and-pan.md)
6. [Rulers and eyedropper](docs/06-rulers-and-eyedropper.md)
7. [Snapshots and buffers](docs/10-snapshot-and-buffers.md)
8. [Settings](docs/07-settings.md)
9. [Keyboard shortcuts](docs/08-keyboard-shortcuts.md)
10. [Troubleshooting and FAQ](docs/09-troubleshooting.md)
11. [Changelog](docs/11-changelog.md)

Screenshots were taken in Unreal Engine 5.8 on macOS.

## Support

Questions, bug reports and feature requests are handled in this repository's [Issues](https://github.com/francoisgfx/ue-cineviewplus-docs/issues). See [how to get support](SUPPORT.md).
