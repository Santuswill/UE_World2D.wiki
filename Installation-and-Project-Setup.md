[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.1**

## 1.1 · Installation and project setup

These steps are for Unreal Engine 5.8.

### Install World2D

> [!IMPORTANT]
> If you are installing the source ZIP, install the Unreal C++ toolchain before opening the project. Unreal uses it to compile the plugin.

1. Close the editor. Open the folder that contains your `.uproject` file.
2. Copy the `World2D` folder into `Plugins`. If your project has no `Plugins` folder, create one. The file should now be at `YourProject/Plugins/World2D/World2D.uplugin`.
3. Double-click the `.uproject` file. If Unreal asks to rebuild the plugin, click **Yes**.
4. In **Edit → Plugins**, check that **World2D** is enabled. Restart if prompted.

> [!TIP]
> Right-click an empty spot in the **Content Browser**. If **World2D** appears in the asset menu, the editor has loaded the plugin.

（建议配图：左图展开工程目录，在同一层看到 .uproject 和 Plugins，并展开到 World2D.uplugin；右图圈出内容浏览器空白处右键菜单中的 World2D。）

### Which plugins does World2D use?

Unreal enables three plugins with World2D.

- **Procedural Mesh Component** gives World2D components the mesh they draw at runtime.
- **Data Validation** lets the editor check World2D assets for setup errors.
- **Toolset Registry** makes World2D’s editor tools available through MCP.

**Instanced Struct** (`FInstancedStruct`) lets each Prefab object store its own kind of **Data**. For example, a pickup can store an item name and a quantity. UE 5.8 includes the type and its editor picker, so you can leave the legacy **Struct Utils** plugin off.

### Find the project settings

Open **Edit → Project Settings → Plugins → World2D**. The defaults work for your first scene.

- **Layers** — Choose what draws in front and how each layer scrolls as the camera moves. The first scene uses **Background** and **World** in the **Default** layer group.
- **Lighting** — Set the default lighting for a scene and the maximum lighting resolution for games and previews.
- **Highlight** — Choose the outline styles objects can use when highlighted.
- **Collision** — Set the grid cell size World2D uses to find nearby collision shapes.
- **Picking** — Set the grid cell size World2D uses to find selectable objects under the pointer.
- **Map View** — Set up map presets and the grid used to find objects in a map view.
- **Instances** — Choose when managed objects load or unload and how much of that work can happen per frame.
- **Tile Editor** — Change the spacing, color, and thickness of the tile editor’s grid lines.
- **Fallback** — Choose the axis World2D sorts objects along when their layer name has no sorting rule.

（建议配图：左侧选中 Plugins → World2D，右侧保留九个分类标题；只展开 Layers → Layer Groups → Default，标出下一节会用到的 Background 和 World。）

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Your First Playable Scene](https://github.com/Santuswill/UE_World2D/wiki/Your-First-Playable-Scene)
