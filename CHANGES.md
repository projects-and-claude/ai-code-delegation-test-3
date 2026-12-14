# What this branch does

This branch turns the original "Minecraft clone" design into **Strata**, an original voxel game about digging down. It contains two documents:

- **[DESIGN.md](DESIGN.md):** the engine and systems design.
- **[IDENTITY.md](IDENTITY.md):** the game design.

## How it got here
1. **Critiqued** the original `DESIGN.md` (from `claude/bold-fermat-e9oqwk`). The 16³ cubic-chunk revision was only half applied, and the critique found other technical gaps.
2. **Applied the critique,** keeping 16-wide column chunks instead of cubic ones, and renamed the project to remove any resemblance to Minecraft.
3. **Wrote the identity design,** then revised it after feedback on fun, depth, tension and horizontal exploration.
4. **Consolidated** all of it into `DESIGN.md` and `IDENTITY.md` and removed the working notes (`CRITIQUE.md`, `REVISION_NOTES.md`, `IDENTITY_CONCERNS.md`, `ANSWER_DEPTH.md`).

## Main decisions now in DESIGN.md
- **Chunks:** 16×512×16 columns, each made of 32 sections of 16³. A section is the unit for meshing, culling and lighting.
- **World:** the world is 512 blocks tall with the surface around y=450, and 6 layers underground.
  - Each layer's floor is unbreakable Fault Rock, crossed only at breaches found through that layer's caves.
  - Key resources grow only on cave walls.
- **Threading:** the main thread owns the world, and jobs get snapshots. Version counters drop stale results, and unwanted jobs can be cancelled.
- **Meshing:** greedy meshing with AO in the merge key, a texture array instead of an atlas, and an 8-byte packed vertex.
- **Rendering:** visibility-graph culling, a tint by depth, glowing blocks, and multi-draw-indirect only as an optional extra.
- **Game systems:**
  - A multi-tool with area commands and a hopper.
  - Structural stability with falling blocks.
  - Flooding, gas and heat hazards, and a Tremor director that paces tension.
  - Stamina and blackout, the Refinery upgrade tree, and camps.
- **Lighting:** sky and block light are a core milestone, because darkness is part of the game.
- **Saves:** a name palette and `format_version`, migrations, atomic writes, and a format fixed in Milestone 2.
- **Plan:** 11 milestones, with a fun check after Milestone 6 before content production. Performance targets, tests and risks were updated to match.
