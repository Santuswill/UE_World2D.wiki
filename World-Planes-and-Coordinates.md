[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.3**

## 1.3 · World Planes and Coordinates

### Choose a plane

Open `PF_FirstScene`. Click **Prefab Settings** in the toolbar. In the right-hand **Details** panel, open **Prefab → Plane**. The plane determines which Unreal world axes point right and up on screen.

| Plane | Right on screen | Up on screen |
| --- | --- | --- |
| Top XY | +X | +Y |
| Front XZ | +X | +Z |
| Right YZ | +Y | +Z |

Use `Top XY` for the top-down scene from 1.2. For a side-scroller where the player runs along X and jumps along Z, choose `Front XZ`.

> [!IMPORTANT]
> Use the same plane for the scene and the player. In `PF_FirstScene`, set **Plane** to `Top XY`. In `BP_FirstScenePawn`, check **Transform Plane** on both **World2D Collision** and **World2D Component**, then check **Plane** on **World2D Camera**. All three should read `Top XY`.

（建议配图：并排展示 Top XY、Front XZ、Right YZ 下的同一角色。每格只画向右、向上两支箭头，沿用 UE 的红 X、绿 Y、蓝 Z，并在箭头旁标出轴名。）

### Place and size an object

In `PF_FirstScene`, select `Wall` in the **World2D Outliner**. These settings in **Details** place the wall from 1.2:

| Setting | Value | What you see |
| --- | --- | --- |
| **Transform → Location** | `(200, 0, 0)` | The wall's anchor sits 200 cm to the right of the Prefab origin. Move the Prefab and the wall moves with it. |
| **Image → Draw Size** | `(40, 220)` | The wall is 40 cm wide and 220 cm tall. Its **Tint** fills the rectangle even with **Texture** empty. |

Hold **M** in the Prefab viewport and drag with the left mouse button from the wall’s left edge to its right edge. The width should read about 40 cm. If it looks twice as wide, check **Draw Size Scale** and the parent’s scale. Both are `1` in this example.

On a component, **Size Mode** lets you choose the units. Use `World Units` to size an image in centimeters, or `Screen Pixels` to keep its on-screen size as the camera zooms.

### Choose a pivot

With `Wall` selected, open **Details → Image → Pivot**. The pivot picks the point on the image that sits at **Location**. The top-left corner is `(0, 0)`. Start with `(0.5, 0.5)` to put the center at the anchor, then change it to `(0, 1)`.

> [!TIP]
> Watch the wall’s bottom-left corner. It now sits exactly where the center used to be. **Location** still reads `(200, 0, 0)`.

（建议配图：两图保持同一视口、同一缩放，在 (200, 0) 画同一个十字。左图标 Pivot (0.5, 0.5)，墙以十字为中心；右图标 Pivot (0, 1)，墙从十字向右、向上延伸。）

Set **Pivot** back to `(0.5, 0.5)` to restore the wall from 1.2.

[Previous: Your First Playable Scene](https://github.com/Santuswill/UE_World2D/wiki/Your-First-Playable-Scene) · [Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Choosing Assets, Components and Prefab Objects](https://github.com/Santuswill/UE_World2D/wiki/Choosing-Assets-Components-and-Prefab-Objects)
