# H3VR2: H3MP2 — multiplayer for H3VR2

*Русский: [README.ru.md](README.ru.md)*

A co-op and PvP multiplayer mod for **Hot Dogs, Horseshoes & Hand Grenades 2** on a Windows PC, played through
**Venture** or **RETUBED**: you and your friends see each other at the base and in the same raid. You fight the same
enemies, shoot, throw grenades, hand items to each other and split the loot.

**Current version: 1.2.0.** Download it from [Releases](../../releases/latest):

| File | What it is |
|---|---|
| `H3VR2-Mod-Manager-h3mp2-1.3.0.zip` | **H3VR2 Mod Manager with H3MP2 and Cursed inside**: one installer, the easiest way |
| `h3mp2.qmod` | the mod only for Venture, for players who already have [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager) |
| `ImmortalSouull-H3MP2-1.2.0.zip` | the mod only for RETUBED, for players who already have the Mod Manager |

> The mod was made with AI (Claude) under the author's direction and tested by the author and testers. It is
> not affiliated with the game's developers. No game files are stored or distributed here.

![Another player's avatar holding a rifle](docs/images/game_avatar.jpg)

| | |
|---|---|
| ![Two players in the armory](docs/images/game_armory.jpg) | ![A shared raid](docs/images/game_raid_room.jpg) |
| ![A fight in a raid](docs/images/game_fight.jpg) | ![Raid level, another player on the stairs](docs/images/game_raid_basement.jpg) |

*Screenshots from a test session. The other player's nickname is blurred.*

## What you get

### Players
- You see each other: body, head, hands and fingers, clothes, the nickname above the head in the player's own
  colour. The body bends, crouches and squats the way the player does.
- Guns in the other player's hands with every moving part (slide, hammer, cylinder, break-action barrel,
  trigger), the rounds in magazines and cylinders, and the laser of a laser attachment.
- Shots with sound and muzzle flash, bullets that hit things, cases flying out of the ejection port.
- Grenades: the pulled pin and the lever flying off are seen by everyone, the blast hurts players nearby.
- **Hand things over:** close your hand on the other player's item and the real item moves into your hand.
  Coins move the same way and go into your own ATM.
- **Snatch and help:** close your hand on the grip another player holds and the gun is yours (the host can turn this
  off). Pull the magazine out of their gun, put yours in, or work its bolt while they hold it.
- A knife let go inside another player stays there and they bleed until someone pulls it out.
- Hits on players show blood and a wound on the avatar (in RETUBED only the wound so far); wounds fade as health comes back.
- Friendly fire, grenade friendly fire, melee between players and the damage players take are rules of the
  server.

### Raids
- Start a raid together or follow a friend into it: the level, its seed and the weather are the same for
  everybody. Everyone goes where they like on the level.
- **Shared enemies:** every player sees the same enemies, and they see, hear and attack every player. A kill by
  anybody counts for all, enemies keep their loot, exploding enemies explode for everybody.
- Drones, turrets, mines and health pickups of the level are shared. So are doors, laser grids and sweeping
  lasers, the alarm, locks, security fuses and keycard readers. A prisoner one player frees is free for all.
- **Shared loot:** what one player takes from a crate is gone for the others; broken things stay broken for
  everybody.
- The raid goes on when its leader leaves: another player takes over the enemies, and the hits they took
  meanwhile still count. A long level load does not drop you from the server.
- **Slow-motion for all:** the power-up taken by one player slows time for everyone (other power-ups stay
  personal).
- Server rules for enemy health (50–300 %) and the damage players take (25–300 %).

### Settings, right in the game
- Every setting changes in a running game: no restarts. The host's settings are the **server's rules** for
  every player; personal settings (nicknames, clothes, colours, language, notices) are each player's own.
- **A menu on the wrist:** open the game's wrist menu and an H3MP2 panel stands above it: the server, the ping, the
  players and where they are, and the buttons "Disconnect" and "Settings". Rest a fingertip on a line to change it.
  The host changes the server's rules there; everyone else can see them.
- **Two looks:** grey, or like the entrance of a bunker. The menu follows the style you pick in the Mod Manager
  ("Classic" or "New").
- In-game notices: who joined or left, connection, raid, rule changes, and a warning when players run
  different H3MP2 versions. Short ones are the game's own message at your left wrist, longer ones stand on a small plate
  in front of you.

![The menu on the wrist in both looks, Classic and New](docs/images/game_wrist_menu_en.jpg)

### Connection
- LAN, a virtual LAN (Radmin VPN / ZeroTier / Tailscale) or the internet. The app opens the port on your router
  by itself (UPnP) and gives you a short code to send to friends.
- Reconnects by itself within seconds if the connection or the server drops.
- Made for 2 players and more; tested by two players in the headset and with a server and 6 bot players at once.

### Not shared
Money, storage, progress and loadouts stay each player's own. Ammo terminals refill each player on their own.
Voice is not included: use Discord.

## H3VR2 Mod Manager

The mod comes inside **[H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)**, a Windows
app that does the setup in one click and is a general mod manager for H3VR2 in Venture and RETUBED:

- Finds the game and Venture on any drive and adds the Scotland2-compatible mod loader to **your own** copy of
  the game. The original is kept; one button brings it back.
- Installs, switches and removes `.qmod` mods (drop a file into the window); on Venture 0.3+ they show up in
  Venture's Mods tab.
- **Play / Host pages:** start a server with one button, join with a friend's code, see servers on your network.
- Settings of H3MP2 and [Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) with search and sections; they
  apply in a running game.
- **Tools:** check and fix the installation, earlier mod versions, mod profiles, save backups, collect the logs
  in one file, copy your versions for a bug report.
- Updates itself and the mods; English, Russian, Polish, German and Spanish.

| | |
|---|---|
| ![Mods page](docs/images/manager_mods_en.jpg) | ![H3MP2 settings](docs/images/manager_h3mp2_settings_en.jpg) |
| ![Play page](docs/images/manager_play_en.jpg) | ![Cursed settings](docs/images/manager_cursed_settings_en.jpg) |

## What you will need

| | |
|---|---|
| Game | your own purchased H3VR2, version **20261215C** (folder `200599` in Venture); a new game version needs a new mod build |
| Platform | **Venture 0.3.0** or **RETUBED** on a Windows PC, headset through SteamVR. A modded game does not run on a standalone Quest |
| Players | every player needs H3MP2 1.2.0 and their own copy of the game |
| Other mods | [Cursed](https://github.com/ImmortalSouull/h3vr2-cursed) is included and works together with H3MP2, and so does [Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro) |

No game files are stored or distributed here. H3VR2 Mod Manager only swaps the game's `libmain.so` in **your
own** copy of the game for the mod loader and re-signs it with a key created on your PC; it does not touch the
game's code or license checks. Everyone makes their own modded copy.

## Installation

Full guide: **[INSTALL_EN.md](INSTALL_EN.md)** · [Инструкция (RU)](INSTALL.md)

1. Unpack `H3VR2-Mod-Manager-h3mp2-1.3.0.zip` and run **`H3VR2-Mod-Manager-H3MP2-Setup.exe`** (Windows may warn about an unknown
   publisher: "More info" → "Run anyway").
2. Close the game and press **"Install loader and H3MP2"**.
3. One player: **"Host"** page → **"Start server"** → send the code. The other: **"Play"** page → paste the
   code → **"Join"**.
4. Both press **"Start game"** and go to the base: you see each other within 5–10 seconds.

## Known limits

- Raid cases and plastic boxes stay where they are (so it is in the game) and cannot be handed over; hand over what is
  inside.
- What another player carries in a holster, a pouch or a backpack is not visible.
- Tied to game version 20261215C: after a game update a new mod build is needed (the Mod Manager tells you).
- Over the internet without UPnP (or behind the provider's CGNAT) use a virtual network or forward UDP 7777.
- Windows SmartScreen may warn about the setup exe (it is not code-signed).

## Bugs

Open an [issue](../../issues) or write on Discord **immortal_souul**. Attach the logs: H3VR2 Mod Manager →
**"Tools"** → **"Collect and save…"**, and say roughly when it happened.

## What's new

- **[1.2.0: what is new and what is fixed](docs/releases/v1.2.0.md)**
- [Changelog of every version](docs/CHANGELOG.md)

## How this mod was made

The mod is written with the AI assistant **Claude** (Anthropic) under my direction. I decide what the mod must
do and how co-op works (what is shared and what stays personal), and every version is tested in the headset by
me and by testers, with logs and videos sent back after each session. The AI writes the code and the network
protocol, analyses the game's code to find what to hook, and fixes the problems found in testing. No
AI-generated art, models, textures or audio are included; the wrist menu is drawn by the mod's own code. H3MP2 is not affiliated with the game's developers.

## License

© 2026 ImmortalSouull. All rights reserved — H3MP2 and H3VR2 Mod Manager are **not open source**. They are
published only here on GitHub and on my Nexus Mods page. You may use them, show them in videos and streams
(name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add them to
Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission —
Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
