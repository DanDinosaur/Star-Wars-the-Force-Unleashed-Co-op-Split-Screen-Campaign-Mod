# Star Wars: The Force Unleashed – Split-Screen Co-op Mod (PC)

> ## ⚠️ Compatibility: GOG version 1.2 and Steam
>
> This mod works with the **GOG** release of *Star Wars: The Force Unleashed – Ultimate Sith Edition*, **version 1.2**, and (since v1.2 of the mod) with the **Steam** release.
> It is **not** compatible with any other storefront (EA app / Origin), the retail disc, or any other version of the game **yet** - please don't install it on those.
>
> **No external 60 FPS patch needed!** Remove any old external 60 FPS patch (on Steam, verify integrity of game files) and use the built-in **FPS MODE** in the Mod Menu instead.

> **Made for controllers.** Both players play with a gamepad. PC (mouse and keyboard) controls for Player 2 are **not implemented yet**.
>
> **You need your own copy of the game.** This mod contains no game files. It works with the **GOG** (v1.2) and **Steam** releases of *Star Wars: The Force Unleashed – Ultimate Sith Edition* (see above). At every start the mod checks that your `SWTFU.exe` contains the game code it was built for (on Steam it checks again once Steam has unlocked the game). On any other version it switches itself off and the game runs normally.
>
> **PlayStation controllers work.** The mod reads Xbox-style (XInput) pads, so a DualShock 4 / DualSense needs Steam Input or DS4Windows. See [Controllers](#controllers).

Two players play the whole story campaign together on one PC, each with their own half of the screen, their own camera, and their own 3D audio listener. Built for the GOG release (Ultimate Sith Edition, v1.2), also works on the Steam release, and tested on a ROG Ally connected to a TV.

**Download:** get the newest zip from the [Releases page](../../releases/latest).

---

## Mod menu

**Open or close it with RB + D-pad Up**, on either controller. Each player gets his own menu in his own half of the screen. While a player's menu is open, his character stands still.

| Button | What it does |
|---|---|
| D-pad Up / Down | Move through the list |
| D-pad Left / Right | Change page, or switch an ON/OFF item |
| A | Use the selected item |
| B | Back / close |

| Menu item | What it does |
|---|---|
| GOD MODE PLAYER 1 / PLAYER 2 | That player can't be hurt |
| INFINITE FORCE P1 / P2 | That player's Force bar never runs out |
| TELEPORT ME TO PLAYER x | Moves you next to the other player (useful for elevators and one-player doors) |
| BRING PLAYER x TO ME | Moves the other player next to you |
| SPAWN FRIEND > | Spawns a character that fights **on your side** (troopers, rebels, creatures, droids, bosses) |
| SPAWN ENEMY > | Spawns a character that fights **against you** |
| MY COSTUME > | Changes **your** costume only (each player can wear a different one; older packs auto-unload so you never hit the level limit) |
| NEAREST ENEMY -> FRIEND | Makes the closest enemy fight for you |
| ALL NEAR ENEMIES -> FRIENDS | Makes every nearby enemy fight for you |
| FRIENDLY FIRE: ON/OFF | **Off by default.** When off, players can't hurt or target each other. When on, players can target, Force Grip, Lightning, and Push each other |
| UNLOCK EVERYTHING: ON/OFF | All Force powers, upgrades, combos, talents, costumes and crystals for both players. Made to keep saving normally |
| FPS MODE | Built-in physics-safe 3-tier FPS toggle: **30 FPS (VANILLA)**, **60 FPS (30 EACH)**, or **120 FPS (60 EACH)** with safe 30 Hz Havok physics (no `SWTFU.exe` edits) |
| BOSS NORMAL P1 CAM | Forces the normal third-person gameplay camera for Player 1 during boss fights |
| MY CAM SENSITIVITY | Independent per-player camera turning speed (`50%–300%`) |
| MY CAM ZOOM | Independent per-player camera distance (`45%–250%`, also adjustable live with D-pad Up / Down) |
| FULL HEALTH (BOTH) | Refills both players |
| REMOVE SPAWNED | Removes everything you spawned |
| CLOSE | Closes the menu |

Spawning notes:
- Characters from other levels are loaded on demand. If one can't be loaded in the current level, the menu says **NOT LOADABLE YET** instead of crashing.
- Big creatures (Rancors, Wampa, Junk Titan) can be spawned in any level with enough room; in tight spaces they refuse and say **TOO BIG TO FIT HERE**.
- Spawned bosses fight with their own lightsaber combos and Force powers. They never start their story finisher cutscenes; those are kept for the real story fights.

## Other button combos

| Combo | What it does |
|---|---|
| **D-pad Up / Down** (during gameplay) | Zoom your own camera in or out live (`45%–250%`, independent per player) |
| Both players hold **BACK** for 2 seconds | Swap Player 1 and Player 2 controllers |
| Player 1 holds **BACK + START** for 3 seconds (or keyboard **F7**) | Emergency: switch co-op off (back to normal single player) and on again |
| **START** on either controller | Pause |
| Keyboard **F8** | Switch between vertical (default) and horizontal split |

## Features

- **Split screen for the whole campaign.** Vertical by default (horizontal with F8). Each half shows its own player's camera.
- **Built-in physics-safe 60 / 120 FPS mode.** Switch between `30 FPS (VANILLA)`, `60 FPS (30 EACH)`, and `120 FPS (60 EACH)` live in the Mod Menu with safe 30 Hz Havok physics (no floating/ragdoll/cloth bugs, 100% GOG + Steam safe).
- **Independent Player 2 3D audio.** Player 2 has his own 3D audio listener so he hears his own lightsaber, Force Lightning, Force Push, and combat SFX at full volume even when far away from Player 1.
- **Boosted & independent per-player camera controls.** Independent camera sensitivity (vanilla slider halfway = old vanilla max, full = `2.0x`) and live D-pad camera zoom (`45%–250%`) per player.
- **Each player has his own HUD.** You get the game's own health and Force bars, and the target box shows what your Force powers will grab.
- **Cutscenes play full screen.** Short in-game moments stay split. Interactive boss moments (button prompts) go full screen for the player doing them when only the boss is left. If other enemies are still around, the split stays so the other player can keep fighting.
- **Co-op death rule.** A player whose health runs out is *downed*: his half goes dark for 10 seconds, then he comes back next to the other player with full health. If both players go down, the game restarts from the checkpoint.
- **Plug-and-play controllers.** Players follow the controllers that are connected, not fixed slots. A ROG Ally turning off its built-in controller when a Bluetooth pad connects does not mix up who is Player 1.
- **1080p full screen**, widescreen, on a TV or the handheld screen.
- **Large Address Aware (4 GB) patch** for SWTFU.exe (GOG only) so spawns from other levels fit in memory (a backup of the original exe is kept). Steam's copy protection refuses a patched exe, so the Steam copy is left untouched and runs with the normal 2 GB.
- **Each half draws its own player's surroundings**, so the two views never mix: no flicker, no giant pieces of the level floating into the picture.

## Controllers

The mod uses **XInput** (Xbox-style) controllers:

- **Xbox controllers** (wired or Bluetooth), the **ROG Ally's built-in controls**, and other XInput pads work directly.
- **PlayStation DualShock 4 / DualSense**: Windows does not show these as XInput by itself. Use one of these:
  1. **Steam Input** (easiest): enable PlayStation Configuration Support in Steam's controller settings. With the Steam version that is all you need; with the GOG version, first add `SWTFU.exe` to Steam as a *non-Steam game* and start it from Steam.
  2. **DS4Windows** (free): run it before starting the game. It makes the PlayStation pad look like an Xbox controller.

  Button names in this README use Xbox labels: **A = Cross, B = Circle, X = Square, Y = Triangle, RB = R1, LB = L1, BACK = Share/Create, START = Options.**

## Installing

1. Own and install the **GOG** (v1.2) or **Steam** version of *Star Wars: The Force Unleashed – Ultimate Sith Edition*. Other versions are not supported yet.
2. Extract the contents of the zip **into your game folder** (the folder that contains `SWTFU.exe`). You should then have `dinput8.dll`, `INSTALL.bat` and the `coop` and `tools` folders next to `SWTFU.exe`.
   - **Steam:** right-click the game in your library → *Manage* → *Browse local files* to open that folder (usually `C:\Program Files (x86)\Steam\steamapps\common\Star Wars The Force Unleashed`).
3. Double-click `INSTALL.bat` once. It:
   - applies the 4 GB memory patch to `SWTFU.exe` on GOG (a backup is kept as `SWTFU.exe.before_4gb`; Steam copies are never patched),
   - switches the game to controller mode,
   - sets full screen at 1080p (or the screen's size if it is smaller).

   If it says the game config folder was not found, start the game once, quit, and run `INSTALL.bat` again.
4. Connect two controllers and start the game:
   - **GOG:** start the game as usual.
   - **Steam:** double-click `PLAY_STEAM.bat` in the game folder - it goes straight into the game. Starting from your Steam library works too, but then you first click *Play* in the game's small launcher window.

   The first time you start the Steam version, Steam may install DirectX / Visual C++ and ask for Windows admin permission - click Yes.

**Updating from an older version:** extract the new zip over the old files (say yes to replace) and run `INSTALL.bat` again.

**Uninstall:** run `UNINSTALL.bat` (deletes `dinput8.dll` and puts the original `SWTFU.exe` back). Your saves are not touched.

**Steam - "Verify integrity of game files":** Steam may remove `dinput8.dll` when it verifies or updates the game. Just extract the zip again (and run `INSTALL.bat`).

## Logs and troubleshooting

- The mod writes `coop\coop_log.txt`. Older logs are kept in `coop\old_logs` and are never deleted. Please attach the log when you report a problem.
- **Game frozen:** run `CLOSE_GAME.bat`.

## Known limitations

- Player 2 can't use mouse and keyboard yet.
- Clone Trooper as a spawnable AI enemy/friend is not available yet. The PC game only has the clone trooper as a player costume, which you can still pick in MY COSTUME.

## Version history

- **v1.3** (22 Dec 2026): **Built-in physics-safe 60/120 FPS mode**, **independent Player 2 3D audio listener**, **boosted & independent per-player camera sensitivity**, **live per-player D-pad camera zoom**, **Boss Fight Normal P1 Camera toggle**, and **automatic FIFO costume unloading + P2 costume persistence**. Fixed Force Lightning visual detachment, Force Push cross-player ghosting, lightsaber detachment during jumps/swings/far-apart play, TIE Factory giant grey/black block glitches, 60/120 FPS & post-cutscene control mix-ups, far-apart Mod Menu close crashes (including 2 GB Steam), Friendly Fire ON player-to-player targeting, identical-camera ("same screen") bug on costume swaps, `SWTFU Launcher.exe` log clobbering, and far-apart portal-seam flickers.
- **v1.2** (1 Dec 2026): **Steam version supported** (tested with two controllers: split screen, own cameras and HUDs, no flicker). New `PLAY_STEAM.bat` starts the Steam copy straight into the game. The 4 GB patch is skipped on Steam. Player 1's camera now re-attaches to him after he falls into an abyss, and MY COSTUME no longer stops with "costume limit for this level".
- **v1.1** (19 Nov 2026): split-screen drawing fixed (no flicker, no giant black walls or floating pieces of the level, players and walls no longer vanish), screens above 1080p (e.g. a 4K TV) switched to the game's size while it runs, saber and Player 2 fixes.
- **v1.0** (11 Nov 2026): first release.

## Credits

Made for playing the campaign with my son. Star Wars: The Force Unleashed is © Lucasfilm Ltd. / LucasArts; PC version by Aspyr. This is an unofficial fan mod, not affiliated with or endorsed by them.
