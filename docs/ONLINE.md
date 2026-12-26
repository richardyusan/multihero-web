# Online multiplayer (web version)

Up to **4 players** fight each other online, each in their own browser. Rooms are hosted by a small
[Cloudflare Worker](https://github.com/richardyusan/multihero-server) (one Durable Object per room);
the game itself runs in every browser.

Server: `https://multihero-server.multihero-web.workers.dev` (set in [`config/online.cfg`](../config/online.cfg)),
shown as four servers in the lobby.

## Servers

| Lobby | Region (`locationHint`) | Public rooms | Private codes |
|---|---|---|---|
| Server 1 – Asia Tenggara | `apac-se` | `SPUB1`–`SPUB3` | `S…` |
| Server 2 – Asia Timur | `apac-ne` | `NPUB1`–`NPUB3` | `N…` |
| Server 3 – US | `enam` | `UPUB1`–`UPUB3` | `U…` |
| Server 4 – Eropa | `weur` | `EPUB1`–`EPUB3` | `E…` |

It is one Worker: a Durable Object (room) is created near the first player who opens it and never
moves, so the Worker gives each new room the region of the first letter of its code
(`multihero-server/src/regions.js`). The ping of a room therefore depends on its server, not on who
created it. `GET <server>/where/<CODE>` shows the data center (`colo`) a room runs in.

The page bar has a server picker (ping and players online per server, from the probes below). The
choice is saved in the browser; on the first visit the server with the lowest ping is chosen.

Before using the four servers the client checks `GET /where/SPUB1`. An older server without regions
does not answer it, and then the lobby shows a single "Server 1" with `PUBLIC1`–`PUBLIC3` – it never
opens the regional rooms there, because a room opened on such a server would be pinned near the
first player for good.

## How to play with friends

1. Press **▶ Play**, then **MULTIPLAYER ONLINE** in the main menu. The room list shows
   **PUBLIC ROOM 1–3** (players x/4, host, ping, "playing" while a match runs) and how many players
   are **online**. Click a public room twice (or select it + JOIN ROOM) to join whoever is there.
2. For a private room one player presses **CREATE ROOM**. The room gets a code such as `KX4P7`, shown in the game and in
   the bar at the top of the page.
3. Press **📋 Copy invite link** and send the link (`…/multihero-web/?room=KX4P7`) to your friends.
   Opening the link and then MULTIPLAYER ONLINE joins the room directly. Friends can also press
   **⌨ Join with code** (or the *enter room code* row) and type the code.
4. In the room everybody can pick a character (**[change]** under the name; Bayu and the enemy fighters need 1.11.5
   or newer for everybody in the room); the host picks the stage and the number of lives. The room shows each player's ping and READY state.
5. Everybody presses **READY**, then the host presses **START**. After a 3 second countdown the
   match starts on every screen at the same time.
6. After the match everybody comes back to the same room automatically, ready for the next round.

**👤 name** in the bar changes the name shown to the others (saved in the browser). Rooms you used
recently are listed in the room list. **ESC** twice during a match leaves it; the CPU plays on for
a player who leaves or loses the connection.

## How it works

```
browser A ──┐                                         ┌── browser B
 game + net │  wss://…/room/KX4P7   Cloudflare Worker │  game + net
 (rollback) ├──────────────────────▶  Durable Object ◀┤  (rollback)
            │        buttons          "KX4P7" (relay) │
```

- **Same game everywhere**: every browser (phone, PC) runs the same deterministic game: same random seed, stage and
  characters. Only the buttons of each player are sent. A checksum of the game state is compared every second;
  "out of sync!" is shown if two players ever differ.
- **Rollback** (since 1.10, when everybody in the room has it): your own buttons are used after 0-5 frames, depending on
  the connection. For the others the game guesses that they keep holding what they held. When their real input
  differs, the state from before that frame is restored (about 450 KB per frame, the last 16 are kept) and the
  frames since then are simulated again, muted, within the same picture. More than 12 frames without input: the game waits.
- **Lockstep** (somebody has an older version): no browser simulates a frame before it has everybody's input for it, so
  every button is sent 3–12 frames early (the *input delay*, chosen from the pings).
- Shared with the Android and PC versions: `src/online.bb` (lobby screens, `np*` functions), `runtime/net/net.cpp`
  (`NetPlay*`, `NetRoll*`) and `runtime/net/rollback.cpp`.
- **Backend `runtime/net/net_worker.cpp`** connects the lobby to the Worker:

  | Game | Worker |
  |---|---|
  | CREATE ROOM | new random 5-character code, WebSocket `wss://<server>/room/<CODE>` |
  | room list | PUBLIC ROOM 1–3 of the shown server (codes `SPUB1`…`EPUB3`, probed, see below), "enter room code", recent rooms |
  | players online | sum of the players in the public rooms |
  | names, characters, READY, ping | relayed message `{k:"hi"}` from every player; `v` = which moves the fighters above 10 have (6 = 1.11.5; they can only be picked when all have the same number), `x` = 0 locks them in the versions up to 1.11.4 |
  | stage / lives | relayed `{k:"room"}` from the host |
  | START | host sends `{k:"go"}`, everybody answers `{k:"fin"}` + `{t:"ready"}`; the server sends `start` with the shared seed when all are ready |
  | match inputs / checksums | relayed `{k:"g",a:[…]}`, several messages per packet: `I` buttons, `C` checksum, `V` knows rollback, `T` clock, `L` / `R` a player left |
  | ping | `"ping"` → `"pong"` (answered by the server without waking the room) |

- **Server limits** (`multihero-server/src/index.js`): 30 messages per second per player (burst 40)
  and 512 characters per message; messages over the limit are dropped. The game produces one input message
  per frame (54 per second), so they are packed: a changed button is sent at once, everything else three frames at a
  time (two in lockstep). A token bucket keeps the total at 28 packets per second at most.
- The **ping** shown for another player is the round trip through the server (their ping + yours),
  which is the delay their inputs really have. In the room list it is the WebSocket ping to that
  public room, measured by the probe.

## Public rooms without a room list on the server

The Worker only knows room codes, so the client finds out what happens in the public rooms itself.
While the room list is on screen it **probes** one public room every ~2.5 s: three probes for the shown
server, then one for another server (shown server's rooms every ~10 s, the other servers more slowly;
all 12 rooms right after the lobby opens, REFRESH probes the shown server again):

1. open `wss://<server>/room/SPUB<n>` – the `welcome` lists the sockets in the room;
2. send `{t:"ready"}` and `"ping"`;
3. every player in the room answers the `join` with its `hi` (name, ready) – the probe counts the
   sockets that sent `hi` (other probes never do) and takes the host name from the lowest slot;
4. close after all names and the `pong` arrived, at most 0.9 s.

A refused socket means the room is full or a match is running ("playing"; the last known player count
is kept). Inside a room, sockets are only shown once they sent `hi`, so probes are invisible. The
probe's `{t:"ready"}` matters: the server starts a match when every socket in the room is ready and
checks that only when a ready arrives – a probe that drops in just while a match starts would
otherwise block the start; with it, the `start` simply lists the probe, and everybody ignores ids
that never said `hi`. Probes stop while the page is hidden.

Cost: every probe is a WebSocket request to a Durable Object plus 2–3 messages (~0.5 requests per
second per player who looks at the room list). The free Cloudflare plan has a daily limit on Durable
Object requests; with many players a `/rooms` endpoint on the Worker would be cheaper (see below).

## Tested

Version 1.11.3, browser (headless Chromium), Linux and Windows builds together in one match with random buttons:
on the live server (private room, about 260 ms ping) and on a local copy of the server with 20-60 ms of artificial delay and jitter:
identical checksums on all three, several hundred rollbacks per minute. A player whose program was closed in the
middle of the match was taken over by the CPU at the same frame on the others. The new version against the
web version 1.7.1 (lockstep): identical checksums.

Earlier, with two and three browsers on the live server: create room, invite link, typed code, public rooms (counts, host,
playing state, online count), a match in a public room while a third browser kept probing it, leaving with ESC, and
the return to the room after the match. Not tested yet: real phones and slow mobile networks.

## Limitations / ideas

- "Players online" counts only the public rooms. A `/rooms` endpoint on the Worker (rooms report
  their players to a lobby object) would also count private rooms and replace the probes; the client
  side is `buildRooms()` / the `Q` probe results in `net_worker.cpp`.
- A browser tab in the background is slowed down by the browser; the others then wait for it and,
  after 15 s without data, the CPU takes over that player.
- Browser, Android and PC players (all from 1.8.0 on; web 1.7.1) use the same rooms and play together.
