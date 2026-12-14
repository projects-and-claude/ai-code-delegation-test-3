# Is 190 blocks too short?

**Yes, as a depth budget it was too short, and it is already fixed in [IDENTITY.md](IDENTITY.md).**

- **Old:** `WORLD_HEIGHT` 256 with the surface near y=200, so about 190 blocks of underground, about 30 per layer. That is too cramped for caves on several levels.
- **Now:** `WORLD_HEIGHT` 512 with the surface near y=450, so about 440 blocks of underground and about 65 per layer.

**Depth alone doesn't set the length of the game.** A 5×5 Excavator drills 190 blocks in minutes, and it would drill 440 just as fast. The length comes from:
1. Fault Rock floors, so you must find a breach sideways.
2. Key resources that only grow on cave walls.
3. Landmarks and camps per layer.

**Cost of 512:** 32 sections per column instead of 16. Air and solid-stone sections are stored as a single value and buried sections are culled, so memory and draw calls grow by much less than 2×. Region files double.

**If 440 still feels short:** 768 is possible at the same per-column design (48 sections). The real limit is the render-time cost of tall caves, which the Milestone 6 grey-box slice should measure before committing.
