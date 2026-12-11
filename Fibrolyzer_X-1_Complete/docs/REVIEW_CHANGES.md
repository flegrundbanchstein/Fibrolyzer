# Creator review revisions

10 December 2026

The latest review changes the carrier sizing, rather than increasing the waveform offset again. All original JSON expressions remain unchanged.

| Area | Current behavior |
|---|---|
| Visible geometry | Only audio-bound waveforms; no bare carrier strokes or coordinate axes |
| Carrier sizing | Authored `w`: Sun 3.5; planet 3.5 at the locus, smoothly reducing to 2 at the opposite orbital arc position |
| Rings | Inherit the same `w` expansion, including cumulative authored translations; waveform strokes remain thicker |
| Orbital carrier | Doubled root layout and planet anchor path; relative arc spacing, locus parameter and orbit period retained |
| Waveform offset | The previously reviewed displacement is retained independently of carrier expansion |
| Shape motion | Each 0.25 increment takes 2.5 seconds; further triggers queue without restarting or snapping the active transition |
| Shed motion | Larger expansion: solar reaches 5.8 times its captured size over 3.6 seconds; planetary reaches 4.2 times over 3 seconds |
| Shatter | Seeded angular speed reduced from up to 5 to 0.35 rad/s; translation reduced to 0.65 solar / 0.45 planetary world-unit factors |
| Shimmer | Still begins at 15% remaining opacity; point drift is slower |
| Depth | Actual orbit, body, ring, and shed strokes sort by camera depth; the Sun occupies its middle depth instead of sitting over the entire orbit |
| Color | Collective orbit waveform shares the background modulation color; Analysis retains the neutral treatment |
| Glow | Existing amplitude mapping, response constants, brightness, and sprite sizes retained; positions follow the larger carriers |
| Files/View | Upper-left chrome, with proper custom-button opacity fading |
| Composition and transport | Same left sidebar; no central Composition button or transport panel over the scene |
| Scene placement | Centered within the area to the right of the 216-pixel sidebar; stable placement while chrome fades |
| Progress | Left vertical Lprog, bottom-to-top seeking and fill; each of its five components receives the collective signed waveform on the same 16-second history clock as the tonal orbit |
| Progress frame | Fixed authored braid coordinates; audio only displaces the waveform locally |
| Collapsed edge | 14-pixel alpha feather on background and scene strokes inside the native input boundary |
| Visibility | Selected focus receives clearance; other planets, rings, and expanding sheds may be clipped during withdrawal |
| Comets | Removed |

The preview remains local and portable. Detailed verification and remaining limits are in VALIDATION.md.

## U4 supersedes size, color and spacing defaults

The newest review centers the orbital envelope vertically; reduces planetary waveform displacement 25%; increases planetary carrier w 6%; makes the Sun smoothly target a 15% lead over complete ringed planet carriers; adds paired-half planet color loops and Vis-only depth fading; and uses a searched asymmetric default three-planet layout. These settings replace the earlier fixed Sun w=3.5, common eightfold displacement and equal-third layout. Details and assumptions are in TUNING_U4.md.
