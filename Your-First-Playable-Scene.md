[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.2**

## 1.2 · Your first playable scene

### Add a floor and a wall

In the Content Browser, create a folder named `FirstScene`. Inside it, right-click and create a **World2D Prefab** named `PF_FirstScene`. Open it and choose the **Top XY** plane.

Add two **Image** objects at the top level of the Prefab. Give both the same opaque square texture. Keep the Prefab pivot at the origin and the image pivots at **(0.5, 0.5)**.

| Image | Position | Draw Size | Layer | Tint | Collision profile |
| --- | --- | --- | --- | --- | --- |
| Floor | (0, 0) | (1000, 600) | Background | Dark | NoCollision |
| Wall | (200, 0) | (40, 220) | World | Light | BlockAll |

Turn on **Collision Shapes**. You should see an outline around the wall only. Save the Prefab.

（建议配图：选中 Wall，让画面同时显示地面、墙和墙的碰撞轮廓。保留右侧的 BlockAll 设置，方便读者对照。）

### Make the player

Create a **Pawn** Blueprint named `BP_FirstScenePawn`. Give it these four components.

| Component | What to set |
| --- | --- |
| World2D Collision | Make it the **root**. Choose **Top XY**, a **Circle** with radius **20**, and **BlockAllDynamic**. |
| World2D Component | Attach it to the root at **(0, 0, 0)**. Choose **Direct → Texture** and use the same square texture with a bright tint. Set **World Units**, Draw Size **(40, 40)**, Pivot **(0.5, 0.5)**, layer **World**, and **NoCollision**. |
| World2D Movement | Choose **Floating**. Set **Max Control Speed** to **300** and **Control Collision Response** to **Slide**. |
| World2D Camera | Choose **Top XY** and set **Ortho Width** to **1200**. Turn on **Auto Activate When Possessed**. For a fixed view, turn off **Enable Follow** and **Use Owner Location**, and leave **Camera Center** at **(0, 0)**. |

（建议配图：截取 Pawn 的 Components 树，标出作为根组件的 World2D Collision；用小图展示玩家的方形贴图和居中的圆形碰撞体。）

### Connect WASD

This example uses **Enhanced Input**. If the input asset types are missing, enable it in **Edit → Plugins**.

Create an **Input Action** named `IA_FirstSceneMove` and set its **Value Type** to **Axis2D**. Create an **Input Mapping Context** named `IMC_FirstScene` and map all four keys to that action.

| Key | Modifiers, in order | Direction |
| --- | --- | --- |
| D | None | Right (1, 0) |
| A | Negate X | Left (−1, 0) |
| W | Swizzle Input Axis Values (YXZ) | Up (0, 1) |
| S | Negate X → Swizzle Input Axis Values (YXZ) | Down (0, −1) |

In the Pawn's Event Graph, add the `IA_FirstSceneMove` event. Use the **World2D Movement** component as the target for **Add Movement Input 2D**. Connect **Triggered** to its execution pin and **Action Value** to **Direction**. Leave **Scale Value** at **1**, then compile and save.

（建议配图：左边展开 S 键的两个修饰器，右边放玩家蓝图接线，完整显示 Triggered、Action Value、Direction 和 Target。）

### Start the scene

Create a **Player Controller** Blueprint named `BP_FirstSceneController`. From **Event BeginPlay**, add a **Sequence** with two outputs.

| Output | What to connect |
| --- | --- |
| Then 0 | Call **Add Mapping Context** on the **Enhanced Input Local Player Subsystem**. Use `IMC_FirstScene` with priority **0**. |
| Then 1 | Call **Spawn World 2D Prefab**. Choose `PF_FirstScene`, set **Origin** to **(0, 0, 0)**, and leave **Scale** at **1**. |

（建议配图：展示完整的 BeginPlay 蓝图，让读者能直接看到两条执行线、Mapping Context 和 Prefab 资产。）

1. Create a **GameModeBase** Blueprint named `GM_FirstScene`. Set **Default Pawn Class** to `BP_FirstScenePawn` and **Player Controller Class** to `BP_FirstSceneController`.
2. Create an empty level named `L_FirstScene`. Place a **Player Start** at **(0, 0, 0)**. In **World Settings**, set **GameMode Override** to `GM_FirstScene` and save.

### Try it

Press **Play** and click in the viewport. Hold **D** until you reach the wall. Keep holding **D** and press **W** to slide up along it.

| If this happens | Check this first |
| --- | --- |
| The floor and wall are missing | Check the Prefab selected on **Spawn World 2D Prefab**. |
| WASD does nothing | Check the level's **GameMode Override**, then see whether **Triggered** fires on the Pawn. |
| You walk through the wall | Check the wall's **BlockAll** profile and the Pawn's collision root. Both use **Top XY**. |
| You get stuck as soon as you start | Check that the floor uses **NoCollision**. |

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: World Planes](https://github.com/Santuswill/UE_World2D/wiki/World-Planes)
