# Dimensions — Game Design Document
**Working Title:** Dimensions
**Version:** 0.1 — Initial Concept
**Author:** WoodmanTech
**Date:** 2026-02-18

---

## 1. The Essence

### Concept

*Dimensions* is a rich, atmospheric puzzle game built around a single breathtaking idea: **the walls that trap you only exist in the dimension you are standing in.**

The player navigates beautiful, handcrafted worlds — lush outdoor landscapes, crumbling ancient architecture, surreal ethereal spaces — solving puzzles by pushing blocks, pulling levers, traversing paths, and occasionally avoiding enemies. The puzzles are satisfying on their own. But layered beneath them is something far more powerful.

The game is secretly teaching the player about dimensions.

### The Hook

Start in a 2D world. Jump between platforms. Hit a wall. The level cannot be completed. Then — without warning — reality tears open and the player is pulled into the 3rd dimension. They walk around the wall. Just... walk around it. The wall never moved. It was never truly impassable. It simply had no depth.

This moment of revelation is the soul of the game.

Then the 3D levels grow stranger. Architecture that makes no sense. Rooms that cannot possibly connect the way they do. The player senses something is wrong with the geometry itself. And then they fall into a tesseract.

The 4th dimension opens.

### The Dimensional Progression

| Stage | World | What the Player Gains |
|---|---|---|
| Early | 2D — platformer-style levels | Dimension shifts are forced, uncontrolled |
| Mid | 3D — full spatial exploration | The "walk around it" revelation |
| Late | 4D — W-slice perception | Superpower over the 3D world |
| Mastery | All three + dimensional controller | Dimension-shifting as a puzzle tool |

### Core Gameplay Loop

- Navigate paths, traverse platforms
- Push blocks, pull levers, interact with environmental puzzles
- Avoid or outwit enemies (touch = danger)
- Use dimensional travel to reach the unreachable
- Many puzzles have multiple valid solutions — the player builds an arsenal of approaches

### The Dimensional Controller

The player begins the game helpless — dimension shifts happen *to* them, not *by* them. This is intentional. Each forced shift is a tutorial disguised as a story moment.

Once the Dimensional Controller is acquired, dimension-shifting becomes an active tool. The player can:
- Drop into 4D to bypass a sealed 3D room
- Return to 2D to solve a puzzle that is simpler in flatspace
- Use dimensional ghosts to scout adjacent W-slices before committing

New mechanics are always introduced by *requiring* them first. Only after the player has solved a puzzle that demands a mechanic do they truly own it as an arsenal item.

### The 4D Rendering Approach

The 4D world uses a **W-slice + ghost layer** system:

- The player sees the full 3D cross-section at their current W position (the "slice")
- Adjacent W-layers are rendered as semi-transparent, color-coded ghost geometry
- Moving in W morphs the world — objects appear, transform, and vanish
- Walls and obstacles only block if they extend into the player's W position
- A sealed 3D room has no "ceiling" in W — it is trivially entered from the 4th dimension

This approach is cognitively accessible while preserving the genuine superpower of 4D movement. The player never needs to visualize a tesseract. They need only learn: *step sideways in W, walk past the wall, step back.*

---

## 2. The World

### Visual Identity

Rich, beautiful, and varied. Each dimensional realm has its own visual language:

| Realm | Aesthetic | Mood |
|---|---|---|
| 2D World | Flat, painterly, saturated — stylized like a living illustration | Innocent, bright, constrained |
| 3D World | Lush outdoor nature, ancient stone ruins, grand architecture | Expansive, warm, mysterious |
| 4D World | Ethereal, shifting, translucent — reality feels thin here | Alien, beautiful, unsettling |

The progression from 2D to 4D is also a progression from the familiar to the transcendent.

### Environments (Planned)

- Forest glades and cliffside paths (2D/3D)
- Ancient temples and crumbling colonnades (3D)
- Subterranean crystal chambers (3D/4D)
- Impossible geometry spaces — Escher-like transitional zones (4D approach)
- The Ethereal Plane — pure 4D, nothing is solid, everything is becoming

---

## 3. Tech Stack

### Engine
**Godot 4** — open source, no licensing fees, excellent 2D and 3D support, first-class GLTF import, exports to Windows, Linux, Mac, and Web from a single project.

### Language
**GDScript** — Godot's native scripting language. Python-like syntax, best-in-class Godot documentation coverage, most community assets and plugins written in it. The 4D vector/matrix math is fully expressible in GDScript. C++ (GDExtension) reserved for any future performance-critical systems only.

### Platform Targets
| Platform | Priority | Notes |
|---|---|---|
| Windows (Steam) | Primary | Core release target |
| Linux (Steam) | Secondary | Near-zero extra effort in Godot |
| Steam Deck (SteamOS) | Secondary | Puzzle games ideal for handheld |
| Mac | Future | Minor extra effort, worthwhile |
| Mobile | Long-term | Potential simplified port after PC release |

### Art Pipeline
| Tool | Purpose |
|---|---|
| **Blender** | Primary 3D asset creation and scene modeling |
| **bpy (Python API)** | AI-assisted procedural asset generation via scripts |
| **Dream Textures** (Blender addon) | Stable Diffusion texturing directly inside Blender |
| **Geometry Nodes** | Procedural variation — ruins, foliage, dimensional effects |
| **Poly Haven** | Free PBR texture library (stone, wood, earth, etc.) |
| **Midjourney** | Concept art, mood boards, style definition |
| **GLTF** | Export format — transfers cleanly into Godot 4 with materials |

Godot 4's **SDFGI** (global illumination) and sky/environment systems provide visual richness from relatively simple geometry. Lighting is the multiplier.

### AI Development Assistance
| Resource | Role |
|---|---|
| Claude (Sonnet) | GDScript logic, bpy asset scripts, design consultation |
| Local LLM (Gemma3:12b) | Potential secondary resource for routine scripting tasks |

The Blender scripting workflow: describe an asset → AI generates a `bpy` script → Blender executes it → export to GLTF → Godot imports. Over time this builds a reusable procedural asset library.

---

## 4. The Market

### Genre
Indie puzzle / atmospheric adventure

### Primary Audience
- Puzzle game enthusiasts (Portal, The Witness, Antichamber fans)
- Players who enjoy mind-bending mechanics and "aha" moments
- Fans of rich atmospheric worlds (Journey, Abzû, Ori)
- Casual-to-mid-core: accessible entry, deep mastery ceiling

### Comparable Titles
| Game | Relevance |
|---|---|
| *Portal / Portal 2* | Mechanic-as-revelation design, rich atmosphere |
| *Fez* | 2D/3D dimension rotation as core mechanic |
| *Antichamber* | Non-Euclidean space, mind-bending geometry |
| *Miegakure* | 4D puzzle navigation (direct precedent — study closely) |
| *The Witness* | Environmental puzzle design, no handholding |

### Differentiation
- *Dimensions* is the only game to treat dimensional travel as a **progressive promotion** — 2D → 3D → 4D — with each transition as a revelatory story beat
- The Dimensional Controller as a late-game tool makes dimension-shifting a *player-owned skill*, not just a narrative device
- Multiple solution paths reward experimentation and replay
- Visual richness distinguishes it from the often-sparse aesthetic of comparable titles

### Distribution
**Steam** — primary. Strong indie puzzle market. Steam Deck compatibility broadens reach significantly. Wishlist campaign and devlog community (Steam, itch.io) during development.

### Monetization
- Premium purchase (one-time price, no DLC, no microtransactions)
- Price target: $15–$20 USD (competitive with comparable indie puzzle titles)
- No mobile ad model — preserve experience integrity

---

## 5. High-Level Development Plan

Development is intentionally slow and iterative — months, not a sprint. Quality over speed.

### Phase 1 — Foundation (2D Puzzle Engine)
- Set up Godot 4 project structure
- Implement 2D platformer mechanics: movement, jumping, block pushing, lever pulling
- Build first environment: a simple beautiful 2D world
- Establish art pipeline: Blender → GLTF → Godot workflow
- Create first Blender procedural asset scripts (platforms, blocks, walls)

### Phase 2 — The First Revelation (2D → 3D)
- Implement 3D movement and camera
- Build the dimensional transition system (the tear/portal effect)
- Design the "walk around the wall" moment — the core hook
- Create first 3D environment: outdoor nature / ancient ruins
- Tune the revelation: pacing, camera work, audio

### Phase 3 — World Building and Visual Richness
- Expand environment library (more biomes, more architectural styles)
- Implement Godot 4 lighting, SDFGI, sky systems
- Develop enemy mechanics (simple — touch avoidance, patrol paths)
- Polish 2D and 3D levels to a high visual standard
- Begin Midjourney concept pipeline for 4D aesthetic

### Phase 4 — The 4D System
- Implement the W-axis as a true movement dimension
- Build the W-slice rendering system
- Add ghost layer rendering for adjacent W positions
- Prototype the "step around the sealed room" puzzle
- Validate that 4D movement is learnable and satisfying

### Phase 5 — The Dimensional Controller
- Implement player-controlled dimension switching
- Design tutorial puzzles that require 4D (forced introduction)
- Build the arsenal system: mechanics introduced by necessity, then kept
- Design puzzles with multiple valid solutions (2D path vs 3D path vs 4D path)
- Develop the Ethereal Plane environment (pure 4D aesthetic)

### Phase 6 — Full Level Design and Story Arc
- Design complete level sequence: 2D → 3D → 4D → mastery
- Write and implement narrative beats (environmental storytelling, no text dumps)
- Implement full enemy roster
- Audio design: music, ambient sound, dimensional transition effects
- Accessibility pass: colorblind modes, rebindable controls, subtitle options

### Phase 7 — Polish and Release Prep
- Performance optimization
- Playtesting and difficulty tuning
- Steam page: screenshots, trailer, store copy
- Wishlist campaign
- Linux / Steam Deck certification
- Launch

---

## 6. Open Questions

- **Title:** "Dimensions" is the working title. A more evocative name may emerge.
- **Narrative framing:** Is there a character? A world mythology? Or pure environmental storytelling?
- **Enemy depth:** Minimal (touch = fail) or more involved AI?
- **4D aesthetic:** How alien vs. how beautiful? Current lean: beautiful-alien.
- **Scope:** How many levels per phase? TBD through prototyping.

---

*This document is a living reference. Update as decisions are made.*
