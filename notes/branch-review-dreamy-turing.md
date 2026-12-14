# What changed on `claude/dreamy-turing-63nygc`

You asked for `claude/dreamy-turing-69nygc`. No branch with that name exists on the remote. The closest match is `claude/dreamy-turing-63nygc`, so I switched to that one. It is now checked out locally and tracks its remote branch.

## Relation to our branch
It starts from our last commit, `a4d3665` ("Design: 16^3 chunks, f64 player state"), on `claude/bold-fermat-e9oqwk`, and adds 6 commits on top. Our branch has nothing it lacks, so it is a straight continuation.

| Commit | Summary |
|---|---|
| `2428500` | Adds a critique of our DESIGN.md |
| `844f909` | Applies the critique: goes back to column chunks and gives the game an original identity |
| `66f9fcf` | Adds an identity critique and the full "Strata" identity design |
| `aea13d0` | Revises the identity for fun, depth, tension and horizontal exploration |
| `8c78ca4` | Adds an answer about depth |
| `9c37c3c` | Merges everything into DESIGN.md and IDENTITY.md and deletes the working notes |

Net file changes: **DESIGN.md** rewritten (+349/−122 overall), **IDENTITY.md** new (144 lines), **CHANGES.md** new (a summary of the branch).

## The big changes

### 1. It reverses your 16³ chunk decision
This is the part you should look at first. You asked for 16×16×16 chunks, but this branch goes back to columns, now **16×512×16 made of 32 sections of 16³**. Its critique gave these reasons for dropping cubic chunks:
- Sky light needs to know what sits above a block. With cubic chunks, the chunk above may not be loaded. Columns avoid that.
- Our perf target of "625 chunks" really counted columns. With cubes it would be about 12,500 chunks.
- Our region files were a 2D layout and didn't fit cubes.
- Features that cross chunk borders would also cross them vertically.

Sections are still 16³ and are the unit for meshing, culling, lighting and remeshing after edits. So most of the edit-cost benefit you wanted stays. What is lost is loading chunks vertically on their own: a whole 512-tall column loads at once. Uniform sections (all air or all rock) keep the memory cost down.

### 2. Your f64 player position is kept
`Player.pos: DVec3` (f64) and camera-relative rendering are still there and described in more detail: vertices are packed relative to each section, and a per-draw offset is computed in f64 and then cast to f32. The f64 position is also saved in `level.dat`.

### 3. It is no longer a Minecraft clone: it is now "Strata"
- A game about digging **down** through 6 layers (Clayshelf, Bonebed, Basalt Vaults, Glimmer Seams, Emberdeep, The Hollow) in a world 512 blocks tall with the surface around y=450.
- Each layer's floor is unbreakable **Fault Rock**. You can only go down through 2–4 **breaches**, which you reach through the caves. That makes sideways exploration required.
- A single multi-tool with heads that work on areas (Excavator, Filler, Leveler, Brace, Surveyor) and a weight-based **hopper** instead of an inventory grid. There is no crafting grid.
- **Cave-ins:** each material has a span limit, ceilings crack and then fall, and braces hold them up.
- Moving hazards (floods, gas, heat) and a **Tremor director** that paces tension. There are no combat enemies.
- Progression through a **Refinery** upgrade tree. Stamina at zero means you black out and lose half of what you carry.
- Originality rules: original names, no 9-slot hotbar, no 3×3 crafting grid, and assets tracked in `CREDITS.md`.

### 4. Engine changes beyond chunks
- Threading model: the main thread owns the world, jobs work on snapshots, version counters drop stale results, and unwanted jobs can be cancelled.
- A section is meshed only once all **8** neighboring columns are ready, which is needed for correct AO at edges.
- A texture array instead of an atlas, an 8-byte packed vertex, and AO included in the greedy-merge key.
- Visibility-graph occlusion culling. Multi-draw-indirect is optional because WebGPU doesn't support it.
- Lighting is now a **core** milestone instead of a stretch goal, because darkness is part of the game.
- Versioned saves: a name palette, `format_version`, migrations and atomic writes.
- 11 milestones, with a "fun check" after Milestone 6 before building more content.

## Things to decide
1. **Chunks:** accept columns with 16³ sections, or keep fully cubic chunks? The branch's reasons (sky light, region format) are sound. It is a tradeoff, not an error.
2. **Scope:** do you want Strata, an original game with much more scope (hazards, director, stability), or the simpler Minecraft-style clone we started with?
3. Nothing has been merged into `claude/bold-fermat-e9oqwk`, and I changed no files on either branch.
