# H3MP2 — multiplayer for H3VR2

*Русский: [README.ru.md](README.ru.md)*

> **In development — files are not distributed yet.**
> H3MP2 and H3VR2 Mod Manager are still being built and tested, so there is nothing to download for now. This
> page shows what is coming. Press **Watch → Custom → Releases** (or **Star**) to be notified when the first
> release comes out.

A co-op multiplayer mod for **Hot Dogs, Horseshoes & Hand Grenades 2** (Quest build, played on PC through
**Venture**): you and your friends see each other at the base and in the same raid. You fight the same enemies,
shoot, throw grenades, hand items to each other and split the loot.

![Another player's avatar holding a rifle](docs/images/game_avatar.jpg)

| | |
|---|---|
| ![Two players in the armory](docs/images/game_armory.jpg) | ![A shared raid](docs/images/game_raid_room.jpg) |
| ![A fight in a raid](docs/images/game_fight.jpg) | ![Raid level, another player on the stairs](docs/images/game_raid_basement.jpg) |

*Screenshots from a test session. The other player's nickname is blurred.*

## What you get

### Players
- You see each other: body, head, hands and fingers, clothes, the nickname above the head. The body bends,
  crouches and squats the way the player does.
- Guns in the other player's hands with every moving part (slide, hammer, cylinder, trigger) and the rounds in
  magazines and cylinders.
- Shots with sound and muzzle flash, bullets that hit things, grenade blasts.
- **Hand things over:** close your hand on the other player's item and the real item moves into your hand.
  Coins move the same way and go into your own ATM.
- Hits on players show blood and a wound on the avatar; wounds fade as health comes back.
- Friendly fire, melee between players and the damage players take are settings of the server.

### Raids
- Start a raid together or follow a friend into it: the level, its seed and the weather are the same for
  everybody. Everyone goes where they like on the level.
- **Shared enemies:** every player sees the same enemies, and they see, hear and attack every player. A kill by
  anybody counts for all, enemies keep their loot, exploding enemies explode for everybody.
- Drones, turrets, mines and health pickups of the level are shared. So are doors, laser grids, the alarm,
  locks, security fuses, keycard readers and trapped prisoners.
- **Shared loot:** what one player takes from a crate is gone for the others; broken things stay broken for
  everybody.
- The raid goes on when its leader leaves: another player takes over the enemies.
- **Slow-motion for all:** the power-up taken by one player slows time for everyone (other power-ups stay
  personal).

### Settings, right in the game
- Every setting changes in a running game: no restarts. The host's settings are the **server's rules** for
  every player (friendly fire, shared enemies, enemy health, damage taken…); personal settings (nicknames,
  clothes, language, notices) are each player's own.
- **A settings menu on the wrist:** the game's wrist menu gets an H3MP2 block (server, players, ping) with a
  settings menu above it. It uses the game's own font and colours and never covers the game's menu. Rest a
  fingertip on a line to change it. Only the host sees the server's rules there.
- In-game notices: who joined or left, connection, raid, rule changes.

### Connection
- LAN, a virtual LAN (Radmin VPN / ZeroTier / Tailscale) or the internet. The app opens the port on your router
  by itself (UPnP) and gives you a short code to send to friends.
- Reconnects by itself within seconds if the connection or the server drops. A long level load does not drop
  you any more.
- Made for 2 players; tested with a server and 6 bot players at once.

### Not shared
Money, storage, progress and loadouts stay each player's own. Voice is not included: use Discord.

## H3VR2 Mod Manager

The mod comes with **H3VR2 Mod Manager**, a Windows app that does the setup in one click and is a general mod
manager for H3VR2 in Venture:

- Finds the game and Venture on any drive and adds the Scotland2-compatible mod loader to **your own** copy of
  the game. The original is kept; one button brings it back.
- Installs, switches and removes `.qmod` mods (drop a file into the window); on Venture 0.3+ they show up in
  Venture's Mods tab.
- **Play / Host pages:** start a server with one button, join with a friend's code, see servers on your network.
- Settings of H3MP2 and of the [Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) mod with search and
  sections; they apply in a running game.
- Updates itself and the mods; English, Russian, Polish, German and Spanish.

| | |
|---|---|
| ![Mods page](docs/images/manager_mods_en.jpg) | ![H3MP2 settings](docs/images/manager_h3mp2_settings_en.jpg) |
| ![Play page](docs/images/manager_play_en.jpg) | ![Cursed settings](docs/images/manager_cursed_settings_en.jpg) |

## What you will need

| | |
|---|---|
| Game | H3VR2, version 20261204F (a new game version needs a new mod build) |
| Platform | Venture on a Windows PC (a patched APK does not run on a real Quest) |
| Players | every player needs the same H3MP2 version and their own copy of the game |
| Other mods | [Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) works together with H3MP2 |

No game files are stored or distributed here. H3VR2 Mod Manager only swaps the game's `libmain.so` in **your
own** copy of the game for the mod loader and re-signs it with a key created on your PC; it does not touch the
game's code or license checks. Everyone makes their own modded copy.

Installation guides (for when the files are out): [INSTALL_EN.md](INSTALL_EN.md) · [Инструкция (RU)](INSTALL.md)

## How this mod is made

The mod is written with the AI assistant **Claude** (Anthropic) under my direction. I decide what the mod must
do and how co-op works (what is shared and what stays personal), and every version is tested in the headset by
me and by testers, with logs and videos sent back after each session. The AI writes the code and the network
protocol, analyses the game's code to find what to hook, and fixes the problems found in testing. No
AI-generated art, models, textures or audio are included. H3MP2 is not affiliated with the game's developers.

## License

© 2026 ImmortalSouull. All rights reserved — H3MP2 and H3VR2 Mod Manager are **not open source**. They are
published only here on GitHub and on my Nexus Mods page. You may use them, show them in videos and streams
(name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add them to
Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission —
Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
