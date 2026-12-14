# Critique of DESIGN.md

Reviewed: `DESIGN.md` at `a4d3665` (branch `claude/bold-fermat-e9oqwk`). Overall the doc is solid: the scope is sensible, the milestones are independently playable, and the tech choices are mainstream. The main problem is that the **switch to 16³ chunks was only half applied**. Several sections still assume 16×256×16 columns, and some of those leftovers are now wrong numbers or wrong designs.

## 1. Inconsistencies left by the 16³ revision (fix first)
| Where | Problem |
|---|---|
| Performance Targets | "Render distance 12 (about 625 chunks)" counts **columns** (25×25). With cubic chunks and Y range -4..16 that is about 12,500 chunks (about 7k if the radius is spherical). The FPS, draw-call and memory targets all have to be redone. |
| Persistence | "Region files (32x32 chunks)" is a 2D layout. Cubic chunks need 3D regions (e.g. 16³ or 32×32×N), or columns stored per region with sparse sections. Pick one and write it down. |
| Terrain gen | "Bedrock at y=0" contradicts the example world floor of y=-64. Sea level (62) and bedrock should come from the configured world bounds. |
| Rendering | "draw calls mitigated by multi-draw-indirect" sits badly with the stated reason for choosing `wgpu` (it "also targets WASM"). WebGPU has no multi-draw-indirect, and `MULTI_DRAW_INDIRECT` is an optional native feature. Choose which one wins. |
| Doc structure | The "Revisions" section is a changelog. Fold it into the body and delete stale text, or readers will keep finding contradictions like the ones above. |

## 2. Technical problems in the design
1. **AO needs more than 6 neighbors.** The lifecycle meshes a chunk once its *6 face* neighbors exist, but per-vertex AO samples edge and corner blocks, so it needs all 26. Otherwise you get seams at chunk edges.
2. **Greedy meshing conflicts with AO and the atlas.** (a) Faces may merge only when their AO/light values also match, or the AO is smeared. Put that in the merge key. (b) A merged quad can't tile its texture from an atlas with plain UVs. You need a `texture_2d_array` (one layer per block texture, `repeat` sampling) or `fract()` in the shader plus manual mip selection. A texture array also removes the atlas bleeding/mipmap risk entirely, so I recommend it over the atlas.
3. **Cross-border features are under-specified.** "A deterministic per-chunk RNG so neighbors agree" isn't enough by itself. Chunk B still has to *place* the parts of A's trees that overlap it. State the rule: either each chunk evaluates the feature seeds of every neighbor within the max feature radius, or a separate decoration stage runs once neighbors are `Generated`. With cubic chunks this applies vertically too (trees crossing y-boundaries).
4. **Cubic chunks make lighting v2 much harder.** Sky light needs to know whether anything opaque sits above a block, possibly in chunks that aren't loaded. This is the best-known hard problem of cubic chunks and is missing from Key Risks. Plan for a per-column heightmap kept up to date regardless of which cubes are loaded.
5. **The concurrency and ownership model is missing.** How do workers read neighbor data, and how does autosave read chunks while the main thread edits them? Suggest: the main thread owns the world; jobs get immutable snapshots (a padded 18³ copy for meshing, `Arc<ChunkData>` for saving); results come back over channels tagged with a chunk *version* so stale results are discarded.
6. **The lifecycle lacks cancellation and eviction races.** If the player moves, queued jobs for far chunks should be dropped. A chunk evicted while a mesh job is in flight must not get resurrected by the late result. Add `Dirty` and `Unloading`/`Saving` states, or a generation counter.
7. **Rebuilding the load set "each frame"** means scanning about 12k positions every frame. Recompute only when the player crosses a chunk boundary or render distance changes.
8. **Occlusion culling is confused.** "Skip chunks fully enclosed by opaque neighbors" rarely triggers and doesn't catch caves. The usual cheap technique is a per-chunk face-to-face visibility graph (flood fill during meshing) traversed from the camera chunk.
9. **Transparency is sorted per chunk only.** Water/glass faces *within* a chunk will still render in the wrong order. That's acceptable for v1, but say so, or sort the transparent quads of nearby chunks.

## 3. Persistence and data gaps
- **No save format versioning.** Writing raw `u16` `BlockId`s means reordering the enum corrupts old worlds. Store a per-chunk or per-world palette (`id -> "stone"`) plus a format version in `level.dat`.
- The "palette compression later" idea for memory and the save palette are the same mechanism. Design it once.
- Autosave on a background thread needs the snapshot model from §2.5, plus crash safety (write to a temp file, then rename, or append-only region writes).

## 4. Testing and process
- No tests are planned for the **chunk manager** (load ordering, eviction, stale-result handling). That's where most bugs will be. Add a headless simulation test that moves a player and checks invariants.
- Add a determinism test **across chunk borders** (a tree spanning two chunks is identical whichever chunk generates first).
- Persistence is Milestone 8, but the on-disk format (palette, versioning) depends on decisions made in Milestones 2–3. Settle the format early even if you implement it late.
- The performance targets don't say which machine they're measured on, and there's no memory target. Add, e.g., "< 1.5 GB RSS at RD 12".

## 5. Minor
- "Lighting-perfect parity" in the non-goals implies parity with another game. For legal reasons, keep the name, textures and assets clearly original (the title "Minecraft Clone" and `cargo new minecraft-clone` should probably change).
- The `pos: [f32;3] (or packed u8s relative to chunk)` vertex plan: pick packed coordinates now. Camera-relative rendering already makes per-chunk local coordinates natural, and it saves bandwidth on integrated GPUs, which is your target.
- The fixed 60 Hz tick and the 60 FPS target are coupled. Document what happens on frames slower than one tick (max substeps / spiral-of-death clamp).
- `hecs` "optional, start without": fine, but the multiplayer `Command` API should be defined in Milestone 4, not left as a stretch goal, since interaction code is written then.

## Priority summary
1. Redo the perf targets, region format and world bounds for cubic chunks.
2. Fix AO neighbor requirements and the greedy-meshing/texture strategy (use a texture array).
3. Specify the threading/ownership model, job cancellation and cross-border features.
4. Add save versioning/palette and put cubic-chunk sky light on the risk list.
