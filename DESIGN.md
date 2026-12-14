# Strata: Voxel Sandbox in Rust: Design

## Identity
Strata is an original voxel sandbox. It uses the familiar "break and place blocks in an endless world" loop, but it is **not a copy of any existing game**:
- **Own name, art and content.** Original block set, names, textures (in-house pixel art at 16 px or a flat-shaded palette style), sounds and UI. No assets, names, logos or UI layouts taken from other games.
- **Own look.** A stylized palette with a soft distance haze and coloured sky light that shifts over the day, instead of a photoreal or retro-parity look.
- **Own twists** (candidates to pick from after Milestone 4):
  - *Strata layers:* the world is built in visible geological bands. Digging deeper reveals distinct layer biomes with their own blocks.
  - *Sculpting tools:* besides single-block edits, the player can smooth, fill or flatten small areas, with costs paid in gathered material.
  - *Tool-based progression* instead of a crafting grid: resources upgrade a small set of tools.

These are design directions, not v1 requirements. v1 proves the engine. The twists make it Strata.

## Goals
A playable voxel sandbox: infinite procedural terrain, first-person movement, block breaking/placing, day/night, and save/load. Single-player first. The world is driven by commands from Milestone 4 on, so multiplayer stays possible.

**Non-goals (v1):** creatures, logic circuits, crafting, advanced lighting, modding.

## Tech Stack
| Concern | Choice | Why |
|---|---|---|
| Windowing/input | `winit` | Standard, cross-platform |
| Rendering | `wgpu` | Safe and modern. Native first; WASM is possible later because nothing here requires native-only features. |
| Math | `glam` | Fast SIMD vec/mat types, `DVec3` for the player |
| Noise | `noise` (OpenSimplex/Perlin) | Terrain generation |
| ECS | none in v1 (plain structs) | Only the player exists early. Revisit with creatures. |
| Threading | `rayon` + `crossbeam-channel` | Generation, meshing and saving off the main thread |
| Serialization | `serde` + `bincode`, `lz4_flex` | Compact, versioned saves |
| Textures | `image` | Load block textures into a texture array |
| Debug UI | `egui` (+ `egui-wgpu`) | Debug overlay; game UI custom later |

## Architecture
```
src/
  main.rs            // event loop, wires everything
  app.rs             // game loop: fixed-timestep update, render
  input.rs           // key/mouse state
  player/            // camera, physics, controller, inventory
  world/
    block.rs         // BlockId + properties table, name registry
    chunk.rs         // column of 16 sections
    generator.rs     // terrain, caves, features
    manager.rs       // load/unload, job scheduling, versions
    command.rs       // World commands (BreakBlock, PlaceBlock, Move)
    raycast.rs       // DDA voxel traversal
    storage.rs       // region files, palette, format version
  render/
    context.rs       // wgpu device/surface
    pipeline.rs      // chunk, sky, outline, UI pipelines
    mesher.rs        // section -> vertex/index buffers
    textures.rs      // texture array + layer lookup
    visibility.rs    // per-section visibility graph, frustum culling
  util/              // AABB, coords, timing
assets/
  textures/blocks/*.png   // original art, one file per texture
```

## Core data model
- **Coordinates:** `BlockPos(i32,i32,i32)` -> `ChunkPos(i32,i32)` (x,z) + local `(u8, y, u8)`. Use `div_euclid`/`rem_euclid` for negatives. The player uses `f64` (see Player state).
- **World bounds:** y = 0..256 (`WORLD_HEIGHT` const). The bedrock-equivalent layer is at y=0, sea level is at `SEA_LEVEL = 64`, and both are derived from these constants.
- **Chunk (column):** 16×256×16, made of 16 **sections** of 16³. Each section is `Uniform(BlockId)` (all air, all stone, …) or `Paletted { palette: Vec<BlockId>, indices: packed bits }`. The section is the unit for meshing, culling and dirtying, so an edit remeshes at most 4096 blocks (plus a neighbor section at borders).
- **Per-column heightmap:** the highest opaque block per (x,z), updated on edits. Used by generation, spawning and sky light.
- **Block registry:** a static table with `name` (stable string key), `opaque`, `solid`, `texture layers [top,bottom,side]`, `hardness`, `emits_light`. `BlockId` (`u16`) is a runtime index only. Saves store names (see Persistence).

## Threading and ownership
- The **main thread owns the world** (`HashMap<ChunkPos, Column>`). Workers never touch it directly.
- Jobs receive **immutable snapshots**:
  - Meshing gets a padded 18×18×18 copy of a section and its 26 neighbors' border blocks (light included once it exists).
  - Saving gets an `Arc<ColumnData>` taken when the job is scheduled (copy on write: an edit after the snapshot clones the column).
- Every column and section carries a **version counter** that is bumped on each edit or reload. Results return over channels tagged with the version they were built from. Stale results (version mismatch, or the column has been unloaded) are dropped.

## Chunk lifecycle
States: `Unloaded -> Queued -> Generating -> Generated -> Decorated -> Ready`, plus the per-section flags `MeshDirty` / `Meshing`, and `Unloading -> Saving`.
1. When the player crosses a chunk boundary (or render distance changes), recompute the wanted set: columns within `render_distance`, sorted nearest-first. Queued jobs for columns that are no longer wanted are cancelled (a cancelled flag checked before the work starts).
2. Workers generate the base terrain for each column.
3. **Decoration** (trees, ores, structures) runs once all 8 neighbors are `Generated`. See Terrain step 5.
4. A section is meshed once its column and all **8 neighboring columns** are `Decorated`. Ambient occlusion and face culling need edge and corner neighbors, not just face neighbors.
5. Meshes upload on the main thread, at most 2–4 per frame.
6. Edits bump the version, mark the section `MeshDirty` (and the touching neighbor sections when the edit is on a border), and remesh at high priority.
7. Columns beyond `render_distance + 2` go to `Unloading`. Modified ones are saved from a snapshot, then evicted. Late results for them are dropped by the version check.

## Meshing
- **Greedy meshing per section.** Faces merge only when the **merge key** matches: texture layer, face direction, all 4 AO values, and light values (once lighting exists). Expect roughly 3–8× fewer triangles; AO reduces merges.
- Only emit faces that border non-opaque blocks.
- **Vertex (8 bytes, packed):** position relative to the section (5 bits × 3), normal index (3 bits), AO (2 bits), texture layer (12 bits), quad size for UV repeat (2 × 5 bits), light (8 bits once lighting exists).
- **Textures:** a `texture_2d_array` with one layer per block texture, `repeat` addressing and nearest-neighbor filtering with mipmaps. Merged quads tile correctly through UVs scaled by the quad size, and an array cannot bleed between tiles.
- Two passes: opaque, then transparent (water, glass, leaves). The transparent pass is sorted back-to-front per section. **Known v1 limitation:** faces inside one section are not sorted, so overlapping water and glass in the same section may blend in the wrong order. Later, sort the transparent quads of the nearest sections.

## Terrain generation (deterministic from seed)
1. **Heightmap:** layered 2D noise (continentalness + erosion + detail), computed once per column.
2. **Biomes:** temperature/humidity noise picks the surface blocks and the feature density. The biome set is original (e.g. ashlands, saltflats, fernwood…).
3. **Fill:** the base layer at y=0, stone bands (Strata layers) below the surface, surface blocks on top, water up to `SEA_LEVEL`.
4. **Caves:** 3D noise thresholding, carved below the heightmap.
5. **Features across borders:** every column derives its feature seeds from `hash(seed, ChunkPos)`. During decoration, a column evaluates the feature seeds of **every column within `MAX_FEATURE_RADIUS` (1 column)** and writes only the blocks that fall inside itself. The result is identical whichever column decorates first. Columns make this purely horizontal: a tree never crosses a chunk boundary vertically.

## Player state
```rust
struct Player {
    pos: DVec3,        // feet position in world units (f64), 1.0 = one block
    vel: DVec3,        // blocks/second
    yaw: f32, pitch: f32,
    on_ground: bool, flying: bool, in_water: bool,
    selected_slot: u8, inventory: Inventory,
}
```
- `f64` keeps precision far from the origin (`f32` jitters past about 10^5 blocks).
- **Camera-relative rendering:** each frame, the CPU computes `section_origin - camera_pos` in `f64`, casts it to `f32`, and passes it as a per-draw offset. Vertices stay section-local (packed), so the GPU only ever sees small numbers.
- The block under the feet is `pos.floor()`. The streaming center is that block's `ChunkPos`.

## Player and physics
- **Fixed 60 Hz tick** with interpolated rendering. At most 5 substeps per frame. Beyond that, the accumulated time is dropped, so the game slows down instead of spiralling.
- AABB (0.6 × 1.8 × 0.6) collision, resolved one axis at a time. Gravity, jump, sprint and a debug fly toggle.
- **Raycasting:** Amanatides–Woo DDA up to 5 blocks. Break or place on the hit face (placing is refused if the block overlaps the player). A wireframe outline marks the target.
- All world changes go through `World::apply(Command)` (`BreakBlock`, `PlaceBlock`, `Move`), starting in Milestone 4.

## Rendering
- Perspective camera, with per-section frustum culling (AABB vs. frustum planes).
- **Occlusion culling with a visibility graph:** while meshing, flood-fill each section's non-opaque blocks to record which pairs of its 6 faces connect. Each frame, run a BFS from the camera's section, crossing only faces that connect and lie in the frustum. This removes caves and buried sections cheaply.
- **Draw calls:** one per visible non-empty section, using a shared vertex/index buffer pool with per-draw offsets. Native `MULTI_DRAW_INDIRECT` is an optional optimization behind a feature check, never required (so WASM stays possible).
- Distance haze that matches the sky colour hides chunk pop-in.
- The sky gradient and the sun/moon follow the time of day, with an ambient multiplier in the shader.
- HUD (crosshair, hotbar): `egui` for development, a custom 2D pass for the shipped look.

## Lighting (phased)
- v1: per-vertex AO plus a global day/night multiplier.
- v2: flood-fill sky light and block light (BFS queues, 0–15 levels) per section, with incremental updates on edits. Columns make sky light straightforward: the column heightmap says where sunlight stops, with no unloaded chunks above to wait for. Light values become part of the snapshot and the merge key.

## Persistence
- **Region files:** 32×32 columns per file, with an offset table. Each column is bincode-serialized and LZ4-compressed, with uniform sections stored as one value.
- **Block palette and versioning:** `level.dat` holds a `format_version` and the world's `name -> BlockId` table. Section palettes store these IDs. On load, the table is remapped to the current registry, so reordering or adding blocks never corrupts old worlds. A format change needs a migration step keyed on `format_version`.
- **Crash safety:** write the new region data to a temporary file and `rename` it into place. `level.dat` is written the same way.
- Modified columns are saved on eviction, on exit, and by periodic autosave. All saves come from snapshots (see Threading).
- `level.dat` also stores the seed and the player state (`f64` position, yaw, pitch, slot, inventory).
- The format (palette, version, region layout) is **fixed in Milestone 2**, even though full persistence lands in Milestone 8.

## Multiplayer (stretch)
The `Command` API already exists from Milestone 4, so a server can own the authoritative world: clients send commands and the server sends results back. The server runs the same fixed 60 Hz physics, and the client predicts and reconciles. Transport is `tokio` + `quinn` (or plain TCP), and columns are sent compressed.

## Milestones
1. **Window + triangle:** wgpu context, resize handling, clear colour.
2. **One column:** flat terrain, naive mesher, texture array, fly camera. **Save format and palette decided.**
3. **Many columns:** chunk manager (versions, cancellation, snapshots), noise terrain, frustum culling, threaded generation and meshing.
4. **Interaction:** `Command` API, raycast, break/place, outline, hotbar.
5. **Physics:** walking, gravity, collision, jumping, swimming.
6. **Polish rendering:** greedy meshing with AO, visibility-graph culling, haze, sky, day/night, transparent pass.
7. **World depth:** original biomes, Strata layers, caves, features, ores.
8. **Persistence:** region files, autosave, migration, settings.
9. **Identity:** pick and build one Strata twist (layers, sculpting or tool progression).
10. **Stretch:** lighting v2, multiplayer, creatures.

## Performance targets
Measured on a reference integrated GPU (e.g. Intel Iris Xe or AMD 680M) at 1080p:
- 60+ FPS at render distance 12 (25×25 = 625 columns, at most 10,000 sections, typically 2–4k non-empty and visible after culling).
- Under 4k draw calls per frame after culling.
- Column generation (with decoration) under 15 ms, and section meshing under 2 ms, on one worker thread.
- The main thread never blocks on chunk work. At most 2–4 mesh uploads per frame.
- Under 1.5 GB RSS at render distance 12.

## Testing strategy
- **Unit tests:** coordinate conversions (negative values), DDA raycast, AABB collision, the palette remap, save round-trip and older-version migration, generator determinism for a fixed seed.
- **Cross-border determinism:** a feature that spans two columns comes out identical whichever column generates or decorates first (both orders tested).
- **Mesher:** a single block gives 6 faces, two adjacent blocks give 10, greedy merges are counted, and faces with different AO never merge. AO at section and column edges matches the same block placed in the interior.
- **Chunk manager (headless simulation):** script a player path and assert the invariants: no stale mesh is applied, evicted columns are never resurrected, modified columns are always saved, and the queue is sorted nearest-first.
- **Benchmarks:** `criterion` for generation, decoration and meshing.

## Key risks
| Risk | Mitigation |
|---|---|
| Meshing stalls or hitches | Worker threads, upload budget, section-level remesh |
| Stale or racing job results | Version counters, cancellation, snapshots |
| Border seams (AO, faces) | Mesh only with all 8 neighbor columns decorated; 18³ padded snapshot |
| Inconsistent features at borders | Neighbor-seed evaluation within `MAX_FEATURE_RADIUS`, plus tests |
| Texture bleeding | Texture array, nothing to bleed |
| Too many draw calls | Visibility graph + frustum culling, buffer pool, optional MDI |
| Save corruption or format drift | Name palette, `format_version`, atomic rename |
| Memory growth | Uniform/paletted sections, strict eviction, RSS target |
| Feeling like a clone | Original assets and names, the Identity section, Milestone 9 |
| Scope creep | Hold to the milestones; each one is independently playable |

## First step
Scaffold with `cargo new strata`, add `winit`, `wgpu`, `glam`, `pollster` and `bytemuck`, and complete Milestone 1.
