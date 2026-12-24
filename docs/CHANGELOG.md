# H3VR2: H3MP2 — changelog

*Русский: [CHANGELOG.ru.md](CHANGELOG.ru.md)*

Every public version of H3MP2, the newest first. Files and checksums are in the notes of each version.

## 1.2.0 (24 December 2026)

Game: 20261215C · [Notes and files](https://github.com/ImmortalSouull/h3mp2/releases/tag/v1.2.0)

### New
- **RETUBED:** H3MP2 now also runs in RETUBED, the PC VR version of the game. Venture and RETUBED players play on
  the same server.
- **A new menu on your wrist:** open the game's wrist menu and a panel stands above it, readable in front of any wall. It
  shows the server, the ping, the players and where they are. "Settings" has the tabs "Mine" and "Rules", and "Cursed" if
  you have that mod, now with its new settings for handfuls too. Numbers can be turned down as well as up.
- **Two looks:** grey, or like the entrance of a bunker. The menu follows the style of your Mod Manager ("Classic" or
  "New").
- **New notices:** short ones (who joined, a raid, the connection) are the game's own message at your left wrist. Longer
  ones stand on a small plate in front of you instead of loose text.
- **Take things out of another player's hands:** close your hand on what they hold, a gun by its grip, and it is yours. The
  host can turn this off (rule "Snatch from hands").
- **Help with another player's gun:** pull its magazine out, put your own magazine in, or work its bolt while the
  other player holds it. (Working the bolt also needs the rule "Snatch from hands".)
- **Knives stay in:** let go of a knife while it is in another player, and it stays there and they bleed until someone
  pulls it out, or until they die or leave. This needs the rules "Friendly fire" and "Melee friendly fire", which are on
  by default.
- **The host's rules are visible:** when you join a server whose rules differ from your own settings, a notice names the
  differences. The wrist menu lists the host's rules and marks the ones that override your settings. If a rule turned
  damage between players off, the game says so on the first hit.
- **Error reports without nicknames:** a random code stands for each player, when the server runs 1.2.0 too.

### Smoother
- **No more hitch every second in raids:** the mod's searches through the level now run one at a time and much less
  often once the level has settled.
- **Less of a hitch when several enemies or other players' guns appear at once:** they are now made one after another.
- **Other players move more evenly:** the delay adapts to your connection instead of being fixed.
- **Bad connections:** only the lost messages are sent again, so doors, items and damage arrive sooner.
- **Honest ping:** it shows the network only and no longer grows when your frame rate drops.

### Bug fixes

#### Raids: enemies and people
- **Every guard of a raid is shared.** Before, some who already stood in a room were each player's own: one you had killed
  could still be alive for the others.
- **People you can talk to in a raid** (a trapped one, for example) stay for every player, and each player has their own.
  Before, they disappeared for everyone who came to the level after the first player.
- When one player's connection dropped for a moment, the enemies of the level could vanish for everyone. That no longer
  happens.
- When the host turns "Shared enemies" off during a game, the other players' enemies go away. Before, they stayed and stood
  still.

#### Raids: loot
- What one player took is gone for everyone, also for those who reach that level later or come back to it. Before, it was
  there again after 3 minutes.
- When two players grab the same thing at the same moment, only one of them gets it.
- An enemy's gun or melee weapon that was near a vending machine, a cash machine or a shop shelf no longer stays there for
  the other players after someone took it.
- Cases and plastic boxes: opened by one player, open for everyone.

#### Raids: the level and the way back
- **The same raid once more** (the daily raid, a chosen seed) begins as a new level for everyone. Before, open doors,
  broken things and the alarm stayed from the last time, and two players who came back together could find no enemies at all.
- **After a raid** players see each other at the range again, and after "Restart" at the base too. Before, someone who had
  been in a raid and someone who had not did not see each other there.
- **A continued raid:** when you quit to the menu after a level and continue the raid later, the others are now told and
  can follow you.
- **Moving lasers** are at the same place for everyone. Before, some of them were never in step, and in a room the
  first player on the level could not see they jumped back once a second.
- **Doors:** when two players open, close or lock the same door at the same moment, everyone now has it the same way. Before,
  it could be open for one of them and closed for the others.

#### Other players
- **Hands (Venture):** other players always have their hands. Before, if you came to the base without gloves after starting
  the game, none of them had any until a restart.
- **Clothes:** putting on a chest rig no longer hides everyone else's shirt, and another player's rig no longer sits on top
  of their shirt.
- **Things that lie in the level** (a pipe wrench, a horseshoe, the big range target) are now seen in the other
  player's hand. When let go, they stay where they are for that player only.
- A spilled box of cartridges no longer makes the guns on the table disappear for the other players.
- On a gun from a mod you don't have, the game's own sight or suppressor now moves with the other player's hand. Before, it
  hung in the air.
- **Shots:** another player's shots no longer cause errors when the game has not loaded that muzzle flash yet.
- With "Bullets stop on other players" turned off, no invisible body that stops bullets stays where another player was.
- **An item that another mod made while the game was running (Venture)** can no longer be handed over. The game could not
  restore it, so it was lost for both players.

#### Start, colours, notices
- **Venture:** removed a possible cause of a rare crash while the game starts.
- The colours of your nickname and of the wrist menu, chosen in the Mod Manager, now work: before, the mod did not read
  them.
- The notice about different H3MP2 builds is clearer and comes once per game.
- While the server is off, the game says so once and keeps trying. Before, "Connection lost" came back about every 17
  seconds.

#### For those who had a test build
Everyone who plays in RETUBED has to update: an old test build still sends some of these faults to the others.
- **RETUBED:** the hats, vests and guns of enemies no longer float in the air without a body, and other players have a
  normal body on every map, not only after a visit to the base.
- **RETUBED:** the names above other players are as big as in Venture (they were about three times smaller).
- **RETUBED:** a gun with a magazine in it, a scope or a suppressor is now shown in the player's hand with everything on it,
  and the others see and hear its shots. Before, a loaded gun was often missing from the hand and fired silently for them.
- **RETUBED:** what you hold is no longer shifted and turned in your hand for the others, and a gun held with both hands no
  longer looks like two.
- **RETUBED:** handing over a gun with a scope or a suppressor no longer leaves a second copy of them, and the others see them
  on a gun that lies on the floor.
- **RETUBED:** doors, crates, loot and mines of a raid are the same for Venture and RETUBED players.
- **RETUBED:** an enemy whose player left no longer exists twice.
- **RETUBED:** no more hitch with every shot or sound of another player, and their gloves are shown.
- **RETUBED:** you can take another player's item from a distance, as in Venture, and an empty hand no longer takes a thing
  from another player who is on a different level.
- **RETUBED:** a thing picked up right next to a living enemy, or in the first moment after its death, no longer stays there
  for the other players as a second copy.
- **RETUBED:** a player who is in another raid no longer shows up in yours as a ghost, and their shots no longer hit you.
- A magazine put into someone's gun by another player locks at once and no longer falls out when touched.

## 1.0.2 (16 December 2026, test build)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3mp2/releases/tag/v1.0.2)

### Fixed
- **Things that lie in the level itself** (a pipe wrench, a horseshoe, the big range target): when a player held one,
  the others saw an empty hand. Now they see it in the hand. When it is let go it stays where it is for that player
  only: every game already has its own one in the level, so no second copy appears for the others.
- **Less stutter in raids:** the mod used to look through the whole scene for the players' machines (5 searches in
  one frame every 5 s) and for the game's item lists every 5 s — a short hitch every few seconds. These searches now
  run one at a time and much less often once a level has settled.
- A store box cannot be handed over (the game itself cannot save it): this no longer goes into the error reports
  as a warning.

## 1.0.1 (16 December 2026)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3mp2/releases/tag/v1.0.1)

### Fixed
- **Items from a mod you don't have:** when another player holds or wears an item from a mod that is not in your
  game (for example a mod that adds new gear), you now get one notice in the game: "Another player has an item
  from a mod you don't have — it is not shown". Before, the item was silently missing and the error report filled up.

## 1.0.0 (15 December 2026, first release)

Game: 20261210B · [Notes and files](https://github.com/ImmortalSouull/h3mp2/releases/tag/v1.0.0)

### What H3MP2 does
- **Players:** body, head, hands and fingers, clothes, a nickname in the player's own colour; guns with every
  moving part, rounds, laser beams, shots, cases, grenades with pin and lever; blood and wounds.
- **Hand things over:** close your hand on another player's item and it moves into your hand; coins too.
- **Shared raids:** the same level, seed and weather; shared enemies that see, hear and attack everybody; shared
  drones, turrets, mines, doors, lasers, alarm, locks, prisoners and loot; the raid goes on when its leader
  leaves; slow-motion for everybody.
- **Rules of the server:** friendly fire, grenade friendly fire, melee, enemy health, damage taken.
- **Settings right in the game:** a menu on the wrist, every setting applies without a restart.
- **Connection:** LAN, Radmin VPN / ZeroTier / Tailscale, or the internet with an invite code (the router port is
  opened by UPnP); reconnects by itself.

### New since the last test build (0.16.1)
- **Version check between players:** the wrist menu shows your H3MP2 version and its build stamp; when players
  run different builds, everybody sees a red "Different H3MP2 versions" line and a notice with each player's
  version, so a mismatch no longer looks like a bug.
- **Nickname colours:** pick the colour of your nickname above your head and the highlight colour of the wrist
  menu (H3VR2 Mod Manager → "Look" → "In the game"), or turn the others' colours off.
- **Grenade lever:** a lever that flies off just after the throw now flies off on the others' screens too
  (before, it often just vanished there).
- The mod's manifest now names its author and has an English description.

---

Earlier test versions (0.9 and 0.10) are in [docs/releases](releases).
