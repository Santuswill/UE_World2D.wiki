[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.3**

## 1.3 · World planes

The plane maps right and up on screen to Unreal world axes.

| Plane | Right | Up | Typical use |
| --- | --- | --- | --- |
| Top XY | +X | +Y | Top-down room |
| Front XZ | +X | +Z | Side-scrolling platformer |
| Right YZ | +Y | +Z | Side view along the world's Y axis |

（建议配图：同一角色在 Top XY、Front XZ、Right YZ 三种视图中的对照图，每格只标屏幕向右和向上的世界轴。）

Use the same plane for the **Prefab**, the player's **World2D Collision** root, and the **World2D Camera**. In the first room, all three use **Top XY**.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Coordinates, Units, Pivots and Scale](https://github.com/Santuswill/UE_World2D/wiki/Coordinates-Units-Pivots-and-Scale)
