# Lotro Enhanced – Grass Distance and View Distance

*[Deutsche Version](README.de.md)*

Draws grass in LOTRO much farther out and improves terrain view distance, LOD and textures.
Everything is set **in-game** from a menu (`/gras`).

Derived from the cinematic script of `lotro-freecam-toolkit`, without the freecam, overlay and
object distance parts.

> **Warning, Terms of Service:** The Frida script modifies the memory of the game client. The
> LOTRO Terms of Service forbid this, even when it only affects graphics. You use it at your own
> risk, including the risk of an account ban.

> **Note:** The in-game menu, chat commands and launcher UI are currently in German. Labels are
> given below with an English translation.

## Components

| File | Purpose |
|---|---|
| `frida/lotro_grass.js` | Changes the grass settings in game memory and loads the landblocks around your character |
| `plugin/LotroEnhanced/` | Lua plugin with the menu. It changes no graphics itself, it only stores the values |
| `Gras starten.bat` | Attaches the script to the running game (needs administrator rights) |
| `Plugin installieren.bat` | Copies the plugin to `Documents\The Lord of the Rings Online\Plugins` |

How they work together: the plugin writes
`PluginData\<Account>\AllServers\LotroEnhanced_Gras.plugindata`. The script reads this file every
second and applies changes immediately. It writes its own state to
`LotroEnhanced_GrasStatus.plugindata`, which the menu shows at the bottom.

## Launcher as EXE

- **`dist\LotroEnhanced-Setup-1.1.exe`**: installer. Installs to your user folder without admin
  rights (optionally for all users) and creates a Start menu shortcut and, optionally, a desktop
  shortcut.
- **`dist\LotroEnhanced.exe`**: portable single file, no installation needed.

On first start the launcher searches your PC for LOTRO: first the registry, default locations and
Steam libraries, then all fixed drives up to five folders deep. It then asks whether to install
the graphics plugin. If you choose "Nicht jetzt" (not now), the graphics mod stays off. You can
run the search again under Settings → "PC nach LOTRO durchsuchen" (search PC for LOTRO).

Both builds bundle Python, Frida, `lotro_grass.js` and the grass plugin. The launcher copies the
plugin into the Plugins folder itself when you play. Rebuild with `build\build.bat` (needs
`py -3.13` with `frida`, `pyinstaller` and `pillow`, plus Inno Setup 6).

## Launcher (recommended)

**`Lotro Enhanced starten.bat`** (or `Lotro Enhanced.pyw`) opens a custom launcher that logs you
in, patches the game and starts it. The sidebar has the pages **Start**, **Grafik-Mod** (graphics
mod), **Plugins**, **Protokoll** (log) and **Einstellungen** (settings); the Play button with
status and progress sits at the bottom.

When the **Grafik-Mod** switch is **AN** (on), the launcher does automatically what the two .bat
files do otherwise:

1. It copies/updates the plugin in the Plugins folder.
2. After launch it waits until the plugin `LotroEnhancedGras` is loaded in the game. That is the
   sign that your character is in the world. So **set the plugin to load automatically once in
   the plugin manager (`/pluginmanager`)**.
3. It then attaches `frida/lotro_grass.js` to the game. No console window is needed. Closing the
   launcher cleanly resets everything (like `rpc.exports.aus()`).

If the plugin does not load automatically: click **"Jetzt anhängen"** (attach now) on the
Grafik-Mod page once you are in the world.

**On/off switch:** while the game is running, AN attaches the mod immediately. AUS (off) resets all
values and detaches it. Without a running game, the switch only remembers whether the mod is
loaded on the next "Spielen" (play).

**Presets** write their values to the same file as the `/gras` window. If the mod is attached,
they apply immediately and the in-game plugin picks them up in its window.

| Preset | Grass distance | Density | Thin out | Terrain distance | Terrain quality | Textures | 3D trees |
|---|---|---|---|---|---|---|---|
| Leistung (performance) | 8 | 70 % | on | 10 | normal | normal | off |
| Ausgewogen (balanced) | 12 | 100 % | on | 14 | max | normal | off |
| Qualität (quality) | 14 | 100 % | on | 16 | max | normal | on |
| Maximum | 20 | 100 % | off | 24 | max | sharp | on |

### Plugin manager

The **Plugins** page manages all LOTRO plugins in
`Documents\The Lord of the Rings Online\Plugins`:

- **Installed:** list with version and status. Updates are detected for plugins installed from
  the catalog (`.plugincompendium` file, the same format OneLauncher and Plugin Compendium use).
  "Remove" moves the files to the **Recycle Bin**. Plugin settings (`PluginData`) are kept.
- **Online catalog:** the plugin list from lotrointerface.com with search and categories.
  "Install" downloads the archive (with an MD5 check when one is given), unpacks it correctly and
  installs required plugins (e.g. Turbine Utilities) along with it.
- **Install ZIP …:** for plugins you downloaded yourself. RAR archives are not supported.

The game only loads new plugins after `/plugins refresh` or via its own plugin manager.

### Login, patching and requirements

- Login works like the official launcher (GLS login, world status, login queue, starting
  `x64\lotroclient64.exe` with a ticket). Your password is only sent via HTTPS to `gls.lotro.com`.
- "Passwort merken" (remember password) stores it encrypted with Windows DPAPI in
  `%APPDATA%\LotroEnhanced\launcher.json`.
- **Patching:** before every game start the launcher checks for updates (can be turned off in
  Settings), or click **"Aktualisieren"** (update) at the bottom. It uses the game's own patch
  client (`patchclient.dll`), like the official launcher: the program files twice, then the game
  data. Progress shows at the bottom, output in the log. It does not patch while the game is
  running. A fresh install or a language change (large initial download) still requires the
  official launcher.
- On start Windows asks for administrator rights because Frida needs them. Run
  `pyw -3.13 -m launcher --no-admin` to start without them; attaching the grass mod may then fail.
- Needs a Python with `frida` (`pip install frida-tools`). The .bat file finds it by itself.

## Using it without the launcher

1. Run **`Plugin installieren.bat`** once.
2. Start LOTRO and log in fully. Then type `/plugins load LotroEnhancedGras`, or enable the plugin
   permanently in the plugin manager.
3. Run **`Gras starten.bat`** and leave the console window open.
4. Type **`/gras`** in-game. This opens the window:
   - **Weites Gras aktiv** (far grass active): turns the grass boost on and off. When off, the
     original values are restored.
   - **Gras-Weite** (grass distance): 3 to 24 landblocks (1 block ≈ 160 m), default 12.
   - **Dichte** (density): 10 to 100 %.
   - **In der Ferne ausdünnen** (thin out in the distance): grass gets sparser from half the
     distance on. Saves FPS.
   - The bottom line shows whether the script is connected and how many landblocks are loaded.

   - **Sichtweite & Details** (view distance & details):
     - **Gelände weiter hochauflösend zeigen** (high-res terrain farther out): the detailed
       terrain ring reaches 6 to 24 landblocks (default 14). Beyond it comes a medium band of 10
       more blocks, then the normal horizon. On by default.
     - **Gelände-Qualität maximal** (max terrain quality): material, shadows, lighting, distant
       normal maps (relief instead of a "painted" ground), smooth transition between near and far.
       On by default. When toggled the game rebuilds the terrain; a short stutter is normal.
     - **Scharfe Texturen** (sharp textures): texture detail and filtering at maximum, 16x
       anisotropic, mip bias −2.5. Off by default because it can shimmer.
     - **Ferne Bäume in 3D** (distant trees in 3D, experimental): distant trees are shown as a
       medium 3D model when one is loaded, otherwise as a 2D image as before. Off by default.

Chat commands: `/gras an`, `/gras aus`, `/gras weite 10`, `/gras dichte 80`, `/gras sicht 16`,
`/gras sicht aus`, `/gras qualitaet an|aus`, `/gras texturen an|aus`, `/gras baeume an|aus`
(`an` = on, `aus` = off, `weite` = distance, `dichte` = density, `sicht` = view distance,
`qualitaet` = quality, `texturen` = textures, `baeume` = trees).

**Stopping:** type `rpc.exports.aus()` in the console window, then close it. If you just close the
window, only the grass values are reset. The held landblocks then stay in memory until the game
restarts.

## What is changed in game memory

- Graphics values for grass distance and density, plus the grass engine fields (distance,
  density, thinning, binding to the player)
- Time budget of the grass loader: 2 ms per frame instead of 8 ms, to reduce stutter
- Landblock limit `cmp r10d,4` → `cmp r10d,8`. This is usually only reset **when the game
  restarts**.
- Landblock sources and surfaces around the character are requested and held. Anything farther
  than distance + 3 blocks is released again.
- View distance & details (depending on settings): terrain radii of the streaming controller
  (SmartBox), terrain quality values via the game's own setters, texture values including a hook
  on the mip bias calculation, `AllowLODs` and the distant 2D impostors. Everything is set back to
  the previous values on exit (`rpc.exports.aus()` or closing the launcher). If these addresses no
  longer match after a patch, only this part stays off; the grass keeps working.

The character is never moved and the script sends nothing over the network. On disk it only
reads and writes the two PluginData files.

## Supported builds

- `5003.0071.5193.4024` (current)
- `5002.0071.4768.4019`

Before starting, the script checks the first bytes of every function it uses. If something no
longer matches after a game patch, it starts with an error message and changes nothing. The
script does **not run at the same time** as the freecam scripts, because their hooks make that
check fail.

## Performance

Grass distance costs the most FPS: at distance R, (2R+1)² landblocks are managed, so 625 at 12
and already 1,089 at 16. Above 16 you hardly see more. Cities like Bree or Minas Tirith are the
most expensive.

Terrain distance comes next. Above roughly 16 to 20 blocks the image barely improves, it mostly
stutters more. If FPS is low, turn things down in this order: grass distance, terrain distance,
then switch off "Scharfe Texturen".
