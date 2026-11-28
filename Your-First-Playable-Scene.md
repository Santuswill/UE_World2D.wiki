[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.2**

## 1.2 · Your first playable scene

### Build the room

Open `PF_FirstRoom`, set the plane to **Top XY**, and keep the Prefab pivot at the origin. Use two root-level **Image** objects with the same opaque square texture and a centered pivot **(0.5, 0.5)**. Reuse the existing Image as the floor.

| Image | Position | Draw Size | Layer | Tint | Collision profile |
| --- | --- | --- | --- | --- | --- |
| Floor | (0, 0) | (1000, 600) | Background | Dark | NoCollision |
| Wall | (200, 0) | (40, 220) | World | Light | BlockAll |

Enable **Collision Shapes**. Only the wall should have an outline. Save the Prefab.

（建议配图：Prefab 编辑器内同时显示 Floor、Wall 和墙的碰撞轮廓，右侧展开 Wall 的 Draw Size、Pivot 与碰撞预设。）

### Build the player Pawn

Create a **Pawn** Blueprint named `BP_FirstRoomPawn`. Add these components, then compile and save.

| Component | Settings |
| --- | --- |
| World2D Collision | **Root** · Top XY · Circle · Radius **20** · **BlockAllDynamic** |
| World2D Component | Attach at the root's center · Direct → Texture · Same square texture, bright tint · World Units · Draw Size **(40, 40)** · Pivot **(0.5, 0.5)** · World layer · **NoCollision** |
| World2D Movement | **Floating** · Max Control Speed **300** · Control Collision Response **Slide** |
| World2D Camera | **Top XY** · Ortho Width **1200** · Auto Activate When Possessed **on** · Enable Follow and Use Owner Location **off** · Camera Center **(0, 0)** |

（建议配图：玩家蓝图的 Components 树，清楚标出 World2D Collision 是根组件；旁边展示圆形半径和相机平面设置。）

### Connect WASD

Create an **Axis2D** Input Action named `IA_FirstRoomMove`. In a new Input Mapping Context named `IMC_FirstRoom`, map these keys to the action.

| Key | Modifiers, in order | Direction |
| --- | --- | --- |
| D | None | (1, 0) |
| A | Negate X | (−1, 0) |
| W | Swizzle Input Axis Values (YXZ) | (0, 1) |
| S | Negate X → Swizzle Input Axis Values (YXZ) | (0, −1) |

In the Pawn's Event Graph, wire `IA_FirstRoomMove` to **Add Movement Input 2D** on the movement component.

- **Triggered** → execution input
- **Action Value** → **Direction** (Scale Value **1**)

（建议配图：左侧展示 IMC 中四个按键及 W、S 的轴修饰器；右侧展示从 Triggered 到 Add Movement Input 2D 的蓝图连线。）

### Start the room from the Player Controller

Create a **Player Controller** Blueprint named `BP_FirstRoomController`. Connect **Event BeginPlay → Sequence**.

| Output | Blueprint action |
| --- | --- |
| Then 0 | Get the **Enhanced Input Local Player Subsystem** → **Add Mapping Context** (`IMC_FirstRoom`, priority **0**). |
| Then 1 | **Spawn World 2D Prefab** (`PF_FirstRoom`, Origin **(0, 0, 0)**, Scale **1**). |

（建议配图：控制器的 BeginPlay 图，完整显示两个分支、Mapping Context、Prefab 资产引用以及 Origin 和 Scale。）

1. Create `GM_FirstRoom` from **GameModeBase**. Set **Default Pawn Class** to `BP_FirstRoomPawn` and **Player Controller Class** to `BP_FirstRoomController`.
2. Create an empty level named `L_FirstRoom`. Add a **Player Start** at **(0, 0, 0)**, set **World Settings → GameMode Override** to `GM_FirstRoom`, and save.

### Play and check contact

Press **Play** and click the viewport. Hold **D** until the player stops against the wall. Keep holding **D** and press **W**. The player should slide along the wall.

| Symptom | Check |
| --- | --- |
| Empty room | Inspect the Prefab reference and return value on **Spawn World 2D Prefab**. |
| No movement | Check Pawn possession, the mapping context, and the action's **Triggered** pin. |
| Player passes through the wall | Check the wall's **BlockAll** profile and the Pawn's **World2D Collision** root. Both should use **Top XY**. |
| Player is blocked everywhere | Set the floor to **NoCollision**. |

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: World Planes](https://github.com/Santuswill/UE_World2D/wiki/World-Planes)
