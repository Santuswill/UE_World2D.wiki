[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.4**

## 1.4 · Choosing Assets, Components and Prefab Objects

### A floor and a wall

Open `PF_FirstScene` and select `Wall` in the **World2D Outliner**. This **Image** object stores the wall's **Draw Size** and **Tint**. Its `BlockAll` collision preset makes the wall solid.

> [!TIP]
> Change the wall’s **Tint** in **Details**. The wall changes color and the floor keeps its original tint. Each Image object stores its own settings.

### A player

Open `BP_FirstScenePawn`. To change the green square's size or color, select **World2D Component** in **Components** and edit **Draw Size** or **Tint** in **Details**. To change how fast it moves, select **World2D Movement** and edit **Max Control Speed**.

（建议配图：并排展示两处操作。左侧在场景 Prefab 中选中 Wall，圈出 Tint；右侧在 Pawn 蓝图中选中 World2D Movement，圈出 Max Control Speed。）

### A pickup

For a heart that drops into the scene, use an **Actor** with a World2D visual and a collision component. When the player overlaps it, restore health and remove that heart. Every heart can share the same spinning **Sequence**.

If the heart is drawn into a background and clicking it just opens a description, add an **Image Region** over it. Put the description in the region's **Data** and read it on click. **Data** uses Unreal's **Instanced Struct**, so you can choose a struct with the fields your item needs. UE 5.8 includes this type even when the legacy **Struct Utils** plugin is off.

[Previous: World Planes and Coordinates](https://github.com/Santuswill/UE_World2D/wiki/World-Planes-and-Coordinates) · [Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Return to the Wiki home](https://github.com/Santuswill/UE_World2D/wiki/Home)
