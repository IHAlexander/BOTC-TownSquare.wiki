# User Guide

This guide walks through a complete Blood on the Clocktower session using BOTC Town Square, using an 8-player game as the running example.

---

## Overview

BOTC Town Square is a local web app that runs on a laptop or PC connected to your TV. It provides:

- **TV Display** — full-screen circular seat layout shown on the TV, visible to all players
- **ST Console** — a mobile-optimised control panel the Storyteller opens on their phone

All changes made on the ST console are broadcast instantly to the TV display over your local Wi-Fi network.

---

## Starting the App

1. Open a terminal in the project folder and run:

   ```
   npm start
   ```

2. Two URLs are printed:

   ```
   BOTC Town Square running on port 3000
     TV display:  http://192.168.1.42:3000/display.html
     ST console:  http://192.168.1.42:3000/storyteller.html
   ```

3. Open the **TV display** URL in a browser on your TV (or any screen you want players to see).
4. Open the **ST console** URL on your phone — or scan the QR code shown on the TV display.

> When the ST console connects, the QR code disappears from the TV automatically.

---

## The TV Display

The TV shows a circular arrangement of seat tokens around a central area. Each token shows the player's name, their current state, and any active badges.

**Night 1 — all 8 seats filled, all players alive:**

```
                    ┌──────────┐  ┌──────────┐
                    │  ░░░░░░  │  │  ░░░░░░  │
                    │ ░ Alice░ │  │  ░ Bob ░ │
                    │  ░░░░░░  │  │  ░░░░░░  │
                    └──────────┘  └──────────┘
          ┌──────────┐                          ┌──────────┐
          │  ░░░░░░  │                          │  ░░░░░░  │
          │ ░ Harry░ │                          │░Charlie░ │
          │  ░░░░░░  │                          │  ░░░░░░  │
          └──────────┘                          └──────────┘
          ┌──────────┐                          ┌──────────┐
          │  ░░░░░░  │                          │  ░░░░░░  │
          │ ░ Grace░ │                          │ ░ Diana░ │
          │  ░░░░░░  │                          │  ░░░░░░  │
          └──────────┘                          └──────────┘
                    ┌──────────┐  ┌──────────┐
                    │  ░░░░░░  │  │  ░░░░░░  │
                    │ ░ Frank░ │  │  ░ Eve ░ │
                    │  ░░░░░░  │  │  ░░░░░░  │
                    └──────────┘  └──────────┘

                         Night 1          8 alive · 4 to execute
```

Token appearance by state:

| State | Token look | Badge |
|---|---|---|
| Alive | Parchment / cream (░) with gold border | None |
| Dead — ghost vote unspent | Dark purple (█) with purple border | **V** (yellow) |
| Dead — ghost vote spent | Dark purple (█) with purple border | None |
| Marked for execution | As above, plus ⚰ badge (top-left) | — |

---

## The ST Console

The ST console is divided into four main areas:

```
┌──────────────────────────────────────────┐
│  Day 1                        ↩ Undo     │  ← header
├──────────────────────────────────────────┤
│  [Session title…]      [Begin Night]     │  ← controls
├──────────────────────────────────────────┤
│  Players  ◀  8  ▶    8 alive · 4 to exec │  ← seat count / majority
├──────────────────────────────────────────┤
│  Nominator… nominates Nominee… [Nominate]│  ← nomination bar
├──────────────────────────────────────────┤
│  ⠿ ○  Alice    [ALV]  👑  ×             │
│  ⠿ ○  Bob      [ALV]  👑  ×             │
│  ⠿ ○  Charlie  [ALV]  👑  ×             │
│  ⠿ ○  Diana    [ALV]  👑  ×             │
│  ⠿ ○  Eve      [ALV]  👑  ×             │
│  ⠿ ○  Frank    [ALV]  👑  ×             │
│  ⠿ ○  Grace    [ALV]  👑  ×             │
│  ⠿ ○  Harry    [ALV]  👑  ×             │  ← player rows
├──────────────────────────────────────────┤
│  ▶ Nomination Log                        │
│  ▶ Game Log                              │
│  [Reset Game]                            │  ← footer
└──────────────────────────────────────────┘
```

Player row controls:

| Control | Function |
|---|---|
| ⠿ (drag handle) | Drag to reorder seats |
| ○ (dot indicator) | Gold = current nominator · Red = current nominee or marked |
| Name field | Click to rename the player |
| `[ALV]` / `[D+V]` / `[DED]` | Tap to cycle player state |
| 👑 | Toggle "on the block" (manual highlight) |
| × | Clear the seat (remove name) |

---

## Setting Up the Game

1. Use **◀ ▶** to set seat count to **8**.
2. Tap each name field and type the player's name. Press Enter or tap away to confirm.
3. Optionally enter a session title (e.g. "Saturday Night Game").

```
┌──────────────────────────────────────────┐
│  Night 1                      ↩ Undo     │
├──────────────────────────────────────────┤
│  Saturday Night Game   [Begin Day]       │
├──────────────────────────────────────────┤
│  Players  ◀  8  ▶    8 alive · 4 to exec │
├──────────────────────────────────────────┤
│  ⠿ ○  Alice    [ALV]  👑  ×             │
│  ⠿ ○  Bob      [ALV]  👑  ×             │
│  ⠿ ○  Charlie  [ALV]  👑  ×             │
│  ⠿ ○  Diana    [ALV]  👑  ×             │
│  ⠿ ○  Eve      [ALV]  👑  ×             │
│  ⠿ ○  Frank    [ALV]  👑  ×             │
│  ⠿ ○  Grace    [ALV]  👑  ×             │
│  ⠿ ○  Harry    [ALV]  👑  ×             │
└──────────────────────────────────────────┘
```

> **Tip:** Drag players by the ⠿ handle to arrange them in the same order they are sitting around the real table. The TV display mirrors this order around the circle.

---

## Day and Night Phases

Tap **Begin Day** / **Begin Night** to toggle the phase.

- The phase indicator in the header updates (e.g. "Day 1", "Night 2")
- The TV display changes its background — **dark for Night, light for Day**
- Day → Night increments the day counter
- Switching to Day resets nomination eligibility for all players

```
  Night background (TV):          Day background (TV):

  ╔══════════════════╗            ╔══════════════════╗
  ║  ·  · stars ·  · ║            ║  parchment / tan ║
  ║   Dark purple bg  ║            ║   Warm day theme ║
  ║                   ║            ║                   ║
  ║  (tokens glow)    ║            ║  (tokens lit up)  ║
  ╚══════════════════╝            ╚══════════════════╝
       Night 1                           Day 1
```

---

## Player States

Tap the state button on any named player row to cycle through three states:

```
  ALV  →  D+V  →  DED  →  ALV  →  …
```

| Button | State | TV token | Ghost vote |
|---|---|---|---|
| `ALV` | Alive | Parchment (░) | — |
| `D+V` | Dead, ghost vote unspent | Dark purple (█) + **V** badge | Unspent |
| `DED` | Dead, ghost vote spent | Dark purple (█), no badge | Spent |

**After Charlie dies and uses their ghost vote — Day 1:**

```
                    ┌──────────┐  ┌──────────┐
                    │  ░░░░░░  │  │  ░░░░░░  │
                    │ ░ Alice░ │  │  ░ Bob ░ │
                    └──────────┘  └──────────┘
          ┌──────────┐                          ┌──────────┐
          │  ░░░░░░  │                          │  ██████  │
          │ ░ Harry░ │                          │ █Charlie█│
          └──────────┘                          │  ██████  │
                                                └──────────┘
          ┌──────────┐                          ┌──────────┐
          │  ░░░░░░  │                          │  ░░░░░░  │
          │ ░ Grace░ │                          │ ░ Diana░ │
          └──────────┘                          └──────────┘
                    ┌──────────┐  ┌──────────┐
                    │  ░░░░░░  │  │  ░░░░░░  │
                    │ ░ Frank░ │  │  ░ Eve ░ │
                    └──────────┘  └──────────┘

                         Day 1          7 alive · 4 to execute
```

The majority count (bottom of TV) updates automatically — only **alive** players count.

---

## Nominations

Nominations are tracked per player per day. Each alive player may nominate once, and each player may be nominated once.

### Starting a Nomination

The nomination bar is only active during the **Day** phase.

1. Select the **nominator** from the left dropdown (only alive, not-yet-nominated players appear).
2. Select the **nominee** from the right dropdown (any named player not yet nominated).
3. Tap **Nominate**.

```
┌──────────────────────────────────────────────┐
│  Alice ▾  nominates  Bob ▾  [Nominate]        │  ← nom controls
└──────────────────────────────────────────────┘
```

On the player list, indicators update immediately:

```
│  ⠿ ●  Alice    [ALV]  👑  ×   │  ← gold dot = nominator
│  ⠿ ●  Bob      [ALV]  👑  ×   │  ← red dot = nominee
```

### Submitting Votes

After the nomination is recorded, the bar switches to the vote input:

```
┌──────────────────────────────────────────────┐
│  Votes: [_4_]   [Submit Votes]   [Cancel]    │
└──────────────────────────────────────────────┘
```

Enter the number of hands raised and tap **Submit Votes**.

**Vote threshold** = `ceil(available_votes / 2)` where available votes = alive players + dead players with unspent ghost votes.

With 7 alive and 1 dead with ghost vote = 8 available → threshold = **4**.

### Vote Outcomes

| Situation | Result |
|---|---|
| Votes < threshold | Safe — no change |
| Votes ≥ threshold AND beats today's highest | Nominee **marked for execution** ⚰ |
| Votes ≥ threshold AND ties today's highest | **Tie** — all execution marks cleared |
| Votes ≥ threshold AND below today's highest | Safe — no change |

**After Bob receives 5 votes (threshold 4) — marked for execution:**

```
                    ┌──────────┐  ┌────⚰─────┐
                    │  ░░░░░░  │  │  ██████  │
                    │ ░ Alice░ │  │  █ Bob █  │
                    └──────────┘  │  ██████  │
                                  └──────────┘
```

The execute row appears at the bottom of the nomination bar:

```
┌──────────────────────────────────────────────┐
│  Bob marked for execution    [⚰ Execute Marked]│
└──────────────────────────────────────────────┘
```

Further nominations can continue in the same Day — if another player receives more votes, the ⚰ mark moves to them. A tie clears all marks.

### Cancelling a Nomination

Tap **Cancel** in the vote row to void the current nomination without recording a result. Nomination eligibility for the nominator and nominee is **not** restored.

---

## Execution

### Execute Marked Player (nomination system)

At the end of the Day, tap **⚰ Execute Marked** in the nomination bar.

- The marked player's state becomes `dead_vote` (they retain their ghost vote per BOTC rules)
- All nomination flags are cleared
- The phase automatically advances to **Night** and the day counter increments

### Manual Execute (On-the-Block)

The 👑 button is a separate manual tool for highlighting a player "on the block" with an optional vote tally — useful for dramatic effect outside the formal nomination system, or for showing the tally on TV.

1. Tap 👑 on a player row to put them on the block (highlighted on TV)
2. Expand the panel to adjust vote count and toggle TV display
3. Tap the **Execute** button inside the panel to kill that player
4. Tap 👑 again (or tap another player's 👑) to move the highlight

```
│  ⠿ ○  Bob      [ALV]  👑(active)  ×           │
│         ─────────────────────────────────       │
│         [ − ]  5  [ + ]   ☑ Show on TV          │
│         [Execute]                               │
└─────────────────────────────────────────────────┘
```

> Both tools are independent — you can use whichever fits your table's style.

---

## Undo

Tap **↩ Undo** in the header to revert the last action. Only one level of undo is available. Undo history is cleared when the server restarts.

---

## Reset Options

Tap **Reset Game** in the footer. A modal appears with two choices:

```
┌─────────────────────────────────┐
│                                 │
│  Would you like to keep the     │
│  existing players?              │
│                                 │
│  ┌─────────────┐ ┌───────────┐ │
│  │Keep Players │ │Full Reset │ │
│  └─────────────┘ └───────────┘ │
└─────────────────────────────────┘
```

| Option | What it resets | What it keeps |
|---|---|---|
| **Keep Players** | Phase → Night 1, all states → alive, all nomination state and logs | Player names, seat count |
| **Full Reset** | Everything — names, states, logs, seat count back to 10 | Nothing |

> **Keep Players** is the typical choice between games with the same group. **Full Reset** is for starting fresh with a new group.

---

## Nomination Log

The **Nomination Log** in the ST footer records every nomination and its vote outcome for the entire game session. It is never cleared between Days — only a Reset clears it.

```
▼ Nomination Log
  [21:34] Alice nominated Bob — 5 votes (threshold 4) → MARKED
  [21:41] Diana nominated Frank — 3 votes (threshold 4) → safe
  [21:52] Bob executed
```

---

## Game Log

The **Game Log** records system events: players joining/leaving, phase changes, and resets. It shows the 30 most recent entries.

```
▼ Game Log
  21:52  Bob executed
  21:34  Phase: Day 1
  21:30  Charlie joined
  21:30  Alice joined
  …
```

---

## Quick Reference

| Action | How |
|---|---|
| Name a player | Tap the name field, type, press Enter |
| Change player state | Tap `[ALV]` / `[D+V]` / `[DED]` button |
| Reorder seats | Drag by ⠿ handle |
| Start nomination | Nomination bar — select nominator + nominee → Nominate |
| Submit votes | Nomination bar vote row — enter count → Submit Votes |
| Execute marked player | **⚰ Execute Marked** button in nomination bar |
| Undo | **↩ Undo** in header |
| Toggle phase | **Begin Day** / **Begin Night** button |
| Reset | **Reset Game** → Keep Players or Full Reset |
