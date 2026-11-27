[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.4**

## 1.4 · Coordinates, units, pivots and scale

When an image appears too large or floats above its collider, inspect four values together: where the object is anchored, how large the image is drawn, which point on the image sits at the anchor, and what transform it inherits.

| Value | What it describes | Example |
| --- | --- | --- |
| World position | A location in the Unreal level, in centimeters | A top-down wall centered at world (200, 0, 0) |
| Local position | An offset relative to the parent or placement | A wall 200 cm to the right of the room's origin |
| Draw Size | The full displayed width and height | A 40 × 220 cm wall in World Units mode |
| Image Pivot | The normalized image point placed at the object's location | (0.5, 0.5) for the center, (0.5, 1) for the bottom center |
| Box Half Extent | The distance from the center of a rectangular collision shape to each side | (20, 110) for a separate box matching that wall |

### Predict the edges

In the first room the wall's draw size is **(40, 220)**, its pivot is centered, and its plane position is **(200, 0)**. At unit scale its left and right edges lie at **X = 180** and **X = 220**. Its bottom and top lie at **Y = −110** and **Y = 110**. An Image with an explicit blocking profile uses its drawn rectangle. If you build a separate rectangular collider for the same art, enter **(20, 110)** as its half extent.

Switch just the image pivot to **(0.5, 1)**. The anchor now sits on the bottom edge, and the image extends upward from it. Normalized image coordinates start at the upper-left corner, so pivot Y increases toward the bottom of the image. Plane Y increases upward. A bottom-center pivot works well for a character anchored at the feet. A centered pivot is convenient for a top-down Pawn with a centered collision circle.

（建议配图：在同一个十字锚点上叠放中心枢轴和底部中心枢轴的墙图，标出实际边缘，并用虚线画出独立碰撞框。）

### Separate texture pixels from world size

A 256 × 256 texture can represent a 40 × 40 cm character. In **World Units**, set **Draw Size** to **(40, 40)**. Its apparent screen size changes as the camera zooms. **Screen Pixels** gives a supported visual a fixed pixel size while its anchor continues to follow the world position. For a wall that needs to line up with collision as the camera moves, use World Units.

For a raw texture, width and height can be entered independently. To preserve its aspect ratio, calculate the second dimension. For example, a 512 × 256 image displayed 100 cm wide should be 50 cm high.

### Check the parent transform

For an unrotated room placed at world **(1000, 0, 0)** with unit scale and its pivot at local zero, the Top XY wall at local **(200, 0)** appears at world **(1200, 0, 0)**. Parent rotation or scale changes that result. When diagnosing a mismatch, begin at unit component scale and **Draw Size Scale = 1**. In the Prefab editor, enable **Draw Bounds** and **Collision Shapes**. Hold **M** and drag across the wall to measure its width in centimeters.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Choosing Assets, Components and Prefab Objects](https://github.com/Santuswill/UE_World2D/wiki/Choosing-Assets-Components-and-Prefab-Objects)
