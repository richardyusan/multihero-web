# Changelog

The web version uses the same version number as the
[Android port](https://github.com/richardyusan/multihero-android).

## 1.11.5 – 2026-12-26
Same changes as MultiHero Android 1.11.5.
- **Every enemy fighter can pick up and use items.** For eleven of them (joker, pig, alien, foot clan, shredder, thug, red
  horns, bowser, thief, turtle, venom) ATTACK on top of an item was only one more attack. Now they pick it up, throw it,
  swing the club, shoot the guns and use the medkit like the normal characters.
- Joker's bombs and the alien's acid no longer make the item in the hand disappear.
- Online: Bayu and the enemy fighters need 1.11.5 for everybody in the room. The normal characters still play together
  with older versions.
- Fixed: a player with an older version could still pick an enemy fighter in a room with a newer version. The other screens
  showed a different fighter and the match went "out of sync" (also between 1.11.3 and 1.11.4). From now on these fighters
  are locked for both sides unless the versions match.

## 1.11.4 – 2026-12-25
Same changes as MultiHero Android 1.11.4.
- **BLOCK works for every enemy fighter.** Pig, alien, foot clan, red horns, bowser, thief and turtle could not block at all:
  the button started an attack or did nothing. They now hold their guard like the normal characters.
- **BLOCK + left / right is a dodge** for every enemy fighter instead of an attack.
- Fixed: the **JUTSU** button did not work for alien, foot clan and bowser.
- CPU opponents in VS use both too. The enemies you meet in Adventure are unchanged.
- Online: Bayu and the enemy fighters need 1.11.4 for everybody in the room. The normal characters still play together
  with older versions.

## 1.11.3 – 2026-12-25
Synced with MultiHero Android 1.11.3 (from 1.7.1). Details of every step: changelog of the
[Android port](https://github.com/richardyusan/multihero-android/blob/main/CHANGELOG.md).
- **Rollback netcode**: your own buttons work after 0-5 frames instead of 3-12. The game guesses what the others do
  until their input arrives and corrects itself. Used when everybody in the room has 1.10 or newer (browser, Android,
  PC), otherwise the old lockstep. The match screen shows the delay of your own buttons ("input N ms").
- **New fighter BAYU** and **12 playable enemies** (CHEATS or Options), with their own rising attack, down + special, throw
  and jutsu. Online they need 1.11.3 for everybody in the room.
- **Touch controls**: four big direction keys, two columns of buttons, measured in millimetres so they fit phones and
  tablets and no longer cover the picture; on 4:3 tablets they are below it. New Options > button size.
- **Credits** screen, better last boss (Venom), Thug and Shredder.
- Fixed: a player in slot 1 who left an online match took the control away from the others.
- Fixed: "needs 1.11.3" in the fighter picker ran over the tiles next to it.
- The Epic Online Services code and settings (never used in the browser) are gone.
- `build_web.sh`: links every file of `runtime/net/`, adds `port_assets/`, and no longer writes the path of the build
  computer into `multihero.js`.
- Tested: browser, Linux and Windows builds in one match, on the live server and with artificial delay (20-60 ms one way):
  identical game state on all three; a player who drops out; and a match against the old web version 1.7.1.
- Server picker: opening it keeps the shown server as your choice (no automatic switch to the lowest ping).
- New screenshots.

## 1.7.1 – 2026-11-04
- Fixed: the system mouse cursor was shown over the game next to the game's own pointer (two cursors).
- The same online rooms are now also used by MultiHero Android 1.8.0 and MultiHero Online (Windows / Linux) 1.8.0:
  browser, phone and PC players play together (tested: browser vs. native Linux build, same match, no desync).

## 1.7.0 – 2026-11-04
- **Public rooms**: PUBLIC ROOM 1-4 are always in the room list with players (x/4), host name,
  ping and "playing" while a match runs; **Online** shows how many players are in the public rooms.
  Works with the current server: the game looks into one public room every ~2.5 s for under a
  second (invisible to the players in the room).
- **4 servers**: Server 1 Asia Tenggara, Server 2 Asia Timur, Server 3 US, Server 4 Eropa, picked in
  the page bar with ping and players per server (saved; the first time the lowest ping wins). Each has
  3 public rooms (`SPUB1`…`EPUB3`); private room codes start with the server letter. Needs
  multihero-server with regions (`/where`); with an older server the lobby falls back to one
  "Server 1" with PUBLIC1–3.
- Ping in the room list is measured to the room itself (WebSocket), not with an HTTP request.
- Players that have not sent their name yet are not shown in a room.
- New screenshots (menu, character select, online lobby and room, gameplay, phone).

## 1.3.0 – 2026-11-04 (web only, numbering before the switch to 1.7.0)
- **Real online multiplayer in the browser** (was a demo lobby): rooms on the Cloudflare Worker
  [multihero-server](https://github.com/richardyusan/multihero-server), up to 4 players, lockstep netplay.
  New backend `runtime/net/net_worker.cpp`; `config/online.cfg` points to the server.
- CREATE ROOM makes a room code; bar on the page with **Copy invite link** (`?room=CODE` joins
  directly), **Join with code** and the player name. Recent rooms in the room list.
- Room: names, characters, READY, ping per player; the host picks stage and lives and starts.
- Match inputs are packed into ~20 packets per second to stay under the server's 30 messages/s limit.
- After a match everybody returns to the same room automatically.

## 1.2.0 – 2026-11-04
Synced with the MultiHero Android port 1.7.0.
- Main menu **CHEATS** page: INFINITE HEALTH, INFINITE JUTSU (Adventure mode) and UNLOCK ALL CHARACTERS + MAPS as
  ON/OFF items you can click with the mouse.
- Multiplayer online menu: stage picker with pictures, player status with ping during a match, players who leave are
  taken over by the CPU (online play in the browser is still the demo lobby).

## 1.1.0 – 2026-11-03
Synced with the MultiHero Android port 1.6.0.
- New on-screen buttons **UP+SP** (up + special) and **DN+SP** (down + special), next to THROW / JUTSU.
- Main menu switches **INFINITE HEALTH** and **INFINITE JUTSU** for Adventure mode (each on/off, saved in the browser).
- **Several gamepads**: each pad controls its own player (first pad used = player 1, second = player 2 ... up to 4),
  also in the menus.
- Fixed: on-screen buttons stopped working after remapping keys in Options > Controls.
- Fixed adventure enemies that never attacked (Venom on stage 50, Shredder, Thug, Pig).
- MULTIPLAYER ONLINE menu (demo lobby with CPU opponents in the browser; real online play is in the Android app).

## 1.0.0 – 2026-10-25
First web release, based on the MultiHero Android port 1.0.1
([richardyusan/multihero-android](https://github.com/richardyusan/multihero-android)).
- MultiHero 0.96 builds to WebAssembly with Emscripten and runs in the browser (`build_web.sh`).
- Keyboard, mouse, gamepad (Gamepad API) and on-screen touch controls on phones/tablets.
- Sound with Web Audio; settings (`game.cfg`, `keys.cfg`) saved in the browser (IndexedDB).
- Original speed: game logic at 54 fps, display capped at 60 fps.
- Playable online with GitHub Pages (`docs/`); game data LZ4-compressed (25 MB → 11 MB download).
- `mh.cpp` is compiled without inlining so the ASYNCIFY link finishes in about a minute.
