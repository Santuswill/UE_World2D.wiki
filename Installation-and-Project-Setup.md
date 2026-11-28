[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.1**

## 1.1 · Installation and project setup

These steps are for Unreal Engine 5.8.

### Install World2D

1. Close the editor. Open the folder that contains your `.uproject` file.
2. Copy the `World2D` folder into `Plugins`. If your project has no `Plugins` folder, create one. The file should now be at `YourProject/Plugins/World2D/World2D.uplugin`.
3. Double-click the `.uproject` file. If Unreal asks to rebuild the plugin, click **Yes**. A source build needs the Unreal C++ toolchain.
4. In **Edit → Plugins**, check that **World2D** is enabled. Restart if prompted.

To check the installation, right-click an empty spot in the **Content Browser**. Look for **World2D** in the menu.

（建议配图：左图展开工程目录，在同一层看到 .uproject 和 Plugins，并展开到 World2D.uplugin；右图圈出内容浏览器空白处右键菜单中的 World2D。）

### Which plugins does World2D use?

Unreal enables these dependencies with World2D. Keep **Procedural Mesh Component** enabled for the game. The editor also uses **Data Validation** to check assets and **Toolset Registry** for its MCP tools.

### Find the project settings

Open **Edit → Project Settings → Plugins → World2D**. Under **Layers → Layer Groups**, expand **Default** to see the **Background** and **World** layers used in the next section. The defaults work for your first scene.

（建议配图：左侧选中 Plugins 下的 World2D，右侧展开 Layers → Layer Groups → Default，圈出 Background 和 World。）

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Your First Playable Scene](https://github.com/Santuswill/UE_World2D/wiki/Your-First-Playable-Scene)
