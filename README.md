# EK's Trim Forge 5.4

**A free AI trim sheet and PBR texture maker for game artists, on Windows.**

- Generates tileable trim sheets and full PBR texture sets (colour, height, normal, roughness, metallic, AO)
- Mesh texturing for your own models, including clothing tools
- Stamps: sculpt-style alphas for carving, embossing, seams and zips, or make new ones with AI
- Export presets for **Blender**, **Unreal Engine** and **DayZ**

## What you need

- Windows 10 / 11
- An **NVIDIA graphics card** (the AI runs on your own PC)
- About **20 GB free space** for the AI engine and models, downloaded on first use

## Download

**[Get the latest version here](../../releases/latest)** and download `EKsTrimForge-x.x-Windows.zip`.

Ignore the "Source code" files on the release page. They only contain this page.

## Install

Trim Forge is portable, so there's no installer.

1. Right-click the zip and choose **Extract All**. Put the folder somewhere you can write to with plenty of space, for example `D:\EKsTrimForge` or your Documents folder. Not Program Files.
2. Open the folder and double-click **EKsTrimForge.exe**.
3. If Windows shows **"Windows protected your PC"**, click **More info** → **Run anyway**. This appears because the app is from a small independent developer, not because anything is wrong.

Keep the `_internal` folder next to the exe. The app needs it.

## First-time setup (once)

Press **Generate** or open **Engine settings…**, then:

1. **Install ComfyUI**: the app downloads its own copy (about 2 GB) into an `engine` folder next to the exe.
2. **Download models**: about 16 GB. If a download is interrupted, it carries on where it stopped.
3. **Test engine**: checks everything is ready.

After that the engine runs hidden in the background whenever you generate.

Already use ComfyUI? You can point Trim Forge at your existing models folder, or at a ComfyUI you already have running, and skip the downloads.

## Updating

Extract the newer zip over the old folder. Your `engine` folder and settings stay in place.
