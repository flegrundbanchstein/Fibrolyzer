# Fibrolyzer X-1 build validation

10 December 2026 · Windows x64 · 0.1.0 preview

## Automated checks

The Release build compiles using MSVC and the pinned vendored dependencies. The core contract executable passes **454 checks**, covering source asset parsing, authored branch differences, cumulative ring translations, all four routing layouts, exact locus/arc-length inversion, the orbital 4π position period, signed band filters, peak/rearm state machines, continuous k progression, traversal offsets, and the seam window. The obsolete comet endpoint check was removed with the effect. The added checks verify the 2.5-second quarter-step transition, queued transitions without restart, the 2-to-3.5 locus sizing law and seam, and authored w scaling of cores and cumulative rings.

The pause/traversal helper checks are supplemented by live engine tests. WAV, MP3, and FLAC each passed decoding, signed positive/negative values in all seven retained band histories, fixed cursor and history values during pause, advancing playback after resume, history validity after seeking, and finite complex phase/coherence features. Playback was muted during verification; this is not a subjective listening assessment. The WAV is a project-generated seven-band signal; the MP3 is an encoding of that same signal through Windows Media Foundation. The FLAC decoder fixture is from the official pinned Miniaudio source archive and is not included in the release.

See the three `audio_*.json` reports for observed durations, load times, peak references, and coherence values. The 36-second WAV/MP3 fixtures loaded and scanned in approximately 0.16–0.17 seconds in the initial measurements; the 35.24-second FLAC fixture took approximately 0.20 seconds. These are short local test files, not a performance guarantee for all tracks.

## Rendering and interaction

The current 30-second hardware-GPU run at 1920x1080 produced 1,753 frames: mean 17.124 ms/frame, 95th percentile 19.182 ms, maximum 38.580 ms, and 213.0 MiB working memory. Mean scene preparation was 5.932 ms. It exercised both modes and all four planet counts with the U4 size/color/spacing changes. Frame export was disabled. This is approximately 58.4 FPS on the supplied machine. The camera basis is cached without changing the projection convention; analytic perspective, clipping and orthographic checks were added. See release_benchmark.json. The separate mask diagnostic tests the two-planet layout, including its two-ring focus and enlarged Sun.

Observed desktop checks include actual application launch, signed-waveform rendering, pause/resume controls, Vis/Analysis switching, contextual composition menus, right-click focus selection, and both directions of fullscreen/windowed transition. Fullscreen testing found and corrected a missing WS_VISIBLE flag in the borderless transition. UI review also corrected labels drawing over menus, ring clearance, and nonuniform scaling of the authored glyph/progress art.

The saved orbital camera and X→Y→Z local rotation convention produce the expected frontal orbital silhouette when compared with the supplied authentic reference. The implementation preserves the supplied expressions, domains, parents, and asymmetries. No TG evaluator or golden world-coordinate table was provided, so exact numerical parity with TG is not independently certified. The code and README explicitly record this distinction.

## Withdrawal and input routing

The real cursor-leave event log records a leave at app time 63.9791 seconds and withdrawal start at 80.9904 seconds: **17.0113 seconds**, within one rendered frame of the specified 17-second timer. The outer fade then completed and the native window region was applied.

A separate test process was placed behind Fibrolyzer. Native region and hit-test assertions confirm that an outer point is excluded, blank orbital interior is included, the outer point resolves to a different underlying window, and the interior resolves to Fibrolyzer. An actual desktop capture showed the test application through the removed outer area. This validates native region-based routing rather than relying on HTTRANSPARENT. The separate-process physical click log was not used as a completed acceptance claim; native hit-test results are the retained evidence.

The creator subsequently clarified that other planets may be clipped during withdrawal; only a selected focus needs extra clearance. The stable region therefore follows the orbital interior plus a conservative focus-only allowance, without following individual moving waveform pixels. Production restoration is based on entering the visible orbital interior, not the previous rectangular bounds. Tab and F11 explicitly recover the interface. A developer-only mask diagnostic can hold the region for inspection; it is not the normal inactivity behavior and is not exposed as a product setting.

## Creator review corrections

U2 removed bare carrier/coordinate-frame strokes, suppressed unavailable/silent histories and unresolved mean strokes, retained thicker waveform strokes, enlarged displacement eightfold, and removed comets. Shatter/shimmer capture displayed extrema rather than mean carrier centers.

U3 clarified that the remaining size issue concerned the carriers themselves. Their authored w now ranges from 2 to 3.5 with orbital arc distance from the locus; the Sun remains at 3.5. The previous waveform offset remains independent and unchanged. Shape increments queue and take 2.5 seconds per quarter step. Larger sheds now last 3 to 3.6 seconds, with much slower seeded drift/rotation. Actual scene strokes, including orbit and shed fragments, sort by camera depth around the Sun. The tonal orbit shares the background hue. Glow amplitude mapping, response constants and sprite brightness/sizing are retained.

Observed desktop review confirmed the upper-left Files/View placement, vertical bottom-to-top seek direction (a higher click moved paused playback from 1:01 to 2:31), focus interaction, and the softened collapsed boundary. All five braid components receive the collective signed history on the same 16-second clock as the tonal orbit; frame coordinates remain fixed. The custom glyph buttons now obey chrome opacity. The selected focus is framed gently from its actual changing geometry rather than shrinking the whole scene to a theoretical bounding sphere. The stable native envelope does not follow waveform pixels. A cached four-pixel grid supplies the 14-pixel inner edge feather to scene vertices; the background uses a matching textured alpha band. Native assertions confirm retained selected-focus waveform samples and empty interior, with the outer test point excluded and resolving to another window.

The final layout follow-up moves Composition and transport into the same left sidebar as Files/View and progress. Scene projection centers the orbital envelope within the remaining area to its right, with a stable 216-pixel sidebar allowance. Focus framing and native bounds use this same content area. No central Composition button remains. Exact tuning values are recorded in REVIEW_CHANGES.md.

The orbital-size follow-up doubles the physical orbital path, displayed tonal carrier and planet anchors while retaining relative arc spacing, source locus parameter and period. Matching camera distance/target/lens scaling retains the authored view angles and local carrier sizing. Desktop checks confirmed the wider layout, two-planet composition, alternate-menu focus of its nested rings, and complete disappearance of upper-left Files/View with inactive chrome. The final core checks also verify doubled arc length, mapped locus and normalized parameter spacing. Original JSON bytes are unchanged.

## U4 tuning validation

Core checks now also cover every count-specific orbital slot, exact locus focus for each slot, the asymmetric three-planet pattern, paired color endpoints/loop/seam, bounded depth opacity, authored solar w linearity and cached projection geometry. Desktop inspection confirmed the lower orbital centering, separated default planets, moving paired colors, larger solar prominence and the largest ringed composition. Planet displacement is 25% smaller, while carrier w is 6% larger.

The fixed asymmetric three-planet offsets improve the nearest-pair median center separation from about 0.202 to 1.263 projected orbit RMS units across 2,048 shared phases. At a 0.30 RMS close-center threshold, equal thirds were close at about 81.5% of sampled phases and the selected slots at none. Other counts retained regular offsets where the search found no material improvement. These are center-distance measurements, not a promise that all rings, waves and sheds can never overlap. See spacing_analysis.json and TUNING_U4.md.

The ring-inclusive Sun size reference is an explicit implementation assumption; its projected radius smoothly targets a 15% lead with the previous minimum retained. Glow amplitude mapping, rise/release and sprite brightness/dimensions are unchanged. The native-region diagnostic now includes the maximum-displacement Sun and selected focus, not only the Sun-center input point.

## What remains limited

- Numerical TG evaluator parity is distinct from source-expression preservation and the observed reference match.
- Filter overlap/phase response, the one-dimensional stereo projection, and display waveform reduction are documented engineering choices. This is an exploratory visualizer, not calibrated instrumentation.
- Phase-dependent timing variation is allowed but disabled; the specified 12/8/6/16-second propagation baseline is implemented.
- Multi-monitor mixed-DPI migration, unusual audio-device loss/reconnection, and very long/large tracks have not been exhaustively qualified. Original stereo PCM is retained in memory; seven band histories are bounded.
- Frame and callback timing do not establish an exhaustive backend audio-underrun count. Muted live playback tests verify clock/history behavior rather than acoustic quality.
- Full public publication still needs the creator's exact Creative Commons variant selected. Third-party notices and source/build instructions are included now.

The portable package is an executable preview for creator review, with source and evidence included; no installer or online service is required.

## Portable package check

Both archives passed ZIP CRC checks. The extracted portable executable launched from its assets directory without an installer or additional runtime downloads. The extracted portable executable was checked with muted 1080p playback. The current build measurements and the separate packaged-launch report are retained in verification. The executable hash matches the project build, all five original JSON files match byte-for-byte, and the dependency audit lists installed Windows system DLLs. Package integrity results are included in verification/package_integrity.json.
