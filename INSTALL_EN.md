# Installing H3MP2 (Venture on PC)

> **H3MP2 is still in development — files are not distributed yet.** This guide is for the first release;
> there is nothing to download for now.

*Русская версия: [INSTALL.md](INSTALL.md).*

**In short:** both players unpack the archive and run `H3VR2-Mod-Manager-H3MP2-Setup.exe` → press
**"Install loader and H3MP2"** in the H3VR2 Mod Manager window → one player starts the server on the **"Host"** page and sends the code, the other pastes
the code on the **"Play"** page → both start the game.

> **Important**
> - Works only in **Venture** on PC. The patched game will not run on a real Quest.
> - Every player needs **their own purchased** H3VR2 in Venture. This repository contains no game files.
>   The app changes only your own copy on your own PC; never share it.
> - Built for game version **20261204F** (folder `200584` in Venture). Both players need the same game
>   version and H3MP2 0.12.0 (shared enemies changed the network: 0.11.x and older do not play with it).

## 1. Download

`H3MP2-0.12.0.zip` in [Releases](../../releases) → **Assets**. Both players need the same version.
(`H3VR2-Mod-Manager-0.12.0.zip` there is the clean mod manager without H3MP2, for single-player mods.)

Already have the H3MP2 app 0.10.x? Then nothing to download: "Status" → "Update". The app becomes H3VR2 Mod
Manager by itself, keeps your settings, removes the old program and puts the new loader in.

| File | What it is |
|---|---|
| `H3VR2-Mod-Manager-H3MP2-Setup.exe` | H3VR2 Mod Manager with H3MP2 and Cursed built in: loader, mods, server, connecting, settings |
| `h3mp2.qmod` | the mod itself (the app installs it; the file is for installing by hand) |
| `h3mp_node.exe` | windowless server (for a separate server PC) and connection check |
| `Start server.bat`, `Check connection.bat` | the same through `h3mp_node.exe`, without the app |
| `Restore original game.bat` | get the original game back without the app |
| `H3MP2-Console.exe` | console install (the same as "Install", for when the window does not open) |
| `ПРОЧТИ.txt`, `README_EN.txt` | short guide |
| `Что проверить.txt` | plan for the first game together (Russian) |

## 2. Install the app and the mod

1. Unpack the archive into any folder (do not run it from inside the archive window).
2. Start H3VR2 in Venture at least once (the game's data folder must exist), then close Venture.
3. Run `H3VR2-Mod-Manager-H3MP2-Setup.exe`. Windows may say "Windows protected your PC" — **More info →
   Run anyway** (the program has no code signature). The app installs itself into
   `%LOCALAPPDATA%\Programs\H3VR2 Mod Manager` (no admin rights), adds Desktop and Start menu shortcuts and
   opens the H3VR2 Mod Manager window. The language is at the top right.
4. The **"Status"** page shows three cards: loader and mods, the H3VR2 game (version and "OK"), Venture.
5. Press **"Install loader and H3MP2"**. The app finds the game and Venture's data on any drive and for any
   Venture version, adds the mod loader to **your own** copy of the game (the original is kept next to it)
   and installs H3MP2 for every Venture account:
   - **Venture 0.2.x** (no Mods tab) — straight into the game's files;
   - **Venture 0.3 alpha and newer** — into the **Mods** tab, where it shows up as "H3MP2", switched on.

   Nothing to drag. If Venture is still open, the app asks you to close it (there is a "Close Venture"
   button). Game not found — "Search all drives" or "Choose folder…".
6. Done when the "Status" page says **"Ready to play"**.

The loader is signed with your own key, created on this PC in `%USERPROFILE%\.h3mp2\`; it never leaves
the PC. The app changes only the game's `libmain.so` (to the mod loader) and the signature; the manifest,
game code and license checks are not touched.

The **Cursed** mod is on the **"Mods"** page → "Included mods" → "Install" and works together with H3MP2.
In co-op it is best if every player has it. Any other `.qmod` mod goes the same way: "Add mod (.qmod)" or drop
the file into the window; each mod has a switch and a bin to turn it off or remove it.

## 3. Connect the PCs

The game uses UDP port **7777** on the server PC. Pick one way:

- **Same home network** — nothing to set up, the friend's server shows up in the list by itself.
- **Over the internet, router with UPnP (nothing to set up)** — when the app starts its server, it opens
  UDP 7777 on the router by itself (UPnP) and shows the external address and **"Code for friends over the
  internet"** on the **"Host"** page — send that code. If the game itself hosts, the same page has **"Open
  the port on the router"**. The port is closed again when the server stops or the app exits. Turned off in
  "Options" → "Network". If the router has no UPnP or it is off, or the router's own external address is
  private (double NAT, the provider's CGNAT), the app says so; then use a virtual network or forward by hand.
- **Virtual network (works with any router)** — both install [Radmin VPN](https://www.radmin-vpn.com/),
  [ZeroTier](https://www.zerotier.com/) or [Tailscale](https://tailscale.com/) and join one network. The
  invite code picks the right address by itself. (Tailscale does not pass network discovery — use the
  code.)
- **Port forwarding by hand** — without UPnP: the player who runs the server forwards UDP 7777 to their PC
  on the router; the other enters the external IP instead of the code.

## 4. Play

1. **Whoever runs the server:** **"Host"** page → **"Start server"** → **"Copy code"** and send the code
   to the friend (like `H3-7KQ2-M9TX`). The server runs inside the window; "Minimize to tray" hides the
   window and the server keeps running. If Windows Firewall has no rule for UDP 7777, the same page has
   **"Allow in firewall"** (Windows asks for admin rights). If you play from this PC too, leave
   "I also play on this PC" on.
2. **The other player:** **"Play"** page → enter your nickname → paste the code (or pick a server under
   "Servers on your network" or "Recent servers") → **"Join"**. **"Check connection"** shows CONNECTED and
   the ping. No answer — check that the server is running, that you are in the same VPN network, and the
   firewall on the server PC; the game is not the problem.
3. Both press **"Start game"** (or start H3VR2 in Venture) and go to the base. You see each other within
   5–10 seconds. If the connection drops, the mod reconnects by itself.

In the game: short notices in front of you, and an H3MP2 block in the game's wrist menu (under the version line)
with the server and players. To disconnect or connect again, hold a fingertip on it for 1.5 seconds.

A fallback without a separate server: "Host" → "No server: my game is the host". Then friends can play only
while you are in the game.

## Settings

The **"Options"** page writes `h3mp2.cfg` of every account at once and takes effect at once, even in a running game
(within a second or two). If you host, the server's rules change for every player without a restart.
In the headset the same can be changed in the game's wrist menu: "[ Settings ]" above the H3MP2 block (rest a
finger on a line for half a second); the "Server rules" section is there for the host only.
"Everything on (recommended)" is the recommended set; "Nothing extra" turns off the notices and the wrist menu block.

The file is in `%LOCALAPPDATA%\Venture\data\users\<id>\com.rustltd.h3vr2\external\ModData\com.rustltd.h3vr2\`
("Help" → "h3mp2.cfg folder"). It can be edited by hand too:

| Key | Default | What it does |
|---|---|---|
| `mode` | `join` | `join` — connect to a server, `host` — the game is the server, `off` — the mod stays silent |
| `ip`, `port` | `127.0.0.1`, `7777` | server address |
| `name` | — | nickname above your head (up to 32 characters) |
| `items` | `1` | items lying in the world |
| `spawned` | `1` | an item from the terminal shows up for others at once, not after it is held |
| `give` | `1` | take the other player's item by hand |
| `shots`, `sounds`, `rounds`, `hits`, `blasts` | `1` | shots, gun sounds, rounds, bullets, explosions |
| `slowmo` | `1` | slowmotion slows everyone |
| `raid` | `1` | shared raid: follow whoever starts a raid first |
| `notify`, `wristmenu` | `1` | notices in front of you, H3MP2 block in the wrist menu |
| `pvp_melee` | `1` | melee weapons hurt other players (together with `pvp`) |
| `melee_damage` | `100` | strength of melee blows at players, % (25–300) |
| `enemy_hearing` | `1` | enemies hear the other players' shots and blasts |
| `level_sync` | `1` | shared doors, laser grids, alarm and broken things on a level |
| `loot_sync` | `1` | shared raid loot: a level item one player takes is gone for everybody (0.14.0) |
| `enemy_health` | `100` | health of raid enemies, % (50–300) (0.14.0) |
| `damage_taken` | `100` | all the damage players take, % (25–300) (0.14.0) |
| `labels`, `clothes` | `1` | nicknames above players, other players' clothes (personal) |
| `lang` | `en` | language of the in-game texts: `ru`, `en`, `pl`, `de`, `es` |
| `sentry` | `1` | diagnostic reports to the author |

## Updates

The app checks GitHub for new versions by itself ("Status" → "Check for updates"). When a new one is
out, "Update now" downloads it, verifies it, replaces the program and reinstalls the mod into the game.

## Reports to the author

So that the author sees errors without anyone mailing logs, the mod sends diagnostic reports: lines of
the mod's own log (which game functions were found, what was sent and received, warnings), the mod
version, the game version and the nickname from the settings. IP addresses are cut out of the text; no
game files, saves or account data are sent. A report goes to the game server (`h3mp_node.exe`), which
passes it on to [Sentry](https://sentry.io) (stored in the EU). On receipt Sentry works out the country
and city of the server PC; the address itself is not kept. The app sends its own errors the same way
(with the mod, game and Venture versions; paths with your user name are hidden).

Turn it off for yourself — "Options" → "Send diagnostic reports to the author" (writes `sentry=0`). Turn it
off on the server for everyone — add `--reports 0` to the command in `Start server.bat`.

## Removing the mod

Only H3MP2: "Mods" page → the bin next to H3MP2 (or switch it off). Everything: "Mods" → **"Restore
original game"** — the loader goes, the mods are switched off but stay in the list. Or "Windows Settings →
Apps → H3VR2 Mod Manager → Uninstall", which offers the same. The `h3mp2.cfg` settings stay.

## Problems

Send the game log ("Help" → "Game logs", file `runtime-com.rustltd.h3vr2.log`) with a short description
of what happened and roughly when: [Issues](../../issues) or Discord **immortal_souul**. The app's own
log: "Help" → "Launcher logs".
