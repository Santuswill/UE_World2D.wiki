[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.4**

## 1.4 · Coordinates, units, pivots and scale

Select the wall in `PF_FirstScene`. Its position **(200, 0)** puts its anchor 200 cm to the right of the Prefab origin. Moving the Prefab moves the wall with it.

### How big is the image?

In **World Units**, **Draw Size** is the full width and height in centimeters. You can draw a 256 × 256 texture at **40 × 40 cm**. Use **Screen Pixels** on supported visuals when you want the image to stay the same size on screen as the camera zooms.

### What does the pivot do?

The **Pivot** picks the point on the image that sits at the anchor. **(0, 0)** is the top-left corner. Try these two pivots on the **40 × 220 cm** wall with scale **1** and rotation **0**.

| Pivot | Where the wall appears |
| --- | --- |
| **(0.5, 0.5)** | The center sits at (200, 0). The wall runs from X = 180 to 220 and Y = −110 to 110. |
| **(0, 1)** | The bottom-left corner sits at (200, 0). The wall extends 40 cm right and 220 cm up. |

（建议配图：两图使用同一个十字标记表示 (200, 0)。左图把墙居中，右图把墙的左下角放在十字上，让读者一眼看到改 Pivot 的效果。）

Switch back to the centered pivot. The wall's left edge is at **X = 180**. With a radius of **20**, the player's center should stop near **X = 160** when you approach from the left.

To measure it yourself, turn on **Draw Bounds** and **Collision Shapes**, then hold **M** and drag across the wall. If you're matching the wall with a separate box collider, set **Box Half Extent** to **(20, 110)**. If the measured width differs from 40 cm, check the parent's scale and **Draw Size Scale**.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Choosing Assets, Components and Prefab Objects](https://github.com/Santuswill/UE_World2D/wiki/Choosing-Assets-Components-and-Prefab-Objects)
