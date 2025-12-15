# Scene 0A – Waiting Area

## Purpose

Introduce the player to the core design philosophy of *Red Magnum*:
systems respond to **compliance**, not action.

This scene teaches that:
- Doing nothing can be progress
- The world changes without player agency
- No failure state exists

---

## Scene Description

A sterile bureaucratic waiting room.

- Static background
- No NPC dialogue
- A numbered queue display
- Chairs bolted to the floor
- A locked door leading forward

The room feels inert and unresponsive.

---

## Hotspots

### Chairs
- LOOK: “Uncomfortable. Deliberately.”
- USE: Player sits down

Sets:
- F_WAITING_SEATED

---

### Queue Display
- LOOK (default): “Now serving: 87”
- LOOK (after advance): “Now serving: 12”

Display updates automatically once conditions are met.

---

### Ticket Dispenser
- LOOK: “Out of order.”
- USE: “Figures.”

No state change.

---

### Poster
- LOOK: “Please wait to be called.”
- USE: “I’m already waiting.”

---

### Safety Notice (Poster / Placard)
A small laminated notice near the door, printed in overly official language.

- LOOK: "They even regulate confidence."
- USE: "I don’t need permission to be prepared."
- TALK: "To a poster? No."

Tone note:
This is the first subtle hint that the system controls legitimacy and “approved” hero symbolism.

Suggested text on the notice (background art):
"REMINDER: SIDEARMS ARE ISSUED POST-CERTIFICATION.
PRE-CERTIFIED PERSONNEL ARE AUTHORIZED TO OPERATE WITHOUT SIDEARM."

---

### Bell
- LOOK: “For assistance.”
- USE: “No response.”

---

### Door
- LOOK: “Locked.”
- USE (before queue advance): “Locked.”
- USE (after queue advance): Scene transition to Scene 0B

Requires:
- F_QUEUE_ADVANCED

---

## Puzzle Logic – The Waiting Protocol

1. Player explores room freely
2. Player USES chairs
   - Sets F_WAITING_SEATED
3. System advances queue automatically
   - Sets F_QUEUE_ADVANCED
   - Display updates from 87 → 12
4. Door becomes usable
5. Scene transitions to Scene 0B

There is no feedback explaining *why* this worked.

---

## Design Constraints

- No inventory usage
- No fail state
- No reset
- No explanation

Progress occurs without player intent.

---

## Tone Notes

The scene must feel:
- Calm
- Impersonal
- Slightly absurd

The system never acknowledges the player directly.