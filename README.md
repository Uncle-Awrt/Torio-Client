<p align="center"><img width="96" alt="TorioGhost Client" src="https://torioghost.net/images/icon.png" /></p>

# TorioGhost Client

A lightweight external ghost client for **Minecraft Bedrock Edition**.
**Supported versions: v26.30 – v26.71**

> **Not a DLL client.** Most Bedrock clients inject a DLL into Minecraft and run inside the game. TorioGhost Client works a different way: it runs as its own program, outside the game, and injects no DLL.

[![GitHub Downloads (total)](https://img.shields.io/github/downloads/Uncle-Awrt/Torio-Client/total?color=pink)](https://github.com/Uncle-Awrt/Torio-Client/releases/latest)
[![GitHub Stars](https://img.shields.io/github/stars/Uncle-Awrt/Torio-Client?color=pink)](https://github.com/Uncle-Awrt/Torio-Client/stargazers)
[![Discord](https://img.shields.io/discord/1447408228798304359?logo=discord&label=Discord&color=5865f2)](https://discord.gg/xq8sWQhuXG)
[![Website](https://img.shields.io/badge/Website-torioghost.net-F25278)](https://torioghost.net)
[![Download](https://custom-icon-badges.demolab.com/badge/-Download-F25278?logo=download&logoColor=white)](https://github.com/Uncle-Awrt/Torio-Client/releases)

<p align="center">
  <img width="49%" alt="GUI window over Minecraft, showing Combat modules" src="https://torioghost.net/images/gui_window.webp" />
  <img width="49%" alt="Click GUI with Combat, Movement, Visual, Utility and Client panels" src="https://torioghost.net/images/gui_ingame.webp" />
</p>

## Links

- 🌐 **Website:** https://torioghost.net
- 💬 **Discord** (announcements, support, feedback): https://discord.gg/xq8sWQhuXG
- 🔗 **Source (C++):** not public until a stable release

## Getting Started

1. Download `TorioClient.exe` from the newest release on the [Releases page](https://github.com/Uncle-Awrt/Torio-Client/releases).
2. Start Minecraft Bedrock, then start TorioGhost Client.
3. The connect screen finds the game and checks its version. Once loaded, open the GUI with your GUI key.

Running an unsupported version? The built-in **Version Switcher** installs a supported one without a third-party launcher.

## Highlights

- **External, not a DLL client**: unlike most Bedrock clients, it runs outside the game instead of being injected into it.
- **103 modules** across Visual, HUD, Combat, Movement and Utility. Almost all can have their own keybind.
- **In-game overlay or separate window**: Modern GUI, DropDown ClickGUI and Glass Mode (acrylic blur).
- **Two ways to draw visuals**: **External** on a window above the game, or **In-game** in the game's own picture.
- **HUD Editor**: move and resize Array List, Watermark, Target HUD, Keystrokes and more on screen.
- **42 client-side cosmetics** with live preview: capes, wings, hats, pets and effects. Make a cape of your own from an image or by drawing it.
- **Pack Changer**: switch texture packs while you play.
- **Config profiles**: create, switch, import and reset. **Server Profiles** switch to the right one when you join a server.
- **10 languages**: English, 日本語, 简体中文, 한국어, Русский, Українська, Deutsch, Español, Français and Português (Brasil).
- **Stream Hide, Process Disguise and Self Destruct** for a clean screen and a clean exit.

## Modules

| Category | Modules |
|---|---|
| **Visual (25)** | ESP, Name Tag, Tracers, Block ESP, Item ESP, Item Physics, Trajectories, Target Aura, Hand Chams, View Model, Crosshair, Fullbright, Motion Blur, Zoom, Free Look, Freecam, Behind You, Mongraal Resolution, No Cam Reset, Anti Effects, Ambience, Emote, Name Spoofer, Murder Mystery, Hide And Seek Helper |
| **HUD (17)** | Array List, Custom Watermark, Notifications, Info HUD, Target HUD, Armor HUD, Potion HUD, Item Counter, Inventory View, Custom Hotbar, Keystrokes, Keybind List, Player List, Radar, Coordinates, Media Overlay, Duck Overlay |
| **Combat (25)** | Reach, Hitbox, Auto Clicker, Double Clicker, Trigger Bot, Aim Assist, Sticky Aim, Silent Aura, Back Track, Ghost Hand, Auto Critical, Auto Mace, Spear Macro, Shield Breaker, Auto Totem, Refill, Auto Crystal, Anchor Macro, Auto Throw, Bow Aimbot, Pearl Aimbot, Auto Rod, No Use Delay, Friends, Teams |
| **Movement (16)** | Toggle Sprint, Velocity, Jump Reset, Auto Block Reset, W-Tap, Auto Stap, Auto Strafe, Air Acceleration, Timer, Clutch, Pearl Clutch, Icy Bridge, Safe Walk, No Slowdown, No Jump Delay, Air Stuck |
| **Utility (20)** | Pack Changer, Auto Requeue, Fake Lag, Blink, Fast Item, Auto Tool, Auto Armor, Auto MLG, Auto Fish, Chest Stealer, Ore Miner, Bed Breaker, Auto 360, Discord Presence, Toggle Sounds, Device ID Spoofer, Reach Display Spoof, Stream Hide, Process Disguise, System Tray |

## Cosmetics

Client-side only (only you see them), each with a live preview in the Cosmetics tab.

| Category | Cosmetics |
|---|---|
| **Capes (13)** | Custom Cape, Torio Cape, 鳥男 Cape, Aurora Cape, Galaxy Cape, Neon City Cape, Matrix Cape, Koi Pond Cape, Citron Cape, Camo Cape, Boop Duck Cape, Gr3nja Cape, YES SIR DADDY Cape |
| **Back (6)** | Dragon Wings, Fairy Wings, Mini Angel Wings, Jetpack, Flame Sword, Cat Tail |
| **Hats (11)** | China Hat, Halo, Cat Ears, Fox Mask, VR Goggles, Ushanka, Turkey Hat, Torio Bandana, Rubber Duck, Poop, Gr3nja |
| **Pets (5)** | Torio Pet, Slime, Pit Bull, Gr3nja Cat, Gr3nja Buddy |
| **Effects (7)** | Player Trail, Jump Circle, Hit Particles, Magic Circle, Emote Props, Cat Footprints, Duck Footprints |

See the [changelog](https://github.com/Uncle-Awrt/Torio-Client/releases) for what each release adds.

## Screenshots

### GUI: solid or glass

<table>
  <tr><th></th><th>Solid</th><th>Glass</th></tr>
  <tr>
    <td><b>Window</b><br>One window, every module</td>
    <td><img alt="Solid-mode GUI window over Minecraft" src="https://torioghost.net/images/gui_window.webp" /></td>
    <td><img alt="Glass-mode GUI window over Minecraft" src="https://torioghost.net/images/gui_glass_window.webp" /></td>
  </tr>
  <tr>
    <td><b>Click GUI</b><br>Every category open at once</td>
    <td><img alt="Solid-mode click GUI" src="https://torioghost.net/images/gui_ingame.webp" /></td>
    <td><img alt="Glass-mode click GUI" src="https://torioghost.net/images/gui_glass_clickgui.webp" /></td>
  </tr>
  <tr>
    <td><b>External</b><br>Or keep it out of the game</td>
    <td><img alt="Solid-mode GUI window next to the Minecraft window" src="https://torioghost.net/images/gui_external_side.webp" /></td>
    <td><img alt="Glass-mode GUI window next to the Minecraft window" src="https://torioghost.net/images/gui_external_side_glass.webp" /></td>
  </tr>
</table>

### Features

<table>
  <tr>
    <td width="50%"><b>HUD Editor</b>: move and resize every HUD element on screen.<br><img alt="HUD editor" src="https://torioghost.net/images/hud_editor.webp" /></td>
    <td width="50%"><b>Emotes</b>: 30 emotes from one wheel.<br><img alt="Emote wheel open over the game" src="https://torioghost.net/images/emote_wheel.webp" /></td>
  </tr>
  <tr>
    <td><b>Cosmetics</b>: hats, capes, wings and pets. Only you see them.<br><img alt="Player wearing the 鳥男 cape, a headband and a shoulder pet" src="https://torioghost.net/images/cosmetics.webp" /></td>
    <td><b>Version Switcher</b>: install any supported version from the connect screen.<br><img alt="Switch Minecraft Version screen" src="https://torioghost.net/images/version_switcher.webp" /></td>
  </tr>
</table>

## History

TorioGhost Client moved from **Python 3.11** to **WPF (C#)** in v1.2.0-beta.1, and was rewritten in **C++** in v2.5.0-beta.1 for a smaller download and better performance. It targets v26+ only.
The Python version (up to [v1.1.0-beta.3](https://github.com/Uncle-Awrt/Torio-Client/releases/tag/v1.1.0-beta.3)) is no longer maintained; its source is at https://github.com/kukentyan/torio-master.

<details>
<summary>Python version screenshots</summary>

<p align="center">
  <img width="49%" alt="Python version: Player modules" src="https://raw.githubusercontent.com/Uncle-Awrt/Torio-Client/main/images/player_modules3.png" />
  <img width="49%" alt="Python version: Visual modules" src="https://raw.githubusercontent.com/Uncle-Awrt/Torio-Client/main/images/visual_modules7.png" />
  <img width="49%" alt="Python version: Combat modules" src="https://raw.githubusercontent.com/Uncle-Awrt/Torio-Client/main/images/combat_modules5.png" />
  <img width="49%" alt="Python version: Movement modules" src="https://raw.githubusercontent.com/Uncle-Awrt/Torio-Client/main/images/movement_modules5.png" />
  <img width="49%" alt="Python version: Misc modules" src="https://raw.githubusercontent.com/Uncle-Awrt/Torio-Client/main/images/misc_modules6.png" />
</p>

</details>

## ⚠️ Disclaimer

Use this software at your **own risk**. The developer is **not responsible** for any issues, penalties or data loss caused by using it.

## 📄 License

Licensed under [CC BY-NC 4.0](https://github.com/Uncle-Awrt/Torio-Client/blob/main/LICENSE). You may share and adapt it for non-commercial purposes with appropriate credit.
