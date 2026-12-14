# NinePatchSprite2D

<img src="./examples/nine_patch_sprite_2d/screenshot.svg" alt="Example" width="100%">

## Description

**A Node2D that displays a texture by keeping its corners intact, but tiling its edges and center**

**NinePatchSprite2D** combines the functionality of [**NinePatchRect**][ninepatchrect] and [**Sprite2D**][sprite2d] into a single [**Node2D**][node2d]. This allows for the creation of panels of any size based on a 3×3 grid from a small texture, while also enabling it to be animated through custom frame coordinates and offsets. When you scale the node, it tiles the texture's edges horizontally or vertically, tiles the center on both axes, and leaves the corners unchanged.

> [!IMPORTANT]
> Once enabled in your project, all relevant information on how to use this add-on can be accessed via <img src="https://github.com/godotengine/godot/raw/master/editor/icons/HelpSearch.svg" width="16px"> **Search Help**.

## Download

Get it from the [latest release][latest] page or from the [Godot Asset Store][page].

[![Asset Store Page](https://github.com/ninstar/gdProject/raw/refs/heads/main/.github/store.svg)][page]

> [!NOTE]
> This add-on is also provided as part of a **larger collection of Godot add-ons**: [**github.com/ninstar/gdProject**](https://github.com/ninstar/gdProject)

[latest]: https://github.com/ninstar/Godot-NinePatchSprite2D/releases/latest
[page]: https://store.godotengine.org/asset/ninstar/nine-patch-sprite-2d
[ninepatchrect]: https://docs.godotengine.org/en/stable/classes/class_ninepatchrect.html
[sprite2d]: https://docs.godotengine.org/en/stable/classes/class_sprite2d.html
[node2d]: https://docs.godotengine.org/en/stable/classes/class_node2d.html