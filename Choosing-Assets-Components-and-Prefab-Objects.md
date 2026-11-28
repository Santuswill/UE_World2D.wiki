[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.5**

## 1.5 · Choosing assets, components and Prefab objects

### A floor and a wall

In `PF_FirstScene`, the floor and wall share one **Texture** asset. Each **Image** in the Prefab has its own size, tint, and collision profile. Change the wall's tint and the floor keeps its color. An Image with **BlockAll** already gives you a solid wall.

### A player

Use a **Pawn** Blueprint for the player. Its World2D components draw the character, move it, and stop it at the wall. Open the Pawn when you want to change how the player moves.

（建议配图：用三张小截图依次标出内容浏览器里的共享纹理、Prefab 里的 Wall、Pawn 里的 Movement 组件。每张圈出读者要点的对象。）

### A pickup

For a heart that drops into the scene, use an **Actor** with a World2D visual and a collision component. When the player overlaps it, restore health and remove that heart. Every heart can share the same spinning **Sequence**.

If the heart is drawn into a background and clicking it just opens a description, add an **Image Region** over it. Put the description in the region's **Data** and read it on click. **Data** uses Unreal's **Instanced Struct**, so you can choose a struct with the fields your item needs. UE 5.8 includes this type even when the legacy **Struct Utils** plugin is off.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Return to the Wiki home](https://github.com/Santuswill/UE_World2D/wiki/Home)
