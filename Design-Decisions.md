# Design Decisions

This page captures key design and display decisions for the BOTC Town Square app so that context is preserved across development sessions.

---

## Token colours

| State | Disc colour | Rationale |
|---|---|---|
| Alive | Parchment / cream (`#f8edd2` → `#dcc78a`) with gold border | Light colour = living player; warm medieval aesthetic |
| Dead (either sub-state) | Dark purple (`#3d2470` → `#1a0f2e`) with purple border | Dark/purple = dead player; gothic contrast against alive |
| Empty seat | Transparent with dashed border | Placeholder — not a player |

Name text on **alive** tokens is dark brown (`#3a2000`) so it is readable on the light disc.
Name text on **dead** tokens is dim grey (`#888`), consistent for both dead sub-states.

Implemented in: `public/display.css`

---

## Ghost vote badge

A small circle badge overlays the bottom-right of the token disc.

| State | Badge shown? | Appearance |
|---|---|---|
| `alive` | No | — |
| `dead_vote` | **Yes** | Yellow disc, letter "V" — unspent ghost vote |
| `dead_no_vote` | No | Badge hidden entirely |

The badge is always present in the DOM but toggled via `display: none` / `display: flex` in `public/display.js`.

Rule: a dead player with no ghost vote should show **no** badge. Showing a greyed-out spent indicator was rejected (audit item 3, fixed in v1.1.3).

---

## Three-state player model

```
alive  →  dead_vote  →  dead_no_vote  →  alive  →  …
```

- **alive** — living player; no badge
- **dead_vote** — dead, ghost vote unspent; yellow V badge shown
- **dead_no_vote** — dead, ghost vote spent or never held; no badge

The state button on the ST console cycles through this sequence. Execute also lands on `dead_vote` (executed players retain their ghost vote per BOTC rules — fixed in v1.1.2).

Implemented in: `lib/state.js` (`applyAction` / `SET_SEAT_STATE`, `EXECUTE_PLAYER`), `public/storyteller.js` (`nextState`)

---

## Majority vote formula

```js
Math.ceil(alive / 2)
```

`alive` counts only named seats in `alive` state. Fixed from `Math.floor(alive/2)+1` in v1.1.1.

Implemented in: `public/display.js` and `public/storyteller.js`

---

## Player count range

Currently **5–20**. The design spec requests 5–15.

Constraining to 15 is backlogged (audit item 9). The `tokenSize()` layout function in `public/display.js` pre-sizes tokens for up to 20 seats.

---

## Seat-based model

The game always has exactly `seatCount` seat objects (5–20). Empty seats have `name: ''`. The ST names, renames, or clears seats — there is no add/remove. This simplifies drag-to-reorder and ensures the circular layout always has a fixed number of positions.

---

## Undo

Single-level snapshot stored in server memory (`previousState` in `server.js`). Not persisted to disk — a server restart clears undo history. The ST console always shows Undo as enabled (the server knows whether a snapshot exists but does not communicate this to clients).

---

## WebSocket protocol

Every mutation broadcasts full state to all clients:

```
Client → Server:  { type: 'ACTION_NAME', ...params }
Server → All:     { type: 'STATE', state: {...}, stConnected: bool, qrCode: 'data:...' }
```

UNDO and RESET are handled directly in `server.js` (they swap the `gameState` reference). All other actions go through `lib/state.js` (`applyAction`).
