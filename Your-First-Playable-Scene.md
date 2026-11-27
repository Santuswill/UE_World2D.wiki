[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.2**

## 1.2 · Your first playable scene

Build a top-down room with a fixed camera. The player starts at the center. Holding **D** moves the player into a vertical wall. Holding **W** moves the player toward the top of the screen. The floor, wall and player can all use the same opaque square texture with different tints.

### Build the room

Open `PF_FirstRoom` and use the **Top XY** plane. Keep the Prefab pivot at the origin. Create two root-level **Image** objects. Reuse the Image from the installation check as the floor. The values below assume unit scale, zero rotation and a fully opaque square texture.

| Object | Plane position | Draw Size | Pivot | Layer | Collision profile |
| --- | --- | --- | --- | --- | --- |
| Floor | (0, 0) | (1000, 600) | (0.5, 0.5) | Background | NoCollision |
| Wall | (200, 0) | (40, 220) | (0.5, 0.5) | World | BlockAll |

Assign the texture to both Images. Tint the floor dark and the wall light. Keep both objects enabled. Turn on **Collision Shapes** in the Prefab viewport. A rectangle should surround the wall. The floor should have no collision outline. Save the Prefab.

（建议配图：Prefab 编辑器内同时显示 Floor、Wall 和墙的碰撞轮廓，右侧展开 Wall 的 Draw Size、Pivot 与碰撞预设。）

### Build the player Pawn

Create a Blueprint derived from **Pawn** named `BP_FirstRoomPawn`. Add these components and configure their defaults.

| Component | Setup |
| --- | --- |
| World2D Collision | Make this the **root**. Choose **Top XY**, a **Circle** of radius **20**, and the **BlockAllDynamic** collision preset. |
| World2D Component | Attach to the root at zero relative location. Use **Direct**, source **Texture**, the opaque square texture, **World Units**, Draw Size **(40, 40)** and Pivot **(0.5, 0.5)**. Choose the **World** layer and a bright tint. Leave visual collision disabled so the root owns the player's body. |
| World2D Movement | Use **Floating**, **Max Control Speed** of **300**, and **Slide** for control collision response. The movement component uses the Pawn's collision root for its sweep. |
| World2D Camera | Choose **Top XY** and an **Ortho Width** of **1200**. Keep **Auto Activate When Possessed** enabled. For a fixed view, disable **Enable Follow** and **Use Owner Location**, and leave **Camera Center** at **(0, 0)**. |

Compile and save. Using a centered pivot for this test aligns the center of the artwork with the center of the collision circle.

（建议配图：玩家蓝图的 Components 树，清楚标出 World2D Collision 是根组件；旁边展示圆形半径和相机平面设置。）

### Connect WASD

1. Create an **Input Action** called `IA_FirstRoomMove`. Set its **Value Type** to **Axis2D**. Create an **Input Mapping Context** named `IMC_FirstRoom`.
2. Map all four keys to that action. Keyboard keys start on the X axis. Apply the modifiers below in the listed order.

| Key | Modifiers | Expected action value |
| --- | --- | --- |
| D | None | (1, 0) |
| A | Negate X | (−1, 0) |
| W | Swizzle Input Axis Values, order **YXZ** | (0, 1) |
| S | Negate X, then Swizzle Input Axis Values **YXZ** | (0, −1) |

3. In the Pawn Event Graph, add the `IA_FirstRoomMove` event. Connect **Triggered** to **Add Movement Input 2D** on the **World2D Movement** component. Pass the action's 2D value into **Direction** and use **Scale Value = 1**. Movement consumes this input each update.

（建议配图：左侧展示 IMC 中四个按键及 W、S 的轴修饰器；右侧展示从 Triggered 到 Add Movement Input 2D 的蓝图连线。）

### Start the room from the Player Controller

1. Create a **Player Controller** Blueprint called `BP_FirstRoomController`. From **Event BeginPlay**, use a **Sequence** node with two outputs.
2. On the first output, get the **Enhanced Input Local Player Subsystem** for this controller and call **Add Mapping Context** with `IMC_FirstRoom` and priority **0**.
3. On the second output, call **Spawn World 2D Prefab** (C++ name `SpawnWorld2DPrefab`). Choose `PF_FirstRoom`, set **Origin** to **(0, 0, 0)** and **Scale** to **1**. The return value is the room instance. An **Is Valid** check here is a useful breakpoint if the room ever appears empty.
4. Create a **GameModeBase** Blueprint called `GM_FirstRoom`. Set **Default Pawn Class** to `BP_FirstRoomPawn` and **Player Controller Class** to `BP_FirstRoomController`.
5. Create an empty level called `L_FirstRoom`. Place one **Player Start** at **(0, 0, 0)**, set **World Settings → GameMode Override** to `GM_FirstRoom`, and save. The controller creates the room at runtime, so keep the level free of additional room instances.

（建议配图：控制器的 BeginPlay 图，完整显示两个分支、Mapping Context、Prefab 资产引用以及 Origin 和 Scale。）

### Play and check contact

Start **Play In Editor** at the default Player Start and click inside the game viewport. Press **W**, **A**, **S** and **D** in turn. The camera should stay centered on the room. Return to the middle and hold **D**. The wall's left edge is at X = 180 cm. A circle of radius 20 cm should stop with its center near X = 160 cm. Keep pressing right and add **W** to slide along the wall and pass its upper end.

| Observation | Check |
| --- | --- |
| The player appears in an empty view | Put a breakpoint after **Spawn World 2D Prefab**. Inspect the returned instance and the selected Prefab asset. |
| The room appears but input does nothing | Verify the possessed Pawn class, the active mapping context, and whether the action's **Triggered** output fires. |
| The player passes through the wall | Check the wall's profile, both bodies' planes, and whether the Pawn's root is the World2D Collision component. |
| The player cannot move anywhere | Check that the large floor Image is set to **NoCollision**. |

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: World Planes](https://github.com/Santuswill/UE_World2D/wiki/World-Planes)
