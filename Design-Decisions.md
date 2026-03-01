# Design Decisions

This page captures key design and display decisions for the BOTC Town Square app so that context is preserved across development sessions.

---

## Token colours

| State | Disc colour | Rationale |
|---|---|---|
| Alive | Parchment / cream (`#f8edd2` → `#dcc78a`) with gold border | Light colour = living player; warm medieval aesthetic |
| Dead (either sub-state) | Dark purple (`#3d2470` → `#1a0f2e`) with purple border | Dark/purple = dead player; gothic contrast against alive |
| Empty seat | Transparent with dashed border | Placeholder — not a player |

Name text on **alive** tokens uses the base cream colour (`#f0e6d0`) — names render below the disc on the dark background, so a dark override would be unreadable. The dark brown override (`#3a2000`) that was briefly added in v1.1.3 was removed in the same release cycle.
Name text on **dead** tokens is dim grey (`#bbb`), consistent for both dead sub-states.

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

---

## Nomination and voting system (v1.2.0)

### Nomination rules enforced by state

| Rule | Implementation |
|---|---|
| Only alive players may nominate | `NOMINATE` guard: `nominator.state === 'alive'` |
| Each player nominates at most once per day | `hasNominated` per-seat boolean; reset by `SET_PHASE` to Day |
| Each player is nominated at most once per day | `hasBeenNominated` per-seat boolean; reset by `SET_PHASE` to Day |
| Dead players may be nominated | No state restriction on nominee |
| One nomination active at a time | `nominationInProgress` top-level boolean |

### Vote threshold

```js
const availableVotes = seats.filter(s => s.name && (s.state === 'alive' || s.state === 'dead_vote')).length;
const threshold = Math.ceil(availableVotes / 2);
```

Available votes = named alive seats + named `dead_vote` seats (ghost votes).

### Vote outcome table

| Condition | Outcome |
|---|---|
| `votes < threshold` | Safe — no change |
| `votes >= threshold && votes > highestVotes` | Nominee marked for execution; previous mark cleared; `highestVotes` updated |
| `votes >= threshold && votes === highestVotes` | Tie — all `markedForExecution` flags cleared |
| `votes >= threshold && votes < highestVotes` | Safe — no change |

`highestVotes` resets to 0 at the start of each Day.

### Execution via EXECUTE_MARKED

`EXECUTE_MARKED` kills the marked player (`state = 'dead_vote'`, retaining ghost vote per BOTC rules), clears all nomination flags, increments `dayNumber`, and sets `phase = 'night'`. It does NOT use the old "on the block" mechanism — that remains a separate manual tool.

### Nomination log

`nominationLog` is a top-level array that is **never cleared** (survives Day transitions and server restarts). It records every nomination and vote outcome for the full game session. It is only cleared by a game Reset.

### State migration

Fields introduced in v1.2.0 are backfilled from defaults in `server.js` when loading an older `state.json`, so no manual file editing is needed after upgrading.

Implemented in: `lib/state.js` (`NOMINATE`, `CANCEL_NOMINATION`, `SUBMIT_VOTES`, `EXECUTE_MARKED`), `public/storyteller.html/css/js`, `public/display.css/js`, `server.js` (migration)

---

## Enhanced Reset (v1.3.0)

The Reset button opens a modal dialog instead of a native `confirm()`, offering two choices:

| Button | Action | Message type |
|---|---|---|
| Keep Players | Resets game state; preserves player names and seat count | `SOFT_RESET` |
| Full Reset | Clears everything including player names | `RESET` |

### SOFT_RESET — what is reset vs preserved

| Field | Behaviour |
|---|---|
| `seatCount` | **Preserved** |
| `seat.name` (each seat) | **Preserved** |
| `seat.state` | Reset → `'alive'` |
| `seat.onBlock`, `seat.blockVotes` | Reset → `false` / `0` |
| All nomination booleans per seat | Reset → `false` |
| `nominationInProgress`, `highestVotes` | Reset → `false` / `0` |
| `nominationLog`, `log` | Reset → `[]` |
| `phase`, `dayNumber` | Reset → `'night'` / `1` |
| `title` | Reset → `'Blood on the Clocktower'` (not preserved) |
| `showVotesOnTV` | Reset → `false` |
| Undo history (`previousState`) | Cleared |

`SOFT_RESET` is handled in `server.js` (like `RESET`) because it replaces the `gameState` reference; it does not go through `lib/state.js` / `applyAction`.

There is no "Cancel" button in the modal — the ST must choose one option. This is intentional: the reset flow is always deliberate.

Implemented in: `server.js` (`SOFT_RESET` handler), `public/storyteller.html` (modal HTML), `public/storyteller.css` (modal styles), `public/storyteller.js` (modal event handlers)
