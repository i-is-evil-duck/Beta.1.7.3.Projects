# Beta.1.7.3.Projects

<img alt="Stargazers" src="https://img.shields.io/github/stars/i-is-evil-duck/Beta.1.7.3.Projects?style=for-the-badge&logo=starship&color=C9CBFF&logoColor=D9E0EE&labelColor=302D41">

### All My Minecraft Beta 1.7.3 Projects

This repository is an index of my Minecraft Beta 1.7.3 related projects.

Most plugin projects are built for **CraftBukkit Beta 1.7.3 servers** and were tested with `Bukkit-0.0.0-980-g4ed23b1-b1060jnks` unless noted otherwise.

# Projects

## b1.7.3 Client
🔗 https://github.com/i-is-evil-duck/b1.7.3-client

**Minecraft Beta 1.7.3 bot/client** (WIP)

A work-in-progress Beta 1.7.3 client/bot project.

**Features:**
- Gravity toggle
- More features planned

---

## b1.7.3 Auth
🔗 https://github.com/i-is-evil-duck/b1.7.3-Auth

### Minecraft Beta 1.7.3 Authentication Plugin

A CraftBukkit plugin that adds simple password authentication to Beta 1.7.3 servers. Useful for offline/cracked-style servers where players need to claim their username.

**How it works:**
- When a player joins, they are teleported to a holding position (`0, 100, 0` in their current world) until they authenticate.
- New players register with `/register <password>`.
- Returning players log in with `/login <password>`.
- Movement is blocked before authentication and the player is reminded to log in/register.
- After successful login/registration, the player is returned to their original join location.

**Features:**
- `/register <password>` account creation
- `/login <password>` authentication
- IP-based auto-login (same IP can rejoin without typing password again)
- Configurable IP cache time (default 12 hours)
- Configurable login timeout setting (`login time out`, default 120 sec)
- Local auth storage in `plugins/AuthPlugin/auth.yml`

**Commands:**
- `/register <password>`
- `/login <password>`

---

## b1.7.3 Death Notif
🔗 https://github.com/i-is-evil-duck/b1.7.3-Death-Notif

### Minecraft Beta 1.7.3 Death Notifications Plugin

Adds custom server-wide death messages when a player dies. The plugin broadcasts a random message for the player who died.

**How it works:**
- Listens for player death events.
- Picks a random message from a configured list and broadcasts: `<playername><message>`.
- Supports per-player message pools (matched by lowercase player name) with fallback to `default-messages`.

**Features:**
- Customizable death message pool in `config.yml`
- Per-player custom death message lists (override defaults for specific players)
- Random message selection on each death
- No commands or permissions required (drop-in plugin)

**Config:**
- `plugins/DeathMessages/config.yml`
- `default-messages:` list
- `players:` map of player-specific message lists

---

## b1.7.3 Color Chat
🔗 https://github.com/i-is-evil-duck/b1.7.3-Color-Chat

### Minecraft Beta 1.7.3 Color Chat & Ranks Plugin

Adds configurable chat formatting for Beta 1.7.3 servers, including colored names, colored chat messages, and simple rank/group prefixes.

**How it works:**
- Intercepts chat messages and reformats them.
- Applies an optional rank prefix based on the player's assigned group.
- Supports separate color settings for a player's name and chat message.
- Example format: `[VIP+] PlayerName: message`

**Features:**
- Group/rank prefixes with configurable group name and color
- Per-player group assignment
- Per-player name color and chat color
- Configurable bracket color and `+` color for rank styling
- In-game admin commands to edit settings
- Config saved to `plugins/ColorChat/config.yml`

**Commands:**
- `/colorchat help`
- `/colorchat reload`
- `/colorchat role <player> <group>`
- `/colorchat name <player> <color>`
- `/colorchat chat <player> <color>`
- `/colorchat clear <player>`

**Alias:** `/cc`  
**Permission:** `colorchat.admin` (default: OP)

---

## b1.7.3 Zombie Flesh
🔗 https://github.com/i-is-evil-duck/b1.7.3-Zombie-Flesh

### Minecraft Beta 1.7.3 Rotten Flesh Plugin

Brings a simple rotten-flesh mechanic to Beta 1.7.3.

**How it works:**
- When a zombie dies, default drops are cleared and replaced with a custom drop.
- Right-clicking the rotten flesh item consumes it and heals the player.

**Features:**
- Zombies drop either a feather (`288`) or Rotten Flesh (`305`) with a 50/50 chance
- Rotten Flesh is usable (right-click) to heal 3 hearts (6 HP), capped at full health
- Consumes one rotten flesh item on use
- Lightweight plugin with no commands/config required

**Notes:**
- Requires a client-side texture pack if you want item `305` to appear as rotten flesh visually.

---

## b1.7.3 More Items
🔗 https://github.com/i-is-evil-duck/b1.7.3-More-Items

### Minecraft Beta 1.7.3 More Items Plugin

A small gameplay additions plugin that adds extra drops and a simple spawn command for Beta 1.7.3.

**Features:**
- **Rotten Flesh drops:** Zombies drop Rotten Flesh (`351:2`) 75% of the time, otherwise a feather (`288`)
- **Edible Rotten Flesh:** Right-click Rotten Flesh (`351:2`) to heal 3 hearts (6 HP), consuming one item
- **Apple drops:** Breaking leaves has a 20% chance to drop an apple
- **Cocoa bean drops:** Breaking logs has a 10% chance to drop cocoa beans (`351:3`)
- **Spawn command:** `/zomb` spawns a zombie at your location (player-only)

**Commands:**
- `/zomb` — spawns a zombie at your current location

**Notes:**
- Some dye-based custom items may require a client-side texture pack for the intended appearance.

---

## b1.7.3 Land Claims
🔗 https://github.com/i-is-evil-duck/b1.7.3-Land-Claims

### Minecraft Beta 1.7.3 3D Land Claims Plugin

A command-only land protection plugin for Beta 1.7.3 servers. Players can create 3D cuboid claims (X/Y/Z), manage trusted players, and set per-claim default permissions.

**How it works:**
- Players define two 3D corners with commands (`pos1`/`pos2`), then create a named claim.
- Claims are stored in YAML and reloaded on server start.
- Non-trusted players are blocked based on the claim's default permission settings.
- Owners (and OPs) can manage trust and permissions per claim ID.

**Features:**
- **3D cuboid claims** (includes Y limits; players specify coordinates)
- **Command-only** workflow (no wand/tool selection)
- **Per-claim trust list** for manually adding friends
- **Per-claim default permission overrides** (`build`, `interact`, `container`, `use`)
- **Overlap protection** (overlapping claims are rejected)
- **Configurable limits** for max claims per player, max claim volume, and max side length
- **YAML persistence** (`plugins/LandClaims/claims.yml`)
- **OP bypass** option in config

**Commands:**
- `/landclaim pos1 <x> <y> <z> [world]` / `/landclaim pos2 <x> <y> <z> [world]`
- `/landclaim pos1 here` / `/landclaim pos2 here`
- `/landclaim create <name>`
- `/landclaim remove <id>`
- `/landclaim info [id]`
- `/landclaim list [player]`
- `/landclaim here`
- `/landclaim trust <id> <player>` / `/landclaim untrust <id> <player>`
- `/landclaim perm <id> <build|interact|container|use> <true|false>`
- `/landclaim reload` (OP)

**Aliases:** `/lc`, `/claim`

---

## Herobrine Plugin
🔗 https://github.com/i-is-evil-duck/HerobrinePlugin

### Minecraft Beta 1.7.3 Herobrine Plugin

A Bukkit plugin that adds a Herobrine-style fake player entity to Beta 1.7.3 servers using NMS packet manipulation (old Beta API era).

**How it works:**
- Spawns Herobrine as a fake player-like entity (client-visible) named `Herobrine`.
- Runs periodic server-side behaviors for spawning, stalking, structure generation, and player harassment.
- Uses proximity/range checks for behavior and auto-despawn.

**Features:**
- Fake player entity appearance (`Herobrine`)
- Random spawn chance near a random online player (15% chance every 60 seconds)
- Creepy structure generation every 5 minutes (netherrack pyramid + fire, redstone torch, obsidian cross, hidden lava trap)
- Occasional strike behavior near players (30% chance every 20 seconds, 1-4 hearts damage)
- Stalking behavior: looks at nearest player and teleports behind them when too close
- Lightning retaliation when attacked (invincibility-style effect)
- Auto-despawn when no players are within 200 blocks

**Commands:**
- `/herobrine spawn` — force spawn Herobrine
- `/herobrine despawn` — remove Herobrine
- `/herobrine toggle` — enable/disable spawning

**Permission:** `herobrine.admin` (default: OP)

**Notes:**
- Built against CraftBukkit Beta 1.7.3 NMS internals (packet-based fake player), so compatibility is tied to that Beta server build.
- The entity is primarily client-side/packet-driven; behavior is managed by plugin logic.

## Views

<img src="https://count.getloli.com/get/@ducky-b1.7.3-projects?theme=rule34" />
