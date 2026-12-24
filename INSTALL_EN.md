# Installing H3MP2 (Venture or RETUBED on PC)

*Русская версия: [INSTALL.md](INSTALL.md).*

**In short:** both players unpack the archive and run `H3VR2-Mod-Manager-H3MP2-Setup.exe` → press
**"Install loader and H3MP2"** in the H3VR2 Mod Manager window → one player starts the server on the **"Host"** page and sends the code, the other pastes
the code on the **"Play"** page → both start the game.

> **Important**
> - Works in **Venture** and **RETUBED** on PC. The patched game will not run on a real Quest.
> - Every player needs **their own purchased** H3VR2. This repository contains no game files.
>   The app changes only your own copy on your own PC; never share it.
> - Built for game version **20261215C** (folder `200599` in Venture) and **Venture 0.3.0** or **RETUBED**. Every player needs
>   the same game version and H3MP2 1.2.0 (the game warns when players have different versions).

## 1. Download

`H3VR2-Mod-Manager-h3mp2-1.3.0.zip` in [Releases](../../releases/latest) → **Assets**. Every player needs the same version.

| File in the zip | What it is |
|---|---|
| `H3VR2-Mod-Manager-H3MP2-Setup.exe` | H3VR2 Mod Manager with H3MP2 and Cursed inside: loader, mods, server, connecting, settings |
| `ПРОЧТИ.txt`, `README_EN.txt` | short guide (Russian, English) |
| `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` | license and third-party parts |

The server, the connection check and restoring the original game are all in the program. Next to it under Assets is the
mod alone, `h3mp2.qmod` for Venture and `ImmortalSouull-H3MP2-1.2.0.zip` for RETUBED, for players who already have
[H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager): open it with the program ("Add mod").

Already have an older H3MP2 test build or the H3MP2 app 0.10.x? Press "Update" in it, or just run the new setup
over it: your settings stay.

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

### If you play in RETUBED (the PC VR version)

1. Open RETUBED once and let it build the game from your own copy of H3VR2, then close the game.
2. Run the same setup. If both Venture and RETUBED are on the PC, the program asks which one you play in; you can
   switch at any time on the "Status" page. If RETUBED is not found, press **"Choose the RETUBED folder"**.
3. If mods are off in RETUBED, press **"Turn mods on"**: RETUBED downloads its own mod loader (BepInEx).
4. On the **"Mods"** page press **"Install"** next to H3MP2. Settings are kept in RETUBED's
   `BepInEx\config\h3mp2.cfg`, with the same keys as below.

The rest is the same. Venture and RETUBED players use the same server and the same code.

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

In the game: short notices, and an H3MP2 panel above the game's wrist menu with the server and the players. To disconnect
or connect again, hold a fingertip on "Disconnect" or "Connect" for 1.5 seconds.

A fallback without a separate server: "Host" → "No server: my game is the host". Then friends can play only
while you are in the game.

## Settings

The **"Options"** page writes `h3mp2.cfg` of every account at once and takes effect at once, even in a running game
(within a second or two). If you host, the server's rules change for every player without a restart.
In the headset the same can be changed from the wrist menu: "Settings" on the H3MP2 panel, then rest a finger on a line for
half a second. The tab "Rules" shows the server's rules; only the host can change them.
"Everything on (recommended)" is the recommended set; "Nothing extra" turns off the notices and the wrist menu block.

The file is in `%LOCALAPPDATA%\Venture\data\users\<id>\com.rustltd.h3vr2\external\ModData\com.rustltd.h3vr2\`
("Help" → "Mod settings folder"). It can be edited by hand too:

| Key | Default | What it does |
|---|---|---|
| `mode` | `join` | `join` — connect to a server, `host` — the game is the server, `off` — the mod stays silent |
| `ip`, `port` | `127.0.0.1`, `7777` | server address |
| `name` | — | nickname above your head (up to 32 characters) |
| `items` | `1` | items lying in the world |
| `spawned` | `1` | an item from the terminal shows up for others at once, not after it is held |
| `give` | `1` | take the other player's item by hand |
| `snatch` | `1` | take what another player is holding out of their hand, work their gun's bolt |
| `shots`, `sounds`, `rounds`, `hits`, `blasts` | `1` | shots, gun sounds, rounds, bullets, explosions |
| `slowmo` | `1` | slowmotion slows everyone |
| `raid` | `1` | shared raid: follow whoever starts a raid first |
| `notify`, `wristmenu` | `1` | notices in the game, H3MP2 panel above the wrist menu |
| `pvp` | `1` | friendly fire: other players' bullets hurt you |
| `pvp_melee` | `1` | melee weapons hurt other players (together with `pvp`) |
| `pvp_grenades` | `1` | other players' grenades hurt you (together with `pvp`) |
| `melee_damage` | `100` | strength of melee blows at players, % (25–300) |
| `enemy_hearing` | `1` | enemies hear the other players' shots and blasts |
| `level_sync` | `1` | shared doors, laser grids, alarm and broken things on a level |
| `loot_sync` | `1` | shared raid loot: a level item one player takes is gone for everybody |
| `enemy_health` | `100` | health of raid enemies, % (50–300) |
| `damage_taken` | `100` | all the damage players take, % (25–300) |
| `labels`, `clothes` | `1` | nicknames above players, other players' clothes (personal) |
| `nick_color` | — | the colour of your nickname for the others, `#rrggbb` (empty = white) |
| `nick_colors` | `1` | show the others' nickname colours (personal) |
| `menu_style` | `classic` | the look of the wrist menu: `classic` (grey) or `bunker`; the Mod Manager writes it with its own style (personal) |
| `menu_accent` | — | the wrist menu's highlight colour, `#rrggbb` (empty = the look's own; personal) |
| `lang` | `en` | language of the in-game texts: `ru`, `en`, `pl`, `de`, `es` |
| `sentry` | `1` | diagnostic reports to the author |
| `log_detail` | `0` | `1` = more of these reports and one more line a minute in the log |

## Updates

The app checks GitHub for new versions by itself ("Status" → "Check for updates"). When a new one is
out, "Update now" downloads it, verifies it, replaces the program and reinstalls the mod into the game.

## Reports to the author

So that the author sees errors without anyone mailing logs, the mod sends diagnostic reports: lines of
the mod's own log (which game functions were found, what was sent and received, warnings), the mod
version, the game version and a random code instead of your nickname (made once on your PC, so that the reports of
two players can be told apart). Nicknames, IP addresses and your Windows user name are cut out before a line is written; no game files, saves or account data are sent. A report goes to the game server (`h3mp_node.exe`), which
passes it on to [Sentry](https://sentry.io) (stored in the EU). On receipt Sentry works out the country
and city of the server PC; the address itself is not kept. The app sends its own errors the same way
(with the mod, game and Venture versions; paths with your user name are hidden).

Turn it off for yourself — "Options" → "Send diagnostic reports to the author" (writes `sentry=0`). When the
host turns it off, the server started in their window passes on nobody's reports.

## Removing the mod

Only H3MP2: "Mods" page → the bin next to H3MP2 (or switch it off). Everything: "Mods" → **"Restore
original game"** — the loader goes, the mods are switched off but stay in the list. Or "Windows Settings →
Apps → H3VR2 Mod Manager → Uninstall", which offers the same. The `h3mp2.cfg` settings stay.

## Problems

H3VR2 Mod Manager → **"Tools"** → **"Check"** finds most installation problems and fixes them ("Fix").
For a bug report: "Tools" → **"Collect and save…"** puts the game and program logs
into one file. Send it with a short description of what happened and roughly when: [Issues](../../issues) or
Discord **immortal_souul**.

## License

H3MP2 and H3VR2 Mod Manager are closed source, all rights reserved © 2026 ImmortalSouull: see
[LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
