[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.5**

## 1.5 · Choosing assets, components and Prefab objects

| Example | Use | What belongs there |
| --- | --- | --- |
| Floor and wall | **Image** objects in the room Prefab | Share one texture asset. Set size, tint, and collision on each Image. The wall can block the player directly. |
| Player | **Pawn** Blueprint with World2D components | The Pawn handles input. Its components provide collision, movement, visuals, and the camera. |
| Dropped heart | **Actor** Blueprint with a World2D visual and collision component | Each heart detects overlap, restores health, and disappears. All hearts can share one spinning **Sequence** asset. |

（建议配图：横向对照内容浏览器中的纹理或 Sprite 资产、Prefab 内 Wall 的 Details、玩家 Pawn 的组件树；用同一配色标出三处的编辑对象。）

If the collectible is painted into a room illustration and only needs a click, use an **Image Region**. Store its description in the region's **Data** and read it in the click event. Give the pickup an Actor when it needs its own movement or gameplay state.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Return to the Wiki home](https://github.com/Santuswill/UE_World2D/wiki/Home)
