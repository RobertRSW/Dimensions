# Phase 0 — Setup and Pipeline Validation
**Goal:** A Blender-created model rendered in a Godot 4 scene with HDR lighting. Running. Beautiful.

This is the technical handshake between all your tools. Once this works, you have a foundation.

---

## What You Need Installed

| Tool | Version | Download |
|---|---|---|
| Godot 4 | 4.3 or later (stable) | https://godotengine.org/download |
| Blender | 3.6+ or 4.x | https://blender.org/download |

**Godot version note:** Download the **standard version**, NOT the ".NET" version. The .NET version is for C# development. We are using GDScript, so standard is correct.

---

## Step 1 — Install Godot 4

Godot is a portable application on Windows — no traditional installer. You download a zip, extract it, and run the executable. Put it somewhere sensible like `C:\Tools\Godot\` or your desktop.

When you first launch Godot you see the **Project Manager** — a list of projects. Nothing is there yet.

---

## Step 2 — Create the Godot Project

In the Project Manager:

1. Click **New Project**
2. **Project Name:** `Dimensions`
3. **Project Path:** Browse to your `dimensions` folder:
   `C:\Users\Stephen\Documents\Projects\WoodmanTech\videogames\dimensions`
4. **Renderer:** Select **Forward+**

   > **Why Forward+?** Godot 4 has three renderers. Forward+ is the full-featured renderer — it supports HDR, SDFGI (global illumination), volumetric fog, and everything else we want. This is the DirectX 11/12-class renderer. Mobile and Compatibility are stripped-down for older hardware or web targets. We want Forward+.

5. Click **Create and Edit**

Godot creates a `project.godot` file in your dimensions folder and opens the editor.

---

## Step 3 — The Godot Editor: Orientation

Before building anything, know where things live. The editor has five main panels:

```
┌─────────────────────────────────────────────────────────┐
│  Toolbar (play, pause, build settings, etc.)            │
├───────────────┬─────────────────────────┬───────────────┤
│               │                         │               │
│  Scene Tree   │       3D Viewport       │   Inspector   │
│  (left panel) │       (center)          │  (right panel)│
│               │                         │               │
│  Hierarchy of │  What your scene looks  │  Properties   │
│  all nodes    │  like, click to select  │  of selected  │
│  in the scene │                         │  node         │
│               │                         │               │
├───────────────┴─────────────────────────┴───────────────┤
│  FileSystem (bottom left) │  Output / Debugger (bottom) │
└─────────────────────────────────────────────────────────┘
```

**Key vocabulary:**
- **Node** — everything in Godot is a node. A camera is a node. A mesh is a node. Your player will be a node with child nodes.
- **Scene** — a tree of nodes saved as a `.tscn` file. Reusable, like a prefab.
- **FileSystem panel** — shows your project folder. This is where your assets live.
- **Inspector** — when you click a node, its properties appear here.
- **Scene Tree** — the hierarchy of nodes in the current scene.

---

## Step 4 — Create the Folder Structure

In the **FileSystem panel** (bottom left), right-click `res://` and create these folders. `res://` is Godot's shorthand for your project root.

```
res://
├── assets/
│   ├── models/       ← imported GLB files from Blender
│   ├── textures/     ← texture files
│   ├── hdri/         ← HDR panorama files (.hdr or .exr)
│   └── audio/        ← sound and music files
├── scenes/
│   ├── levels/       ← complete level scenes
│   ├── objects/      ← reusable object scenes (Block, Door, etc.)
│   └── ui/           ← menus, HUD
└── scripts/          ← GDScript files (.gd)
```

Alongside the Godot project (outside `res://`, in your `dimensions` folder), also create:

```
dimensions/
└── blender/
    ├── scripts/      ← bpy Python scripts for asset generation
    └── sources/      ← .blend source files
```

Blender source files live outside the Godot project intentionally. Godot doesn't need them — it only needs the exported GLB files.

---

## Step 5 — Get an HDRI for Lighting

Download a free HDRI from Poly Haven before building the scene. You need one that evokes an outdoor environment.

1. Go to https://polyhaven.com/hdris
2. Filter by category: **Outdoor** or **Sky**
3. Pick something beautiful — "kloppenheim", "sunflowers", "venice sunset" are all good
4. Download at **2K resolution** (plenty for now), format **HDR**
5. Save the `.hdr` file into your project at: `res://assets/hdri/`

Just copy the file there — Godot will auto-import it when you switch back to the editor.

---

## Step 6 — Create a Test Asset in Blender

Make the simplest meaningful object: a stone block. This will become your first pushable puzzle block.

In Blender:

1. Delete the default cube (X → Delete)
2. Add a cube: **Shift+A → Mesh → Cube**
3. Scale it to a 1×1×1 meter block (it already is by default — Blender's default cube is 2m, so scale to 0.5: **S → 0.5 → Enter**)
4. Add a simple material:
   - In the **Properties panel** → **Material** tab → **New**
   - Set Base Color to a medium grey-brown (stone-ish)
   - Roughness: 0.8 (stone is not shiny)
5. Add a bevel for realism: **Ctrl+B**, move mouse slightly, scroll to 2 segments, click
6. Apply all transforms: **Ctrl+A → All Transforms** (important before export)

**Export as GLB:**

1. **File → Export → glTF 2.0 (.glb/.gltf)**
2. In the export dialog (right panel):
   - **Format:** glTF Binary (.glb) — single file, easy to manage
   - **Include → Limit to:** Selected Objects (export only the block)
   - **Data → Mesh:** Apply Modifiers ✓
   - **Transform → +Y Up:** ✓ (converts Blender's Z-up to the glTF/Godot Y-up standard)
3. Navigate to `dimensions/blender/sources/` and save as `block_stone.glb`
4. Also save your `.blend` file there as `block_stone.blend`

---

## Step 7 — Import the Asset into Godot

1. In your file system, copy `block_stone.glb` from `dimensions/blender/sources/` to `dimensions/assets/models/`
2. Switch back to the Godot editor — it detects the new file and auto-imports it
3. You will see `block_stone.glb` appear in the **FileSystem panel** under `assets/models/`
4. Click on it once — the **Import** tab appears at the top right (next to the Inspector tab)
5. The default import settings are fine for now. Click **Reimport** if prompted.

**What Godot actually imports:** When you import a GLB, Godot creates a hidden `.import` file alongside it. The GLB contains a mesh, and Godot understands the coordinate conversion automatically. Your material from Blender comes across as a StandardMaterial3D.

---

## Step 8 — Build the Test Scene

Now build the scene that confirms everything works.

**Create a new scene:**
- Menu: **Scene → New Scene**
- In the Scene Tree panel, click **+ Other Node**
- Search for `Node3D` and select it — this is your scene root
- Rename it `TestScene` (click its name in the Scene Tree, F2 to rename)
- Save: **Ctrl+S**, save as `res://scenes/levels/test_scene.tscn`

### Add the Ground

1. In the Scene Tree, click the **+** button to add a child node to TestScene
2. Search for `StaticBody3D` — add it, rename it `Ground`
3. Add a child to Ground: `CollisionShape3D`
   - In the Inspector, set **Shape** → New `BoxShape3D`
   - Set size: X=20, Y=0.2, Z=20 (a flat 20m × 20m platform)
4. Add another child to Ground: `MeshInstance3D`
   - In the Inspector, set **Mesh** → New `BoxMesh`
   - Set size: X=20, Y=0.2, Z=20 (match the collision)
   - Under **Surface Material Override**, add a new StandardMaterial3D, set color to a green-brown (grass placeholder)

> **Why StaticBody3D?** It tells Godot's physics engine "this object does not move, but things can collide with it." Compare to CharacterBody3D (for the player, moves under script control) and RigidBody3D (fully physics-simulated). Static is ground, walls, platforms. Character is the player.

### Add Your Blender Model

1. In the **FileSystem panel**, find `assets/models/block_stone.glb`
2. **Drag it directly into the Viewport** (the 3D view in the center)
3. Godot adds it as a node in your scene tree — a `Node3D` containing a `MeshInstance3D` with your block mesh
4. In the Inspector, set the Position Y to about 0.5 so it sits on the ground
5. The block currently has no collision — fine for Phase 0, we add that in Phase 2

### Add a DirectionalLight (the Sun)

1. Add a child node to TestScene: `DirectionalLight3D`
2. Rename it `Sun`
3. In the Inspector:
   - **Rotation:** X = -45, Y = -30 (angled downward and to the side)
   - **Light → Energy:** 1.5
   - **Light → Color:** warm white (slight yellow tint, like sunlight)
   - **Shadow → Enabled:** ✓ (turn on shadows)
   - **Shadow → Shadow Blur:** 1.0

### Add the Environment (Sky + HDR)

1. Add a child node to TestScene: `WorldEnvironment`
2. In the Inspector, next to **Environment**, click **New Environment**
3. Click into the new Environment resource. You will see many settings:

   **Sky:**
   - **Background → Mode:** Sky
   - **Sky → Sky Material:** New `PhysicalSkyMaterial`
     - This gives you a realistic atmospheric sky that responds to your DirectionalLight3D automatically
     - The sun in the sky will match your light direction — it works together with DirectionalLight3D

   **Ambient Light:**
   - **Ambient Light → Source:** Sky (bounces sky color into shadows)
   - **Ambient Light → Energy:** 0.3

   **Tone Mapping** (this is the HDR pipeline):
   - **Tone Map → Mode:** ACES (filmic tone mapping, like modern game engines)
   - **Tone Map → Exposure:** 1.0
   - **Tone Map → White:** 6.0

   **SDFGI (Global Illumination):**
   - **SDFGI → Enabled:** ✓
   - This is Godot 4's signed distance field global illumination — bounced lighting, color bleeding, the works. This is what makes scenes look like they have real light interaction rather than flat direct lighting.

   **To use your downloaded HDRI instead of PhysicalSkyMaterial:**
   - **Sky → Sky Material:** New `PanoramaSkyMaterial`
   - **Panorama:** drag your `.hdr` file from the FileSystem into the Panorama slot
   - This wraps the photo-real sky around your scene and uses it for lighting

### Add a Camera

1. Add a child node to TestScene: `Camera3D`
2. Position it so it looks at the block:
   - **Position:** X=0, Y=3, Z=6
   - **Rotation:** X=-25 (tilt down toward the block)
3. In the Inspector, click **Preview** in the Camera3D section to see what the camera sees

---

## Step 9 — Run the Scene

1. Press **F5** or click the **Play** button (triangle) in the toolbar
2. Godot will ask you to set a Main Scene — select `test_scene.tscn`
3. The game window opens

**What you should see:**
- A ground plane
- Your Blender stone block sitting on it
- A physical sky with atmospheric scattering
- Sunlight casting a shadow from the block
- Global illumination filling the shadows with soft ambient light

If it looks flat or wrong, the most common culprits:
- SDFGI needs a moment to "bake" when the scene loads — move the camera and it fills in
- If the block has no shadow, check that Shadow is enabled on DirectionalLight3D
- If the sky is black, confirm WorldEnvironment has an Environment resource with Sky mode set

---

## Step 10 — Confirm the Pipeline

You have just completed:

```
Blender (modeled) → GLB export → Godot import → Scene placement → Running game
```

This is the entire pipeline. Everything from Phase 1 onward is repetition and refinement of this same loop.

**Save everything:**
- Ctrl+S in Godot to save the scene
- Save your Blender file as well

---

## Quick Reference: Godot 4 Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Run scene | F5 |
| Run current scene | F6 |
| Stop running | F8 |
| Save scene | Ctrl+S |
| Add child node | Ctrl+A |
| Duplicate node | Ctrl+D |
| Move node in viewport | W |
| Rotate node in viewport | E |
| Scale node in viewport | R |
| Focus on selected | F |
| Toggle fullscreen viewport | Ctrl+Space |

---

## Common Gotchas

**"My model is huge / tiny in Godot"**
Blender's default unit is meters, and so is Godot's. If your model looks wrong in scale, the issue is in Blender. Apply scale before export (Ctrl+A → Scale in Blender).

**"My model has no material / is grey"**
Check that your Blender material is a standard Principled BSDF material. Fancy Blender node setups do not always export. Simple Principled BSDF → works perfectly.

**"The scene is dark"**
SDFGI needs a camera with some movement to populate, and needs the scene to have a sky. Ensure WorldEnvironment has a sky, and the DirectionalLight3D has adequate energy.

**"I can't click my model in the viewport"**
The imported GLB creates a `Node3D` with children. Click the scene tree entry instead of trying to click in the viewport, or click through the hierarchy.

---

## Phase 0 Complete

When you can see your stone block sitting in a nicely lit outdoor scene, Phase 0 is done.

Next: [Phase 1 — A Character Walking in a World]
(docs/PHASE_1_PLAYER.md — created when you are ready)
