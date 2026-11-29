# LOTRO Imito 1.0.2 - Quick Fix

- Camera movement now combines high-rate touch samples before sending them to the game, preserving the complete turn while reducing input overhead when using the joystick and camera together.
- Problem reports now include recent game frame timings, free RAM, memory pressure, battery temperature and thermal status, plus the Vulkan driver and display-fitted resolution.
- HD resolution fitted to your display and the Low graphics defaults from 1.0.1 remain in place.

This update targets the reported movement/camera stutter. The result on the reporting Motorola Edge 70 Max is not yet verified. If stuttering continues, use **Settings → Report a problem** just after it happens so the new measurements are included.

---

# LOTRO Imito 1.0.1

- Reduced unnecessary Touch UI redraws when moving with the joystick and rotating the camera together.
- Fixed texture quality being reset to **Very High** at every launch. Your chosen quality now stays saved.
- Graphics are set to **Low** once on the first launch after this update. Later changes made in the game are preserved.
- The default remains **HD resolution fitted to your display**. HD texture files remain available if you choose to increase quality.

The Motorola Edge 70 Max performance report is still under investigation; these changes have not yet been verified on that device.

[Report a problem](https://github.com/MrAnonymz/LOTRO-Imito/issues/new/choose) if the issue continues, or use **Settings → Report a problem** in the app.

---

# LOTRO Imito 1.0.0

**Your Middle-earth. Your character. Now on Android.**

Play **The Lord of the Rings Online** on your Android phone or tablet with **Imito Touch UI**. Sign in to your own account and play your existing characters through the official LOTRO launcher. No PC is needed while playing.

**[Download LOTRO Imito APK](https://github.com/MrAnonymz/LOTRO-Imito/releases/download/v1.0.0/LOTRO-Imito.apk)**

## Requirements

- **Android 12 or newer**, an ARM64 processor and 64-bit Android.
- A compatible **Vulkan GPU** and **4 KB Android memory pages**.
- **6 GB RAM recommended.** 4 GB may work, but has not been tested.
- Allow **60 GB of free storage** for setup with HD textures, plus room for updates.
- Your own LOTRO account and an internet connection.

LOTRO shares the graphics compatibility code from WoW Imito's 64-bit runtime and checks the system driver or a suitable bundled Turnip/PanVK driver. It still requires a working Vulkan path; the OpenGL/VirGL fallback used by older WoW clients is not available in this build.

The official launcher is included. **The game and HD textures are downloaded separately.** Performance depends on your device and the scene.

## Start playing

1. Install the APK, choose your language and follow the short introduction.
2. Tap **PLAY**. The ready-to-use official launcher downloads the game, HD textures and updates.
3. Already have LOTRO on PC? Copy the complete installation anywhere on your phone or SD card and allow storage access. The app finds it automatically. **Game files → Choose client** also lets you search again or select a folder manually; existing files are reused.
4. Sign in, choose your world and enter with your character. If controls are missing on your first visit to a world, tap **Enable Touch UI**. Later visits load it automatically.

Downloads and the game can keep running while you use another app. Keep LOTRO Imito running.

## Imito Touch UI

- **Movement and menus:** touch joystick, swipe camera, pinch zoom, target, jump, walk/run, autorun, map, bags and a menu of LOTRO shortcuts, including quests, skills, crafting, social features, instances and the Store.
- **Three skill pages:** tap the page control to cycle **A → B → C**. Each page supports **11 skill slots**; enable the optional second row in Touch UI settings. Food and item slots switch with the selected page too.
- **Real skill descriptions:** an empty skill slot opens the game's Skills window. Hold and drag skills or items into touch slots; assignments are saved per character. Original game-bar assignments are not imported automatically.
- **Extra bars:** optional native bars **4 and 5**, centered at the top and bottom of the screen, are off by default. Enable them in the game's settings and assign skills or items by dragging.
- **Your layout:** move and resize touch controls, change all skill or item slot sizes together, and save a layout for each character.
- **Chat and items:** scrollable chat history, a compact pinnable chat view, channel selection, keyboard entry and item links from bags or equipment. The original chat remains available.
- **XP progress:** a movable, resizable XP bar with current / required XP and remaining XP on tap. Current XP refreshes when the game reports an XP gain; `?` means not yet known and `~` marks the last saved value.
- **Touch guide:** replay the controls tutorial, with highlights following your current layout. Two-finger scrolling works in supported game lists and longer text panels.

## App features

- **HD textures enabled**, with a display-shaped HD game resolution by default and adjustable resolution settings.
- **Eco mode:** choose **30, 40, 50 or 60 FPS**. **40 FPS is recommended** to reduce heat and battery use; normal mode has separate frame-limit options.
- **11 languages:** English, German, Czech, Polish, Russian, Italian, Spanish, Simplified Chinese, Japanese, Turkish and Arabic for the app, touch controls, tutorials and patch notes.
- **In-app updates** and patch notes available by tapping the app name/version.
- **Settings → Report a problem:** send device and game details with your description and open the resulting GitHub report.

## Gameplay screenshots

![LOTRO Imito — Targeting and chat](https://github.com/MrAnonymz/LOTRO-Imito/blob/d7db1102bc096ae7b3a22ef216b2e9df21336953/assets/screenshots/gameplay-01.png?raw=true)

![LOTRO Imito — Exploring Middle-earth](https://github.com/MrAnonymz/LOTRO-Imito/blob/d7db1102bc096ae7b3a22ef216b2e9df21336953/assets/screenshots/gameplay-02.png?raw=true)

![LOTRO Imito — Travel destinations](https://github.com/MrAnonymz/LOTRO-Imito/blob/d7db1102bc096ae7b3a22ef216b2e9df21336953/assets/screenshots/gameplay-03.png?raw=true)

**[Learn more](https://github.com/MrAnonymz/LOTRO-Imito#readme)** · **[Report a problem](https://github.com/MrAnonymz/LOTRO-Imito/issues/new/choose)**
