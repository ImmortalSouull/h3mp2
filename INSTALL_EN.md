# Installing H3MP2 (Venture on PC)

*Русская версия: [INSTALL.md](INSTALL.md).*

**In short:** both players unpack the archive and run `H3MP2-Setup.exe` → drag the new APK and
`h3mp2.qmod` into Venture's Mods tab → one player runs the server, the other checks the connection →
both start the game.

> **Important**
> - Works only in **Venture** on PC. A patched APK will not run on a real Quest.
> - Each player needs **their own purchased** copy of H3VR2 in Venture. No game files are in this
>   repository. Never share your patched APK: everyone makes their own.
> - Built for game version **20261204F** (Venture folder `200584`). Both players need the same version.

## 1. Download

`H3MP2-0.9.0.zip` from [Releases](../../releases) → **Assets**. Both players need the same version.

| File | What it is |
|---|---|
| `H3MP2-Setup.exe` | setup: adds the mod loader to your copy of the game and saves the settings |
| `h3mp2.qmod` | the mod itself |
| `h3mp_node.exe` | the server and the connection check |
| `Start server.bat` | starts the server |
| `Check connection.bat` | checks that the other PC's server can be reached |
| `README_EN.txt`, `ПРОЧТИ.txt` | short instructions |
| `Что проверить.txt` | a 20-minute checklist for the first game together (Russian) |

## 2. Run the setup

1. Unpack the archive into any folder (not inside the archive window).
2. Start H3VR2 in Venture at least once before (the setup needs the game's data folder).
3. Run `H3MP2-Setup.exe`. Windows may say "Windows protected your PC" — click **More info → Run anyway**
   (the program is not code-signed).
4. Choose **2 - English**, then answer:
   - **nickname** — shown above your head (up to 32 characters);
   - **who runs the server** — `1` me, `2` my friend; for `2` type the friend's address.
5. The setup writes `H3VR2-200584-h3mp2.apk` next to itself and opens that folder.

The first run creates your own signing key in `%USERPROFILE%\.h3mp2\`; later runs reuse it. It never
leaves your PC.

## 3. Add the files in Venture

1. Venture → H3VR2 → **Mods** tab.
2. Drag `H3VR2-200584-h3mp2.apk` there, then `h3mp2.qmod`.
3. If the Cursed mod is enabled, turn it off while playing together.

## 4. Connect the PCs

The game uses UDP port **7777** on the server PC. Pick one way:

- **Same home network** — use the server PC's local address (`ipconfig` → IPv4, e.g. `192.168.1.20`).
- **Virtual LAN (easiest over the internet)** — both install [Radmin VPN](https://www.radmin-vpn.com/),
  [ZeroTier](https://www.zerotier.com/) or [Tailscale](https://tailscale.com/), join one network, and
  use the server PC's address in that program.
- **Port forwarding** — forward UDP 7777 on the server player's router to their PC, and the other
  player uses the public IP.

Then:

1. The server player runs **`Start server.bat`** and keeps the window open. If Windows Firewall asks,
   allow access on private and public networks.
2. The other player runs **`Check connection.bat`** and types the server PC's address. "подключён"
   (connected) and a ping mean the network is fine. If it fails, check the address, the VPN program and
   the firewall — it is not a game problem.

## 5. Play

Both start the game and go to the base. You see each other within 5–10 seconds. If the connection drops,
the mod reconnects by itself.

To change the nickname or address later, run `H3MP2-Setup.exe` again (the APK can stay as it is; the old
settings are kept as `h3mp2.cfg.bak`).

## Settings file

`h3mp2.cfg` is in `%LOCALAPPDATA%\Venture\data\users\<id>\com.rustltd.h3vr2\external\ModData\com.rustltd.h3vr2\`:

```
mode=join
ip=127.0.0.1
port=7777
name=Player
```

`ip` is the server PC's address (`127.0.0.1` if the server runs on your own PC). Restart the game after
editing it.

## Removing the mod

Venture → Mods → delete h3mp2. To get the game back without the loader, reinstall the game in Venture.

## Problems

Send the game log `%LOCALAPPDATA%\Venture\logs\runtime-com.rustltd.h3vr2.log` with a short description of
what happened and roughly when: [Issues](../../issues) or Discord **immortal_souul**.
