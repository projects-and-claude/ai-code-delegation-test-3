# Strata: Identity Design

This file covers two things: a critique of the *Identity* section in `DESIGN.md`, and a full identity design that replaces it.

---

## Part 1: Critique of the current Identity section

### What works
- It states the originality rule plainly: own names, assets and UI.
- *Strata layers* is a good seed. It hints that the game is about going **down**, which most block sandboxes leave implicit.

### Problems
1. **Identity is deferred to Milestone 9.** Everything before it (art pipeline, lighting, world height, generation, tool interaction) gets built for a generic block game. By M9 the engine has decided what the game is, and that game is a clone. Identity decisions must land **before** M2 (art) and M4 (interaction).
2. **The three twists don't connect.** Layers, sculpting and tool progression are listed as alternatives ("pick one"). Separately each is a feature. Together they could be the core loop. As written, there is no core loop at all.
3. **No core fantasy, goal or stakes.** The section never says what the player is trying to do or why they would keep playing. "Break and place blocks" with nothing else is exactly the genre default the section wants to escape.
4. **The layers aren't distinct yet.** Bands of different stone underground are common in the genre. Layers only become an identity if each one changes how you play: hazards, tools, resources, mood.
5. **"Sculpting" doesn't fit a cube grid.** "Smooth" means nothing when every block is a full cube. Either the design adds non-cube shapes (a mesher, collision and save-format change) or it narrows the verb. The cost model ("paid in gathered material") isn't defined.
6. **Tool progression is undefined.** It has no tiers, no gates and no upgrade method. "Instead of a crafting grid" says what it isn't, not what it is.
7. **The art direction is undecided** ("16 px *or* flat-shaded"). This choice drives texture format, mipmaps, AO strength and the palette. It can't wait.
8. **It contradicts the engine plan.** "Coloured sky light that shifts" needs lighting v2, but v1 only has a global multiplier.
9. **The world height doesn't fit the theme.** With `SEA_LEVEL = 64` there are only about 64 blocks of underground. A game about descending needs most of the 256 blocks below the surface.
10. **No tone, audience or session shape.** There's nothing to resolve design arguments against.

---

## Part 2: Full identity design

### Logline
> **Strata** is a voxel sandbox about digging *down*. You are a surveyor who carves a path through layered underground worlds, shapes the rock to survive it, and upgrades your tools to reach the next depth, until you find what lies at the bottom.

### Pillars (use these to settle design arguments)
1. **Depth is progress, width is discovery.** Every big goal is below you, and the way down is always found *sideways*.
2. **The rock fights back.** Terrain is the antagonist: cave-ins, floods, heat, gas and tremors. It is active, not static.
3. **Shape, don't just place.** The main verbs work on *areas* of rock, and collapse is a tool as much as a threat.
4. **Read the ground.** Surveying turns the unknown into informed risk.
5. **Get back out.** Loot is only safe once it reaches a camp. The trip back up is part of the run.

### Core loop
```
Arrive in layer ──► Explore caves sideways (survey, light, brace) ──► Find key resource + a Fault breach
      ▲                                                                       │
      └── Upgrade at camp ◄── Haul back to camp (extraction pressure) ◄───────┘
```
- **Moment to moment (seconds):** read cracks and sounds, choose to dig or walk, place light, brace.
- **Expedition (10–20 min):** leave a camp, push into the unknown, return with loot. This is where the tension lives.
- **Layer (1–2 h):** map the layer, set up a camp, find the breach, descend.
- **Run (15–25 h):** reach **The Hollow**. After that, a free sandbox.

See *Where the fun comes from* below for why each step is fun and not a chore.

### World structure (engine change required)
| Constant | Old | New | Why |
|---|---|---|---|
| `WORLD_HEIGHT` | 256 | **512** (32 sections per column) | Gives about 440 blocks of underground. Each layer is about 65 blocks tall, enough for multi-level cave systems. |
| Surface (average) | ~64–80 | ~450 | |
| `SEA_LEVEL` | 64 | 446 | Water stays near the surface |

Depth on its own is **not** what makes the game long. A 5×5 Excavator could drill 440 blocks in minutes. Length comes from **horizontal content per layer**, plus the gates below that stop players drilling straight down. 512 is chosen for *room*: tall caverns, layered caves and a slow, felt descent. Cost: twice as many sections per column. Air and solid-stone sections are stored as `Uniform`, and the visibility graph culls buried ones, so memory and draw calls grow far less than 2×. Region files double in size.

### The layers
Each layer is a **horizontal level** with its own palette, sound bed, hazard, cave style and tool gate. Boundaries are noisy (±8 blocks).

| # | Layer | y range | Cave style (what you explore) | Hazard | Key resource | Tier |
|---|---|---|---|---|---|---|
| 0 | **Greencap** (surface) | 430–512 | hills, sinkholes into Clayshelf | none | timber, flint | — |
| 1 | **Clayshelf** | 360–430 | narrow winding tunnels, low ceilings | collapses | clay | 1 |
| 2 | **Bonebed** | 290–360 | flooded galleries, giant fossil skeletons | floods | amber | 2 |
| 3 | **Basalt Vaults** | 210–290 | huge caverns, pillars, chasms | falls, tremors | iron-glass | 3 |
| 4 | **Glimmer Seams** | 130–210 | geode chambers, crystal mazes | gas | prism | 4 |
| 5 | **Emberdeep** | 40–130 | lava rivers, slag bridges | heat | heartstone | 5 |
| 6 | **The Hollow** | 0–40 | an open void with floating rock | — | the ending | — |

**Layer floors are Fault Rock.** Fault Rock is unbreakable at any tier. The only ways down are **breaches**: 2–4 natural fault cracks per 512×512 area, placed deterministically from the seed and *only* reachable through that layer's caves. Your tool tier lets you widen a breach, not ignore the floor.

### Verbs and tools
The player carries **one multi-tool** with swappable **heads**. There is no crafting grid.

| Head | Verb | Area | Notes |
|---|---|---|---|
| **Pick** | break one block | 1 | Always available, the slowest option |
| **Excavator** | remove an area | 3×3 → 5×5 (by tier) | Main digging tool. Drains charge. |
| **Filler** | fill an area with a held material | 3×3 → 5×5 | Spends stored material |
| **Leveler** | flatten an area to the target height | up to 7×7 | Cuts higher blocks, fills lower ones. This is "sculpting" on a cube grid. |
| **Brace** | place a support column or beam | line, up to 8 | Prevents cave-ins (see below) |
| **Surveyor** | take a core sample | a column 32 blocks deep | Shows a cross-section strip in the HUD |

- **Material hopper instead of an inventory grid:** broken blocks go into a per-material store with a weight cap. Filler and Brace draw from it.
- **Charge:** area heads cost charge, refilled at the Refinery or with amber cells. Charge is the "pay in material" cost the old section was missing, kept simple.
- **v2 (optional):** slope and half-block shapes so the Leveler can truly smooth. This needs a shape field per block, mesher support for sloped faces, and slope collision. It is explicitly not in v1.

### Signature system: structural stability (cave-ins)
(Also used by the Tremor director, blast charges and burrowers.)
Every place and break edit runs a **local support check** within a radius of 6:
- Each non-bedrock block has a **span** limit by material (clay 3, stone 6, basalt 10, braced: unlimited).
- If a ceiling block is farther from support than its span limit, it **cracks** (a visual warning plus sound) and falls about 1.5 s later as a falling-block entity.
- Braces and walls supply support.

This turns digging into decisions about shape, and it is what makes Strata *Strata*. Engine impact: a bounded BFS on edit, run on the main thread with a cap of 512 blocks visited, plus a falling-block entity. Add both to the DESIGN.md milestones.

### Progression: the Refinery
- The **Refinery** is a placeable station (one per world, which can be moved). You feed it hauled materials and pick upgrades from a small tree:
  - 5 **tier upgrades** (gates to the next layer)
  - about 12 **side upgrades** (area size, charge capacity, hopper weight, brace length, survey depth, coolant and gas filter)
- Each tier upgrade needs the key resource of the **current** deepest layer. That forces you to explore each layer, not just dig straight through.
- **Lift line:** the player can build a lift shaft (rails plus a winch block) to haul loads up. This is a mid-game convenience that rewards building good shafts.

### Failure and stakes
- **Hazards drain stamina.** At zero you **black out** and wake at your last **camp**. Half of your carried hopper stays where you fell, marked on the depth gauge, and can be recovered.
- **Relaxed mode:** no cave-ins, no hopper loss, no tremors.

### Where the fun comes from
The current loop risked being a chore: dig, haul, refine, repeat. Fun needs **decisions under uncertainty, discovery, and mastery**. These systems provide them:

| Source of fun | System | What the player feels |
|---|---|---|
| **Discovery** | Landmarks: generated set pieces per layer (fossil giants, geode cathedrals, a sunken bridge, a vault "organ" of basalt pipes) placed at roughly 1 per 128×128 area | "What's around that corner?" Caves are worth walking. |
| **Risky choices** | Digging costs charge and causes instability. Walking caves is free but long and dangerous. | Shortcut or safe route? |
| **Toy physics** | Collapse is a tool: **blast charges** and pulling the last brace drop a ceiling on purpose, to open a cavern or seal off a flood | Clever, emergent "I did that" moments |
| **Traversal mastery** | Rope anchor, brace bridges across chasms, sliding on clay | Crossing the Vaults feels earned |
| **Expression** | Camps and lift lines that you build and connect between layers | My mine, my network |
| **Extraction** | A full hopper slows you down, and the trip back is tense | Relief and reward when you reach camp |

**Fun check:** at the end of M6, build a 15-minute grey-box slice of Clayshelf plus Bonebed. If playtesters don't choose to explore one landmark sideways without being told, revisit the design before building more layers.

### Tension without enemies
Tension = **threat + uncertainty + stakes + time pressure**. None of these needs a monster:
- **The Tremor director:** a pacing system modelled on an "AI director", but for the rock. It tracks how long you've been below and how much you've disturbed (blocks removed, unbraced spans), then cycles **calm → creaks → tremor → aftershock**. Tremors weaken unbraced spans and can trigger collapses. Calm phases are guaranteed so tension has a rhythm.
- **Hazards that move:** floods *spread* (a water BFS with a budget per tick), gas clouds *drift* towards low ground, and heat builds over time. Every hazard announces itself in advance through sound and particles.
- **Darkness as a resource:** deep caves are black apart from emissive blocks. Amber lamps are limited, so where you place light is a choice.
- **Stakes:** carried loot and the trip back (pillar 5).
- **Later (not v1): non-combat creatures** that interact with the physics instead of attacking you. *Burrowers* tunnel and destabilize rock, and *lumen moths* eat light sources. They give life and threat without turning the game into combat.

### Why caves matter (horizontal play)
The worry was right: in the earlier version the optimal play was to drill straight down, which made caves pointless. These rules fix it:
1. **Fault Rock floors plus breaches:** you *must* travel sideways to go down.
2. **Key resources live in caves:** tier ores generate only on exposed cave walls in deep pockets, at least 48 blocks from any breach. Solid rock holds only common filler.
3. **Charge makes walking cheaper than digging.** Caves are the efficient route, and digging is the tactical shortcut.
4. **Landmarks and lore** (fossil murals that hint at The Hollow) reward exploration directly.
5. **Camps:** each layer needs a camp (a respawn point, a hopper drop-off, a lift line anchor), and setting one up is a horizontal project.

### Art direction (decided)
- **16×16 pixel textures with a strict palette:** 8 colours per layer plus a shared neutral ramp. Each layer is recognisable by colour alone.
- Chunky textures that read well at distance. The generous AO pass carries the shapes.
- **Depth tint (v1, no lighting v2 needed):** the ambient colour, haze colour and haze distance blend by player depth, from the warm green-gold of the surface to the rust of Clayshelf, amber in the Bonebed, cold blue-grey in the Vaults, violet in the Seams, and red in the Emberdeep. This replaces the "coloured sky light" promise in v1.
- **Self-lit blocks:** amber, prism and heartstone use an emissive texture channel (a shader-only glow), so the deep layers look lit before real lighting exists.
- **Silhouette rule:** no humanoid enemies and no green explosive creatures. Rock formations (basalt columns, geodes) are the hero shapes.

### Audio
- Each layer has its own sound bed: wind (Greencap), dripping (Clayshelf), groaning water (Bonebed), deep resonance (Vaults), crystalline hum (Seams), rumble (Emberdeep).
- A distinct **crack** sound and a short delay before cave-ins: the sound gives the warning.
- A depth gauge "tick" when you cross a layer boundary.

### UI
- **Depth gauge:** a vertical bar on the screen edge with the layer bands, your y position and the deepest point reached. It is the main progress indicator.
- **Core-sample strip:** the Surveyor result shown as a vertical cross-section beside the gauge.
- **Hopper panel:** material weights, not a slot grid.
- **Head wheel:** radial selection of the tool heads, which replaces the hotbar.

### Naming and originality rules
- Every block, item, layer and biome name is original and is checked against a list of well-known genre terms before it's added.
- No borrowed UI layouts (9-slot hotbar, 3×3 crafting grid), mascot creatures, or familiar block names used as-is.
- All assets are made in-house or under CC0 with recorded provenance in `assets/CREDITS.md`.

### Changes needed in DESIGN.md
1. Identity work moves before engine milestones: **M2** gets the layer palette and art test, and **M4** gets the multi-tool (Pick, Excavator, Filler) and the hopper instead of the hotbar.
2. `WORLD_HEIGHT` goes to 512 and `SEA_LEVEL` to 446. The generator gains layer bands, Fault Rock floors, breaches, a cave style per layer, and landmarks.
3. A new **support-check plus falling-block** system (M6), with tests for span limits.
4. The ambient and haze **depth tint** plus an emissive channel join the v1 renderer.
5. The `Command` API gains area commands (`Excavate{center, size}`, `Fill`, `Level`, `Brace`).
6. M6 ends with the **fun-check grey-box slice**.
7. M9 becomes **Refinery, upgrade tree, Tremor director, moving hazards, camps, The Hollow ending**.
8. New systems to add to the risks table: hazard simulation budgets (flood and gas BFS) and director pacing tuning.

### Open questions
- Is The Hollow a narrative ending (lore found in the Bonebed fossils) or only a visual reveal?
- Hopper loss on blackout: whole hopper or half?
- Should the surface support a "generations" mode where a new world reveals the next layer set?
