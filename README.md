# ds-vr — Dead Space (2008) in VR · alpha for Linux

A VR mod for the original **Dead Space** (2008, Steam app 17470), played through
**SteamVR on Linux** (Steam + Proton). You play in first person: you look around
with your head, hold a gun in each hand, grab and throw things, and use stasis and kinesis
from your palms. Isaac's own arms follow your controllers. The game's holograms stay holograms.

> **Alpha.** It has been played on one PC (AMD GPU, Proton, SteamVR, Valve
> Index controllers and the Steam Frame). Expect bugs. It's not
> affiliated with EA or Motive.

## Download

Get `ds-vr-0.2.3-alpha-x86_64.AppImage` from the
[Releases](https://github.com/Mortygotvr/deadspace-vr/releases) page and
follow the steps below.

## What you need

- Dead Space (2008) on Steam, running under Proton.
- SteamVR, with a headset and two tracked controllers.
- On Windows, use the Windows release instead (`install.exe`, latest for
  Windows: 0.2.2-alpha); its README is in `ds-vr-<version>-windows.zip`.

## Install

The mod is one file, `ds-vr-<version>-x86_64.AppImage`, with everything it
needs inside (the extractor's own Python too: nothing else to install).

1. Close the game.
2. Make the AppImage executable (Properties › Permissions, or
   `chmod +x ds-vr-*.AppImage`) and run it (double-click opens it in a
   terminal). It finds the game in your Steam libraries (otherwise it asks,
   or give its folder: `./ds-vr-*.AppImage --dir "/path/to/Dead Space"`),
   copies the mod in, then makes your hands and the holsters' guns from your
   own game (see below). Run it again to update; it asks.
3. In Steam, right click Dead Space › Properties › Launch options:

   ```
   WINEDLLOVERRIDES="d3d9=n,b" %command%
   ```

4. In the game's own options, play **windowed** with **VSync off** (the mod
   paces frames to your headset).
5. Valve Index controllers: with SteamVR closed, run
   `./ds-vr-*.AppImage --steamvr-binding` once (A/B as buttons, trackpads off, grip at 30%). Other controllers use
   SteamVR's defaults.

Optional, if the view stutters: give SteamVR's compositor the priority it asks
for (one time, needs your password):

```
sudo setcap CAP_SYS_NICE=eip ~/.local/share/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher
```

To remove the mod: `./ds-vr-*.AppImage --uninstall`, and clear the launch
option. `--help` lists every option; `--copy-files <folder>` copies this
README, the OBS and Theater files, the controls picture and the licences out
of the AppImage.

## Playing

Start SteamVR, then the game. Menus, loading screens and videos show on a
floating screen; in a level you're in Isaac's body. When a level has loaded,
the view centers on you: face the way you want to play.

### Controls

Each hand is its own: what a button does depends on whether that hand holds
a gun. The same as a picture: `controls.png` (from `--copy-files`).

| Control | Empty hand | Gun in that hand |
|---|---|---|
| Left stick | Walk · click: run | |
| Right stick | Turn ← → · ↑ jump (zero-G) · ↓ heal · click: crouch | |
| Left A, right A | Accept, interact | Reload |
| Left B | Locator · held: system menu | Alternate fire |
| Right B | Stomp | Alternate fire |
| Left trigger | Kinesis from the palm | Fire |
| Right trigger | Stasis from the palm | Fire |
| Grips | Grab, throw | Holster / draw |
| Right stick click, held 1 s | **VR settings menu** | |

- **Guns** sit in holsters on your body: reach there with a grip to draw
  one, let go there to put it back. One gun in each hand works.
- **Grab** crates, items and limbs; open the hand mid-swing to throw. Swing
  a gun or a held object into a monster to hit it.
- **Your RIG** is the disk on your left forearm: map, inventory, health,
  stasis and air. Point at it with the other hand; its grip or trigger
  presses.
- **The store** opens as three windows on the RIG (shop, inventory, safe):
  carry items between them with your grip, then CONFIRM.

### System menu

Hold **left B**. It opens on the RIG and the world keeps running: RESUME,
VR MENU, SAVES (quick saves), RECENTER, QUIT (to the game's menu or to the
desktop).

### Saving

Save stations work as in the game. Quick save anywhere with **F5** (or SAVES
› quick save); **F8** loads the last one, or pick one in SAVES.

### VR settings menu

Hold the right stick click for a second. Right stick up/down picks a line,
left/right changes it, right B closes.

- **Graphics**: resolution (VR 75–150% of what SteamVR recommends; apply
  with right A), depth stereo and its focus distance, anti-aliasing (FXAA,
  SMAA), upscaling (AMD FSR 1), frame cap, and the desktop view (the game on
  your monitor while you play: off if nobody watches).
- **Comfort**: smooth or snap turning, turn speed, snap angle, walk
  smoothing, head bob filter, zero-G turning, swapped sticks, holster side,
  set hips (hands on your hips, A), the asteroid cannon's invert, menu size,
  throwing guns, the disk's light.
- **Cheats**: infinite health, stasis or credits, health or air to 1,
  monster hitboxes.
- **Spawning**: spawn one of the game's monsters behind you, in front of
  you or out of the nearest vent, and remove the ones you spawned. A monster
  can be spawned once it has been met in the game (bosses only in their own
  level). The twitcher and the guardian are in the list.
- **Unfinished**: work in progress (foveated rendering, hologram culling,
  the Avocado of Death).

Settings are kept in `ds-vr.cfg` in the game folder.

### Tuning console (optional)

`./ds-vr-*.AppImage --console` is a desktop window with every setting as a slider; changes
apply live while the game runs. Note that clicking it takes focus from the
game, which then pauses.

## Stream overlay (OBS, with Theater Scene)

`obs/deadspace_rig.rhai` (`--copy-files` gets it out of the AppImage) shows Isaac's health and stasis on stream, in the
game's hologram look, with a flash and a number on each hit or heal. It's a
source for the [Theater Scene](https://github.com/Mortygotvr/Theater-Scene)
OBS plugin:

1. Copy it into Theater Scene's `filters` folder
   (`%APPDATA%\obs-studio\plugin_config\theater-scene\filters\` on Windows),
   then restart OBS once. **⚕ Dead Space RIG** is now in OBS's sources.
2. The mod sends the game's data to the Theater relay (Theater Reader, port
   41837) on its own. If OBS runs on another PC, set the relay to accept
   your network in Theater Reader, then type that PC's IP in
   the console › **Relay address** › **Apply** (applied at once and
   kept). Or add a line `relay_host <that PC's IP>` to `ds-vr.cfg`.

The same data is also on `ws://127.0.0.1:47601` (JSON messages), for any
other overlay or tool, and for **haptic vests**: hits with their strength,
grabs (and by which monster), death, a heartbeat at low health, items used.
It also carries Isaac's position and status, his inventory and safe, his
weapons, the loot and creatures around him and the store, and it takes
commands: spawn a monster, give ammo, health, air, credits or treasure.
The messages are described in `feed.md` (also from `--copy-files`), so anyone
can write a program for their own vest or stream tool.

## Your hands and the holsters' guns

The mod draws Isaac's own hands and forearms at your controllers, and the
guns as holograms on the holsters. These are the game's own models, so they
aren't in this package: they're made from your copy of the game, once, by
the extractor, inside the AppImage, which runs it when it installs (files
already there are kept). To make them again:

    ./ds-vr-*.AppImage --extract

`--suit 1` to `--suit 5` or `--suit marine` picks the suit the hands come
from (2 by default), at the install or with `--extract`. The hands' textures
are sharpened with Real-ESRGAN (inside the AppImage, needs Vulkan).

## Known issues

- Spawning a boss (the HiveMind) outside its level switches the view to flat
  and crashes the game.
- A spawned twitcher has its footsteps but not its scream.
- Loading a quick save (F8, or Continue) puts you at the save's own place in
  the level, not always exactly where you saved.
- The image can feel a bit heavy when the GPU is near its limit (SteamVR
  then drops to a lower frame rate).
- If the GPU ever crashes while loading at some resolution, go back to
  2560 × 1920 (edit `game_width` / `game_height` in `ds-vr.cfg`).

## When something goes wrong

The log is `deadspace_vr.log` in the game folder (earlier runs in `logs/`).
Please share the log with your bug report.

## Credits

- **ReverseEngineeringGamer**, whose first-person Cheat Engine table and notes
  showed where the game keeps its camera, holograms and more.
- Valve's OpenVR (`openvr_api.dll`, BSD license, see `LICENSE-openvr`).
- DXVK, through Proton.
- SMAA and AMD FidelityFX FSR 1 (see `LICENSE-smaa` and `LICENSE-fsr`).
- Real-ESRGAN by Xintao Wang and contributors, which sharpens the hands'
  textures (the realesrgan-x4plus model, BSD 3-Clause; realesrgan-ncnn-vulkan,
  MIT; built on Tencent's ncnn, BSD 3-Clause; see `LICENSE-realesrgan*` and
  `LICENSE-ncnn`): <https://github.com/xinntao/Real-ESRGAN>.
- Python (PSF License, `LICENSE-python`), from python-build-standalone, runs
  the extractor.
- The AppImage runtime (MIT; with musl, libfuse LGPL 2.1, squashfuse and
  zstd: `LICENSE-appimage-runtime`).
