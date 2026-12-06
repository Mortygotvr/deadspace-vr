# ds-vr — Dead Space (2008) in VR · alpha for Linux

A VR mod for the original **Dead Space** (2008, Steam app 17470), played through
**SteamVR on Linux** (Steam + Proton). You play in first person: you look around
with your head, hold a gun in each hand, grab and throw things, and use stasis and kinesis
from your palms. Isaac's own arms follow your controllers. The game's holograms stay holograms.

> **Alpha.** It has been played on one PC (AMD GPU, Proton, SteamVR, Valve
> Index controllers and the Steam Frame). Expect bugs. It's not
> affiliated with EA or Motive.

## Download

Get `ds-vr-0.2.0-alpha-linux.tar.gz` from the
[Releases](https://github.com/Mortygotvr/deadspace-vr/releases) page, extract
it, and follow the steps below from the extracted folder.

## What you need

- Dead Space (2008) on Steam, running under Proton.
- SteamVR, with a headset and two tracked controllers.
- On Windows, use the separate Windows package (`ds-vr-<version>-windows.zip`,
  untested so far).

## Install

1. Close the game.
2. Run `./install.sh` from this folder. It finds the game in your Steam
   libraries; otherwise give its folder: `./install.sh "/path/to/Dead Space"`.
3. In Steam, right click Dead Space › Properties › Launch options:

   ```
   WINEDLLOVERRIDES="d3d9=n,b" %command%
   ```

4. In the game's own options, play **windowed** with **VSync off** (the mod
   paces frames to your headset).
5. Valve Index controllers: with SteamVR closed, run `./steamvr-binding.sh`
   once (A/B as buttons, trackpads off, grip at 30%). Other controllers use
   SteamVR's defaults.

Optional, if the view stutters: give SteamVR's compositor the priority it asks
for (one time, needs your password):

```
sudo setcap CAP_SYS_NICE=eip ~/.local/share/Steam/steamapps/common/SteamVR/bin/linux64/vrcompositor-launcher
```

To remove the mod: `./uninstall.sh`, and clear the launch option.

## Playing

Start SteamVR, then the game. Menus, loading screens and videos show on a
floating screen; in a level you're in Isaac's body. When a level has loaded,
the view centers on you: face the way you want to play.

### Controls

Each hand is its own: what a button does depends on whether that hand holds
a gun. The same as a picture: `controls.png` in the package.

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
- **Spawning**: spawn one of the game's monsters behind you or in front of
  you, and remove the ones you spawned. A monster can be spawned once it has
  been met in the game (bosses only in their own level).
- **Unfinished**: work in progress (foveated rendering, hologram culling,
  the Avocado of Death).

Settings are kept in `ds-vr.cfg` in the game folder.

### Tuning console (optional)

`./ds-vr-console` is a desktop window with every setting as a slider; changes
apply live while the game runs. Note that clicking it takes focus from the
game, which then pauses.

## Stream overlay (OBS, with Theater Scene)

`obs/deadspace_rig.rhai` shows Isaac's health and stasis on stream, in the
game's hologram look, with a flash and a number on each hit or heal. It's a
source for the [Theater Scene](https://github.com/Mortygotvr/Theater-Scene)
OBS plugin:

1. Copy it into Theater Scene's `filters` folder
   (`%APPDATA%\obs-studio\plugin_config\theater-scene\filters\` on Windows),
   then restart OBS once. **⚕ Dead Space RIG** is now in OBS's sources.
2. The mod sends the game's data to the Theater relay (Theater Reader, port
   41837) on its own. If OBS runs on another PC, set the relay to accept
   your network in Theater Reader, then type that PC's IP in
   `./ds-vr-console` › **Relay address** › **Apply** (applied at once and
   kept). Or add a line `relay_host <that PC's IP>` to `ds-vr.cfg`.

The same data is also on `ws://127.0.0.1:47601` (JSON messages), for any
other overlay or tool, and for **haptic vests**: hits with their strength,
grabs, death, a heartbeat at low health. The messages are described in
`feed.md`, so anyone can write a program for their own vest.

## Known issues

- Spawning a boss (the HiveMind) outside its level switches the view to flat
  and crashes the game.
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
