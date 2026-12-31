# Camera

Turn, tilt and lift the camera, pull it closer or further away, and stop it snapping back to your character once you have moved it away.

Survival Log's camera looks at your character from one fixed angle, and it snaps back to them whenever they take the stairs, an object menu closes or build mode ends, even while you are looking somewhere else. Camera lets you orbit the view all the way round, tilt it steeper or flatter, raise and lower it, and move it closer or further away, and it keeps the view where you put it until you press the center camera key. It only moves the camera. It never changes your character, the world or a save.

## Features

- **Orbit**: hold the middle mouse button and drag to turn the camera around your character and tilt it. The game's rotate keys, `Period` (.) and `Comma` (,), turn it too, smoothly and all the way round.
- **Tilt**: `Insert` tilts the view steeper (toward looking straight down), `Delete` flatter. By default the angle stays between 25 and 85 degrees below the horizon. The game's angle is always allowed.
- **Height**: `PageUp` lifts the camera, `PageDown` lowers it.
- **Reset**: `Home` resets the angle, height and zoom to default.
- **Real zoom**: the scroll wheel moves the camera toward or away from your character instead of stretching the lens. You set how close and how far it can go (by default from half the game's distance out to three times it) and how far each scroll step moves it.
- **Zoom stays put**: without the mod, the game puts your zoom back to an older setting whenever it re-centers the camera on your character, for example when they take stairs or a ladder. Camera keeps the zoom you chose.
- **No more snapping**: once you have moved the camera off your character (by panning it or by looking at another floor), only the game's center camera key (`Space` by default, or `G` with Time Control) and the camera button on the screen bring it back to them. Stairs and ladders, closing an object menu, leaving build mode after moving or placing something, and the game's rotate keys all leave the camera where it is, on any floor. Cutscenes, photo mode, starting a game, the tutorial and travelling to another map still move the camera like they normally do. Turn off `OnlyCenterKeyFollows` to choose the stairs, menu and build mode cases one by one instead.
- **Works on expeditions**: orbit, tilt, raise and zoom work while exploring, the same as at home.
- **Photo mode and cutscenes**: photo mode, cutscenes and the death camera get the game's view, and your view comes back afterwards. Build mode keeps your view, and you can keep turning there (turn off `AllowInBuildMode` to have it ease back to the game's angle while you build).
- **A log file**: `BepInEx\camera.log` shows what the mod set up, every time it kept the camera from jumping back to your character, and every time it let the camera go back and why.

## Controls

| Control | What it does | Setting |
| --- | --- | --- |
| Hold the middle mouse button and drag | Drag left and right to turn the camera around your character, up and down to tilt it | `MouseButton` |
| `Period` (.) / `Comma` (,) | Turn left / right. These are the game's rotate keys, so if you changed them in the game's key settings, the mod uses yours | `RotateLeftKey`, `RotateRightKey` |
| `Insert` / `Delete` | Tilt steeper (toward looking straight down) / flatter | `TiltUpKey`, `TiltDownKey` |
| `PageUp` / `PageDown` | Raise / lower the camera | `RaiseKey`, `LowerKey` |
| `Home` | Reset the angle, height and zoom to default | `ResetKey` |
| Scroll wheel | Move the camera closer to or further from your character | `Closest`, `Farthest`, `ScrollSpeed` |
| `Space` (`G` with Time Control) | The game's center camera key: brings the camera back to your character (and, if you turn on `CenterKeyResetsView`, also resets the view) | `CenterKeyResetsView` |

The keys do nothing while you type in a text box, while a menu or panel is open, or while you rebind a key. A key the game or another Survival Log mod already uses is turned off and the log says which one, so pick another in the settings. The mod reads Time Control's pause and center keys from Time Control's settings and leaves them alone.

Camera adds no data to your save and does not edit game files. You can remove it at any time.

## Known issues and limits

- With `OnlyCenterKeyFollows` off, leaving build mode only keeps the view while you were looking at another floor. On your character's floor the game puts the camera back on them.
- Once you have moved the camera off your character, the game's rotate keys orbit the view where it is. Without the mod they send the camera back to your character. If the mod's rotate keys are off (`Enabled` off under `[Rotate]`), the game's rotate keys do nothing until the camera follows your character again.
- A game event the mod doesn't know about can still move the camera to another floor or map.
- With `MouseButton` on `Middle`, dragging with the middle mouse button turns the camera and no longer pans it. Pan with the keyboard, or set `MouseButton` to `Right` or `None`.
- Photo mode, cutscenes and the death camera use the game's camera. Your view comes back when they end. Build mode keeps your view unless you turn off `AllowInBuildMode`.
- On an expedition, with `MouseButton` on `Middle`, dragging with the middle mouse button turns the camera as it does at home. Dragging with the left button still looks around the way the game does.
- The camera keys do nothing the whole time a page you can type in is open (the crafting table and the codex), even when you aren't typing in its search box. The game turns on typing for as long as such a page is open, so the mod can't tell whether you are actually typing.
- The game counts at most five notches per scroll step, so on a wheel that sends several notches at once, high `ScrollSpeed` values zoom no further than lower ones.
- Right after your character comes out on another floor, the floor buttons ignore a click for a moment.

## Requirements

- Survival Log 1.3.25706. A game update can break it until the mod is updated.
- The [BepInEx Pack for Survival Log](https://www.nexusmods.com/survivallog/mods/12), the BepInEx 6 (IL2CPP) build for the game, version `6.0.0-be.788`.
- [Exiled's Toolkit](https://github.com/AnExiledDev/SurvivalLog-ExiledToolkit) 0.19.0 or newer. Camera does not load without it. It applies settings changed on the Mod Manager's Mods screen without restarting the game, and keeps the camera keys quiet while you type in another mod's window.
- Optional: [Mod Manager](https://www.nexusmods.com/survivallog/mods/73). With it, you can change every setting in game on its Mods screen and see what each one does, without opening the config file.

## Install

1. Install the [BepInEx Pack for Survival Log](https://www.nexusmods.com/survivallog/mods/12) (if no other mods were installed before, start the game once so BepInEx finishes setup, then quit).
2. Install Exiled's Toolkit. Download `ExiledToolkit-x.y.z.zip` from [its latest release](https://github.com/AnExiledDev/SurvivalLog-ExiledToolkit/releases/latest) or from [Nexus Mods](https://www.nexusmods.com/survivallog/mods/61), and extract it into the game folder (the folder with `SurvivalLog.exe`).
3. Download `Camera-x.y.z.zip` from the [latest release](https://github.com/AnExiledDev/SurvivalLog-Camera/releases/latest) or from [Nexus Mods](https://www.nexusmods.com/survivallog/mods/67).
4. Extract the zip into the game folder (the folder with `SurvivalLog.exe`). It holds a `BepInEx` folder, so the DLL lands in the right place. When asked, merge the folders. The result should be:
   `C:\Program Files (x86)\Steam\steamapps\common\Survival Log\BepInEx\plugins\Camera.dll`

## Uninstall

Delete `Camera.dll` from the `BepInEx\plugins` folder. For a clean slate, also delete `BepInEx\config\com.dev.survivallog.camera.cfg`, `BepInEx\camera.log` and `BepInEx\camera.log.1`.

## Configuration

Settings live in `BepInEx\config\com.dev.survivallog.camera.cfg`, created the first time the game starts with the mod. Change them in game on the Mod Manager's Mods screen, or edit the file while the game is closed. Settings you change on the Mods screen take effect at once. Changing a setting doesn't move the camera from where you turned it, except turning `Rotate` `Enabled` off, which turns it back to the game's angle. Each setting in the cfg file is explained in English and Simplified Chinese. On Mod Manager's Mods screen, the settings show in English, Chinese, Korean, Japanese, Russian, French and Spanish. Korean, Japanese, Russian, French and Spanish are machine translations and need Exiled's Toolkit 0.47.0 or later (0.53.1 for Spanish). The game has no French pack, so to get French, pick it in the Toolkit's `Language` setting. See [CONFIG.md](CONFIG.md) for every setting.

## Troubleshooting

Built against BepInEx `6.0.0-be.788`.

Check `BepInEx\LogOutput.log` for a line starting `===== Camera 0.4.13 started`. It says whether rotating is on and which mouse button turns the camera. A later line lists the other settings, and is written again when a setting changes on the Mods screen. The lines after that say whether each part of the mod set up, which keys the camera uses (and which were turned off because something else uses them), and the game's camera angle once a world loads.

The same lines are in `BepInEx\camera.log`, which survives restarts. It also gets a line for every time the mod kept the camera from jumping back to your character, and for every time it let the camera go back and why.

If the camera does not turn at all, look in the log for a line starting `could not`. If a key does nothing, look for its setting name: the log says when a key was turned off and why.

## Feedback and bug reports

Found a bug, have an idea, or something feels off? Come say hi in the [unofficial modding Discord for Survival Log](https://discord.gg/pDrQtqbZgb). You can also post in the Posts tab of the mod's Nexus Mods page. When reporting a bug, attach `BepInEx\LogOutput.log` and `BepInEx\camera.log`.

To reach me directly, message `exiled.dev` on Discord. You can find me in the [unofficial modding Discord](https://discord.gg/pDrQtqbZgb) and the [official Survival Log Discord](https://discord.gg/MZGg4gQAUe). I'm also on X as [@AnExiledDev](https://x.com/AnExiledDev).

A Survival Log wiki with detailed documentation for all of my mods is coming soon.

## Build

This is a BepInEx 6 IL2CPP plugin. It compiles against BepInEx and the game's IL2CPP interop assemblies, so a game install with BepInEx set up and started once is required. Those assemblies come from the game and are not part of this repo. The .NET 8 SDK is required.

```
dotnet build src/Camera -c Release -p:GameDir="C:\path\to\Survival Log"
```

`GameDir` is the game folder. The default in the project file is a local path you will almost certainly need to override. Compiling also needs Exiled's Toolkit 0.19.0 or newer: point `-p:ToolkitDll="C:\path\to\ExiledToolkit.dll"` at its DLL. The output DLL is at `src\Camera\bin\Release\Camera.dll`.

The unit tests cover the pure camera rules (limits, easing, the zoom range, which snaps are held back, key clashes and reading Time Control's keys) and need nothing from the game:

```
dotnet test tests/Camera.Tests
```

## License

MIT. Copyright (c) 2026 AnExiledDev. See [LICENSE](LICENSE).
