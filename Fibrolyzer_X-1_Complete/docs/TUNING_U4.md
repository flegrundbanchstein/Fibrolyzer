# Visual tuning U4

This creator review supersedes the earlier fixed solar size, uniform three-planet slots, and common waveform displacement settings.

| Setting | Current implementation |
|---|---|
| Vertical placement | Center the projected orbital envelope vertically, removing the previous upward camera framing bias |
| Planet waveform offset | Multiplier 6 instead of 8: 25% less displacement, including rings; stroke widths retained |
| Planet carrier size | Multiply authored `w` by 1.06: range 2.12 to 3.71; base R1 and audio gain remain independent |
| Solar prominence | Smoothly target a projected carrier radius 15% greater than the largest complete planet carrier, including its assigned rings; retain the previous minimum solar `w=3.5` |
| Solar framing | Include the solar carrier and maximum waveform excursion in gentle viewport fitting; the stable native envelope includes a fixed solar allowance |
| Planet colors | Each body has a pair of colors. Two halves of each path use opposite colors, with narrow seam crossfades; the pattern loops in 18 seconds of playback |
| Palette ownership | Both core branches and assigned rings share their planet's pair; frozen sheds retain their departure colors |
| Analysis | Color-cycle phase is fixed, and depth fading is disabled; waveform propagation remains active |
| Depth opacity | Vis waveform opacity tapers smoothly from 100% near the camera to 55% at the rear; selected focus retains at least 93% |
| Glow | Existing amplitude mapping, sprite dimensions, rise/release response and brightness preserved; planet glow color follows the local paired color |
| Three-planet arc slots | 0, 0.556640625, 0.7783203125 of the full arc |
| Other counts | Regular halves, quarters and fifths retained because asymmetric candidates did not materially improve the sampled score |
| Focus | All anchors still shift together; the selected asymmetric slot lands on the exact authored locus |

The Sun-size comparison includes rings as an explicit implementation assumption from the review's optional clarification. `Renderer::solarIncludesRings` is the internal choice; it is not an extra product setting. Prominence uses carrier geometry, independently of current audio amplitude, and adjusts through the same authored linear `w` expansion. It has a smooth response, so a changing shape/layout can briefly precede the target ratio.

The three-planet search sampled a complete revolution at 2,048 shared arc phases using the saved camera. Under a close-center threshold of 0.30 times the orbit's projected RMS radius, the equal-third baseline was close for approximately 81.5% of phases; the selected offsets had no close-center phase in that sample. The nearest-pair median rose from approximately 0.202 to 1.263 RMS units. These measurements concern projected centers; they do not promise that every waveform, ring or expanding shed can never overlap.

The deterministic search and baseline/selected metrics are in `tools/spacing_probe.cpp` and `verification/spacing_analysis.json`. All five original geometry JSON files remain unchanged. The camera basis is cached per view update, with analytic projection checks, to avoid recomputing trigonometry for every waveform vertex.
