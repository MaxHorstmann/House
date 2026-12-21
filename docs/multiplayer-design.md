# Two-player online co-op: design

Status: proposal, not implemented.

## Goal

Two people on two computers play one game of House together. Each controls one kid. They see the same house, the same enemies, and share score and lives. Everything else stays the same: one static `index.html` on GitHub Pages, no build step, and single-player still works offline.

## Do we need a game server?

Not a game server in the classic sense. With two players, one browser can be the **host**: it runs the real simulation. The other browser is the **guest**: it sends its inputs and draws what the host tells it. This "host-authoritative peer-to-peer" model is common for small co-op games. It avoids building, hosting and paying for an always-on server.

The two browsers still need help to **find each other**, which is called signaling. Some players also need help to **reach each other** through strict NATs or firewalls. That relay is called a TURN server. Both are off-the-shelf services; neither runs game logic.

## Options

| Option | What runs where | Server work for us | Cost | Notes |
| --- | --- | --- | --- | --- |
| **A. WebRTC P2P with [Trystero](https://trystero.dev/)** (recommended) | Game data goes browser to browser over a WebRTC data channel. Signaling uses public Nostr relays, MQTT brokers or BitTorrent trackers. | None | Free | Made for static sites like GitHub Pages. One `<script type="module">` import, no API keys. You join a room by name. |
| **B. WebRTC P2P with [PeerJS](https://peerjs.com/)** | Same as A, but signaling goes through the free PeerJS Cloud server. | None (or a self-hosted PeerServer) | Free | Mature and simple. The cloud broker is shared and best-effort. Peers connect by ID, so the host shares a code. |
| **C. WebSocket relay on [Cloudflare Durable Objects / PartyServer](https://github.com/cloudflare/partykit)** | Both browsers connect to a tiny "room" object at the edge, which forwards messages. It could later become authoritative. | ~50 lines of JS plus a Cloudflare account and a Worker deploy | Free tier likely enough for us | No NAT problems, because it's plain WebSockets. Adds ~10–50 ms through the nearest edge, and a second thing to deploy besides Pages. |
| **D. [Colyseus](https://docs.colyseus.io/)** | A full authoritative Node.js game server with rooms, matchmaking and binary delta state sync. | Port the game simulation to the server and host a Node process (self-hosted VPS or Colyseus Cloud). | VPS or managed fee | Overkill for 2-player co-op. Makes sense only with many rooms, matchmaking, accounts or anti-cheat. |
| **E. From scratch** (Node + `ws` on a VPS) | Our own relay or authoritative server | Write, host and maintain it | VPS fee | No advantage over C. |

**Recommendation:** start with **A (Trystero over WebRTC)**. It keeps the "static page only" setup. If connection reliability turns out to be a problem, switch the transport to **C**. The game-side code below stays the same, because only the `send` and `onMessage` functions change.

### NAT traversal caveat for A and B

WebRTC connects directly for most home networks via STUN. Some networks (symmetric NAT on both sides, some corporate or mobile networks) need a TURN relay. Options:
- Cloudflare Realtime TURN: 1,000 GB/month free, then $0.05/GB. Our traffic is tiny (a few KB/s). Credentials must be minted by a small server-side call, so this needs a Worker anyway.
- Fallback to option C for those players.

Start without TURN, measure how often connections fail, and add it if needed.

## Netcode model

The game already runs a **fixed 60 Hz simulation** (`STEP_MS = 1000 / 60` with an accumulator), separate from rendering. That makes networking easier.

### Host-authoritative with state snapshots (recommended)

```
guest:  every step   -> send { seq, input: {left,right,up,down,jump} }
host:   every step   -> apply local input to kid 0, latest guest input to kid 1, run update()
host:   every 3rd step (20 Hz) -> send snapshot { frame, kids, enemies, items, gates, ... }
guest:  render the newest snapshot, interpolating between the last two
```

- Inputs are tiny and sent unreliably and often; losing one doesn't matter. Snapshots carry the whole relevant state, so a lost snapshot is replaced by the next one.
- The guest feels about one round trip of input lag (roughly 30–100 ms on typical connections). For a slow, careful platformer that's acceptable. If it feels sluggish, add **client-side prediction** for the guest's own kid only: run `updateKid()` locally with local input, then snap or blend to the host's position when snapshots arrive.
- Sounds: the host includes sound events in the snapshot (e.g. `sfx: ['jump', 'die']`), and the guest plays them.

### Why not lockstep / rollback

Lockstep means both sides run the identical simulation and exchange only inputs. Bandwidth would be minimal, but the code uses `Math.random()` in many places (`randomBetween`, crooks, rats, rain, shark timing). Every one would have to switch to a seeded PRNG, and any float or ordering difference would make the two games drift apart. Rollback (GGPO-style) on top of that is a big project. Snapshots are simpler and good enough for two players.

## Changes to `index.html`

1. **Split state from presentation.** Gather everything `update()` mutates into a serializable `world` part of `game`: kids, crooks, shark, bats, spiders, rats, barrels, ghosts, chandeliers, fireballs, crumbles, vents, trapdoors, gates/doors/plates, coins/keys, score, lives, `levelIndex`, `state`. Render-only data stays out: intro rain, camera, minimap canvas.
2. **`serialize()` and `applySnapshot()`.** Round positions to integers or 0.5 to keep packets small (JSON at 20 Hz is a few KB/s, fine). The level map isn't sent, only `levelIndex`; the guest calls `loadLevel()` itself.
3. **Per-kid controls.** Today only `game.active` gets input; the other kid stands still. In network mode, kid 0 takes host input and kid 1 takes guest input, and `Tab`/`C` swapping is disabled.
4. **Per-player camera.** Each player's camera follows their own kid; `game.camY` becomes local. The minimap shows both kids already.
5. **Lobby UI** on the title screen:
   - `H` (host): create a room and show a short code like `HOUSE-7KQ2`, plus a shareable link like `https://maxhorstmann.net/House/#join=7KQ2`.
   - `J` (join) or opening the link: enter the code and connect.
   - Show "waiting for player 2…" and connection or ping status in the HUD.
6. **Disconnects.** If the guest drops, the host continues in single-player (swap enabled again). If the host drops, the guest sees "HOST LEFT" and returns to the title screen.
7. **Hidden `N` key** in network mode: host only.

The transport is a small adapter, so options A and C are interchangeable:

```js
const net = {
    send(msg) {},        // A: room.makeAction('m')[0](msg); C: ws.send(JSON.stringify(msg))
    onMessage(fn) {},
    onPeerLeave(fn) {}
};
```

## Dependencies

Option A adds one ES module import from a CDN (pinned version) or a vendored copy in the repo. The game would still need no build step and keep the single-file feel, just with `<script type="module">`.

## Rough plan (one PR each)

1. Refactor: per-kid controls plus `serialize()` / `applySnapshot()`, with no networking yet. Test it by running two local "players" in one tab (host sim plus a mirrored guest view).
2. Transport adapter plus lobby with Trystero; host and guest over the network; snapshots at 20 Hz.
3. Interpolation, sound events, disconnect handling.
4. Optional: guest-side prediction, TURN credentials via a tiny Cloudflare Worker, ping display.

## Open questions

- Shared lives (current design: both kids share the pool) or per player?
- Should the guest be able to host the next session or rejoin mid-level?
- Is a Cloudflare account OK, if we need option C or TURN later?
