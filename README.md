<p align="center">
  <img src="docs/icon.png" width="96" alt="MultiHero icon">
</p>

<h1 align="center">MultiHero Web</h1>

<p align="center">
  Play <b>MultiHero 0.96</b>, the 2D multiplayer platform fighting game by <b>mhman</b>, in a web browser.
</p>

<p align="center">
  <a href="https://github.com/richardyusan/multihero-web/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/richardyusan/multihero-web"></a>
  <img alt="built with: WebAssembly" src="https://img.shields.io/badge/built%20with-WebAssembly-654FF0?logo=webassembly&logoColor=white">
  <img alt="crossplay: Web ↔ Android ↔ PC" src="https://img.shields.io/badge/crossplay-Web%20%E2%86%94%20Android%20%E2%86%94%20PC-3DDC84">
  <a href="LICENSE"><img alt="Port code: MIT" src="https://img.shields.io/badge/port%20code-MIT-blue"></a>
</p>

<p align="center">
  <a href="https://richardyusan.github.io/multihero-web/"><b>▶&nbsp;&nbsp;PLAY NOW IN YOUR BROWSER</b></a><br>
  <sub>Free, no install · keyboard, mouse, gamepad or touch · online multiplayer · about 12 MB download</sub>
</p>

<p align="center">
  <a href="https://richardyusan.github.io/multihero-web/"><img src="docs/screenshots/gameplay.png" alt="MultiHero in the browser"></a>
</p>

| Menu | Character select |
|---|---|
| ![Main menu](docs/screenshots/menu.png) | ![Character select](docs/screenshots/select.png) |
| **Online: public rooms + players online** | **Online: in a room (ping, READY)** |
| ![Online room list](docs/screenshots/online_lobby.png) | ![Online room](docs/screenshots/online_room.png) |
| **Online match** | **Phone (touch controls)** |
| ![Online match](docs/screenshots/online_match.png) | ![Phone layout](docs/screenshots/phone.png) |

The game still runs from its original Blitz3D / Blitz BASIC source; additions of the port are marked. A small transpiler turns it into C++,
a tiny 2D runtime replaces Blitz, and Emscripten compiles everything to **WebAssembly**. No game
engine, no plugins: one HTML page, one `.wasm` file and the game data.

This is the browser version of the [MultiHero Android port](https://github.com/richardyusan/multihero-android);
both share the same transpiler and runtime. What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Features

- Runs in modern browsers on desktop and mobile (tested in Chromium); nothing to install.
- Original speed: game logic at **54 fps** like the PC game, display capped at 60 fps.
- **Keyboard** (uses your `keys.cfg`, Options → Controls works), **mouse** for the menus,
  **gamepads** (Gamepad API) and **on-screen touch controls** that fit phones and tablets
  (size: Options → button size).
- Sound through Web Audio (24 channels, 44.1 kHz).
- Settings (`game.cfg`, `keys.cfg`) are saved in the browser (IndexedDB).
- **New fighters**: *Bayu*, an original pencak silat wind fighter, and 12 enemies you can play with **CHEATS → enemy
  fighters** (or Options → use enemies), each with its own specials, throw and jutsu.
- **Online multiplayer** for up to 4 players on **4 servers** (Asia Tenggara, Asia Timur, US, Eropa):
  public rooms with players, host and ping in the room list, **players online** count, private rooms with a code and an invite link, player names,
  character / stage / lives choice, ping and READY in the room (see [below](#online-multiplayer)).
- **Rollback netcode**: your own buttons react at once on a good connection, within 0.1 s on a slow one.
- Full-screen button; phones go full screen in landscape when you press Play.
- About 2 MB of code + 11 MB of game data (LZ4-compressed, 25 MB unpacked).

## Play online

**<https://richardyusan.github.io/multihero-web/>** — click **▶ Play**. The game is served by GitHub
Pages from the [`docs/`](docs/) folder of this repository (`index.html`, `multihero.js`,
`multihero.wasm`, `multihero.data`).

To play offline, download this repository (**Code → Download ZIP**), then open the `docs` folder
with a local web server (see [Play](#play) below).

## Online multiplayer

1. **▶ Play** → **MULTIPLAYER ONLINE**. Pick a server in the bar at the top of the page
   (🌐 *Server 1 – Asia Tenggara · 45 ms · 3 online*; the first time the one with the lowest ping is
   chosen). The room list shows its **PUBLIC ROOM 1–3** with players, host and ping, and how many
   players are online. Click a public room twice (or JOIN ROOM) to play with whoever is there.
2. For a private game press **CREATE ROOM**: the room gets a code, e.g. `KX4P7`. **📋 Copy invite link**
   (bar at the top of the page) and send it to your friends; they open the link, press Play and
   MULTIPLAYER ONLINE and are in your room. Or they press **⌨ Join with code**.
3. Pick your character, everybody presses **READY**, the host picks stage + lives and presses **START**.
4. After the match everybody is back in the same room for the next round.

Up to 4 players per room. Servers:

| Server | Region | Room codes start with |
|---|---|---|
| Server 1 | Asia Tenggara (`apac-se`) | `S` |
| Server 2 | Asia Timur (`apac-ne`) | `N` |
| Server 3 | US (`enam`) | `U` |
| Server 4 | Eropa (`weur`) | `E` |

All four are the same Cloudflare Worker; each room is created in its server's region, so invite
links and codes always lead to the right server. Rooms are served by a Cloudflare Worker
([richardyusan/multihero-server](https://github.com/richardyusan/multihero-server)); every browser runs
the game itself and only the players' buttons travel over the network (rollback netcode), so all players see
the same fight. Bayu and the enemy fighters can be picked when everybody in the room has 1.11.5 or newer. Details, protocol and limits: [docs/ONLINE.md](docs/ONLINE.md).

## Game data

The original game files are not in this repository as loose files. The only copy is packed inside
`docs/multihero.data` for the online version. Many characters belong to third parties
(see [NOTICE.md](NOTICE.md)).

To **build** the game yourself you need the original **MultiHero 0.96** folder (`gfx/`, `sounds/`,
`Maps/`, `game.cfg`, `keys.cfg`, `maps.dat`). Copy it into `game/` or pass its path to the build
script — see [game/README.md](game/README.md).

## Build

Requirements: **Linux or WSL** (Windows Subsystem for Linux), **Python 3** with **Pillow**, git and
the **Emscripten SDK**.

```bash
# 1. Emscripten (once)
git clone https://github.com/emscripten-core/emsdk.git ~/emsdk
cd ~/emsdk && ./emsdk install latest && ./emsdk activate latest

# 2. Python image library (once)
pip install pillow

# 3. Build
git clone https://github.com/richardyusan/multihero-web.git
cd multihero-web
./build_web.sh /path/to/MultiHero096       # on WSL, drive E: is /mnt/e/...
```

The build takes about 2½ minutes and writes everything to `build/web/`:

```
build/web/
├── index.html        page, input, sound, saving
├── multihero.js      loader
├── multihero.wasm    the game (WebAssembly)
├── multihero.data    gfx, sounds, maps
├── icon.png
└── play_web.bat      Windows helper to play locally
```

Build options (environment variables):

| Variable | Effect |
|---|---|
| `CODE_ONLY=1` | compile the code without game data (check that it builds; the page won't start) |
| `ASYNC=jspi` | use JSPI instead of ASYNCIFY: faster build and code, but **Chrome/Edge 137+ only** |
| `DEBUG=1` | unoptimised build with runtime checks |
| `PAGES=1` | also copy the playable files into `docs/` (updates the online version after a push) |
| `EMSDK=/path` | where emsdk is installed (default `~/emsdk`) |

## Play

The page has to be loaded from a web server; opening `index.html` by double-clicking it does not work.

- **Windows:** double-click `build/web/play_web.bat` (needs Python). Your browser opens
  `http://localhost:8080`. For the ready-made copy in `docs/`, copy `web/play_web.bat` into `docs/` first.
- **Linux / WSL / macOS:**

  ```bash
  cd build/web && python3 -m http.server 8080
  ```

  then open <http://localhost:8080>.

Click **▶ Play** (browsers only allow sound after a click).

### Put it online

This repository already hosts the game with **GitHub Pages**:

1. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch **`main`**, folder **`/docs`** → **Save**.
2. After a minute the game is live at `https://<your-user>.github.io/<repo-name>/`.
3. To publish a new version: `PAGES=1 ./build_web.sh /path/to/MultiHero096`, then commit and push
   the changed files in `docs/`.

Any other static host works too (Netlify, Cloudflare Pages, itch.io as an HTML5 game): upload the
files from `build/web/` or `docs/`. No special server settings are needed.

## Controls

| Keyboard (player 1 default) | Gamepad | Touch | Action |
|---|---|---|---|
| W A S D | D-pad / left stick | D-pad | move, menus |
| N | A | ATTACK | attack |
| M | B | JUMP | jump |
| H | X | SPECIAL | special |
| Space | Y, L2 / R2 | BLOCK | block |
| J | L1 / R1 | THROW | throw / pick up |
| Esc | Select / Back | ESC | in-game menu |
| Enter | Start | OK | confirm |
| Mouse | – | tap the game picture | click in menus |

Keys can be changed in **Options → Controls**, just like in the PC game. The touch buttons always
follow player 1's keys, and they hide while you use a keyboard or gamepad.

## How it works

```
src/*.bb ──(tools/bb2cpp.py)──▶ mh.cpp ─┐
              runtime/bbrt.cpp  ────────┤  em++ (Emscripten)
           runtime/mh_glue.cpp  ────────┼──────────────────▶ multihero.wasm + multihero.js
          runtime/web_main.cpp  ────────┘                     + web/shell.html → index.html
game data ──(tools/prep_assets.py)──────────────────────────▶ multihero.data
```

- **`tools/bb2cpp.py`** – Blitz BASIC → C++ transpiler that copies Blitz's rules (case-insensitive
  names, type suffixes, integer division, `Goto`, `Select`, …).
- **`runtime/bbrt.cpp`** – portable Blitz 2D runtime: 640×480 software renderer with colour-key
  masks, BMP loader, WAV + 24-channel mixer, case-insensitive files, timers, input, touch controls.
- **`runtime/web_main.cpp`** – browser backend. The game is a normal blocking Blitz loop, so the
  build uses **ASYNCIFY**: every wait (`WaitTimer`, `Flip`, `Delay`, input polling) briefly hands
  control back to the browser, which paints the frame, delivers input and plays sound, then the
  game continues.
- **`web/shell.html`** – the page: canvas scaling (sharp pixels), keyboard/mouse/touch/gamepad,
  Web Audio, saving to IndexedDB, loading screen, online bar (room code, invite link, name).
- **`runtime/net/`** – online play: lobby functions and netplay (`net.cpp`, `rollback.cpp`, shared with
  the Android port) and the Cloudflare Worker client (`net_worker.cpp`).

More detail: [docs/HOW_IT_WORKS.md](docs/HOW_IT_WORKS.md) (transpiler and runtime) and
[docs/WEB.md](docs/WEB.md) (browser backend).

## Repository layout

| Path | Contents |
|---|---|
| `src/` | Original MultiHero 0.96 Blitz source by mhman; additions of the port: `online.bb`, `port.bb`, `bayu.bb`, `jutsu.bb`, lines marked `;[android port]` |
| `port_assets/` | Graphics made for the port (Bayu, effects), drawn by `tools/mkbayu.py` and `tools/mkfx.py` |
| `tools/` | `bb2cpp.py` transpiler, `prep_assets.py` asset preparation, font generator |
| `runtime/` | Blitz 2D runtime, game glue, web backend, headless Linux test backend, `net/` online play |
| `config/` | `online.cfg` – online server address (bundled with the game data) |
| `web/` | Page template (`shell.html`), icon, `play_web.bat` |
| `scripts/` | `test_linux.sh` – headless build + smoke test (no browser needed) |
| `docs/` | The playable build for GitHub Pages (`index.html`, `.js`, `.wasm`, `.data`), docs, screenshots |
| `game/` | Put the original game data here to build (not included) |
| `build_web.sh` | Builds the web version |

## Limitations

- The level editor (`Editor.bb`) is not ported.
- "Players online" counts the players in the public rooms; players in private (code) rooms cannot
  be counted by the current server.
- Browser, Android and PC players play together from version 1.8.0 on. If somebody in the room has a version before
  1.10, the match uses the older lockstep netcode (more input delay).
- On iPhone/iPad, full screen and screen-rotation lock depend on Safari's support.
- Tested in Chromium (desktop and phone-sized touch layout). Please report problems in other
  browsers in the Issues.

## The MultiHero family

| Repository | What it is |
|---|---|
| [multihero-android](https://github.com/richardyusan/multihero-android) | Android app |
| [multihero-online](https://github.com/richardyusan/multihero-online) | Windows and Linux version |
| [multihero-server](https://github.com/richardyusan/multihero-server) | Online rooms for all of them (Cloudflare Worker) |

## Credits

- **MultiHero** and its source code: **mhman**, the creator of MultiHero. All credit for the game goes to him.
- Characters, sprites and sounds: their respective owners (see [NOTICE.md](NOTICE.md)).
- Web and Android port: transpiler, runtime and backends in this repository.

## License

The porting code (`tools/`, `runtime/`, `web/`, `scripts/`, `build_web.sh`, `.github/`, `docs/`) is
released under the [MIT License](LICENSE), like `port_assets/` and the port's own files in `src/`. The original game source in `src/` and the game data
remain under their owners' terms — see [NOTICE.md](NOTICE.md).

## Donation

To support this porting project, you can donate:

| Coin | Network | Address |
|---|---|---|
| BTC | Bitcoin | `1455F5BFc41XKc1Tjg8himciuiZXtHdrsz` |
| ETH | Ethereum (ERC-20) | `0x411bd0C7a9A18d5A66B79F8C8c9D2b214D4A8214` |
| BNB | BNB Smart Chain (BEP-20) | `0x411bd0C7a9A18d5A66B79F8C8c9D2b214D4A8214` |
| USDT | ERC-20 / BEP-20 | `0x411bd0C7a9A18d5A66B79F8C8c9D2b214D4A8214` |

Details and QR code: [DONATE.md](DONATE.md)
