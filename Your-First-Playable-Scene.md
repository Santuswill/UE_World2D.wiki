[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.2**

## 1.2 · Your first playable scene

### Add a floor and a wall

This example uses World2D **0.174.0** or later. You can draw all three shapes with **Draw Size** and **Tint**.

1. In the **Content Browser**, create and open a folder named `FirstScene`. Right-click an empty spot and choose **World2D → World2D Prefab**. Name it `PF_FirstScene`.
2. Double-click `PF_FirstScene`. Click **Prefab Settings** in the top toolbar. In the **Details** panel on the right, expand **Prefab** and set **Plane** to **Top XY** (`TopXY`). This gives you a top-down view.
3. Right-click an empty spot in the **World2D Outliner**. Open **New Object** and click **Image** under **Simple**. Select the new row and press **F2** to name it `Floor`.
4. With `Floor` selected, find **Image** in the right-hand **Details** panel. Leave **Texture** at **None**. Set **Draw Size** to **X = 1000, Y = 600** and **Pivot** to **(0.5, 0.5)**. Click the **Tint** swatch and pick a dark blue. You should see a wide blue rectangle.
5. Click **Prefab Settings** again to clear the selection. Use the same Outliner menu to add a second **Image** named `Wall`. Both names should line up at the same level in the Outliner. Select each row in turn and enter the settings below. Leave **Texture** empty on both.

| Details field | Floor | Wall |
| --- | --- | --- |
| Transform → Location (X, Y, Z) | (0, 0, 0) | (200, 0, 0) |
| Image → Draw Size (X, Y) | (1000, 600) | (40, 220) |
| Image → Pivot (X, Y) | (0.5, 0.5) | (0.5, 0.5) |
| Image → Tint | Dark blue, Alpha 1 | Pale yellow, Alpha 1 |
| Sorting → Layer Name | Background | World |
| Collision → Collision Presets | NoCollision | BlockAll |

If the collision preset is grayed out, turn off **Use Asset Settings** in the **Collision** section first. Above the Prefab viewport, turn on **Collision Shapes**. The pale wall should have a collision outline and the blue floor should have none. Click **Save**.

（建议配图：第一张圈出上栏 Prefab Settings 和右侧 Details → Prefab → Plane 的 Top XY。第二张选中 Floor，保留 Texture 为 None、Draw Size 为 1000 × 600、Tint 色块和蓝色地面。第三张选中 Wall，拍到同级的两个对象、墙的碰撞轮廓和右侧 BlockAll。）

### Make the player

1. In `FirstScene`, create another **World2D Prefab** named `PF_FirstScenePlayer`. Open it and add one **Image** as above. Leave **Texture** empty and **Location** at the origin. Set **Draw Size** to **(40, 40)**, **Pivot** to **(0.5, 0.5)**, **Tint** to bright green, **Layer Name** to **World**, and the collision preset to **NoCollision**. Save the Prefab.
2. In the **Content Browser**, right-click and choose **Blueprint Class → Pawn**. Name it `BP_FirstScenePawn` and double-click it.
3. In the Blueprint's **Components** panel, click **Add** to find each component below. Select the component in the tree to edit its **Details** on the right.

| Component | What to set |
| --- | --- |
| World2D Collision | Drag it onto **DefaultSceneRoot** to make it the root. Set **Transform Plane** to **Top XY**. Expand **Shape**, choose **Circle**, and set its radius to **20**. Set **Collision Presets** to **BlockAllDynamic**. |
| World2D Component | Add it under the collision root and leave its relative **Location** at **(0, 0, 0)**. Set **Animation Mode** to **Direct**, **Source Type** to **Prefab**, and **Prefab** to `PF_FirstScenePlayer`. The green square follows the collision root. |
| World2D Movement | Set **Motion Mode** to **Floating**, **Max Control Speed** to **300**, and **Control Collision Response** to **Slide**. |
| World2D Camera | Set **Plane** to **Top XY** and **Ortho Width** to **1200**. Turn on **Auto Activate When Possessed**. To keep the camera still, turn off **Enable Follow** and **Use Owner Location**. Leave **Camera Center** at **(0, 0)**. |

（建议配图：左图在玩家 Prefab 中显示绿色方块及其 Draw Size、Tint；右图在 Pawn 蓝图中选中 World2D Component，同时露出作为根的 World2D Collision、Source Type = Prefab 和 PF_FirstScenePlayer。）

### Connect WASD

This example uses **Enhanced Input**. If the input asset types are missing, enable it in **Edit → Plugins**.

In the **Content Browser**, right-click and choose **Input → Input Action**. Name it `IA_FirstSceneMove`. Double-click it and set **Value Type** to **Axis2D**. In the same folder, choose **Input → Input Mapping Context** and name it `IMC_FirstScene`. Open it and add four key mappings for `IA_FirstSceneMove`. Expand each key's **Modifiers** list to enter the values below.

| Key | Modifiers, in order | Direction |
| --- | --- | --- |
| D | None | Right (1, 0) |
| A | Negate X | Left (−1, 0) |
| W | Swizzle Input Axis Values (YXZ) | Up (0, 1) |
| S | Negate X → Swizzle Input Axis Values (YXZ) | Down (0, −1) |

Open `BP_FirstScenePawn` and switch to **Event Graph**. Right-click the graph, search for `IA_FirstSceneMove`, and add its input event. Drag **World2D Movement** from **Components** into the graph. Drag from its blue pin and choose **Add Movement Input 2D**. Connect **Triggered** to the white execution input and **Action Value** to **Direction**. Leave **Scale Value** at **1**. Click **Compile**, then **Save**.

（建议配图：左边展开 S 键的两个修饰器，右边放玩家蓝图接线，完整显示 Triggered、Action Value、Direction 和 Target。）

### Start the scene

In the **Content Browser**, create a **Blueprint Class** with **Player Controller** as its parent. Name it `BP_FirstSceneController`. Open its **Event Graph**, drag from **Event BeginPlay**'s white pin, and choose **Sequence**. Connect its two outputs as shown below.

| Output | What to connect |
| --- | --- |
| Then 0 | Call **Add Mapping Context** on the **Enhanced Input Local Player Subsystem**. Use `IMC_FirstScene` with priority **0**. |
| Then 1 | Call **Spawn World 2D Prefab**. Choose `PF_FirstScene`, set **Origin** to **(0, 0, 0)**, and leave **Scale** at **1**. |

（建议配图：展示完整的 BeginPlay 蓝图，让读者能直接看到两条执行线、Mapping Context 和 Prefab 资产。）

1. Compile and save the controller. Create a **Blueprint Class** with **GameModeBase** as its parent and name it `GM_FirstScene`. Open it and click **Class Defaults**. In **Details**, set **Default Pawn Class** to `BP_FirstScenePawn` and **Player Controller Class** to `BP_FirstSceneController`. Compile and save.
2. In the Level Editor, choose **File → New Level → Empty Level**. Drag a **Player Start** from **Place Actors** into the level. Select it and set **Details → Transform → Location** to **(0, 0, 0)**.
3. Open **Window → World Settings**. Set **GameMode Override** to `GM_FirstScene` and save the level as `L_FirstScene`.

### Try it

Press **Play** and click in the viewport. Hold **D** until you reach the wall. Keep holding **D** and press **W** to slide up along it.

| If this happens | Check this first |
| --- | --- |
| The floor and wall are missing | Check the Prefab selected on **Spawn World 2D Prefab**. |
| WASD does nothing | Check the level's **GameMode Override**, then see whether **Triggered** fires on the Pawn. |
| You walk through the wall | Check the wall's **BlockAll** profile and the Pawn's collision root. Both use **Top XY**. |
| You get stuck as soon as you start | Check that the floor uses **NoCollision**. |

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: World Planes](https://github.com/Santuswill/UE_World2D/wiki/World-Planes)
