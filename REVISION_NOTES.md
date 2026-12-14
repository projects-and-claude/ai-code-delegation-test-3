# DESIGN.md revision notes

These notes cover the rewrite of `DESIGN.md` that applies [CRITIQUE.md](CRITIQUE.md), with two decisions from the owner:

1. **The 16³ cubic chunks are reverted.** The world uses 16×256×16 columns again, now split internally into 16³ sections. Sections keep the cheap remesh that motivated the cubic design (at most 4096 blocks per edit) without the cubic-chunk problems, sky light in particular.
2. **Not a copy of Minecraft.** The project is renamed *Strata*. A new Identity section requires original assets, names and UI, a distinct visual style and candidate original mechanics (Strata layers, sculpting tools, tool-based progression), and adds a Milestone 9 for them. Wording that implied parity with Minecraft was removed.

## How each critique point was handled
| Critique item | Resolution |
|---|---|
| Perf target of 625 chunks | Now correct for columns. Section counts, a draw-call budget, a reference GPU and an RSS target were added. |
| 2D region files | Correct again for columns (32×32 columns per region). |
| Bedrock y=0 vs. y=-64 | World is y = 0..256, and `SEA_LEVEL` and the base layer are derived from constants. |
| Multi-draw-indirect vs. WASM | MDI is an optional feature only. The default path is per-section draws from a buffer pool. |
| Revisions changelog | Removed; the doc is now a single consistent spec. |
| AO needs 26 neighbors | Meshing waits for all 8 neighboring columns and uses an 18³ padded snapshot. |
| Greedy meshing vs. AO and atlas | AO and light are in the merge key. A texture array replaces the atlas, with a packed 8-byte vertex. |
| Cross-border features | Neighbor-seed evaluation in a separate decoration stage, plus a test that both orders match. |
| Cubic-chunk sky light risk | No longer applies: the column heightmap makes sky light simple. |
| Concurrency model | The main thread owns the world, jobs get snapshots, and version counters drop stale results. |
| Cancellation and eviction races | Cancel flags, `Unloading`/`Saving` states, version check. |
| Per-frame load-set scan | Recomputed only on a chunk-boundary crossing. |
| Occlusion culling | Per-section visibility graph with BFS. |
| Transparency sorting | Kept per-section and documented as a known v1 limitation, with a later fix. |
| Save versioning and palette | Name palette in `level.dat`, `format_version`, migrations, atomic rename. Format fixed in Milestone 2. |
| Chunk-manager tests | Headless simulation test with explicit invariants. |
| Spiral of death | At most 5 substeps per frame. |
| `Command` API timing | Moved into Milestone 4. |
| Naming and originality | Renamed to Strata, plus the Identity section. |
