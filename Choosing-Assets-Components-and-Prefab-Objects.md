[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.5**

## 1.5 · Choosing assets, components and Prefab objects

The first room uses the same texture three times. Its file is a **content asset**. The floor and wall are **objects in a Prefab**, each with its own position, size, tint and collision settings. The player is a **Pawn** whose **components** provide the body, visual, movement and camera. These choices determine where you edit a setting and which game objects share it.

### Choose by what the object needs to do

| You want to… | Start with | Where to put the changing values |
| --- | --- | --- |
| Place a single decorative picture | An Image object in the Prefab | Set the texture, tint, draw size and pivot on the object. |
| Reuse artwork with a shared region or socket setup | A World2D Sprite asset | Define the reusable data on the Sprite and place Sprite objects where needed. |
| Play an ordered set of frames | A World2D Sequence asset | Define frames and timing on the asset. Use a component or Prefab visual for playback. |
| Repeat a background horizontally | A TiledTexture visual | Configure the tile's world size, horizontal repetition and draw limits on the visual. |
| Add a wall matching a rectangular image | An Image with a blocking collision profile | Set the profile on the wall. Its draw rectangle supplies the collision geometry. |
| Create a trigger without visible artwork | A Shaped Area object in the Prefab | Define the area and choose an event trigger. Enable area detection on the entering body. Physical blocking is a separate profile setting. |
| Make part of a room illustration clickable | An Image Region on the parent Image | Paint the region, supply its data, and handle its click event in the Prefab or on the instance. |
| Control a player or run enemy behavior | A Pawn or Actor Blueprint with World2D components | Keep input, health, movement and other per-character state on the instance. |
| Reuse a group of placed objects | A nested Prefab or another spawned Prefab instance | Author the arrangement once and expose the settings that individual placements need. |

（建议配图：横向对照内容浏览器中的纹理或 Sprite 资产、Prefab 内 Wall 的 Details、玩家 Pawn 的组件树；用同一配色标出三处的编辑对象。）

### Decide whether a pickup needs an Actor

A collectible drawn into a room illustration can be an **Image Region**. Its click event already identifies the selected region, so the Prefab can pass that region's data to an inspection panel. A dropped heart that moves independently, detects a touching Pawn, restores health, and disappears is a good candidate for an **Actor Blueprint** with a World2D visual and collision component. The heart's spinning artwork can still be a shared Sequence.

### Trace one change through the room

Choose the wall in `PF_FirstRoom` and change its tint. The floor can keep its own tint even though both use the same texture. Spawn two copies of the Prefab and each starts with the authored wall settings. For a door that can open independently in each room, keep the open state on the corresponding runtime instance or its door Actor. That preserves the asset as the starting definition for the next room.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Return to the Wiki home](https://github.com/Santuswill/UE_World2D/wiki/Home)
