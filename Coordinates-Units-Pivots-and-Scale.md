[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.4**

## 1.4 · Coordinates, units, pivots and scale

| Setting | Meaning |
| --- | --- |
| Local position | Offset from the parent, in the selected plane. The parent's transform places the object in the world. |
| World Units | **Draw Size** sets the full width and height in centimeters. A 256 × 256 texture can draw at 40 × 40 cm. |
| Screen Pixels | On supported visuals, the image keeps its pixel size as the camera zooms. |
| Image Pivot | The point on the image anchored at the object's position. **(0, 0)** is the top-left corner. |
| Box Half Extent | Half the collision box's width and height. A **40 × 220** wall takes a half extent of **(20, 110)**. |

### See what the pivot changes

Keep the tutorial wall at **(200, 0)** with Draw Size **(40, 220)**, zero rotation, and unit scale.

| Image Pivot | Horizontal edges | Vertical edges |
| --- | --- | --- |
| Center **(0.5, 0.5)** | X = 180 to 220 | Y = −110 to 110 |
| Bottom-left **(0, 1)** | X = 200 to 240 | Y = 0 to 220 |

（建议配图：并排展示同一面墙，十字标记固定锚点；左图用中心 Pivot，右图用左下角 Pivot。标出两图的左边缘和中心 Pivot 示例中玩家与墙接触的位置。）

With the centered pivot, the wall begins at **X = 180**. A player approaching from the left with collision radius **20** stops with its center near **X = 160**.

To check your own scene, enable **Draw Bounds** and **Collision Shapes** in the Prefab editor. Hold **M** and drag to measure. If the size differs from **Draw Size**, check the parent scale and **Draw Size Scale**.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Choosing Assets, Components and Prefab Objects](https://github.com/Santuswill/UE_World2D/wiki/Choosing-Assets-Components-and-Prefab-Objects)
