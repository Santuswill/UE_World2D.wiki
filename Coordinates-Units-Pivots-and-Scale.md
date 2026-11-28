[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.4**

## 1.4 · Coordinates, units, pivots and scale

Open `PF_FirstScene` and select **Wall** in the **World2D Outliner**. In **Details → Transform → Location**, **X = 200** puts the wall's anchor 200 cm to the right of the Prefab origin. Moving the Prefab moves the wall with it.

### How big is the image?

In **Details → Image → Draw Size**, the wall's **X = 40** is its full width and **Y = 220** is its full height in centimeters. This works with an empty **Texture**. If you assign a texture later, it fills that same rectangle.

On components that offer **Size Mode**, choose **World Units** for a size in centimeters. Choose **Screen Pixels** to keep the same size on screen as the camera zooms.

### What does the pivot do?

With **Wall** selected, open **Details → Image → Pivot**. This sets which point on the image sits at its anchor. **(0, 0)** is the top-left corner. Try the two values below and watch the wall move while its **Location** stays the same.

| Pivot | Where the wall appears |
| --- | --- |
| **(0.5, 0.5)** | The center sits at (200, 0). The wall runs from X = 180 to 220 and Y = −110 to 110. |
| **(0, 1)** | The bottom-left corner sits at (200, 0). The wall extends 40 cm right and 220 cm up. |

（建议配图：两图使用同一个十字标记表示 (200, 0)。左图把墙居中，右图把墙的左下角放在十字上，让读者一眼看到改 Pivot 的效果。）

Switch back to the centered pivot. The wall's left edge is at **X = 180**. With a radius of **20**, the player's center should stop near **X = 160** when you approach from the left.

Above the Prefab viewport, turn on **Draw Bounds** and **Collision Shapes**. Move the pointer to the wall's left edge, hold **M**, then drag with the left mouse button to the right edge. The width should read about **40 cm**. A separate box collider of the same size would use **Box Half Extent = (20, 110)**.

If the wall measures twice as wide as expected, check its **Draw Size Scale** in **Details** and the scale on any parent object. The tutorial uses **1** for both.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Choosing Assets, Components and Prefab Objects](https://github.com/Santuswill/UE_World2D/wiki/Choosing-Assets-Components-and-Prefab-Objects)
