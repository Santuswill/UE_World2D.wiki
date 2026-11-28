[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.3**

## 1.3 · World planes

Open your Prefab and click **Prefab Settings** in the top toolbar. In the right-hand **Details** panel, expand **Prefab** and find **Plane**. Choose **Top XY** for a top-down scene or **Front XZ** for a side-scroller where the player jumps along the world's Z axis.

| Plane | Right on screen | Up on screen |
| --- | --- | --- |
| Top XY | +X | +Y |
| Front XZ | +X | +Z |
| Right YZ | +Y | +Z |

（建议配图：用同一角色并排展示三种平面。每格只画向右、向上两支箭头，写上对应的世界轴。）

For the first scene, set **Plane** to **Top XY** in `PF_FirstScene`. Then open `BP_FirstScenePawn`. In **Components**, select **World2D Collision** and **World2D Component** in turn and check **Transform Plane** in **Details**. Select **World2D Camera** and check **Plane**. All three should read **Top XY**.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Coordinates, Units, Pivots and Scale](https://github.com/Santuswill/UE_World2D/wiki/Coordinates-Units-Pivots-and-Scale)
