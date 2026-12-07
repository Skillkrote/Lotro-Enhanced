# Lotro Enhanced

*[Deutsche Version](README.de.md)*

A custom launcher for **The Lord of the Rings Online** with a built-in graphics mod and plugin
manager. It logs you in, patches and starts the game. It can also draw grass much farther out and
improve terrain view distance, LOD and textures.

> **Warning: this program uses [Frida](https://frida.re).** The graphics mod attaches to the
> running game client with Frida and changes values in its memory. The LOTRO Terms of Service
> forbid this, even when it only affects graphics. You use it at your own risk, including the
> risk of an account ban. Because Frida needs them, Windows asks for administrator rights when
> the launcher starts.

## Features

### Launcher

- Login works like the official launcher: account login, world status, login queue.
- **Remember password** stores your password encrypted with Windows DPAPI. It is only sent over
  HTTPS to the official login server.
- **Patching** with the game's own patch client, like the official launcher. Before each game
  start the launcher checks for updates (you can turn this off), or you start it by hand.
- On first start it finds your LOTRO installation by itself: registry, default locations, Steam
  libraries, then a search of all fixed drives.
- English and German interface.

### Graphics mod

- **Grass distance:** 3 to 24 landblocks (1 block ≈ 160 m) instead of the game's short default.
- **Grass density**, with optional thinning in the distance to save FPS.
- **High-res terrain farther out:** the detailed terrain ring reaches up to 24 landblocks.
- **Maximum terrain quality:** material, shadows, lighting, distant normal maps and a smooth
  transition between near and far.
- **Sharp textures:** maximum texture detail, 16x anisotropic filtering, stronger mip bias.
- **Distant trees in 3D** (experimental).
- **Presets:** Performance, Balanced, Quality and Maximum.
- Turn it on or off at any time while the game is running. Turning it off restores all original
  values.
- Fine-tune everything in-game with the `/gras` window and chat commands. An in-game plugin that
  comes with the launcher provides them; the launcher installs it for you.

| Preset | Grass distance | Density | Thin out | Terrain distance | Terrain quality | Textures | 3D trees |
|---|---|---|---|---|---|---|---|
| Performance | 8 | 70 % | on | 10 | normal | normal | off |
| Balanced | 12 | 100 % | on | 14 | max | normal | off |
| Quality | 14 | 100 % | on | 16 | max | normal | on |
| Maximum | 20 | 100 % | off | 24 | max | sharp | on |

### Plugin manager

- Lists your installed LOTRO plugins with version and status, and finds updates.
- **Online catalog** from lotrointerface.com with search and categories. Installing a plugin also
  installs the plugins it depends on.
- Install plugins from ZIP files you downloaded yourself.
- Removing a plugin moves it to the Recycle Bin and keeps its settings.

## Installation

Two versions are available:

- **Installer** (`LotroEnhanced-Setup.exe`): installs to your user folder without admin rights
  (optionally for all users) and creates Start menu and desktop shortcuts.
- **Portable** (`LotroEnhanced.exe`): a single file, no installation needed.

Both include everything they need, Python and Frida as well.

**One-time step in the game:** set the plugin `LotroEnhancedGras` to load automatically in the
in-game plugin manager (`/pluginmanager`). The launcher uses it to tell when your character has
entered the world, and only then attaches the graphics mod.

## How the graphics mod works

The in-game plugin stores your settings in a PluginData file. The Frida script reads that file
every second and applies changes immediately. It changes:

- the grass settings and the grass engine, and the number of landblocks kept loaded around your
  character
- the terrain streaming radii and terrain quality values
- the texture settings, including the mip bias
- LOD and the distant 2D tree images

It never moves your character and sends nothing over the network. When you turn the mod off or
close the launcher, all values go back to what they were before. One exception: the game only
resets the higher landblock limit when it restarts.

Before attaching, the script checks every game function it uses. If something no longer matches
after a game patch, it changes nothing and shows an error. If only the view distance part no
longer matches, the grass part keeps working.

**Supported game builds:** `5003.0071.5193.4024` (current), `5002.0071.4768.4019`

## Performance

Grass distance costs the most FPS: at distance R the game manages (2R+1)² landblocks, so 625 at
12 and 1,089 at 16. Above 16 you hardly see more. Cities like Bree or Minas Tirith are the most
expensive. Terrain distance comes next; above about 16 to 20 blocks the image barely improves.

If FPS is low, turn things down in this order: grass distance, terrain distance, sharp textures.
