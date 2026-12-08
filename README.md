# H3MP2 — multiplayer for H3VR2

*Русский: [README.ru.md](README.ru.md)*

A multiplayer mod for **Hot Dogs, Horseshoes & Hand Grenades 2** (Quest build, played on PC through
**Venture**): players see each other at the base and in a shared raid, shoot, throw grenades and hand items over.

> The mod was made with AI (Claude) under the author's direction and tested by the author. It is not
> affiliated with the game's developers. No game files are stored or distributed here: a release contains
> the mod, a small dedicated server and the H3MP2 app, which adds the mod loader to your own copy of the
> game.

**Current version: 0.10.5 (test build)** — download `H3MP2-0.10.5.zip` from [Releases](../../releases).
0.10.0 fixed what the first game by two real players turned up and added the H3MP2 app and the first step
of a shared raid; 0.10.1 makes the shared raid sturdier and prepares shared enemies; 0.10.2–0.10.5 make the app guard
the game's files better and the mod and the connection sturdier. This version has not
been played in the headset yet. Notes for every version are in [docs/releases](docs/releases).

## Features

- You see each other: body, hands and fingers, clothes, nickname above the head.
- Guns in hands with all moving parts (slide, hammer, cylinder, trigger), rounds in magazines and
  cylinders.
- Shots: sound, muzzle flash, bullets hit. Grenade explosions.
- Items the other player held and put down stay visible where they lie.
- **Taking an item by hand:** close your hand on the other player's item and the real item moves into your
  hand. Coins move the same way and go into your own ATM.
- **Slowmotion for both:** the power-up taken by one player slows time for everyone. Other power-ups are
  personal.
- **Shared raid (first step):** when one player starts a raid, the others' next raid goes to the same
  level with the same seed and weather. Everyone keeps their own loadout and extraction.
- In-game notices (who joined, connection, item received, raid) and a status panel on your left wrist (server
  and players). Both can be turned off in the app.
- Reconnects by itself within 5–10 seconds if the connection or the server drops.
- The H3MP2 app installs the mod into Venture, shows versions and updates, runs the server and finds
  servers on your network.

**Not yet:** shared enemies in a raid (on the shared level each player has their own enemies), damage to
each other, voice (use Discord). Money, storage and progress stay personal.

| | |
|---|---|
| Game version | 20261204F (Venture folder `200584`) |
| Platform | Venture on PC only (a patched APK does not run on a real Quest) |
| Players | made for 2; tested with 3 (one player and two bots) |
| Network | LAN, a virtual LAN (Radmin VPN / ZeroTier / Tailscale) or UDP port 7777 forwarded |
| Other mods | Cursed works together with H3MP2; best if both players have it |
| Versions | every player and the server need the same H3MP2 version (0.10.x does not play with 0.9.x) |

## Installation

Full guide: **[INSTALL_EN.md](INSTALL_EN.md)** · [Инструкция (RU)](INSTALL.md)

1. Unpack `H3MP2-0.10.5.zip` and run **`H3MP2-Setup.exe`**. It installs the **H3MP2 app** (Start menu
   and Desktop shortcuts, no admin rights).
2. Close Venture and press **"Install"**. The app finds the game and Venture on any drive, adds the mod
   loader to **your own** copy of the game and installs the mod (on Venture 0.3+ into the Mods tab).
   Nothing to drag; the original is kept and "Restore original game" brings it back.
3. One player: **"Host"** page → "Start server" → send the friend the code. The other: **"Play"** page →
   paste the code → "Join". On the same network (LAN, Radmin VPN, ZeroTier) the server shows up in the
   list by itself.
4. Both start the game and go to the base: you see each other within 5–10 seconds.

The app only swaps the game's `libmain.so` for the mod loader and re-signs **your own** copy with a key
created on your PC. It does not touch the manifest, game code or license checks. No game files are sent
anywhere. Never share your patched game: everyone makes their own.

## Known limits

- In a raid the level, seed and weather are shared, but each player has their own enemies.
- No damage between players.
- Tied to game version 20261204F: after a game update a new mod build is needed.
- Windows SmartScreen may warn about `H3MP2-Setup.exe` (unsigned): "More info" → "Run anyway".

Found a problem? Open an [issue](../../issues) with the game log
`%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log` and a short description.

## How this mod was made

The mod was written with the AI assistant **Claude** (Anthropic) under my direction. I set what the mod
must do and decided how co-op must work (what is shared and what stays personal), and I tested every
version in the headset myself against bot players, sending logs and videos back after each session. The
AI wrote the code and the network protocol, analysed the game's code to find what to hook, and fixed the
problems I found in testing. No AI-generated art, models, textures or audio are included.

## License

© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on
GitHub and on my Nexus Mods page for it. You may play it, show it in videos and streams (name the mod, its
author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections.
Re-uploads, modified versions, translations and reusing the code need my permission — Discord:
**immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts:
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
