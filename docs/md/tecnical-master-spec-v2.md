# Red Magnum – Technical Master Spec (MVP) – v2

> **Purpose of this document**  
This document defines the technical and structural foundation of *Red Magnum*, updated to formally integrate Scene 0A (Waiting Area) and Scene 0B (Margaret Blythe’s Office) as the official opening flow of the game.

This version supersedes earlier technical drafts and should be treated as the **canonical technical reference**.

---

## 1. Core Design Goals

- 90s-style point-and-click adventure
- Single-screen scenes with static backgrounds
- Left/right movement on a walkable strip
- Reduced verb set: LOOK / TALK / USE / PICK UP
- Instant inventory pickup (no animation)
- Global persistent state (no resets)
- Consequence-based progression (no fail states)

---

## Core Narrative Mechanic: The Missing Sidearm

### Overview
Red Magnum believes that a **real hero must possess a sidearm**.

Not for violence or gameplay advantage, but as a **symbol of legitimacy**.
To Red, the sidearm represents official hero status in the same way a uniform or badge might.

The world never explicitly confirms or denies this belief.

---

### Design Intent
- The sidearm is **never obtainable**
- The sidearm is **never an inventory item**
- The sidearm is **never required to solve puzzles**
- Its absence is **intentional and thematic**

Red completes all heroic actions **without** the sidearm.

---

### Narrative Function
The missing sidearm functions as:
- A recurring comedic motif
- A symbol of Red’s misunderstanding of heroism
- A contrast between *action* and *certification*

Authority figures consistently evaluate **outcomes**, not symbols.
Red remains emotionally fixated on the symbol.

---

### Player Experience
- The player is repeatedly led to expect the sidearm
- The expectation is never fulfilled
- The absence becomes part of the joke
- The player understands the irony before Red does

---

### Implementation Constraints (Important)
- Do not create mechanics related to weapons
- Do not allow the player to acquire or use a gun
- References to the sidearm should be limited to:
  - dialogue
  - environmental storytelling
  - administrative language

The sidearm exists only as an **idea**, not as a system.

---

### Endgame Resolution (High-Level)
Late in the game, Red receives official certification.

Documentation confirms:
- All requirements have been met
- A sidearm is **not required**

This moment resolves the narrative tension without ever providing the symbol.

The system moves on.
Red does not.

---

## 2. Canonical Scene Order (Locked)

The game follows a strict, non-branching structure.

### Opening

1. **Scene 0A – Waiting Area**  
   Tone-setting system puzzle (“The Waiting Protocol”)

2. **Scene 0B – Margaret Blythe’s Office**  
   Inciting incident and contract scene

### Trials

3. **Scene 1 – Trial 1: Conflict Resolution**  
4. **Scene 2 – Trial 2: Public Safety**  
5. **Scene 3 – Trial 3: Accountability**

This order is fixed and non-optional.

---

## 3. Data Model

### Scene Definition
Each scene is defined as a data object with:

- sceneId
- backgroundImage
- walkablePolygon (or strip)
- hotspots[]
- npcs[]
- spawnPoint
- audio (optional)

### Hotspot
A hotspot represents any interactive element.

- id
- type (NPC | Object | Exit)
- bounds
- usePoint
- verbs (LOOK / TALK / USE / PICK UP)
- requiresFlags[] (optional)
- setsFlags[] (optional)

### NPC
- id
- bounds
- talkPoint
- idleLoop
- dialogEntry

---

## 4. Global Game State

The game uses a single persistent GameState.

- flags: Map<string, bool>
- inventory: Set<string>
- incidentLog: Incident[]
- currentSceneId
- playerPosition

No state is ever reset.

---

## 5. Verb & Interaction System

### Available Verbs

- LOOK
- TALK
- USE
- PICK UP

### Implicit Verb – FISTS

- Always available
- Never succeeds on NPCs
- Triggers internal monologue only
- Does not modify game state
- Does not log incidents

---

## 6. Interaction Router

All interactions are routed through a central handler:

HandleInteraction(verb, target, selectedItem?)

Responsibilities:
1. Validate target
2. Check required flags
3. Execute correct handler
4. Set flags or log incidents
5. Emit feedback text

---

## 7. Movement System

- Click-to-walk along walkable strip
- Actions execute upon arrival at usePoint
- If unreachable, snap to nearest valid position

---

## 8. Dialog System

Dialog is implemented using a deterministic system (Ink / Yarn or similar).

Must support:
- Reading/writing global flags
- Simple commands:
  - SetFlag()
  - LogIncident()
  - CompleteScene()

---

## 9. Incident Logging

Incidents represent **outcomes**, not failures.

Incident structure:
- sceneId
- severity (0–3)
- tags[]
- descriptionKey
- resolved

Trial 3 resolves one logged incident.

---

## 10. Trial Manager

Controls progression through trials.

- Active trial index
- Completion flags:
  - F_TRIAL1_COMPLETE
  - F_TRIAL2_COMPLETE
  - F_TRIAL3_COMPLETE

Trials unlock sequentially only.

---

## 11. Save / Load

Save data includes:
- flags
- inventory
- incidentLog
- currentSceneId

Autosave triggers:
- scene transitions
- trial completion
- item pickup

---

## 12. Asset Scope (MVP)

Per scene:
- 1 background image
- hotspot definitions
- 0–2 NPC idle loops

Shared:
- Red Magnum sprite set
- UI sprites (verb bar, inventory)

---

## 13. Definition of Done (MVP)

The MVP is complete when:
- Scene 0A plays end-to-end
- Scene 0B introduces trials
- Scene 1 is fully playable
- State persists correctly
- No resets exist anywhere

---

## 14. Final Design Principle

> **Red Magnum is not judged by intent, style, or force — but by what remains after he leaves.**