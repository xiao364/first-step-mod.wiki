# First Steps 4.00

First Steps shows a title when you enter a Minecraft structure. Give a village a quiet bell or make a desert pyramid play an entire intro.

[中文指南](https://github.com/xiao364/first-step-mod/wiki/Quickstart-ZH) · [What changed in 4.00](https://github.com/xiao364/first-step-mod/blob/main/docs/release-4.00/CHANGELOG_3.00_TO_4.00_EN_ZH.md)

## Install

Replace the old First Steps JAR in your instance’s `mods` folder.

| Loader | Minecraft | Files to install |
|---|---|---|
| Forge | 1.20 through 1.20.4, plus 1.20.6 | First Steps Forge/NeoForge JAR |
| NeoForge | 1.21 through 1.21.4, plus 1.21.11 | The same JAR |
| Fabric | 1.21.6–1.21.10, 1.21.11, or 26.x | Matching Fabric build and Fabric API. Mod Menu is optional. |

## Make your first title

1. Open First Steps settings. In the structure list, select the structure you want to edit. Leave the selection empty to change the default for all structures.
2. Open **Personalization**. Drag the title into place. The cyan corner handle resizes it and the gold handle rotates it. Select the subtitle to edit it separately.
3. Add an image, MP4 video or text layer. Pick a font or import a TTF/OTF. Under sound, choose a Minecraft sound or import WAV, MP3 or FLAC. Click **Apply**.

## Try a preset

Select a structure, open **Personalization → Import**, choose the ZIP and preview it. Click **Apply** to keep it. **Export** saves your design and imported media together. [Desert pyramid preset](https://github.com/xiao364/first-step-mod/blob/main/docs/release-4.00/沙漠神殿-可导入预设.zip)

**For servers:** Install First Steps on the server and distribute the example through Minecraft’s server resource pack setting. Clients with First Steps can play its media after accepting the pack. Vanilla clients receive ordinary titles. If the pyramid stays quiet, explicitly enable `minecraft:desert_pyramid` in the server settings because the default small-structure filter can hide it. [Example server resource pack](https://github.com/xiao364/first-step-mod/blob/main/docs/release-4.00/沙漠神殿-服务器资源包.zip)

