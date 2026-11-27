[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.1**

## 1.1 · Installation and project setup

This guide uses **World2D 0.173.0** with **Unreal Engine 5.8**. The example uses the core World2D plugin. All gameplay in this chapter is authored in Blueprints.

### Install the plugin

1. For a source distribution, start with a blank C++ game project and a working Unreal C++ toolchain. You can also use an existing C++ project. Close that project's editor before installing its plugin files.
2. Place the plugin folder under the project's `Plugins` directory. The descriptor should be at `YourProject/Plugins/World2D/World2D.uplugin`. If you extracted an archive, check for an extra nested `World2D` folder.
3. Generate or refresh the project files and build the project's **Development Editor** target for your platform. On Windows, select **Development Editor** and **Win64**, then build the game project. Open the project with Unreal Engine 5.8.
4. Open **Edit → Plugins**, search for **World2D**, and confirm it is enabled. Enable **Enhanced Input** for the WASD tutorial. Restart the editor if it requests a restart.

If World2D is already installed and compiled for your editor, start at step 4. A Blueprint gameplay project can use a compatible precompiled installation.

（建议配图：并排展示工程的 Plugins/World2D 目录和编辑器 Plugins 窗口中的 World2D 启用状态，突出描述文件的位置。）

### Verify editor integration

1. In the Content Browser, create the folder `Content/FirstRoom`.
2. Open its asset creation menu and find the **World2D Prefab** asset type. Create `PF_FirstRoom` and open it.
3. Add an **Image** from the Prefab editor's object menu. Select it in the Outliner and find **Texture**, **Draw Size**, and **Pivot** in Details. Assign any opaque texture, save the Prefab, close it, and open it again. Keep this Image for the next section.

**Expected result.** The Prefab opens in its own editor. The Image remains in its Outliner after reopening, and its assigned texture is visible in the Prefab viewport.

### If the check fails

| Symptom | First check |
| --- | --- |
| World2D is missing from the Plugins window | Confirm the descriptor path and check which project you opened. |
| Unreal reports a missing or incompatible module | Check the engine version and the first build error for the project's Editor target. |
| The Prefab opens but the Image is blank | Select the Image, assign a texture with visible pixels, and press **Shift+F** with the viewport or Outliner focused. |

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Your First Playable Scene](https://github.com/Santuswill/UE_World2D/wiki/Your-First-Playable-Scene)
