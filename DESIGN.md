# Minecraft Clone in Rust: Design

## Goals
A playable voxel sandbox: infinite procedural terrain, first-person movement, block breaking/placing, day/night, and save/load. Single-player first; multiplayer is a stretch goal and the architecture leaves room for it.

**Non-goals (v1):** mobs, redstone, crafting, lighting-perfect parity, modding.

## Tech Stack
| Concern | Choice | Why |
|---|---|---|
| Windowing/input | `winit` | Standard, cross-platform |
| Rendering | `wgpu` | Safe, modern, also targets WASM |
| Math | `glam` | Fast SIMD vec/mat types |
| Noise | `noise` (OpenSimplex/Perlin) | Terrain generation |
| ECS (optional) | `hecs` or plain structs | Only player/entities needed early; start without |
| Threading | `rayon` + `crossbeam-channel` | Chunk gen/meshing off main thread |
| Serialization | `serde` + `bincode`, `lz4_flex` | Compact chunk saves |
| Textures | `image` | Load a block texture atlas |
| Debug UI | `egui` (+ `egui-wgpu`) | F3 overlay, inventory later |

## Architecture

```
src/
  main.rs            // event loop, wires everything
  app.rs             // game loop: fixed-timestep update, render
  input.rs           // key/mouse state
  player/            // camera, physics, controller, inventory
  world/
    block.rs         // BlockId enum + properties table
    chunk.rs         // 16x256x16 storage
    generator.rs     // terrain, caves, trees
    manager.rs       // load/unload, neighbor tracking, dirty flags
    raycast.rs       // DDA voxel traversal
    storage.rs       // region files on disk
  render/
    context.rs       // wgpu device/surface
    pipeline.rs      // chunk, sky, outline, UI pipelines
    mesher.rs        // chunk -> vertex/index buffers
    atlas.rs         // texture atlas + UV lookup
    camera_uniform.rs
  util/              // AABB, coords, timing
assets/
  textures/atlas.png
```

### Core data model
- **Coordinates:** `WorldPos(i32,i32,i32)` -> `ChunkPos(i32,i32)` + `LocalPos(u8,u8,u8)`. Use `div_euclid`/`rem_euclid` for negatives.
- **Chunk:** 16x16 columns, height 256, stored as `Vec<[BlockId; 4096]>` sections of 16^3 (empty sections are `None`, saving memory and meshing time). `BlockId` is a `u16`.
- **Block registry:** static table: `opaque`, `solid`, `texture faces [top,bottom,side]`, `hardness`, `emits_light`.

### Chunk lifecycle
`Unloaded -> Generating -> Generated -> Meshing -> Ready`
1. Each frame, compute the chunks within `render_distance` of the player; request missing ones, sorted nearest-first.
2. A worker pool generates chunk data and sends it back over a channel.
3. When a chunk and its 4 horizontal neighbors exist, it is queued for meshing (neighbors are needed for correct face culling at borders).
4. Meshes are uploaded to the GPU on the main thread, with a per-frame upload budget to avoid hitches.
5. Block edits mark the chunk (and border neighbors) dirty and re-mesh at high priority.
6. Chunks outside `render_distance + 2` are saved if modified, then evicted.

### Meshing
- Greedy meshing per section: merge coplanar same-texture faces to cut triangle count by roughly 5-10x.
- Only emit faces adjacent to non-opaque blocks.
- Vertex: `pos: [f32;3] (or packed u8s relative to chunk)`, `uv`, `light`/AO `u8`, `face normal index`. Pack into 8-12 bytes later if needed.
- Two passes: opaque, then transparent (water, glass, leaves) sorted back-to-front by chunk.
- Baked ambient occlusion per vertex gives a big visual boost for little cost.

### Terrain generation (deterministic from seed)
1. **Heightmap:** layered 2D noise (continentalness + erosion + detail).
2. **Biomes:** temperature/humidity noise -> plains, desert, forest, snow, mountains; the biome picks surface block and tree density.
3. **Fill:** stone below, dirt/grass/sand on top, water up to sea level (y=62), bedrock at y=0.
4. **Caves:** 3D noise thresholding ("cheese" caves), carved below the surface.
5. **Features:** trees, flowers, ore veins. Decorations that cross chunk borders are generated from a deterministic per-chunk RNG so neighbors agree.

### Player & physics
- Fixed 60 Hz tick, interpolated rendering.
- AABB (0.6 x 1.8 x 0.6) collision, resolved per axis against solid blocks. Gravity, jump, sprint, and a fly toggle for debugging.
- **Raycasting:** Amanatides-Woo DDA up to 5 blocks for target selection. Left click breaks; right click places on the hit face (disallowed if it intersects the player AABB). Draw a wireframe outline on the targeted block.

### Rendering details
- Perspective camera, view-frustum culling per chunk section (AABB vs. frustum planes).
- Fog matching the sky color to hide chunk pop-in.
- Sky gradient plus sun/moon driven by a day-time value; ambient light multiplier in the shader.
- Texture atlas with nearest-neighbor sampling; mipmaps with care for bleeding (pad tiles).
- Crosshair and hotbar rendered as a simple 2D pass (egui for dev, custom later).

### Lighting (phased)
- v1: per-vertex AO plus a global day/night multiplier.
- v2: flood-fill sky light and block light (BFS queues, 0-15 levels) stored per chunk, with incremental updates on block edits.

### Persistence
- Region files (32x32 chunks) with an offset table; each chunk is bincode-serialized and LZ4-compressed.
- Save modified chunks on eviction and on exit; autosave periodically from a background thread.
- Store player position and seed in `level.dat`.

### Multiplayer (stretch)
Keep game logic behind a `World` API that takes `Command`s (`BreakBlock`, `PlaceBlock`, `Move`) so a server can own the authoritative world later. Transport via `tokio` + `quinn` or plain TCP; send chunk columns compressed.

## Milestones
1. **Window + triangle:** wgpu context, resize handling, clear color.
2. **One chunk:** flat chunk, naive mesher, textured atlas, fly camera.
3. **Many chunks:** chunk manager, noise terrain, frustum culling, threaded gen/meshing.
4. **Interaction:** raycast, break/place, outline, hotbar with block selection.
5. **Physics:** walking, gravity, collision, jumping, swimming.
6. **Polish rendering:** greedy meshing, AO, fog, sky, day/night, transparent pass.
7. **World depth:** biomes, caves, trees, ores.
8. **Persistence:** region files, autosave, settings.
9. **Lighting v2 / multiplayer / mobs:** stretch.

## Performance Targets
- 60+ FPS at render distance 12 (about 625 chunks) on integrated GPU.
- Chunk gen < 5 ms and meshing < 3 ms per chunk on a worker thread.
- Main thread never blocks on chunk work; at most 2-4 mesh uploads per frame.

## Testing Strategy
- Unit tests: coordinate conversions (negative values), DDA raycast, AABB collision, chunk (de)serialization round-trip, generator determinism for a fixed seed.
- Mesher tests: single block yields 6 faces; two adjacent blocks yield 10; greedy merge counts.
- Headless benchmarks (`criterion`) for generation and meshing.

## Key Risks
| Risk | Mitigation |
|---|---|
| Meshing stalls / hitches | Worker threads, upload budget, section-level remesh |
| Border artifacts | Mesh only when neighbors are loaded; padded neighbor sampling |
| Texture bleeding | Atlas padding, nearest filtering, clamp UVs |
| Memory growth | Sparse sections, palette compression later, strict eviction |
| Scope creep | Hold to milestones; each one is independently playable |

## First Step
Scaffold with `cargo new minecraft-clone`, add `winit`, `wgpu`, `glam`, `pollster`, `bytemuck`, and complete Milestone 1.
