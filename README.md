---
title: Home
nav_order: 1
permalink: /
description: "CineViewPlus is an Unreal Engine 5 editor plugin that turns the Cinematic Viewport into a compositing-style image viewer: fixed render resolution, 2D zoom and pan, rulers and eyedropper."
---

# CineViewPlus

CineViewPlus is an editor plugin for Unreal Engine 5.6, 5.7, 5.8 and 5.9 that turns the Cinematic Viewport into a compositing-style image viewer. The image renders at a fixed resolution, whatever the size of the panel, and you can zoom and pan it in 2D without moving the camera.

**[Get CineViewPlus on Fab](https://www.fab.com/listings/eff7b59d-3233-4b94-867d-9cb518eef07e)**

![Cinematic Viewport with CineViewPlus active, rulers on, zoomed on a detail](docs/images/hero.png)

## Features

- **Fixed render resolution**, independent of the panel size
- **2D zoom and pan** on the rendered image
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

## Documentation

1. [Installation](docs/01-installation.md)
2. [Quick start](docs/02-quick-start.md)
3. [The controls bar](docs/03-controls-bar.md)
4. [Resolution and quality](docs/04-resolution-and-quality.md)
5. [Zoom and pan](docs/05-zoom-and-pan.md)
6. [Rulers and eyedropper](docs/06-rulers-and-eyedropper.md)
7. [Snapshots and buffers](docs/10-snapshot-and-buffers.md)
8. [Settings](docs/07-settings.md)
9. [Keyboard shortcuts](docs/08-keyboard-shortcuts.md)
10. [Troubleshooting and FAQ](docs/09-troubleshooting.md)

Screenshots were taken in Unreal Engine 5.8 on macOS.

## Support

Questions, bug reports and feature requests are handled in this repository's [Issues](https://github.com/francoisgfx/ue-cineviewplus-docs/issues). See [how to get support](SUPPORT.md).
