# Dimensions — Development Roadmap
**Version:** 0.2
**Last Updated:** 2026-02-18

---

## Philosophy

- Build slowly, build well. No sprint, no crunch.
- Each phase must feel complete before moving to the next.
- Every phase ends with a playable, demonstrable goal — not just code.
- Simple first. Complexity earns its place.

---

## Phase 0 — Setup and Pipeline Validation
**Goal:** A Blender-created model sitting in a lit Godot 4 scene, running on screen.

This validates the complete development pipeline before any real game work begins.

- [ ] Install Godot 4
- [ ] Create project and folder structure
- [ ] Configure Blender GLTF export settings
- [ ] Create a simple test asset in Blender, export as GLB
- [ ] Import asset into Godot
- [ ] Build a minimal scene: ground, sky, HDRI lighting, imported model, camera
- [ ] Run the scene — pipeline confirmed

**Deliverable:** A model from Blender rendered beautifully in Godot with HDR lighting.

**See:** `docs/PHASE_0_SETUP.md` for detailed technical steps.

---

## Phase 1 — A Character Walking in a World
**Goal:** A player character moving through a beautiful outdoor 3D environment.

- [ ] Player scene: CharacterBody3D with walk, run, jump
- [ ] Third-person camera that follows the player
- [ ] Ground terrain mesh
- [ ] Sky with sun (DirectionalLight3D + PhysicalSkyMaterial)
- [ ] HDR environment from Poly Haven HDRI
- [ ] SDFGI global illumination enabled
- [ ] Some basic scenery (a rock, a tree, a wall) from Blender
- [ ] Footstep audio (placeholder)

**Deliverable:** Walking around a pretty outdoor space feels good. Movement is satisfying.

---

## Phase 2 — Core Object Library
**Goal:** All fundamental interactive objects exist as reusable Godot scenes.

For each object: Blender model → GLB → Godot scene → correct behavior.

- [ ] **Platform** — raised static surface, walkable
- [ ] **Wall** — impassable static barrier
- [ ] **Block** — pushable by player (one space at a time)
- [ ] **Lever** — toggle state, connected to other objects via signal
- [ ] **Button** — pressure plate, active while player stands on it
- [ ] **Door** — opens/closes when triggered by lever or button
- [ ] **Exit** — level complete trigger
- [ ] **Enemy** — patrol path, contact with player = level fail

All objects use a consistent material system: same geometry, swappable skin (stone / wood / crystal).

**Deliverable:** A sandbox scene where all objects can be placed and behave correctly.

---

## Phase 2.5 — DimensionsAI Tool (MVP)
**Goal:** A working AI assistant embedded in the Godot editor for rapid asset and level creation.

Built after the object library so we are automating known patterns, not guessing at them.

- [ ] Python/FastAPI server: receives prompts, calls Gemma3:12b via Ollama, returns structured output
- [ ] Blender headless pipeline: server executes bpy scripts, exports GLB to project folder
- [ ] Godot EditorPlugin: chat dock panel inside the editor, calls Python server via HTTP
- [ ] Scene context: plugin reads current scene and injects it into every Gemma prompt
- [ ] `game_context.yaml`: complete object library, rules, and conventions for Gemma
- [ ] Undo last AI action support

**Deliverable:** Type "add a staircase of three platforms going up to the right." Watch it appear in the viewport.

**See:** `docs/AI_TOOL.md` for full architecture and development detail.

---

## Phase 3 — First Complete 3D Level
**Goal:** A small, complete, playable puzzle level. Feels like a game.

- [ ] Design a level that uses most object types
- [ ] Level has a clear start and a win condition
- [ ] Win and fail states work (restart, level complete)
- [ ] Outdoor environment: grass, sky, some ruins or stonework scenery
- [ ] Lighting is polished — time of day, mood
- [ ] Placeholder audio: ambient, interaction sounds
- [ ] Player can complete the puzzle in 2–5 minutes

**Deliverable:** Show this to someone unfamiliar. They should understand what to do and be able to finish it.

---

## Phase 4 — 2D Mode
**Goal:** A working 2D platformer layer. The beginning of the game.

- [ ] 2D scene type: side-scrolling camera, constrained movement
- [ ] 2D-appropriate player controller (jump arc tuned for platformer feel)
- [ ] 2D level layout tools (TileMap or scene-placed objects)
- [ ] Gravity, collision, all correct in 2D view
- [ ] First 2D level: introduce the player to the world, simple puzzle
- [ ] 2D environment has its own visual identity (flatter, painterly)

**Deliverable:** A complete 2D level that feels like a classic platformer.

---

## Phase 5 — The First Revelation (2D → 3D)
**Goal:** The hook. The moment the game earns its concept.

- [ ] Rift Zone trigger object — when player enters, dimension shifts
- [ ] Transition effect: visual (screen tear, blur, color shift) + audio
- [ ] The specific level: a 2D level with an impassable wall
- [ ] The shift: player is pulled into 3D and can walk around the wall
- [ ] Camera transitions correctly from 2D to 3D
- [ ] The moment is paced — slow enough to land, fast enough not to lose tension

**Deliverable:** A playable sequence that goes: 2D puzzle → forced dimension shift → "I walked around the wall." Show this to someone. Watch their face.

---

## Phase 6 — 4D System
**Goal:** W-axis movement and the W-slice rendering system.

- [ ] W-axis: player has a W coordinate, can move along it (when controller acquired or forced)
- [ ] W-slice: world geometry filtered by W proximity
- [ ] Ghost layers: adjacent W slices rendered semi-transparent, color-tinted
- [ ] Dimensional objects: some objects exist only at certain W ranges
- [ ] First 4D puzzle: a sealed 3D room — trivially entered from W direction
- [ ] Rift Zone variant for 3D → 4D transition
- [ ] Transition effect for 4D shift (distinct from 2D/3D shift)

**Deliverable:** A puzzle that cannot be solved in 3D but is trivial in 4D. The player uses W-movement to step inside a sealed room, retrieve something, step back.

---

## Phase 7 — Dimensional Controller and Arsenal System
**Goal:** The player owns dimension-shifting as a skill.

- [ ] Dimensional Controller as a collectible item
- [ ] Player input: shift dimension on demand (button press)
- [ ] Arsenal system: mechanics introduced by necessity, then freely available
- [ ] Levels designed with multiple valid solutions (2D path / 3D path / 4D path)
- [ ] UI: subtle indicator of current dimension and available W range
- [ ] Player can combine: push a block in 3D, shift to 4D to bypass a barrier, return

**Deliverable:** A level where the player freely chooses how to solve the puzzle. Skilled players find the elegant 4D shortcut. Others solve it the long way. Both feel rewarding.

---

## Phase 8 — Full Game
**Goal:** A complete experience from first boot to credits.

- [ ] Full level sequence across all three dimensions
- [ ] Story told through environment (no text dumps, no dialogue boxes)
- [ ] Protagonist identity and visual design
- [ ] Full audio: music, ambient, effects, transitions
- [ ] Ethereal Plane environment (pure 4D aesthetic)
- [ ] Main menu, pause menu, settings
- [ ] Accessibility: colorblind modes, rebindable controls
- [ ] Performance pass: all levels run well on modest hardware
- [ ] Steam page: screenshots, trailer, store description
- [ ] Linux / Steam Deck build and certification

**Deliverable:** A shippable game.

---

## Parallel Tracks (run alongside main phases)

These happen gradually across all phases, not in a single burst:

**Art Pipeline Development**
- Grow the Blender bpy script library with each new asset needed
- Establish material/texture conventions early, apply consistently
- Midjourney concept sessions for each new environment before building it

**Documentation**
- Update GDD and ROADMAP as decisions are made
- Keep a dev log (even brief notes) — useful for Steam devlog and memory

**Playtesting**
- Show each phase deliverable to at least one outside person
- Their confusion is data. Their "whoa" is confirmation.

---

## Current Status

| Phase | Status |
|---|---|
| Phase 0 — Setup | Not started |
| Phase 1 — Walking | Not started |
| Phase 2 — Object Library | Not started |
| Phase 2.5 — DimensionsAI Tool | Not started |
| Phase 3 — First Level | Not started |
| Phase 4 — 2D Mode | Not started |
| Phase 5 — First Revelation | Not started |
| Phase 6 — 4D System | Not started |
| Phase 7 — Controller | Not started |
| Phase 8 — Full Game | Not started |
