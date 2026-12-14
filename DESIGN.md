# Strata: Technical Design

Strata is an original voxel sandbox about digging **down**. The player is a surveyor who explores layered underground worlds **sideways** to find the way **down**, shapes and braces rock to survive it, and upgrades a multi-tool to reach the bottom of the world: **The Hollow**.

This document is the engine and systems design. The game design (fantasy, pillars, layers, tools, tension, art, audio, UI, originality rules) is in **[IDENTITY.md](IDENTITY.md)**. Both documents are kept consistent.

## Goals
- A playable underground run: layered procedural world, first-person movement, area digging and building, structural collapse, hazards, progression, and save/load.
- Single-player first. All world changes go through a `Command` API from Milestone 4, so multiplayer stays possible.

**Non-goals (v1):** combat, creatures, logic circuits, a crafting grid, non-cube block shapes (slopes), modding.

**Originality:** Strata is not a copy of any existing game. All names, art, audio and UI are original. The rules are in IDENTITY.md, *Naming and originality rules*.

## Tech Stack
| Concern | Choice | Why |
|---|---|---|
| Windowing/input | `winit` | Standard, cross-platform |
| Rendering | `wgpu` | Safe and modern. Native first; WASM is possible later because nothing here requires native-only features. |
| Math | `glam` | Fast SIMD types, `DVec3` for the player |
| Noise | `noise` (OpenSimplex/Perlin) | Terrain, caves, layer boundaries |
| ECS | none in v1 (plain structs) | Only the player and falling blocks exist. Revisit with creatures. |
| Threading | `rayon` + `crossbeam-channel` | Generation, meshing and saving off the main thread |
| Serialization | `serde` + `bincode`, `lz4_flex` | Compact, versioned saves |
| Textures | `image` | Block textures loaded into a texture array |
| Debug UI | `egui` (+ `egui-wgpu`) | Debug overlay only. The game UI is custom. |

## Architecture
```
src/
  main.rs              // event loop, wires everything
  app.rs               // game loop: fixed-timestep update, render
  input.rs             // key/mouse state
  player/              // camera, physics, controller, stamina
  tools/               // multi-tool heads, hopper, charge
  world/
    block.rs           // BlockId + properties table, name registry
    chunk.rs           // column of 32 sections
    generator/         // layers, terrain, caves, fault rock, breaches, landmarks, ores
    manager.rs         // load/unload, job scheduling, versions
    command.rs         // World commands (single-block and area)
    stability.rs       // support check, falling blocks
    hazards.rs         // flood, gas, heat simulation
    director.rs        // Tremor director
    light.rs           // sky and block light (Lighting milestone)
    raycast.rs         // DDA voxel traversal
    storage.rs         // region files, palette, format version
  game/                // Refinery, upgrades, camps, lift lines, blackout
  render/
    context.rs         // wgpu device/surface
    pipeline.rs        // chunk, sky, outline, falling-block, UI pipelines
    mesher.rs          // section -> vertex/index buffers
    textures.rs        // texture array + layer lookup
    visibility.rs      // per-section visibility graph, frustum culling
    depth_tint.rs      // ambient and haze by player depth
  ui/                  // depth gauge, core-sample strip, hopper panel, head wheel
  util/                // AABB, coords, timing
assets/
  textures/blocks/*.png   // original art, 16×16, one file per texture
  CREDITS.md              // provenance of every asset
```

## Core data model
- **Coordinates:** `BlockPos(i32,i32,i32)` → `ChunkPos(i32,i32)` (x,z) plus local `(u8, y, u8)`. Use `div_euclid`/`rem_euclid` for negatives. The player uses `f64` (see Player state).
- **World bounds:** `WORLD_HEIGHT = 512` (y = 0..512), average surface about y=450, `SEA_LEVEL = 446`. Layer ranges are listed under Terrain generation. All of these values are constants in one module.
- **Chunk (column):** 16×512×16, made of **32 sections** of 16³. Each section is `Uniform(BlockId)` (all air, all stone, …) or `Paletted { palette: Vec<BlockId>, indices: packed bits }`. The section is the unit for meshing, culling, dirtying and lighting, so an edit remeshes at most 4096 blocks (plus neighbor sections on borders). Most deep sections are uniform rock or air, so the tall world costs little memory.
- **Per-column heightmap:** the highest opaque block per (x,z), updated on edits. Used by generation, sky light and the surface/underground check.
- **Block registry:** a static table with `name` (stable string key), `layer`, `opaque`, `solid`, `tier` (the tool tier needed to break it; Fault Rock is unbreakable), `hardness` (dig speed within a tier), `span` (support limit, see Structural stability), `emissive`, and `texture layers [top,bottom,side]`. `BlockId` (`u16`) is a runtime index only. Saves store names.

## Threading and ownership
- The **main thread owns the world** (`HashMap<ChunkPos, Column>`). Workers never touch it directly.
- Jobs receive **immutable snapshots**:
  - Meshing gets a padded 18×18×18 copy of a section and its 26 neighbors' border blocks, with light values once lighting exists.
  - Saving gets an `Arc<ColumnData>` taken when the job is scheduled (copy on write: an edit after the snapshot clones the column).
- Every column and section carries a **version counter** that is bumped on each edit or reload. Results return over channels tagged with the version they were built from. Stale results (version mismatch, or the column has been unloaded) are dropped.
- Simulation systems (stability, hazards, director, light updates) run **on the main thread** with fixed budgets per tick (see each system).

## Chunk lifecycle
States: `Unloaded → Queued → Generating → Generated → Decorated → Ready`, plus the per-section flags `MeshDirty` / `Meshing`, and `Unloading → Saving`.
1. When the player crosses a chunk boundary (or render distance changes), recompute the wanted set: columns within `render_distance`, sorted nearest-first. Queued jobs for columns that are no longer wanted are cancelled (a cancelled flag checked before the work starts).
2. Workers generate the base terrain (layers, caves, Fault Rock) for each column.
3. **Decoration** (ores, landmarks, breaches) runs once all 8 neighbors are `Generated`. See Terrain generation, Features across borders.
4. A section is meshed once its column and all **8 neighboring columns** are `Decorated`. AO and face culling need edge and corner neighbors.
5. Meshes upload on the main thread, at most 2–4 per frame.
6. Edits bump the version, mark the section `MeshDirty` (and the touching neighbor sections on borders), and remesh at high priority.
7. Columns beyond `render_distance + 2` go to `Unloading`. Modified ones are saved from a snapshot, then evicted. Late results for them are dropped by the version check. Hazard and stability simulation stop at loaded-column boundaries and resume when the columns are loaded again.

## Terrain generation (deterministic from seed)
1. **Surface heightmap:** layered 2D noise (continentalness + erosion + detail) around y≈450, computed once per column. Original surface biomes (e.g. ashlands, saltflats, fernwood) pick the surface blocks and vegetation.
2. **Layer bands:** six underground layers, with boundaries offset by 2D noise (±8 blocks):

   | # | Layer | y range | Cave style | Hazard | Key resource | Tier |
   |---|---|---|---|---|---|---|
   | 0 | Greencap (surface) | 430–512 | hills, sinkholes | none | timber, flint | — |
   | 1 | Clayshelf | 360–430 | narrow winding tunnels | collapses | clay | 1 |
   | 2 | Bonebed | 290–360 | flooded galleries | floods | amber | 2 |
   | 3 | Basalt Vaults | 210–290 | huge caverns, chasms | falls, tremors | iron-glass | 3 |
   | 4 | Glimmer Seams | 130–210 | geode chambers, crystal mazes | gas | prism | 4 |
   | 5 | Emberdeep | 40–130 | lava rivers, slag bridges | heat | heartstone | 5 |
   | 6 | The Hollow | 0–40 | open void, floating rock | — | ending | — |

3. **Caves:** 3D noise with **per-layer parameters**: tunnel width, cavern scale, vertical stacking and fluid fill (water in the Bonebed, lava in the Emberdeep). Every layer has caves on several levels.
4. **Fault Rock floors:** a 2–4 block band of unbreakable Fault Rock at every layer boundary.
5. **Breaches:** 2–4 natural cracks through each Fault Rock floor per 512×512 area. They are placed by a seeded jittered grid, at least 64 blocks from the area edges, and always connected to the cave network of the layer above. Generation guarantees that a breach can be reached on foot (a carved connector tunnel if needed). A breach can be widened only with the tier of the layer below.
6. **Ores and key resources:** key resources appear **only on exposed cave walls**, at least 48 blocks from any breach. Solid rock holds only common filler.
7. **Landmarks:** generated set pieces (fossil giants, geode cathedrals, basalt "organs", sunken bridges), roughly one per 128×128 area per layer, placed on a seeded cell grid.
8. The **Hollow** is a hand-authored template, generated at a fixed place per world.

### Features across borders
Every feature (ore vein, landmark, breach) has a seed derived from `hash(world_seed, kind, cell)` and a bounding box. During decoration, a column evaluates **every feature whose bounding box overlaps it**: small features from neighbor columns within `MAX_FEATURE_RADIUS = 1`, and landmarks and breaches from their cell grid (cell size ≥ largest landmark). It writes only the blocks that fall inside itself. The result is identical whichever column decorates first. Columns make this purely horizontal: nothing crosses a chunk boundary vertically.

## Player state
```rust
struct Player {
    pos: DVec3,        // feet position in world units (f64), 1.0 = one block
    vel: DVec3,        // blocks/second
    yaw: f32, pitch: f32,
    on_ground: bool, flying: bool, in_water: bool,
    stamina: f32,
    tool: MultiTool,   // active head, unlocked heads, tier, charge
    hopper: Hopper,    // material -> amount, with a weight cap
    camp: Option<BlockPos>,     // respawn point
    deepest_y: i32,
}
```
- `f64` keeps precision far from the origin (`f32` jitters past about 10^5 blocks).
- **Camera-relative rendering:** each frame, the CPU computes `section_origin - camera_pos` in `f64`, casts it to `f32`, and passes it as a per-draw offset. Vertices stay section-local (packed), so the GPU only sees small numbers.
- The block under the feet is `pos.floor()`. The streaming center is that block's `ChunkPos`.
- Hopper weight slows movement (expedition pressure; see IDENTITY.md).

## Player and physics
- **Fixed 60 Hz tick** with interpolated rendering. At most 5 substeps per frame. Beyond that, the accumulated time is dropped, so the game slows down instead of spiralling.
- AABB (0.6 × 1.8 × 0.6) collision, resolved one axis at a time. Gravity, jump, sprint, swimming, rope anchors, and a debug fly toggle.
- **Raycasting:** Amanatides–Woo DDA up to 5 blocks. The target is outlined. Area heads show a preview box of the affected area.
- **Stamina:** gas, heat and cold water drain it. At zero the player **blacks out**: they respawn at their camp, and half of the hopper drops as a recoverable cache marked on the depth gauge.

## Tools and commands
- One **multi-tool** with swappable heads, selected with the head wheel: Pick, Excavator, Filler, Leveler, Brace, Surveyor. The heads are described in IDENTITY.md, *Verbs and tools*.
- Every world change goes through `World::apply(Command)`:
  - `BreakBlock`, `PlaceBlock`, `Move`
  - `Excavate { center, size }`, `Fill { center, size, material }`, `Level { center, size, target_y }`, `Brace { from, to }`, `Blast { center, radius }`
  - `Survey { column, depth }` (read-only; returns a cross-section for the UI)
- Each command checks tier, hopper material and charge, then applies its edits **as one batch**: one version bump per touched section, and one stability check over the union of the edited area.
- Blocks that are broken go into the hopper (up to its weight cap). The excess is destroyed, and the player is warned.

## Structural stability
- After each command batch, run a **support check**: a BFS from the edited blocks within radius 6, capped at **512 blocks visited**.
- A block is **supported** if a path through solid blocks reaches the ground (a block with solid below it down to Fault Rock, bedrock or unloaded data) or a brace, within the material's `span` (clay 3, stone 6, basalt 10, braced: unlimited).
- Unsupported blocks enter a **cracking** state (a visual cue and a crack sound) for 1.5 s, then become **falling-block entities**: AABB physics, landing as blocks, and damaging the player.
- Collapses re-run the check where blocks land, with a per-tick budget so chain reactions spread over several frames.
- Relaxed mode skips the check.

## Hazards
All hazards are simulated on the main thread with a **per-tick budget**, and only inside loaded columns.
- **Flooding:** water spreads by BFS from opened aquifer pockets (Bonebed), at most 256 blocks per tick, with finite volume per pocket. A rising-water sound gives warning.
- **Gas:** gas clouds are volumes of cells that drift towards lower ground and drain stamina inside them. A sound and particles give warning.
- **Heat:** a stamina drain scaled by depth in the Emberdeep, offset by coolant upgrades.
- **Tremor director:** tracks time spent below and disturbance (blocks removed, unbraced spans), and cycles **calm → creaks → tremor → aftershock** with guaranteed calm phases. A tremor runs extra support checks with temporarily reduced span limits near the player. Its state is saved.

## Meshing
- **Greedy meshing per section.** Faces merge only when the **merge key** matches: texture layer, face direction, all 4 AO values, light values, and the emissive flag.
- Only emit faces that border non-opaque blocks.
- **Vertex (8 bytes, packed):** position relative to the section (5 bits × 3), normal index (3 bits), AO (2 bits), texture layer (12 bits), quad size for UV repeat (2 × 5 bits), light (8 bits: 4 sky + 4 block).
- **Textures:** a `texture_2d_array` with one layer per block texture, `repeat` addressing and nearest-neighbor filtering with mipmaps. Merged quads tile correctly through UVs scaled by the quad size, and an array cannot bleed between tiles. An emissive mask is kept per texture.
- Two passes: opaque, then transparent (water, glass, crystal). The transparent pass is sorted back-to-front per section. **Known v1 limitation:** faces inside one section are not sorted. Later, sort the transparent quads of the nearest sections.

## Rendering
- Perspective camera, with per-section frustum culling (AABB vs. frustum planes).
- **Occlusion culling with a visibility graph:** while meshing, flood-fill each section's non-opaque blocks to record which pairs of its 6 faces connect. Each frame, run a BFS from the camera's section, crossing only faces that connect and lie in the frustum. This matters even more underground in a 512-tall world.
- **Draw calls:** one per visible non-empty section, using a shared vertex/index buffer pool with per-draw offsets. Native `MULTI_DRAW_INDIRECT` is an optional optimization behind a feature check, never required.
- **Depth tint:** the ambient colour, haze colour and haze distance blend by player depth through each layer's palette, from green-gold on the surface to red in the Emberdeep.
- **Emissive blocks** (amber, prism, heartstone, lamps) glow in the shader, so the deep layers look lit before real lighting exists.
- Sky gradient and sun/moon on the surface, driven by the time of day.
- Falling-block entities are drawn as instanced cubes.
- **UI** (custom 2D pass): depth gauge, core-sample strip, hopper panel, head wheel, stamina and charge meters, crosshair. `egui` is used only for the debug overlay.

## Lighting
Darkness is part of the game (IDENTITY.md, *Tension without enemies*), so lighting is a **core milestone**, not a stretch goal.
- **Before the Lighting milestone:** per-vertex AO, depth tint and emissive glow only.
- **Lighting milestone:** flood-fill **sky light** and **block light** (BFS queues, levels 0–15) per section, with incremental updates on edits.
  - Sky light starts from the column heightmap. Columns mean nothing unloaded can sit above a block, so no waiting is needed.
  - Block light comes from emissive blocks and placed lamps.
  - Light is part of the meshing snapshot and the merge key, and is stored in saves so it isn't recomputed on load.

## Persistence
- **Region files:** 32×32 columns per file, with an offset table. Each column is bincode-serialized and LZ4-compressed, with uniform sections stored as one value.
- **Block palette and versioning:** `level.dat` holds a `format_version` and the world's `name → BlockId` table. Section palettes store these IDs. On load, the table is remapped to the current registry, so reordering or adding blocks never corrupts old worlds. A format change needs a migration step keyed on `format_version`.
- **Crash safety:** write the new region data to a temporary file and `rename` it into place. `level.dat` is written the same way.
- Modified columns are saved on eviction, on exit, and by periodic autosave. All saves come from snapshots.
- `level.dat` also stores the seed, the player state (`f64` position, yaw, pitch, stamina, tool, hopper, camp, deepest y), the Refinery state and unlocked upgrades, camps and lift lines, blackout caches, the director state, and the relaxed-mode flag.
- The format (palette, version, region layout) is **fixed in Milestone 2**, even though full persistence lands in Milestone 8.

## Multiplayer (stretch)
The `Command` API already exists from Milestone 4, so a server can own the authoritative world: clients send commands and the server sends results back. The server runs the same fixed 60 Hz physics, stability, hazards and director, and the client predicts and reconciles. Transport is `tokio` + `quinn` (or plain TCP), and columns are sent compressed.

## Milestones
Each milestone is independently playable.
1. **Window + triangle:** wgpu context, resize handling, clear colour.
2. **One column:** flat test terrain, naive mesher, texture array, fly camera. **Art test:** the Clayshelf palette at 16×16. **Save format and palette decided.**
3. **Many columns:** chunk manager (versions, cancellation, snapshots), surface noise, layer bands, basic caves, frustum culling, threaded generation and meshing.
4. **Interaction:** `Command` API (single-block and area), raycast with area preview, multi-tool with Pick, Excavator and Filler, hopper, head wheel, depth gauge.
5. **Physics:** walking, gravity, collision, jumping, swimming, rope anchors, hopper weight.
6. **Feel:** greedy meshing with AO, visibility-graph culling, depth tint, emissive glow, transparent pass, **structural stability and falling blocks**, Brace head. Ends with the **fun check**: a 15-minute grey-box slice of Clayshelf plus Bonebed. If playtesters don't choose to explore a landmark sideways without being told, revisit the design before Milestone 7.
7. **World depth:** all layers with their cave styles, Fault Rock, breaches, ore placement rules, landmarks, surface biomes.
8. **Persistence:** region files, autosave, migration, settings.
9. **Lighting:** sky and block light, placed lamps.
10. **Game:** Refinery and upgrade tree, Leveler, Surveyor, Blast, stamina and blackout, flooding, gas, heat, Tremor director, camps, lift lines, relaxed mode, The Hollow ending.
11. **Stretch:** multiplayer, non-combat creatures (burrowers, lumen moths), slope shapes for the Leveler.

## Performance targets
Measured on a reference integrated GPU (e.g. Intel Iris Xe or AMD 680M) at 1080p:
- 60+ FPS at render distance 12: 25×25 = 625 columns, at most 20,000 sections, typically 2–4k non-empty and visible after culling.
- Under 4k draw calls per frame after culling.
- Column generation (with decoration) under 25 ms, and section meshing under 2 ms, on one worker thread.
- The main thread never blocks on chunk work. At most 2–4 mesh uploads per frame.
- Main-thread simulation (stability + hazards + director + light updates) under 2 ms per tick in the worst case, enforced by the per-tick budgets.
- Under 2 GB RSS at render distance 12.

## Testing strategy
- **Unit tests:** coordinate conversions (negative values), DDA raycast, AABB collision, palette remap, save round-trip and older-version migration, generator determinism for a fixed seed.
- **Cross-border determinism:** ore veins, landmarks and breaches that span columns come out identical whichever column generates or decorates first (both orders tested).
- **World rules:**
  - Fault Rock is unbreakable at every tier.
  - Every breach can be reached on foot from its layer's caves (pathfinding test on generated worlds over many seeds).
  - Key resources appear only on cave walls and outside the minimum distance from breaches.
- **Mesher:** a single block gives 6 faces, two adjacent blocks give 10, greedy merges are counted, and faces with different AO or light never merge. AO at section and column edges matches the same block placed in the interior.
- **Stability:**
  - Span limits per material.
  - Braces support.
  - The visit cap is respected.
  - Chain collapses are spread across ticks.
  - The same edit sequence always produces the same collapse (determinism).
- **Hazards:** flood volume is conserved, gas drifts to lower ground, and budgets are respected.
- **Chunk manager (headless simulation):** script a player path and assert the invariants: no stale mesh is applied, evicted columns are never resurrected, modified columns are always saved, and the queue is sorted nearest-first.
- **Benchmarks:** `criterion` for generation, decoration, meshing, the support check and light propagation.

## Key risks
| Risk | Mitigation |
|---|---|
| The core loop isn't fun | The fun check at the end of Milestone 6, before content production |
| Meshing stalls or hitches | Worker threads, upload budget, section-level remesh |
| Stale or racing job results | Version counters, cancellation, snapshots |
| Border seams (AO, faces) | Mesh only with all 8 neighbor columns decorated; 18³ padded snapshot |
| Inconsistent features at borders | Bounding-box feature evaluation, plus tests in both orders |
| Unreachable breaches (softlock) | Connector tunnels, plus a reachability test over many seeds |
| Collapse or hazard simulation spikes | Visit caps and per-tick budgets, spread across frames |
| Director pacing feels unfair | Guaranteed calm phases, audible warnings, tuning in playtests, relaxed mode |
| Texture bleeding | Texture array, nothing to bleed |
| Too many draw calls in a 512-tall world | Visibility graph + frustum culling, buffer pool, optional MDI |
| Save corruption or format drift | Name palette, `format_version`, atomic rename |
| Memory growth | Uniform/paletted sections, strict eviction, RSS target |
| Feeling like a clone | IDENTITY.md originality rules, original assets, `CREDITS.md` |
| Scope creep | Hold to the milestones; each one is independently playable |

## First step
Scaffold with `cargo new strata`, add `winit`, `wgpu`, `glam`, `pollster` and `bytemuck`, and complete Milestone 1.
