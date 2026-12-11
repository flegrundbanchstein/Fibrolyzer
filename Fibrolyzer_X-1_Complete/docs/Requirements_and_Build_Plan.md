# Fibrolyzer X-1: requirements extraction and build plan

Implementation checkpoint, update 6 · 10 December 2026 · Rev D plus creator clarifications and live review

This document consolidates the supplied requirements, identifies superseded ideas, and records the execution plan. The creator subsequently authorized the build, which is implemented as a native Windows x64 preview with source and validation evidence. Source geometry files remain authoritative; the latest creator correction U4 takes precedence over all earlier optional-effect and frame-visibility proposals.

**Current decisions:** The green-chroma image replaces the RGB ring. Sun alone has two independent core bands. The supplied camera states are present and graphics implementation is delegated. Propagation uses the accepted Sun 12 s / core 8 s / ring 6 s / tonal 16 s playback-clock history contract, with optional phase timing variation disabled initially. **U2 live-review correction:** show only audio-bound waveforms, not their coordinate frames or an averaged carrier center stroke; apply thicker lines to the waveforms, with rings thickest. Increase waveform displacement radius heavily (the revised preview uses an eightfold multiplier). Remove comets completely. During withdrawal, other planets may be clipped; retain a selected focus through a stable focus allowance. Crisp waveform strokes, shatter, and shimmer remain. The creator's build go-ahead has been received; no further build authorization is pending.

## Latest creator review: U4

U4 supersedes the earlier fixed Sun w, common waveform radius, and equal-third placement defaults. Center the orbital envelope vertically by removing its upward projection bias. Reduce only planetary/ring waveform displacement from 8 to 6 (25%); retain stroke widths and solar/tonal displacement. Enlarge planet carriers a touch through w: multiply the previous 2–3.5 range by 1.06, yielding 2.12–3.71. Keep R1 unchanged so audio gain stays independent of carrier sizing.

The Sun smoothly targets a projected carrier radius 15% greater than the largest complete planetary carrier, including assigned rings, retaining the previous minimum w=3.5. The ring-inclusive comparison is an explicit implementation assumption made while the creator's optional rings-versus-cores clarification is pending; it is reversible through an internal constant. Use the same authored linear w expansion, preserve geometry/k state, and fit the Sun and selected focus within the scene viewport. Preserve glow response/brightness.

Planet branches and rings share a two-color palette: two moving half-path colors, narrow seam crossfades and an 18-second playback loop. Analysis holds color phase fixed. In Vis only, waveform opacity tapers from 1 near the camera to .55 at the rear; selected focus retains at least .93. Captured shed colors freeze at departure.

Use three-planet arc slots 0, .556640625, .7783203125. A deterministic search over 2,048 camera-projected phases improved median nearest-pair center distance from .202 to 1.263 orbit RMS units and removed close-center phases under the sampled .30 RMS threshold, compared with 81.5% close phases for equal thirds. This improves center separation, not a guarantee against all ring/wave/shed overlap. Retain regular halves/quarters/fifths where the search found no meaningful improvement. Shared focus uses each selected slot and still lands at exact t=21.987. This explicitly supersedes uniform three-planet spacing, not the arc-length lookup, source path, clock, or global common-offset rule.

The current preview passes 454 core checks. TUNING_U4.md and spacing_analysis.json retain methods, defaults and limits. Original source JSON files remain unchanged. No new build authorization is required.

## Latest creator review: U3

**U3 layout follow-up:** Composition, Files/View, progress and transport occupy the left sidebar. Shift and center the scene within the remaining area to its right. Preserve this placement when controls fade; no central Composition button remains. The sidebar allowance is 216 pixels, and focused framing uses the remaining content rectangle.

**U3 orbital follow-up:** double the orbital carrier and shared planet anchor path. Preserve normalized arc spacing, the exact source locus parameter and orbital period. Camera distance, target and focal calibration scale together to retain the authored view angles and local object sizing while enlarging the orbital silhouette. Original JSON bytes remain unchanged.

This section overrides earlier presentation/sizing proposals wherever they differ. The authored carrier expansion variable w now supplies sizing: Sun 3.5; planets smoothly range from 3.5 at the locus to 2 at the opposite orbital arc position. Rings inherit that same expansion. Retain the already-reviewed waveform offset; do not enlarge it again to solve carrier sizing.

Move Files/View into fading upper-left chrome. Move progress to the left, vertical and bottom-up, with collective signed waveforms on every Lprog component, synchronized to the tonal orbit's 16-second playback history. Keep its authored frame fixed. Increase shed expansion, extend sheds to 3–3.6 seconds, slow shatter/shimmer drift and rotation, and preserve glow behavior. Make each 0.25 shape shift take 2.5 seconds with queued, continuous transitions. Match tonal orbit color to the background tint. Depth-order actual orbital/body/shed strokes around the Sun's middle layer. Add a 14-pixel inner alpha feather to the collapsed edge. Other planets/rings/sheds may clip during withdrawal; selected focus receives stable clearance and gentle framing as its actual geometry changes. Comets remain excluded.

Implementation is compiled and verified. The preview passes 412 core checks. Final timings, native-region assertions, decoder results, and source/build instructions are supplied with the portable preview. REVIEW_CHANGES.md records exact internal tuning constants. No further design answer or build permission is pending.

## 1. Evidence and precedence

The review covered both complete Rev D Markdown documents, all five JSON exports, the supplied background, and all five reference screenshots in the project folder.

Source labels used below:

- **S**: `Fibrolyzer_X-1_Spec_RevD.md`, sections 1–10 and Final release commitments.
- **H**: `Fibrolyzer_X-1_Astra_Handoff_RevD.md`, sections 1–7, Additional exact UI source geometry, and Final release commitments.
- **J**: the five original JSON files in `source_assets`.
- **V**: the supplied screenshots and background in `source_assets`.
- **U1**: the creator's clarification message following the first review, including optional effects. U1 supersedes conflicting Rev D proposals.
- **P2**: the creator-supplied “Fibrolyzer X-1 — Waveform Propagation Addendum” in the subsequent message. P2 supersedes earlier open propagation proposals and any expectation that an additional hierarchy specification is needed.
- **U4**: the latest vertical placement, planet line/carrier size, solar prominence, paired color and asymmetric spacing review; U4 supersedes earlier conflicting size/layout defaults.
- **U3**: the creator's subsequent carrier-w sizing, left vertical tonal progress, slower shape/shed motion, depth/color, and edge-feather correction; U3 supersedes older horizontal-progress and solar Files/lower-playback placement.
- **U2**: the creator's correction after viewing the running app: hide coordinate frames, substantially increase waveform radii, remove comets, and retain only a selected focus rather than all planets in the withdrawn region.

Latest explicit user decisions take precedence over assistant proposals and editor defaults. S establishes product behavior; H and J establish the mathematical contract; current V references establish presentation. A proposed implementation technique is not part of the creator's mathematics. Historical screenshots and illustrative assistant diagrams cannot override current equations or the current composition reference.

**Status terms:** REQUIRED means an established product or mathematical requirement. PROPOSED means a documented proposal or a recommendation made in this review. OPTIONAL means a requested effect/refinement to attempt within the build budget, not a release blocker. OPEN means a real unresolved contract or product distinction. EXCLUDED means explicitly removed or outside X-1. The propagation addendum is received; no timing-source request remains pending.

### Asset audit

| Asset | Observed contents | Role |
|---|---|---|
| `SunVis(1).json` | 3 nodes; 2 trail paths; 720 samples; domain 0…12π | Canonical Sun geometry |
| `PlanetVis(1).json` | 7 nodes; 5 trail paths; 720 samples; domain 0…12π | Two core branches and three nested ring paths |
| `OviswithPersp.json` | 2 nodes; 1 trail path; 1440 samples; domain 0…12π | Current shared orbit, full-audio carrier, camera |
| `Fibronvis.json` | 2 nodes; 1 trail path; 2880 samples; domain 0…12.687 | Thematic button glyph |
| `Lprog(1).json` | 10 nodes; 5 trail paths; 1440 samples; domain 0…12π | Playback progress artwork |
| `Neon Green Wisps on Dark Teal(1).webp` | Dark background with green wisps | Background tint mask/source |
| `Screenshot 2026-12-10 110641.webp` | Current frontal orbital composition | Authoritative scene presentation |
| `Screenshot 2026-12-10 124306.webp` | Authored fibron silhouette | Button presentation reference |
| `Screenshot 2026-11-22 174227.webp` | Five-thread vertical braid | Progress-art reference; present vertically, bottom-up [U3] |
| `Screenshot 2026-12-09 193553(1).webp`, `Screenshot 2026-12-09 193608(1).webp` | Historical alternate views | Supplemental topology/depth references |

All five JSON files parse, and every nonempty parent-frame ID resolves inside its file. Sun and Planet reuse IDs, so instances must namespace them. `Fibronvis.json` has a stale `radiusParam: R1` metadata entry while its actual expression uses defined parameter R. This is not a missing mathematical input; treat it as editor metadata unless TG's evaluator proves otherwise.

**Camera recheck:** Every JSON contains `camera.yaw`, `camera.pitch`, `camera.distance`, a three-coordinate `camera.target`, and `camera.ortho=false`. The only current filename containing “Pers” is `OviswithPersp.json`. Its camera values exactly match R25 below. No missing camera pose or request to recapture an angle is implied. What is not serialized is the scope's interpretation code: spherical-to-position convention, rotation/frame composition, and any fixed FOV/projection rule. First reproduce the existing state against the references; request only the relevant code or sample coordinates if a specific discrepancy cannot be resolved.

H mentions two additional historical screenshots, `Orbit Vis(1).json`, and an earlier saxophone/profile experiment. Those are absent from this folder. The old orbit is superseded; the historical screenshots and audio experiment are optional context/test material. Their absence does not block the specified application. The folder contains source definitions and references, not a TG evaluator, application implementation, or test audio.

## 2. Required product and mathematical behavior

### 2.1 Scope and delivery

| ID | Requirement | Source |
|---|---|---|
| R01 | Windows x64 standalone desktop application; local decoding, processing, playback, and GPU rendering; no runtime server, account, administrator access, installer, or required internet connection. | S1; Final commitments |
| R02 | Distribute a portable ZIP, source, and build instructions. Bundle needed redistributable runtimes and retain third-party notices. | Final commitments |
| R03 | Vis and Analysis share one audio/geometry engine. Audio and its timebase survive mode and composition changes. | S1, S2, S6 |
| R04 | Preserve supplied Fibronic mathematics and asymmetries. Build a focused public demonstration, not a scope editor, physical planetary simulation, or Neural Bloom implementation. | S1; H1 |
| R05 | Credit mathematical design and concept to Flegrund Banchstein; credit software as AI-assisted development, with Astra implementation and ChatGPT planning assistance. Include the creator-supplied citation in About and README. | Final commitments |
| R06 | Creator-controlled X-1 material is intended for Creative Commons distribution, including source, binary, documentation, geometry, and assets insofar as rights permit. Exact CC variant remains open; third-party work keeps its own licenses. Supply LICENSE and THIRD_PARTY_NOTICES. | Final commitments |

The supplied citation is: Banchstein, F. (2026). *Banksian Fibron Space Reciprocal Winding and Hierarchical Geometric Construction.* https://doi.org/10.5281/ZENODO.24075512. This review preserves it as supplied and does not independently verify the publication.

### 2.2 Audio and normalization

Seven analysis bands are derived from decoded PCM; they are not encoded speaker channels. Every supported track always has the same seven bands, regardless of duration or selected planet count.

| Band | Hz | Family | Subweight | Default placement, 3 planets |
|---|---:|---|---|---|
| Sub-bass | 20–60 | F1 | W1 | Sun B1 |
| Bass | 60–250 | F1 | W2 | Sun B1 Contra |
| Low-mid | 250–500 | F2 | W2 | Independent planet core |
| Mid | 500–2,000 | F2 | W1 | Independent planet core |
| Upper-mid | 2,000–4,000 | F2 | W3 | Mid planet's ring |
| Presence | 4,000–6,000 | F3 | W1 | Independent planet core |
| Brilliance | 6,000–20,000 | F3 | W2 | Presence planet's ring |

- **R07:** Acquire independent signed band-limited waveforms, envelopes/peaks, and phase-change information on a common playback clock. FFT magnitudes, energy profiles, and envelopes cannot replace signed waveforms. [S2; H3]
- **R08:** Oline carries the full signed audio signal; background color follows collective amplitude. Full audio may include content outside the seven specified bands. [S2–3]
- **R09:** Miniaudio is the approved local decoding/playback dependency; KissFFT is the approved complex-transform dependency. MP3, WAV, and FLAC are the release baseline. [Final commitments]
- **R10:** The global visual reference is **1.075 × the largest measured amplitude across all seven bands**. Visual gain never changes playback gain. Events use individual band peak references; the exact envelope/reference estimator is open. [S2; H4]
- **R11:** Separate playback seconds T, source curve coordinate t, progressive shape k, analysis-hop time, and layer-adoption cadence. Index histories from audio samples, not rendered frame counts. All propagation clocks and propagation-only interpolation/modifier state follow playback time and pause with playback. Carrier geometry, k, orbit, and glow phase do not drive propagation timing. [S5; H3; P2]
- **R12:** Keep valid time-indexed history and fractional delayed reads. Seeks and track changes must invalidate old histories/filter/phase state so unrelated samples cannot bleed into the new position. Preserve continuity through ordinary regrouping and mode changes. [S2, S6; H3]

Engineering choices still to validate include stereo-to-visual mapping, filter transitions at band boundaries, handling files whose Nyquist limit is below 20 kHz, envelope window/floor, complete-track peak scanning versus a running reference, and measured analysis latency. A silent/unavailable band remains allocated but contributes zero; it must not be amplified into false events. Preserve stereo playback independently of the visual reduction.

### 2.3 Geometry and expression rules

- **R13:** Use J's exact local expressions, parent relationships, and authored domains; use radians. Scope flags such as `axes`, `visible`, `trail`, `join`, and slider limits describe the editor and are not sufficient production rendering rules. [S3; H2]
- **R14:** Use the saved camera pose already present in each JSON. Verify TG's rotation order, handedness, matrix composition, camera-coordinate convention, and any fixed projection/FOV through implementation/reference comparison. Those interpretation rules are not serialized; the camera angles themselves are supplied. Numerical parity requires evaluator/sample evidence; screenshots establish visual parity. This is an implementation check, with a targeted source request only if needed. [H2; J; U1]
- **R15:** Namespace reused IDs. Preserve Sun's two branches; preserve Planet's two core branches. Planet P1 uses 3k/2 while its Contra uses √3k/2. Do not make the branches artificially symmetric or assume they are antipodal. [H2]
- **R16:** P Core and PA Ring are sibling frames attached to the same planet placement. Ring 2 is a child of Ring 1; Ring 3 is a child of Ring 2. These are cumulative translations, not independent world rings. Retain mathematical parents even when they are not drawn. [H2]
- **R17:** Assigned ring paths remain visible even if they also parent another assigned ring. A maximum of three nested ring levels exists; current routing uses at most two. Parent-only/unassigned paths need not render. [H2, H4]
- **R18:** k controls shape, R1 controls base size, and w controls expansion. U3 uses w for live 2–3.5 carrier sizing, with Sun fixed at 3.5 and planetary size determined by distance from the locus. k progresses continuously without forced reset or editor-slider clamp. Use stable long-running accumulation; do not infer a common planetary k period. [S5; H4]
- **R19:** Express audio as signed displacement on authored carriers in a suitable rotating local basis. Do not accelerate geometry t to manufacture audio frequency or insert an extra independent helix. Preserve branch/sample identity and authored local frames. [S5; H3]
- **R20:** Local coordinate frames and unmodulated baselines are not drawn. Suppress the averaged carrier-center stroke in unresolved waveform rendering and remove unmodulated glow-highlight segments. Only valid audio-bound waveforms receive thick strokes, with rings thickest. Suppress unavailable/silent waveform histories rather than displaying a carrier in their place. Authored UI glyph/progress art remains separate. [U2 supersedes prior localized-frame illumination]
- **R21:** Propagate each assigned signed waveform along its local carrier through continuous audio-history reads with frame-relative sampling offsets. Initial full-path traversal times are Sun **12 s**, planetary core **8 s**, planetary ring **6 s**, and collective tonal carrier **16 s**; these are internal provisional tuning constants. Retain independent per-layer state/anchors and sequential processing of state updates, while keeping rendering continuous. Relative audio phase **may** produce bounded timing variation but must not reset the geometry or interrupt movement. Use fractional interpolation, appropriate visual anti-aliasing, and smooth closed-path seams; propagation operates in both modes and pauses with playback. The fixed-duration baseline is sufficient; P2 does not require an additional timing hierarchy or define a mandatory phase modifier. [S5; H3 as clarified/superseded by P2]

The handoff's example displacement formula can now use P2's history-offset contract. This is implementation sampling math, not a change to the authored Fibronic expressions:

`Q_i(T) = P_i(t_i,k) + gain × W_band(T − τ_i(T)) × D_i`

The direction D_i can rotate in a local displacement basis without changing waveform values/order. For the initial baseline, use τ_i = D_type × u_i, where u_i is the stable normalized position along that authored path's sample order and D_type is its traversal time. This moves waveform history independently of k, orbit, and glow; do not drive the local displacement twist from glow phase. Basis construction and seam treatment require validation. A closed geometric curve does not make arbitrary audio periodic: P2 permits smooth visual seam handling, which must remain explicitly documented and separate from raw signal data. Keep ring anchoring based on unmodulated parent transforms; per-type traversal times are not automatically added along the mathematical parent tree.

### 2.4 Scene, routing, and focus

- **R22:** Fixed-perspective genuinely 3D scene: a centered Sun independent of Oline, planets sharing one fixed asymmetric carrier, their nested rings, and the supplied background. No global scene rotation. [S1, S3]
- **R23:** OviswithPersp is canonical. Its R1 is 60; parent angles are `(t/2,t/2,t/2)` and child position is `(2R1 cos(2t)/√3, −3R1 sin(2t)/√3, −2R1 cos(2t)/√3)`. It has no k, shed, or glow behavior. [S3; H2]
- **R24:** Preserve the 12π export as reference but use the 4π positional period for orbit placement/production traversal, after evaluator parity checks. Avoid three coincident copies. This special rollover does not apply automatically to the other assets or to k. [S3; H2]
- **R25:** Match the existing saved camera/reference: yaw −9.463999999999922; pitch 0.5199999999999989; distance 306.6577403981423; target `(−10.759064146746232, −10.545453027185413, −20.744494567122366)`; `ortho=false` (perspective). These values are confirmed present in `OviswithPersp.json`. Projection interpretation remains an implementation parity check, not a missing camera-angle request. [S3; J; U1]
- **R26:** Space planet anchors at equal cumulative arc-length intervals on the **undisplaced** carrier, not equal t increments or the audio-displaced path. Use a monotone arc-length lookup and common offset. [S3]
- **R27:** The exact focus locus is **t = 21.987**, not the exported neighboring sample 21.9911485751286. Its equivalent 4π-wrapped value is approximately 9.42062938564. Preserve the exact source value before converting to distance. [S3; H2]
- **R28:** Right-click focus smoothly shifts every planet together until the chosen planet reaches the locus, preserving spacing/order and camera. Suspend automatic orbit during focus; right-click the focused planet to release. Resume very slow automatic orbit smoothly in Vis. Analysis has no automatic orbit. [S3, S8]
- **R29:** Select 2–5 planets, excluding the fixed Sun; default 3. Reserve F1 for Sun, seed Mid/F2 and Presence/F3, then promote extra cores in ascending family/subweight order. Allocate remaining channels to same-family rings. No cross-family routing and no second independent band on a planet core. [S4; U1]
- **R30:** Only the Sun has two independent core bands: Sub-bass on B1 and Bass on Contra. Each planet core has one assigned band. Preserve both authored planet trajectories and use that same band for both; branch geometry is distinct from independent channel count. Remove the generic dual-channel planetary allocation/size path from v1. Two tones per planet cover its core and rings; export debug colors are not final palettes. [S3–4 as amended by U1]

The following is the source documents' **proposed exact routing interpretation**, pending review, rather than a newly inferred alternative:

| Planets | Independent non-Sun cores | Additional ring assignments |
|---:|---|---|
| 2 | Mid, Presence | Mid: Low-mid then Upper-mid; Presence: Brilliance |
| 3, default | Mid, Presence, Low-mid | Mid: Upper-mid; Presence: Brilliance; Low-mid ringless |
| 4 | Mid, Presence, Low-mid, Upper-mid | Presence: Brilliance |
| 5 | Mid, Presence, Low-mid, Upper-mid, Brilliance | None |

All seven bands remain represented. Each planet drives both authored branches from one band and remains a one-channel body. U1 confirms no independent channel double-ups on planets; the unused generic dual-channel planet path and 1.4× size variant are removed. This does not delete P1 or Contra from the supplied mathematics.

### 2.5 Glow, shedding, and shape events

- **R31:** In Vis, amplitude maps **directly to geometry-relative glow position**. Rising amplitude advances and falling amplitude reverses the point. Preserve the intended rhythmic reversals; do not integrate amplitude into velocity. Glow is geometry-bound, not attached to literal waveform peaks. [S5; H4]
- **R32:** Sun and planet cores have two branch glow points; each assigned ring has one faster-traversing point. Use the actual branches, not an assumed π-offset. Sun has persistent solar glow in Vis; planets have localized glowing regions rather than globally emissive lines. Detached objects never glow. [S3, S5, S7; H4]
- **R33:** A planet core sheds at an eligible upward crossing of **87.5%** of its assigned channel's peak reference. Wait for amplitude to reach/fall below **67%**, then begin a **one-second** lockout. [S5]
- **R34:** Sun's trigger is **67%**, with a **one-second** cooldown measured from the shed. No extra solar 50% rearm threshold is mandated. Sub-bass must participate; whether bass also drives the event remains open. [S5; H4]
- **R35:** Snapshot a departing core's currently expressed geometry, k, and waveform. Freeze subsequent audio modulation; expand locally and fade. The live core continues. Rings never trigger sheds; tonal carrier/background never trigger sheds. Core-only shed snapshots are the current proposed interpretation of an older “top layer” phrase. [S5]
- **R36:** Each accepted core shed advances **other active bodies' k targets by +0.25**. Rings follow their parent's k. Define event ordering and preserve interpolation continuity; do not double-count an event. [S5]

The edge semantics proposed in S/H require a fresh upward crossing after cooldown, preventing repeated sheds from a sustained high note. A planet need not stay below 67% throughout its one-second lockout. Peak-threshold shedding is not guaranteed beat detection.

Exact glow phase interval, branch-specific versus combined amplitude, faster ring traversal, solar event aggregation, live-triggering-core behavior, and simultaneous-event ordering need a documented rule. Some have straightforward proposed defaults in section 5; they do not require inventing new geometry.

### 2.6 Modes

| Behavior | Vis | Analysis |
|---|---|---|
| Signed waveforms, routing, propagation, tonal path | Active | Active |
| Continuous automatic orbit | Very slow, unless focused | Off |
| Explicit focus selection | Active | Retained; repositioning is proposed interpretation |
| Glow, including solar glow | Active | Off |
| Shed effects | Active | Off; clear existing sheds proposed |
| Background hue motion | Collective amplitude | Off; static neutral tint |
| Core k progression | +0.25 to other bodies per accepted shed | Planets +0.15 every 1 s; Sun +0.25 every 2 s |
| Ring k | Inherits parent | Inherits parent |
| Independent shape-progression pause | Not specified as a Vis feature | Required; separate from playback/waveform motion |

**R37:** Mode switching must not reload audio, stop playback, or rebuild unrelated state. Analysis keeps a common visual gain by default to preserve amplitude relationships; it is an exploratory display, not a calibrated measurement instrument. Labels/fixed references are proposals. The earlier optional per-channel gain control conflicts with the later explicit exclusion of advanced user-facing gain tuning; omit it from v1's UI. [S6, S8; Final commitments]

### 2.7 Rendering and background

- **R38:** Hardware-accelerated line rendering, compact batched buffers, stable sample/branch IDs, and independent geometry/displacement stages. Preserve exact base geometry while optimizing storage/evaluation. Source sample counts are references, not a guarantee of sufficient audio-display resolution. [S7; H5]
- **R39:** Avoid visual aliasing through an explicitly defined display bandwidth/resolution policy. Keep actual audio/analysis data separate; do not present a reduced display as complete audio-resolution data. [H5]
- **R40:** Reuse frozen shed geometry through bounded pools, local expansion, and fade. Avoid per-vertex object allocation, unnecessary parent-frame recomputation, and excessive transparent overdraw. Localized shader emission is preferred to full-scene bloom. [S7; H5]
- **R41:** Keep the supplied background dark and retain its luminance/depth. Tint the green wisps via a mask/equivalent shader. Collective amplitude drives violet → indigo → blue → green → yellow → orange → red in Vis. Keep faint waveform lines legible. [S7]
- **R42:** The provided green-chroma background fully replaces the former RGB ring. Hue-shift its masked wisps; do not add a separate fixed or focus-centered RGB ring. “Neon” in the asset filename is generative labeling and does not require extra emission or bloom. This clarification is closed. [U1 supersedes S7]

### 2.8 Interface and withdrawal

- **R43:** Scene-first interface. Conventional menu/playback controls appear on first launch, automatically hide, and can be disabled by preference; contextual controls remain available. Include short first-run guidance and keyboard navigation. [S8]
- **R44:** Stable hover/hit regions: Composition and Files/View/Settings in the left fading sidebar; progress vertically and transport below within that sidebar. Center the scene in the remaining area to its right. This U3 placement supersedes the earlier split solar lens and lower lens playback proposal. Use opacity transitions. Open menus stay until dismissed; empty-space left-click dismisses. Left-click operates controls; right-click selects planets even when controls overlap. Provide alternate focus selection and an indicator when controls are shown. [S8]
- **R45:** Files accepts a supported individual file or a directory with supported files. Ignore unsupported entries; report empty/unreadable directories. Implement a supported-track queue. Track ordering and extra queue conveniences are implementation proposals. [S8; acceptance additions]
- **R46:** Provide play/pause, seek, elapsed/duration, volume, track name, and loading/error feedback. Provide fullscreen/windowed and controls visibility. Settings stay operational: menu preference, auto-withdraw, Analysis shape pause, and ordinary playback/window preferences. [S8]
- **R47:** Keyboard shortcuts operate only in the active application context; do not register global playback hotkeys, and ignore playback keys while typing. Preserve standard OS recovery/close access. Exact key assignments are proposed. [S8]
- **R48:** After the cursor leaves the application, start exactly **17 seconds**; returning before expiry cancels withdrawal. Fade outer chrome, peripheral background, and outer controls; relinquish input there while retaining the stable orbital interior, including empty space without lines. Only a selected focus requires extra stable clearance; other planets may be clipped while withdrawn. Do not enlarge the region to keep every planet on screen. [S8; U2]
- **R49:** Hovering the former outer rectangle must not wake the withdrawn app. Entering its stable orbital interior restores it smoothly. Do not use moving waveform pixels as the input mask or make the whole app click-through. Preserve audio/scene state; verify underlying applications receive clicks/focus without accidental activation. [S8]
- **R50:** Use cached/projected Fibronvis geometry for thematic buttons, preserving silhouette/asymmetry and its authored domain. Remove scope axes, labels, and anchors. Use generous stable hitboxes, accessible names, and labels/state distinctions where the same glyph is reused. [S8; H7]
- **R51:** Use all five expressed Lprog threads/hierarchy for the playback progress art. Rotate/fit at the presentation root to make longitudinal Z vertical, with bottom-up progress [U3]; do not change child expressions. Cache the braid, show elapsed/remaining progress, and seek through a stable rectangular monotone time mapping rather than thread crossings. Keep time/duration accessible. [S8; H7]

## 3. Explicitly excluded or superseded ideas

| Status | Old idea | Current treatment |
|---|---|---|
| EXCLUDED | Two layers per minute / duration-derived layer count | Seven fixed bands; user chooses 2–5 planets |
| EXCLUDED | Master/contra/C-R books, reverse dependencies, book-driven C/R progression | Do not restore this architecture; P2 implements timing through audio-history offsets |
| EXCLUDED | General hierarchical encoding, Neural Bloom organs/nexus/integration | Remain outside X-1; P2 needs no extra hierarchy beyond retained local frames/per-layer state |
| SUPERSEDED | `Orbit Vis(1).json` and older frontal presentation | `OviswithPersp.json` plus current 110641 screenshot |
| SUPERSEDED | Exported t=21.9911485751286 as focus locus | Exact locus t=21.987 |
| EXCLUDED | Fourth planetary ring | Maximum three nested levels |
| EXCLUDED | Comets, including the temporarily reopened Lprog-to-Sun version | Removed on creator live review U2; shed shatter/shimmer remain allowed |
| SUPERSEDED | Separate fixed/focus-centered RGB background ring | Supplied green-chroma background and its amplitude-driven hue shift |
| EXCLUDED | Independent dual-channel planet cores and 1.4× dual-core size variant | Sun alone has two independent core bands; planets retain both authored branches with one band |
| SUPERSEDED | Independent glow timers or amplitude integrated as glow velocity | Direct amplitude-to-phase position with intended reversal |
| EXCLUDED | Generic coils/circles/Lissajous substitutions or added helix geometry | Evaluate supplied expressions and displace their carriers |
| EXCLUDED | Speeding up geometry t to encode audio windings | Separate audio sample time and curve parameter |
| EXCLUDED | Rotating the whole scene or separate planetary orbit rigs | Fixed camera/carrier and common arc-length offset |
| EXCLUDED | Coordinate-frame paths, averaged carrier outlines, duplicate tonal baseline | Audio-expressed waveforms and glow points only; no unmodulated highlight segments |
| EXCLUDED | Fixed shape rollover/clamp at slider limit; required 27-hour failure | Continuous k; no required timeout |
| EXCLUDED | Ring sheds or glowing detached Sun/core | Rings remain live; detached core is frozen and non-glowing |
| EXCLUDED | An invented extra solar 50% rearm threshold | 67% solar trigger and one-second cooldown |
| EXCLUDED | Advanced gain/delay/sensitivity/shader/rate controls; hard presets | Operational settings and planet-count selector |
| EXCLUDED | Required OGG/M4A/AAC, cross-platform build, installer, cloud/account dependency | Windows portable MP3/WAV/FLAC baseline |
| EXCLUDED | Proprietary creator-work restriction or an unsolicited separate MIT license for it | Creator's CC intent; third-party licenses remain separate |

Not everything incomplete is an excluded idea. Filters, envelopes, projection parity, and stereo mapping are engineering checks. Propagation timing is now specified by P2; phase-based variation is an optional refinement. Likewise, the source Planet preview w=2 and editor slider ranges are not mandated production defaults. The narrowly specified new optional effects do not revive older discarded effects or alter the supplied base mathematics.

## 4. Proposed architecture and implementation plan

### Native architecture

**Selected implementation baseline under the creator's graphics delegation:** C++20 and CMake, a Win32 shell, Direct3D 11 for scene rendering, DirectComposition for desktop composition, and DirectWrite/Direct2D or equivalent native drawing for text and cached UI art. Use the already approved Miniaudio and KissFFT. Choose/pin the small JSON/expression/image-loading dependencies during implementation; include their notices. The background may be losslessly converted to a bundled GPU-friendly texture at build time if needed, preserving the supplied image rather than altering its art.

This is an engineering recommendation based on the Windows-only target and required shaped-window behavior, not a requirement to use a particular renderer. Prove compositing and input behavior early before committing to the window integration. Do not assume a browser wrapper or a transparent framebuffer automatically implements desktop click-through correctly.

| Component | Responsibility |
|---|---|
| Geometry evaluator | Parse the required expression dialect; validate frames; evaluate exact local/world transforms in double precision; retain source/sample identity; generate CPU reference coordinates |
| Audio transport | Decode, queue, play, pause, seek; retain stereo playback; expose sample-position timebase and account for device buffering |
| Analysis worker | Produce signed bands, envelopes, peaks, phase features, and valid time-indexed history; retain raw features separately from visual smoothing |
| Allocation registry | Map fixed bands to Sun/core/ring slots; change layout without restarting audio |
| Propagation scheduler | Implement P2's 12/8/6/16-second history offsets, playback-clock pause behavior, valid fractional reads, and independent layer state; keep any optional phase modifier bounded and isolated |
| Scene state | Core k targets, event/rearm state, focus/common orbit offset, mode, and shed pool |
| Renderer | Hidden mathematical carriers; waveform strokes with rings thickest, heavy displacement radius, local glow points, frozen shatter/shimmer sheds, masked background tint, camera/depth, DPI/resize; no comets |
| Native UI/window | Context menus, keyboard/accessibility, dialogs, playback art, preferences, 17-second withdrawal and recovery |
| Packaging | Reproducible release build, pinned dependencies, notices, credits, source/build documentation, portable ZIP |

The audio callback should avoid file access, FFT work, allocation, or waiting for graphics. Worker processing can run ahead while the renderer reads timestamped snapshots against the playback clock. Use bounded history and feature caches rather than retaining seven full-length PCM copies for every track. A peak scan may stream through the complete file, discard most samples, then playback uses bounded read-ahead. Measure startup time and memory before fixing the cache design.

### Staged execution after this review

| Stage | Work | Evidence required before moving on |
|---|---|---|
| 0. Finish planning review | U1, P2, build authorization, and U2 are integrated. Retain the original source contract and documented implementation defaults. | Native preview implemented; actual test results and remaining qualification limits recorded in docs/VALIDATION.md |
| 1. Establish mathematical fidelity | Implement the minimal evaluator and inspect Sun, Planet/rings, orbit, button, braid with modulation off using saved camera states. Verify nesting, locus, and 4π orbit parity; investigate conventions against references. | Reference-image parity; numerical parity where TG evidence is available; request targeted evaluator/projection evidence only for an unresolved discrepancy |
| 2. Prove native-window behavior | In parallel with the isolated geometry/audio work, prototype the chosen GPU composition/window-region route, stable interior mask, 17-second transition, return behavior, DPI, and fullscreen. | A separate underlying application receives outer-region input; blank interior stays interactive; recovery works |
| 3. Build audio transport/analysis | Add file/directory queue, baseline formats, playback clock, signed-band extraction, envelopes/peaks, phase features, seek/reset, and bounded history. | Synthetic tones, sweeps, impulses, silence, boundary bands, stereo/antiphase, and seek tests; playback remains clean |
| 4. Assemble orbital composition | Add fixed Sun, exact common carrier, arc-length lookup/spacing, count routing, shared focus and slow Vis orbit. | Every band accounted for at all four counts; no anchor motion from waveform displacement; exact locus reached |
| 5. Couple audio to carriers | Add local signed displacement, stable basis, P2's 12/8/6/16-second frame-relative history offsets, playback pause, valid history reads, anti-aliasing, and explicit smooth seam treatment. Leave optional phase variation off initially. | Measured traversal-time, pause/resume, polarity/travel, seam and seek fixtures; timing independent of FPS; no NaNs, unstable twists, or accidental waveform replacement |
| 6. Implement behaviors and modes | Add direct-amplitude glow, event thresholds/rearm, frozen core sheds, deterministic k targets, and Analysis clocks/pause. | Sustained notes do not retrigger; low-crossing rearm works; falling amplitude reverses glow; Analysis removes spectacle while waveforms continue |
| 6a. Optional presentation | Thick waveform strokes, shatter, and shimmer are implemented. Comets were evaluated and removed following U2. | Waveforms only; heavy radius increase; captured samples and bounded effect lifetime; no unmodulated frame strokes or comet runtime |
| 7. Complete scene controls | Add lens-hover menus, thematic buttons, braid progress/seek, loading/errors, first-run guidance, local shortcuts, settings, About, and focus alternatives. | Keyboard and mouse operation, overlapping controls, open-menu persistence, queue behavior, DPI and resize verified |
| 8. Measure and package | Profile target hardware; set internal quality limits; test long playback, rapid seeks/count/mode changes, device loss, and the portable build on a clean Windows account. | Recorded performance/memory/underruns; offline unprivileged ZIP launch; complete source/build/credits/notices |

The creator granted explicit build authorization after this planning review. Geometry, native-window, audio, propagation, interaction, and optional shed effects are implemented. The staged table remains a traceability checklist; actual validation and remaining qualification limits are in the build's docs/VALIDATION.md and JSON reports.

The proposed performance target remains approximately 60 FPS at 1080p and song-analysis readiness within a few seconds after decoding on the measured target machine. Neither is a demonstrated guarantee. Profile geometry evaluation, draw/overdraw cost, peak scanning, memory, and audio underruns before setting release claims.

## 5. Defaults to review without expanding scope

These proposals make the plan concrete. They are not questions requiring the creator to choose every engineering constant.

| Subject | Proposed treatment | Qualification |
|---|---|---|
| Routing | Use the four-count table in section 2.4. One channel drives both planetary branches; assigned parent rings remain visible. Sun alone has two independent core bands. | U1 confirms avoiding independent planetary double-ups; exact ring-parent table remains the documented interpretation |
| Event reference | Complete-track per-band peak reference, separate from 1.075 global visual headroom; use one consistent envelope definition and silence floor. | Measure load cost and envelope response first |
| Trigger driver | Initially sub-bass alone triggers solar sheds, while bass remains visibly assigned to Contra. | Minimal documented solar driver; expanding aggregation requires an explicit recorded choice |
| Event edges | Fresh upward crossings; planet low crossing starts lockout, Sun cooldown starts at shed. | Source proposal prevents sustained-note retriggers |
| Shed contents | Capture only both live core branches, no rings or glow; freeze waveform/shape and expand from captured placement. | Resolves current “core-only” interpretation; older “top layer” wording remains noted |
| k event ordering | Evaluate accepted events from one analysis timestamp, snapshot departures, then apply +0.25 per event to each other live core. A core does not receive its own increment; rings inherit. Sum simultaneous contributions deterministically. | Literal implementation of “other bodies”; no assumed reset of the emitter |
| Transitions | Begin with 180 ms smoothstep k changes, maintaining continuity if another target arrives. | H/S tuning proposal |
| Shed lifetimes | Begin with 450 ms planet and 750 ms Sun; cap/pool effects and give Sun a larger expansion. | H/S tuning proposal |
| Glow | Use the amplitude of the band assigned to each branch; one-channel planets share that input across branches. Start with 8 ms attack / 25 ms release, then validate visible reversals. Tune phase span/ring speed internally. | No claim that a full geometric wrap has distinct min/max positions |
| Propagation | Use P2's Sun 12 s / core 8 s / ring 6 s / tonal carrier 16 s as full-path history spans, with a single playback sample clock and stable frame-relative offsets. | Provisional internal constants; independent of shape, orbit, glow, and display FPS |
| Phase timing variation | Start at zero variation; retain phase features and an isolated bounded-modifier interface. | P2 says “may,” so its exact mapping is optional tuning, not a missing mandatory rule |
| Waveform seam | Start with a short smooth display-only attenuation at the fixed seam, so endpoint displacement joins continuously; tune against references. | P2 explicitly requires smooth seam handling. Document this visual window; retain unmodified signed audio/features and do not claim every seam sample is displayed unchanged |
| Focus/mode | Shortest wrapped common-offset focus transition; explicit focus may reposition in Analysis; clear decorative sheds on entry to Analysis. | These are existing proposals, not new features |
| Sizes/orbit speed/colors | Calibrate internally from references; start live w=1 with R1 sizing; very slow orbit. Rings receive the thickest scene stroke, without full-line bloom. | Preview w=2 is not a live default; the unused 1.4× dual-channel planetary variant is removed |
| Stereo/filter/envelope | Preserve stereo playback and retain stereo analysis data until a documented visual reduction is validated. Compare filters and envelope windows with fixtures; compensate known analysis offsets. | Do not silently cancel antiphase content or describe a mono projection as the whole stereo signal |
| Queue/UI conveniences | Implement the required queue first. Previous/next is useful; drag/drop, shuffle/repeat, remembered directory, always-on-top, and optional analytical labels remain optional. | Do not let conveniences delay the specified release |
| Keyboard | Start with Space, Ctrl+O, F11, Tab, Esc, arrows, A as suggested in S. | Window-local; respect typing and standard OS behavior |
| License | CC BY 4.0 is the existing proposed creator-work variant. | Exact variant must be selected before publication, not before geometry/audio development |

### 5.1 Requested optional effects: scope and feasibility

The creator's optional request has been fulfilled with waveform stroke thickness, shatter, and shimmer. Comets were implemented for review and then explicitly removed under U2. Mathematical fidelity, timing, audio quality, and native interaction take priority. No advanced tuning panels are added. Graphics design and numerical tuning are delegated.

| ID | Effect | Priority / estimated relative cost | Proposed scope |
|---|---|---|---|
| O01 | Thicker saturated lines without full-line glow | Planned first; low relative cost | Use crisp antialiased strokes, with rings modestly thicker than all other scene paths. Keep source centerlines exact. |
| O02 | Shed shatter | First additional effect to attempt; moderate | Partition captured waveform/frame sample positions into alternating groups of 2 and 3; give each fragment a stable random drift/rotation alongside expansion. |
| O03 | Shed shimmer | Follow shatter if budget permits; low-to-moderate incremental cost | At the 15% visibility edge, disconnect the dying shed's samples into drifting points; works independently of shatter. |
| O04 | Comet | EXCLUDED by U2 after live review | No comet generation/rendering/runtime toggle. Lprog is retained for playback progress only. |

These are feasibility estimates from the data/rendering design, not measured benchmarks or implementation results.

**O01: strokes.** Apply antialiased screen-space width to the audio-bound waveform display, not to the hidden mathematical carrier. Initial widths are approximately 1.4 pixels for ordinary waveform paths and 1.9 for rings. Rings remain thickest. U2 removes the averaged center stroke and unmodulated highlight segments and increases displacement radius eightfold. Signal-dependent visibility suppresses near-silent frame-looking outlines. “Neon without glow” means saturated clean strokes without line-wide bloom; the distinct Vis-only glow points/solar effect remain.

**O02: shatter.** At the accepted shed event, capture the same currently expressed waveform positions and local sample-frame identities used for the frozen shed. Treat each branch separately; partition consecutive frame/sample positions as 2,3,2,3,…, retaining any final partial group without inventing connections across branches or the seam. Do not regroup them by world distance or regenerate audio after capture. Each fragment gets its own captured pivot and one random translational/angular velocity generated once at launch, including drift with or against radial expansion. Keep source positions fixed inside each moving fragment.

One possible presentation transform, explicitly engineering math rather than Fibronic geometry, is:

`x_j(u) = o + E(u)(c_j − o) + u v_j + R_j(u)[E(u)(q − c_j)]`

Here q is a captured sample, o the captured shed origin, c_j its fragment pivot, E the normal shed-expansion scale, v_j a stable random drift, and R_j a stable time-driven fragment rotation. At launch E=1 and R is identity, so every sample starts exactly at its captured waveform position. Randomness is seeded per shed for repeatable checks, not regenerated every frame. Use bounded GPU/batched fragment state and pooled lifetime management; do not allocate one CPU object per sample every frame. The live core and its rings are unaffected. A fragmented frozen shed remains non-glowing; only its post-capture placement changes.

**O03: shimmer.** Interpret the stated 15% visibility edge as normalized shed opacity reaching 0.15, pending contrary creator steering. Trigger once per shed, disconnect its line segments, and display the captured/transformed samples as individual points with bounded drift until cleanup. If shatter is active, points inherit the fragments' current positions/motion so conversion is continuous. If shatter is absent, start from the ordinary expanding shed snapshot. Do not apply this to live waveforms or turn it into a persistent particle system. Tune point lifetime/size internally so the effect is visible without leaving a long tail or excessive overdraw.

**O04: comet — retired.** The creator rejected the visible result during live review. Its generation, rendering, toggle, and unused trajectory helper/test are removed. Do not revive this idea from older messages or handoff language.

All remaining optional motion is Vis-only. Entering Analysis clears fragments/points along with sheds. Frame/sample histories, band routing, event thresholds, and phase features are unaffected. Shatter/shimmer operate on displayed waveform bounds, not on unmodulated carrier-center samples. Optional overhead must fit the measured budget.

## 6. Accepted propagation contract and implementation checks

### Camera clarification closed; evaluator interpretation remains an implementation check

The saved camera state is present in all five JSONs, including OviswithPersp's exact pose. The earlier broad wording about missing camera information was misleading: no recapture is needed. What may need investigation is how the custom scope turns yaw/pitch/distance/target into a camera, what FOV it uses, and how it composes local rotations/parent frames. Different implementations can interpret the same numbers differently.

The creator delegates graphical implementation. Use the serialized states and authentic screenshots first, document the conventions and verified extent, and request only the specific evaluator/projection code or sample coordinates if an unresolved discrepancy actually appears. Numerical source parity cannot be claimed from screenshots alone. This does not ask the creator to design GPU code or re-explain the mathematics.

### Propagation: sufficient baseline received

P2 resolves the former implementation gap. It specifies continuous audio-history sampling, independence from geometry/shape/orbit/glow, four target traversal durations, fractional interpolation/anti-aliasing/seam handling, both-mode operation, and playback-clock pause behavior. No additional creator mathematics is needed to implement this baseline. Relative phase variation is explicitly permitted rather than required; its exact mapping remains unspecified, so begin with zero variation and treat any later bounded modifier as delegated engineering tuning.

| Associated path | Initial full-path traversal time |
|---|---:|
| Each Sun branch | 12 seconds |
| Each planetary core branch | 8 seconds |
| Each assigned planetary ring | 6 seconds |
| Collective tonal carrier | 16 seconds |

**Concrete baseline sampling:** Let T be current playback time, F_s the analysis/history sample rate, and u_i a stable normalized authored sample coordinate from 0 to 1. With D chosen from the table, read the band's signed history at `F_s × (T − D × u_i)`, using a bounded circular buffer and fractional interpolation. At a fixed audio-history time T_0, that feature moves according to `u = (T − T_0)/D`; thus its baseline end-to-end traversal takes D seconds. Per-layer update processing remains deterministic; it does not replace the sample clock or synchronously reset every layer. Per-type times describe each associated full path, not extra cumulative delays attached to every parent level. Preserve Sun/Planet authored domains and the verified one-period 4π production Oline traversal.

**Pause/resume:** When T is stationary, history-read positions and propagation-only modifier/interpolation clocks are stationary. Resume from the same sample relationship without a wall-clock catch-up jump. This pause rule concerns propagation; it does not silently rewrite the separately specified Analysis shape-progression controls.

**History validity:** Allocate for the longest configured traversal plus any allowed phase-modifier margin, filter/history requirements, and interpolation support. At startup, unavailable pre-track history is zero. On a seek/track change, invalidate unrelated samples and phase-estimator state; rebuild correct pre-roll from the current track where practical, otherwise use explicit zero/validity gating until history is available. Do not reset k or the carrier geometry merely to refill waveform history.

**Optional phase modifier:** If later enabled, document its phase reference and maximum effect; keep reads causal, in retained history, and continuously varying. Limit delay-change rate so the read head does not jump or reverse unintentionally, and preserve monotone progression along the sample order. Low-energy/incoherent estimates return smoothly to the baseline rather than resetting movement. Keep raw phase features separate from these display adjustments. P2 does not authorize interpreting residual spectral phase as measured inter-band/group delay or rebuilding the retired three-book architecture.

**Sampling density and anti-aliasing:** A seconds-long history can contain more oscillations than the source's 720/1440 vertices or the screen can resolve. Fractional interpolation alone does not solve that. Select display sample density and a multiresolution/anti-aliasing policy from projected resolution, preserving signed PCM and features separately. Do not naively sample a high band at a sparse vertex rate and present the resulting false low-frequency pattern as real. Where individual cycles cannot be resolved, represent waveform coverage/extrema with a documented display policy; do not replace all propagation with an FFT magnitude or falsely claim full sample resolution. This is implementation validation, not another creator-side mathematical specification.

**Smooth seams:** Arbitrary audio from opposite ends of a history window need not agree. The initial implementation proposal is a narrow smooth display attenuation at a fixed seam, preserving the raw signed history and making the rendered displacement continuous at closure. Record/tune its width; make no hidden claim that this window leaves the displayed waveform unchanged at the seam. P2 delegates smooth seam handling, so the former open-seam proposal is superseded. The seam treatment never moves planet anchors or changes the base geometry/glow clock.

### Background clarification closed

The supplied green-chroma image replaced the RGB ring. Apply the established amplitude-driven hue shift to the masked artwork only. The filename's “Neon” label is incidental. No separate ring layer, extra background bloom, or clarification is needed.

### Interpretations already made concrete for review

Sun-only independent dual-band cores are confirmed. The four-count ring-parent table, sub-bass-only initial solar trigger, core-only shed snapshots, and deterministic “other bodies” increments remain the concrete interpretations recorded above. The optional effects have explicit scope, priorities, and proposed implementation details. There is no need to ask the creator to select every graphics constant.

Stereo/filter details, envelope windows, glow span/speed, exact orbit speed, fade duration, stroke widths, optional-effect tuning, numerical quality, Windows masking technique, and benchmark hardware are implementation work. They need measured validation and recorded defaults, not a new feature-design questionnaire. Exact CC variant is a publication decision and can wait until packaging. No further design answer is required to begin the build once the creator authorizes it.

## 7. Acceptance evidence to retain

1. **Math:** Use existing camera states; verify nesting/branch identity, exact locus, orbital period/seam, and cached UI-art parity. Match modulation-off references without axes; retain numerical TG checks where source evidence is available and identify the verified extent precisely.
2. **Audio:** Isolated tones route to correct bands; signed polarity survives; filter transitions and latency are measured; silence/near-silence is stable; Nyquist limits and stereo/antiphase fixtures are explicit; no stale seek history.
3. **Layout:** All four planet counts retain seven bands and correct family routing; only the Sun has two independent core bands; default has exactly two ring-bearing planets and one ringless planet; focus shifts every anchor equally in arc length without scene rotation.
4. **Propagation/rendering:** Fixtures verify 12/8/6/16-second baseline traversal, unchanged timing under k/orbit/glow changes, fixed read positions while paused, continuous resume, safe startup/seek history, and smooth documented seams in both modes. Reads stay valid, timing survives render-rate variation, high-band display is not misleadingly aliased, and raw analysis is not overwritten by visual smoothing. If phase variation is enabled, verify bounds/continuity and reliability fallback independently. The background has no separate RGB ring.
5. **Lifecycle:** Sustained high notes produce one eligible shed; rearm/cooldown fixtures match each body's rule; rings never shed; detached snapshots cannot change with later audio; k accumulation and simultaneous events are deterministic.
6. **Modes:** Analysis disables all glow/sheds/hue/orbit but retains audio, signed waveform motion, routing, propagation, focus controls, and independently pausable k progression. Switching back preserves playback.
7. **Interaction:** File/directory queue, empty/unreadable/unsupported handling, controls overlap, menu dismissal, alternate focus, keyboard typing, braid seeking, resizing/DPI, fullscreen, and OS recovery work.
8. **Withdrawal:** Leave/return cancellation and exactly 17-second expiry; outer-region click-through tested against a separate application; interior empty space remains interactive; former outer rectangle cannot restore; entering interior can restore without audio interruption.
9. **Release:** Measured 1080p frame times, memory and audio-underrun results; bounded shed/vertex use; offline portable launch without administrator privileges; readable source/build instructions, credits, correct license selection, and pinned dependency notices.
10. **Optional effects:** Rings have the thickest crisp waveform strokes without full-line bloom. Shatter partitions consecutive captured waveform positions in alternating groups of 2/3, starts continuously from the snapshot, and has stable bounded motion. Shimmer converts once at 15% shed opacity without emitting unmodulated carrier centers. Comets are absent. Analysis clears optional motion; randomness is repeatable for checks and performance caps are measured. During withdrawal only a selected focus requires added stable clearance.

## 8. Primary engineering references checked

These references support feasibility checks and dependency handling; they do not supply Fibronic mathematics or establish that the proposed application has been implemented.

- [Microsoft: CreateSwapChainForComposition](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgifactory2-createswapchainforcomposition) describes Direct3D swap-chain integration with DirectComposition. This supports investigating the proposed native composition route.
- [Microsoft: SetWindowRgn](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowrgn) describes shaping the displayed window region. Its interaction with the chosen GPU window and the exact fade/input transition still needs a prototype.
- [Microsoft: WM_NCHITTEST](https://learn.microsoft.com/en-us/windows/win32/inputdev/wm-nchittest) limits HTTRANSPARENT forwarding to underlying windows in the same thread. Returning that value alone is not proof of click-through to an unrelated desktop application.
- [Microsoft: Window Features](https://learn.microsoft.com/en-us/windows/win32/winmsg/window-features) describes layered-window hit testing based on transparency and whole-window transparent styles. The chosen solution must preserve the filled interactive interior rather than use moving line alpha.
- [Miniaudio manual](https://miniaud.io/docs/manual/index.html) confirms built-in WAV/MP3/FLAC decoding; [its license](https://github.com/mackron/miniaudio/blob/master/LICENSE) offers the MIT No Attribution option selected by Rev D.
- [KissFFT BSD-3-Clause license](https://github.com/mborgerding/kissfft/blob/master/LICENSES/BSD-3-Clause) supports the handoff's dependency-license designation. Preserve actual pinned-source copyright and bundled-component notices rather than copying placeholder copyright fields from a generic license template.

The plan incorporates U1, P2, explicit build authorization, U2, and U3. A native Windows x64 preview and source package are produced from this baseline. Camera/evaluator numerical parity and broader hardware/device/DPI qualification remain documented limits rather than new creator-side design questions. Exact CC variant selection remains a public-publication step.
