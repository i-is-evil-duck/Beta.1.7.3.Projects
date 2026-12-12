# Beta.1.7.3.Projects

<img alt="Stargazers" src="https://img.shields.io/github/stars/i-is-evil-duck/Beta.1.7.3.Projects?style=for-the-badge&logo=starship&color=C9CBFF&logoColor=D9E0EE&labelColor=302D41">

### All My Minecraft Beta 1.7.3 Projects

This repository is an index of my Minecraft Beta 1.7.3 related projects, plus a couple of related tools.

Most plugin projects are built for **CraftBukkit Beta 1.7.3 servers** and were tested with `Bukkit-0.0.0-980-g4ed23b1-b1060jnks` unless noted otherwise. Client mods are built for **Babric / Fabric Loader** on Beta 1.7.3 unless noted otherwise.

# Projects

## Client Mods (Babric / Fabric)

### DuckyTweaks
🔗 https://github.com/i-is-evil-duck/DuckyTweaks

A lightweight video-settings and QoL mod for Beta 1.7.3. Trimmed-down build of [UniTweaks](https://github.com/danygames2014/UniTweaks) that keeps only the video/controls features and always enables them, so it needs **no GlassConfigAPI or StationAPI**.

**Features:**
- FOV slider (70-110, with first-person hand adjustment)
- Render distance (2-32) and FPS limit (5-300 + Unlimited) sliders
- Cloud height slider, clouds toggle, fog density slider, brightness slider
- Improved controls menu (searchable keybinds, reset buttons, conflict highlighting)
- Front View Third Person, Quit Game button on the main menu
- Clipboard support in text fields (Ctrl+A/C/X/V)
- Ignite entities with Flint and Steel
- Wooden slab mining fix

**Notes:**
- Builds with JDK 21+ (Loom requirement), compiles to Java 17 bytecode.
- All options saved to the normal `options.txt`.

---

### DuckyControls
🔗 https://github.com/i-is-evil-duck/DuckyControls

Xbox 360 controller support for Beta 1.7.3 on Fabric/Babric. Reads the pad directly through LWJGL 2 / JInput and feeds it into the normal keyboard and mouse paths.

**Features:**
- Analog movement (left stick) and camera (right stick, respects sensitivity/invert-Y)
- Jump, sneak, attack, use on the face buttons and triggers
- Hotbar scrolling with LB/RB and the D-pad
- Inventory, pause, drop and perspective buttons
- Every controller action rebindable in-game (`Options -> Controls -> Controller...`)
- Menu navigation (D-pad/stick selects, A confirms, B goes back)
- Adjustable look speed, deadzones, camera Y direction, stick swap
- Bundled universal JInput native for macOS (Apple Silicon works out of the box)

**Config:** `config/duckycontrols.properties`

---

### EasyLAN
🔗 https://github.com/i-is-evil-duck/EasyLAN

Open your Beta 1.7.3 singleplayer world to LAN with one click. Starts a local Babric server with the same world and mod set, then connects you to it.

**Features:**
- One-click LAN hosting from the pause menu
- Bundled server jar and automatic world setup/backup
- LAN browser and settings screens
- World folder resolver so the hosted server uses the exact singleplayer world

---

### F3Mod
🔗 https://github.com/i-is-evil-duck/F3Mod

Reworks the debug screen (F3), adds a small API other mods can hook into, and backports the most useful modern F3 keybinds - **without requiring StationAPI**. Originally by [Lukiiy](https://github.com/Lukiiy/F3Mod); this fork adds the feature set of [KeyF3](https://github.com/yunivers/keyf3) natively.

**Features:**
- Reworked left column: seed, XYZ, chunk + slime chunk, facing, biome, light, time, day
- Conditional right-column status lines (debug graph, entity IDs, hitboxes, chunk borders, pause on lost focus)
- Frame-time graph (hold Left Alt by default)
- Entity IDs and hitbox rendering
- Backported keybinds: F3+A/B/C/D/G/P/Q/T, F3+Esc, F3+F4 (with BHCreative)
- Client-side only; Java 8+ runtime, JDK 17 to build

**Config:** `config/f3mod.properties`

---

### Beta-Fixed-Menus
🔗 https://github.com/i-is-evil-duck/Beta-Fixed-Menus

Small client-side fix for the **Controls** (keybinds) menu when many mods add keybinds. Vanilla places the Done button too low and it overlaps keybind buttons.

**Features:**
- Done button stays fixed at the bottom
- Keybind list becomes scrollable (up/down buttons)
- Buttons are hidden/clamped to the list area so they never overlap Done

---

### Beta-Mod-Menu
🔗 https://github.com/i-is-evil-duck/Beta-Mod-Menu
🟢 Modrinth: https://modrinth.com/mod/beta-mod-menu

A lightweight mod list menu for Babric b1.7.3, adding a **Mods** button to the title screen.

**Features:**
- Lists installed Fabric/Babric mods (name, version, id, description)
- Built-in config screen for **Chat History** (`config/chathistory.properties`)
- Optional interop with **Mod Menu Babric** so Configure can open other mods' config screens

---

### Chat History
🔗 https://github.com/i-is-evil-duck/b1.7.3-chat-history
🟢 Modrinth: https://modrinth.com/mod/beta-chat-history

A small client-side Babric mod that adds chat/command history.

**Features:**
- **Up Arrow:** cycle to previous sent message/command
- **Down Arrow:** cycle forward, then restore your in-progress draft
- Works for both chat and `/` commands
- Max history size configurable in `config/chathistory.properties` (`maxHistory=200`, range 10-5000)
- Client-side only, history stored in memory per session

---

### Beta Player List
🔗 https://github.com/i-is-evil-duck/b1.7.3-player-list
🟢 Modrinth: https://modrinth.com/mod/player-list

A small client-side Babric mod that shows a modern-style player list overlay while holding **Tab**.

**Features:**
- Hold Tab to show the overlay
- Sorted player names from the current world, own name highlighted
- Hidden while a screen/menu is open
- Client-side only; because Beta 1.7.3 has no modern tab-list networking, it only lists players known to the client world (loaded/tracked nearby)

---

### Babric Distant Terrain
🔗 https://github.com/i-is-evil-duck/babric_distant_terrain

**Work in progress.** A modular distant-terrain LOD renderer for Beta 1.7.3 (StationAPI), intended to give a Distant Horizons-like experience.

**Notes:**
- Captures surface data from real chunks and keeps it after normal chunk unload
- Renderer-independent `lod` packages (`TerrainTileData`, `LodLevel`, `LodMesh`, `LodMeshGenerator`, `LodTileKey`, `LodManager`) kept free of Minecraft/StationAPI/LWJGL so the system can be ported to a TeaVM browser client later
- Platform-specific code lives in adapter/integration packages, GL calls only in the client renderer

---

## Server Plugins (CraftBukkit)

### b1.7.3 Land Claims
🔗 https://github.com/i-is-evil-duck/b1.7.3-Land-Claims
🟢 Modrinth: https://modrinth.com/project/betaclaims

2D land protection plugin for CraftBukkit Beta 1.7.3 servers. Players select an X/Z area and the claim protects the full world height (0-127). Owners can trust friends and control default permissions per claim.

**Features:**
- **2D claims** (X/Z selection, full height 0-127)
- **Selection wand** (`/wand`, golden shovel; left-click = pos1, right-click = pos2)
- **Per-claim permissions** for non-trusted players: `build`, `interact`, `container`, `use`
- **Per-claim trust list**
- **Owner controls** for perms and trusted players
- **Overlap protection**
- **Configurable limits:** max claims per player, max claim area, max side length
- **YAML persistence** (`plugins/LandClaims/claims.yml`)
- **OP bypass** (configurable)

**Commands:**
- `/wand` - get the selection wand
- `/lc help`
- `/lc setpos1` / `/lc setpos2`
- `/lc pos1 <x> <y> <z> [world]` / `/lc pos2 <x> <y> <z> [world]`
- `/lc create <name>` / `/lc remove <id>`
- `/lc info [id]` / `/lc list [player]` / `/lc here`
- `/lc trust <id> <player>` / `/lc untrust <id> <player>`
- `/lc perm <id> <build|interact|container|use> <true|false>`
- `/lc reload`

**Aliases:** `/lc`, `/claim`

---

### b1.7.3 Zombie Flesh
🔗 https://github.com/i-is-evil-duck/b1.7.3-Zombie-Flesh
🟢 Modrinth: https://modrinth.com/plugin/zombieflesh

Brings a simple rotten-flesh mechanic to Beta 1.7.3.

**How it works:**
- When a zombie dies, default drops are cleared and replaced with a custom drop.
- Right-clicking Rotten Flesh consumes it and heals the player.

**Features:**
- Zombies drop either a feather (`288`) or Rotten Flesh (`305`), 50/50
- Rotten Flesh heals 3 hearts (6 HP), capped at full health, and is consumed on use
- No commands or config required

**Notes:**
- Requires a client-side texture pack for item `305` to look like rotten flesh.

---

## Clients / Ports

### Beta 1.7.3 Patched
🔗 https://github.com/i-is-evil-duck/Beta-1.7.3-patched

A patched browser port of Beta 1.7.3, playable [here](https://peytonplayz595.github.io/Beta-1.7.3/web/).

**Credits:**
- **PeytonPlayz585** - original Eaglercraft/Beta 1.7.3 web port
- **j3ly** - patching and modding

**Ported mods** (toggle via **Mods and Texture Packs** on the title screen or **Mods...** in the pause menu; saved to `minecraft/webmods.txt`):
- Chat History
- Enhanced F3
- Player List
- Death Coords
- Sheep Eat Grass
- Omnilook (Free Look)
- My Name Tag
- Minimap
- Skin Layers
- Entity Culling (ported from Entity Culling by tr7zw)

Also includes controller support, GUI/menu navigation work and the wooden slab mining fix in the patched source.

---

## Modpacks / Tooling

### Babric Pack
🔗 https://github.com/i-is-evil-duck/babric-pack

A ready-to-use Prism/MultiMC **Babric b1.7.3 instance** (`babric-b1.7.3`) with a curated mod set already installed, including StationAPI, OptiFine + OptiBabric, F3Mod, Chat History, Player List, Minimap, Omnilook, Skin Layers, Entity Culling and more.

Use it as a starting point for a Beta 1.7.3 modded client - just import the instance into your launcher.

---

### OptiBabric
🔗 https://github.com/i-is-evil-duck/OptiBabric-master

An OptiFabric fork for Beta 1.7.3 / Babric that loads OptiFine into Fabric. OptiFine is **not** bundled and must be downloaded separately.

**Fixes in this build:**
- Compatibility with Fabric Loader 0.19.5
- Compatibility with current Babric ModMenu and StationAPI 2.0.0-alpha.6.5
- Compatibility with OptiFine's replacement text renderer

**Supported editions:** HD G, HD S G, HD MT G2, HD MT G2 + Long Distance Patch 1.1, HD AA G5 (without StationAPI).

See `WRITEUP.md` and `PATCH_NOTES.md` for the full root-cause write-up and patch details.

---

## Other Projects

### Void.Keep
🔗 https://github.com/i-is-evil-duck/Void.Keep-rewrite

Keep your inventory and XP when falling into the void. Multi-loader rewrite (Stonecutter workspace with `forge` and `paper` modules).

**Builds:**
- Forge: 1.18 - 1.21.4
- NeoForge: 1.20.2 - 1.21.4
- Fabric: 1.17 - 1.21.4 (requires Fabric Loader >= 0.14.0 and Fabric API)
- Paper: 1.21.4 plugin (`/paper`)

[Modrinth Page](https://modrinth.com/plugin/voidkeep)

---

## Also on GitHub (not cloned in this workspace)

- **b1.7.3 Client** - WIP Beta 1.7.3 bot/client (gravity toggle, more planned): https://github.com/i-is-evil-duck/b1.7.3-client
- **b1.7.3 Auth** - password authentication plugin (`/register`, `/login`, IP auto-login): https://github.com/i-is-evil-duck/b1.7.3-Auth · [Modrinth](https://modrinth.com/plugin/betaauth)
- **b1.7.3 Death Notif** - random custom death messages, per-player pools: https://github.com/i-is-evil-duck/b1.7.3-Death-Notif · [Modrinth](https://modrinth.com/plugin/death-notifs)
- **b1.7.3 Color Chat** - ranks, name/message colors, `/cc` admin commands: https://github.com/i-is-evil-duck/b1.7.3-Color-Chat · [Modrinth](https://modrinth.com/plugin/color-chat)
- **b1.7.3 More Items** - rotten flesh, apple/cocoa drops, `/zomb`: https://github.com/i-is-evil-duck/b1.7.3-More-Items
- **Herobrine Plugin** - NMS packet-based fake Herobrine entity, structures and stalking: https://github.com/i-is-evil-duck/HerobrinePlugin

## Views

<img src="https://count.getloli.com/get/@ducky-b1.7.3-projects?theme=rule34" />
