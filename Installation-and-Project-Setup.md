[Home](https://github.com/Santuswill/UE_World2D/wiki/Home) › [1. Getting Started](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) › **Section 1.1**

## 1.1 · Installation and project setup

This guide uses **World2D 0.173.0** and **Unreal Engine 5.8**.

### Install and enable World2D

| Distribution | Setup |
| --- | --- |
| Precompiled | Install the build for your engine version and platform, then open your Blueprint or C++ project. |
| Source | Close the editor. Place the plugin at `YourProject/Plugins/World2D/World2D.uplugin`. Generate project files, build the C++ project's **Development Editor** target (**Win64** on Windows), then reopen the project. |

In **Edit → Plugins**, enable **World2D** and **Enhanced Input**. Restart if prompted.

（建议配图：并排展示工程的 Plugins/World2D 目录和编辑器 Plugins 窗口中的 World2D 启用状态，突出描述文件的位置。）

### Verify the installation

1. In the Content Browser, create a **World2D Prefab** named `PF_FirstRoom` under `Content/FirstRoom`.
2. Open it, add an **Image**, and assign an opaque square texture in **Details → Texture**.
3. Save and reopen the Prefab. You should see the image in the viewport. If it is out of view, select it in the Outliner and press **Shift+F**.

[Chapter overview](https://github.com/Santuswill/UE_World2D/wiki/Getting-Started) · [Next: Your First Playable Scene](https://github.com/Santuswill/UE_World2D/wiki/Your-First-Playable-Scene)
