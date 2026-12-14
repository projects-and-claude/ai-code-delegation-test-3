# Answers: fun, depth, tension, caves

I've applied all of these changes to [IDENTITY.md](IDENTITY.md).

## 1. Where's the fun?
You were right to ask. The old loop (dig → haul → refine → upgrade) was a **chore loop**: it gave progress but no decisions. The fun now comes from:
- **Discovery:** generated landmarks in every layer (fossil giants, geode cathedrals, basalt "organs") make it worth looking around the next corner.
- **Risky choices:** digging is fast but costs charge and weakens the rock. Walking the caves is free but long and dangerous.
- **Collapse as a toy:** blast charges, and pulling the last brace, drop a ceiling on purpose, for example to seal off a flood.
- **Traversal mastery:** ropes and brace bridges across chasms.
- **Extraction:** a full load slows you down, so the trip back to camp is tense and arriving is a relief.

There is also a **fun check**: a 15-minute grey-box slice at the end of M6. If playtesters don't wander off to explore on their own, rethink the design before building more layers.

## 2. Is 190 blocks too short?
Yes, though the bigger problem was elsewhere. Depth doesn't set how long the game lasts: a 5×5 Excavator digs 190 blocks in minutes, and it would dig 1,000 just as fast. **Length comes from horizontal content per layer**, plus gates that block a straight drill-down. That said, 190 blocks was cramped for multi-level caves, so:
- `WORLD_HEIGHT` goes from 256 to **512**, giving about 440 blocks underground and about 65 per layer. Sky light and the column model still work.
- Cost: twice as many sections per column. Air and solid-stone sections are stored as a single value and buried sections get culled, so the real cost is well under 2×.
- The run is now about 15–25 hours, with 1–2 hours per layer.

## 3. Tension without enemies
Tension needs threat, uncertainty, stakes and time pressure, not monsters:
- **The Tremor director:** a pacing system that watches how much you've disturbed the rock and cycles calm → creaks → tremor → aftershock. Tremors weaken unbraced ceilings.
- **Hazards that move:** floods spread, gas drifts and heat builds, each with sound and visual warnings.
- **Darkness:** light sources are limited, so where you place them matters.
- **Stakes:** if you black out, half of your load stays where you fell.
- **Later:** non-combat creatures that interact with the physics (burrowers that weaken rock, moths that eat light) instead of attacking you.

## 4. What's the point of caves if you never go sideways?
None. That was a real hole in the design. The fix makes horizontal exploration **required**:
1. **Layer floors are unbreakable Fault Rock.** You can only go down through 2–4 breaches per 512×512 area, reachable only through that layer's caves.
2. **Key resources grow only on cave walls**, far from the breaches.
3. **Walking is cheaper than digging**, so caves are the efficient route.
4. **Each layer needs a camp** (a respawn point, a drop-off for loot, a lift anchor), and setting one up is a horizontal project.

The game becomes "explore each layer **sideways** to find the way **down**". Depth is progress, width is discovery.
