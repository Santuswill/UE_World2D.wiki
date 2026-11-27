[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.3**

## 1.3 · World planes

Choose a plane before placing the first wall. A World2D position has two components: the first moves right in the selected plane, and the second moves up. The plane determines which Unreal world axes those directions follow.

| Plane | Right | Up | Axis outside the plane | Typical scene |
| --- | --- | --- | --- | --- |
| Top XY | +X | +Y | Z | A room viewed from above |
| Front XZ | +X | +Z | Y | A side-scrolling platformer |
| Right YZ | +Y | +Z | X | A side view built along the world's Y axis |

（建议配图：同一角色在 Top XY、Front XZ、Right YZ 三种视图中的对照图，每格只标屏幕向右和向上的世界轴。）

### Place the same point in three planes

Take a plane position of **(200, 60)**. With the origin at world zero, unit scale, and zero offset along the remaining axis, its Unreal world position is **(200, 60, 0)** in Top XY, **(200, 0, 60)** in Front XZ, and **(0, 200, 60)** in Right YZ. This conversion is useful when a Blueprint node expects a world-space Vector and your input or Prefab layout uses a Vector2D.

### Match the drawing, collision and camera

In the first room, the **Prefab Plane**, the player's **World2D Collision → Transform Plane**, and the **World2D Camera → Plane** all use **Top XY**. If a visual component exposes its own transform plane, match it as well. A movement component with a World2D Collision root takes its effective movement plane from that root. Its **Movement Plane** property supplies the plane for a plain scene root.

For a side-view jump, start with **Front XZ** or **Right YZ**, configure the movement component for **Grounded** motion, and supply a blocking floor. World gravity points down the Z axis. Both side-view planes contain Z, so gravity can pull the character toward the floor. In Top XY, ordinary world-Z gravity has no component along either movement axis. This is why changing **Gravity Scale** alone does not turn a top-down room into a platformer.

### Check a direction before tuning gameplay

Starting at the origin, feed **(1, 0)** into **Add Movement Input 2D**. The player should travel right on screen. In the top-down room, **(0, 1)** should move the player toward the top, along world +Y. If the collision debug outline moves in the expected world direction but the view looks wrong, inspect the active camera's plane before changing the input mappings.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Coordinates, Units, Pivots and Scale](https://github.com/Santuswill/UE_World2D/wiki/Coordinates-Units-Pivots-and-Scale)
