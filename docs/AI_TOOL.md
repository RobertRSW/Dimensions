# DimensionsAI — Developer Tool
**The AI-powered level design and asset creation assistant for Dimensions**

---

## The Vision

A solo developer, a chat panel, and a live Godot viewport. You describe what you want. It appears. No team required.

DimensionsAI is a Godot 4 editor plugin that replaces a large chunk of what would traditionally require a team: asset artists, level designers, technical artists. You describe intent in plain language. The tool translates that into geometry, scenes, and object placement — while you remain in full control via Godot's native editor.

This is not a replacement for Godot. It is Godot with a voice.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│  GODOT 4 EDITOR                                     │
│                                                     │
│  ┌─────────────────────┐   ┌─────────────────────┐ │
│  │  DimensionsAI Dock  │   │  3D Viewport        │ │
│  │  (EditorPlugin)     │   │                     │ │
│  │                     │   │  ← nodes appear     │ │
│  │  [mode selector]    │   │    here instantly   │ │
│  │  [chat input]       │   │                     │ │
│  │  [send button]      │   │  ← meshes reload    │ │
│  │  [output log]       │   │    when GLB updated │ │
│  │  [undo last]        │   │                     │ │
│  └──────────┬──────────┘   └─────────────────────┘ │
└─────────────┼───────────────────────────────────────┘
              │ HTTP  (localhost:8000)
              ▼
┌─────────────────────────────────────────────────────┐
│  Python Server  (FastAPI, runs locally)             │
│                                                     │
│  • Receives request + current scene context        │
│  • Calls Ollama / Gemma3:12b                       │
│  • Parses response (bpy script or placement data)  │
│  • Runs Blender headlessly if asset needed         │
│  • Returns result to plugin                        │
└─────────────────────────────────────────────────────┘
              │
              ├── Asset output  →  res://assets/models/*.glb
              │                    (Godot auto-reloads)
              │
              └── Scene output  →  plugin places nodes
                                   directly in live scene
                                   (instant, no reload)
```

### Why Plugin + Server (not plugin-only)

The plugin is GDScript. GDScript is good at scene manipulation and UI. It is awkward for subprocess management and HTTP to Ollama. Python is ideal for both. Splitting the work plays to each language's strengths. The server is a small FastAPI app you start once and leave running in the background.

---

## Three Modes

### Mode 1 — Asset Mode
**Purpose:** Create a new 3D object that does not yet exist in the library.

**Example prompts:**
- *"Create a crumbling stone archway 3 meters wide with two broken columns"*
- *"Make a wooden lever with a worn handle, wall-mounted"*
- *"Generate five stone platform variations with different surface cracks"*

**Flow:**
```
prompt → Gemma → bpy script → Blender headless → GLB
→ saved to res://assets/models/
→ Godot live-reloads the mesh
→ log shows: "Created: archway_stone_broken.glb"
```

The plugin can optionally auto-place the new asset at a chosen position in the scene.

---

### Mode 2 — Scene Mode
**Purpose:** Place and arrange existing objects in the current scene.

**Example prompts:**
- *"Add three platforms in a staircase going up-right, starting at 0,0,0, each 1m higher and 2m forward"*
- *"Place a lever on the top platform connected to the door at position 8,0,2"*
- *"Surround the current level with walls on all four sides"*
- *"Add some scattered rocks and a fallen column for scenery, roughly north of center"*

**Flow:**
```
prompt + current scene context → Gemma → placement data (JSON)
→ plugin reads JSON
→ plugin directly adds/configures nodes in live scene
→ changes appear in viewport instantly
```

No file reload. Direct scene manipulation. The plugin reads the existing scene tree before every request so Gemma knows what is already there and where.

---

### Mode 3 — Puzzle Mode *(later)*
**Purpose:** Design the logical structure of a puzzle, which then feeds into Scene Mode.

**Example prompts:**
- *"Design a puzzle where the player must use 4D to bypass an impassable wall"*
- *"Create a two-lever puzzle where both must be activated simultaneously"*
- *"Make a puzzle that introduces the block-pushing mechanic for the first time"*

**Flow:**
```
prompt → Gemma reasons about puzzle logic
→ outputs: object list, positions, connections, win condition
→ feeds directly into Scene Mode for execution
→ full level scaffold appears in the viewport
```

This mode requires Gemma to understand game rules and puzzle design principles. It is the most ambitious mode and comes last. Claude builds the puzzle-design prompting guidelines; Gemma executes them.

---

## The Game Context File

The game context is a YAML file injected into every Gemma system prompt. It is the bridge between natural language and correct output. Without it, Gemma guesses. With it, Gemma knows.

```yaml
# game_context.yaml
# The single source of truth for DimensionsAI

meta:
  game: Dimensions
  units: meters
  up_axis: Y
  coordinate_system: right-handed
  grid_size: 1.0  # objects snap to 1m grid

objects:
  block:
    scene_path: "res://scenes/objects/block.tscn"
    description: "Pushable cube. Player can push one space at a time."
    default_size: [1, 1, 1]
    skins: [stone, wood, crystal]

  platform:
    scene_path: "res://scenes/objects/platform.tscn"
    description: "Raised static surface. Player can walk and stand on it."
    default_size: [2, 0.2, 2]
    skins: [stone, wood, crystal]

  wall:
    scene_path: "res://scenes/objects/wall.tscn"
    description: "Impassable static barrier."
    default_size: [1, 2, 0.2]
    skins: [stone, wood, brick]

  lever:
    scene_path: "res://scenes/objects/lever.tscn"
    description: "Toggle switch. Activates connected objects via signal."
    connects_to: [door]

  button:
    scene_path: "res://scenes/objects/button.tscn"
    description: "Pressure plate. Active while player stands on it."
    connects_to: [door]

  door:
    scene_path: "res://scenes/objects/door.tscn"
    description: "Opens when triggered by lever or button."
    default_size: [1, 2, 0.2]

  exit:
    scene_path: "res://scenes/objects/exit.tscn"
    description: "Level complete trigger. Player walks through to win."

  enemy:
    scene_path: "res://scenes/objects/enemy.tscn"
    description: "Patrols a path. Contact with player = level restart."

rules:
  - "Blocks can only be pushed, not pulled."
  - "A button requires constant player contact. A lever holds its state."
  - "Objects must be placed on a 1m grid unless otherwise specified."
  - "Platforms have a Y position at their top surface. A platform at Y=0 has its top at Y=0.1."
  - "All interactive objects must have a collision body."

dimensions:
  current_phases: [2D, 3D]  # update as phases are built
  w_axis_range: [-3, 3]     # valid W positions for 4D objects
```

This file is maintained by the developer and grows with the game. Every new object added in Phase 2 gets an entry here.

---

## Scene Context Injection

Before every Gemma call in Scene Mode, the plugin scans the live scene and appends current state:

```
CURRENT SCENE: outdoor_level_01.tscn
EXISTING OBJECTS:
  - Platform at (0, 0, 0), size 2x2
  - Platform at (3, 1, 0), size 2x2
  - Door at (8, 0, 0), connected to: nothing yet
  - Exit at (10, 0, 0)

REQUEST: "Place a lever on the second platform connected to the door"
```

Gemma now knows the door's exact position and can place the lever in a meaningful location. This context awareness is what separates useful output from random placement.

---

## Technology Stack

| Component | Technology | Notes |
|---|---|---|
| Editor UI | GDScript (EditorPlugin) | Dock panel inside Godot editor |
| HTTP client | GDScript HTTPRequest | Calls Python server at localhost |
| Python server | FastAPI | Lightweight, async, fast to build |
| LLM runtime | Ollama + Gemma3:12b | Local, private, no API costs |
| LLM fallback | Claude API (Sonnet) | For complex or failing requests |
| Asset generation | Blender (headless) via subprocess | `blender --background --python script.py` |
| Scene manipulation | GDScript EditorInterface | Direct node placement in live scene |
| Game context | YAML file | Injected into every system prompt |

---

## Development Phases for the Tool

### Tool Phase 1 — Python Server (minimal)
Build before the plugin. Validate the LLM pipeline works.

- [ ] FastAPI server with a single `/generate` endpoint
- [ ] Receives: `{ mode, prompt, context }`
- [ ] Calls Ollama API with Gemma3:12b
- [ ] Returns: `{ type: "placement" | "script", data: ... }`
- [ ] Test with `curl` — no UI yet

### Tool Phase 2 — Blender Headless Pipeline
- [ ] Server can receive a bpy script from Gemma and execute it via subprocess
- [ ] Blender runs headlessly, exports GLB to project folder
- [ ] Validate one asset generation end-to-end from command line

### Tool Phase 3 — Godot Editor Plugin (basic)
- [ ] Create EditorPlugin in GDScript
- [ ] Add a dock panel with: text input, send button, output log
- [ ] Plugin calls Python server via HTTPRequest
- [ ] Plugin places a received node in the live scene
- [ ] Test: type "add a block at 0,0,0" — block appears in viewport

### Tool Phase 4 — Scene Context
- [ ] Plugin scans current scene before every request
- [ ] Serializes existing node types and positions
- [ ] Appends to every Gemma prompt
- [ ] Test: existing objects are referenced correctly in new placements

### Tool Phase 5 — Polish and Reliability
- [ ] Undo support (remove last AI-placed batch of nodes)
- [ ] Mode selector (Asset / Scene / Puzzle)
- [ ] Error handling and helpful failure messages
- [ ] Claude fallback for when Gemma output is invalid
- [ ] Template library: common prompt patterns that reliably produce correct output

---

## Prompt Engineering Notes

Gemma3:12b is capable but needs tight constraints. Key principles:

**Always output structured data, never prose.** The server prompt instructs Gemma to return JSON only. No explanations. Parseable, executable.

**Use templates, not freeform generation.** For Scene Mode, Gemma fills in a placement schema. For Asset Mode, it fills in a bpy script template. It is completing a form, not writing an essay.

**Claude builds the templates; Gemma fills them in.** The complex reasoning about what makes a good prompt template, what edge cases to handle, what the bpy script structure should be — that's done once with Claude. Gemma then operates within those rails at runtime.

**Failure is recoverable.** If Gemma returns invalid JSON or a broken bpy script, the server catches it, logs it, and returns an error to the plugin. The plugin shows it in the log. Nothing breaks in Godot. Try again with a clearer prompt.

---

## File and Folder Additions

```
dimensions/
├── ai_tool/
│   ├── server/
│   │   ├── main.py            ← FastAPI server entry point
│   │   ├── llm.py             ← Ollama / Gemma calls
│   │   ├── blender_runner.py  ← headless Blender subprocess
│   │   ├── templates/         ← bpy script templates
│   │   │   ├── platform.py
│   │   │   ├── wall.py
│   │   │   └── ...
│   │   └── requirements.txt
│   └── game_context.yaml      ← the source of truth for Gemma
└── godot/
    └── addons/
        └── dimensions_ai/
            ├── plugin.cfg     ← Godot plugin manifest
            ├── plugin.gd      ← EditorPlugin entry point
            ├── dock.gd        ← chat UI logic
            └── dock.tscn      ← chat UI layout
```

---

## The Bigger Picture

What this tool represents is a fundamental shift in what a solo developer can build.

Traditional game development at this scope requires:
- A technical artist for assets
- A level designer for layout
- A tools programmer for the pipeline
- Iteration time measured in days

With DimensionsAI:
- Asset creation: describe it, it's generated in minutes
- Level layout: describe it, it's placed instantly
- Iteration: change your mind, describe the change, done

The game's complexity does not require a team. It requires good AI tooling, a clear game context, and a developer who knows what they want.

*This document is a living reference. Update as the tool is built.*
