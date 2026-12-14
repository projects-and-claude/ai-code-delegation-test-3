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
1. **Depth is progress.** The y-coordinate is the progression bar. Every major goal lies below you.
2. **The rock fights back.** Terrain is the antagonist: cave-ins, floods, heat and gas. There are no zombies.
3. **Shape, don't just place.** The main verbs work on *areas* of rock, not single cubes.
4. **Read the ground.** Knowing what lies beneath (surveying) is a skill and a tool, not a guess.

### Core loop
```
Survey ──► Excavate ──► Brace / shape ──► Haul back up ──► Refine ──► Upgrade tools ──► (deeper) Survey
```
- **Session goal (about 30–60 min):** open a shaft to the next layer, or finish one upgrade.
- **Run goal (about 10–20 h):** reach **The Hollow** at the bottom of the world.
- **Sandbox afterwards:** all tools stay unlocked, and the world is yours to reshape.

### World structure (engine change required)
| Constant | Old | New | Why |
|---|---|---|---|
| Surface (average) | ~64–80 | ~200 | Leaves about 190 blocks of underground |
| `SEA_LEVEL` | 64 | 196 | Water stays near the surface |
| `WORLD_HEIGHT` | 256 | 256 | Unchanged |

The surface (y > ~190) is **base camp**: open sky, building space, the Refinery. The game happens below it.

### The layers
The boundaries are noisy (±6 blocks), and each layer has its own palette, ambient tint, sound bed, hazard and tool gate.

| # | Layer | y range | Signature blocks | Hazard | Key resource | Tool tier needed |
|---|---|---|---|---|---|---|
| 0 | **Greencap** (surface) | 190–256 | loam, turf, reedstone | none | timber, flint | — |
| 1 | **Clayshelf** | 150–190 | ochre clay, siltstone | soft ceilings collapse easily | clay (for bracing) | Tier 1 |
| 2 | **Bonebed** | 110–150 | fossil marl, amberlode | **floods**: aquifer pockets burst | amber (light source) | Tier 2 |
| 3 | **Basalt Vaults** | 70–110 | columnar basalt, obsidianite | huge caverns, long falls | iron-glass | Tier 3 |
| 4 | **Glimmer Seams** | 30–70 | geode shell, prism crystal | **gas pockets** that drain stamina | prism (tool cores) | Tier 4 |
| 5 | **Emberdeep** | 5–30 | cinderrock, slag | **heat**: you need coolant to stay | heartstone | Tier 5 |
| 6 | **The Hollow** | 0–5 | — (an open void with floating rock) | none: it is the ending | the secret | — |

**Rule:** a layer's blocks can't be broken until you have the matching tool tier. The boundary is a hard wall, and getting through it is a milestone. A finer **hardness** value within a tier controls dig speed.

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
- **Hazards wear down stamina** (gas, heat, cold water). At zero you **black out** and wake at the last Brace beacon, dropping your hopper contents at the spot where you blacked out (you can recover them).
- **No combat in v1.** The antagonist is the rock (pillar 2).
- **Relaxed mode:** no cave-ins and no hopper loss, for sandbox players.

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
2. `SEA_LEVEL` goes to 196 and the generator gains layer bands with noisy boundaries.
3. A new **support-check plus falling-block** system (M6), with tests for span limits.
4. The ambient and haze **depth tint** plus an emissive channel join the v1 renderer.
5. The `Command` API gains area commands (`Excavate{center, size}`, `Fill`, `Level`, `Brace`).
6. M9 becomes **Refinery, upgrade tree, hazards, The Hollow ending**.

### Open questions
- Is The Hollow a narrative ending (lore found in the Bonebed fossils) or only a visual reveal?
- Hopper loss on blackout: whole hopper or half?
- Should the surface support a "generations" mode where a new world reveals the next layer set?
