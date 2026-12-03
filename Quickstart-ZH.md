# First Steps 4.00 玩家指南

进入结构时，First Steps 会显示它的名字。你可以给村庄配一声钟，也能让沙漠神殿播放一段专属短片。[English guide](https://github.com/xiao364/first-step-mod/wiki)

## 安装

在实例的 `mods` 文件夹中替换旧版 First Steps。

| 加载器 | Minecraft 版本 | 需要安装 |
|---|---|---|
| Forge | 1.20 至 1.20.4，以及 1.20.6 | Forge/NeoForge 统一 JAR |
| NeoForge | 1.21 至 1.21.4，以及 1.21.11 | 同一份统一 JAR |
| Fabric | 1.21.6–1.21.10、1.21.11 或 26.x | 对应的 Fabric 版与 Fabric API，Mod Menu 可选 |

## 做一个自己的标题

1. 打开 First Steps 设置，在结构列表中勾选要修改的结构。不勾选时，编辑的是所有结构的默认样式。
2. 进入**个性化**，拖动主标题调整位置。拖青色手柄缩放，拖金色手柄旋转。点选副标题后可以单独编辑。
3. 添加图片、MP4 视频或文字图层，再选择字体或导入 TTF、OTF。在音效面板选择游戏音效，或导入 WAV、MP3、FLAC。最后点**应用**。

## 使用和分享预设

选中结构后，在个性化底栏点**导入配置**，选择 ZIP，预览满意后点**应用**。点**导出配置**可把排版和导入的素材一起分享。[沙漠神殿示例预设](https://github.com/xiao364/first-step-mod/blob/main/docs/release-4.00/沙漠神殿-可导入预设.zip)

**服主用法**　在服务端安装 First Steps，并通过原版服务器资源包分发示例。装有模组的玩家接受资源包后能看到完整媒体，纯原版玩家收到普通标题。如果神殿不触发，请在服务端显式启用 `minecraft:desert_pyramid`，默认的小结构过滤可能会隐藏它。[服务器示例资源包](https://github.com/xiao364/first-step-mod/blob/main/docs/release-4.00/沙漠神殿-服务器资源包.zip)

