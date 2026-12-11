# Fibrolyzer X-1 — Complete

A portable Windows x64 music visualizer driven by Flegrund Banchstein's authored Fibronic geometry.

## Run

Extract the complete portable ZIP into a writable folder. Run **Fibrolyzer_X-1.exe** beside its `assets` directory. No installation, account, network connection, or administrator access is needed. A Direct3D 11 graphics device and an audio output are required. Windows 10/11 x64 is the intended platform; verification was performed on the supplied Windows machine.

Open an MP3, WAV, or FLAC, open a music folder, or drop one onto the window. Folder queues include supported files in subdirectories and are sorted by path. Files are decoded and scanned before playback so each band has a repeatable complete-track peak reference. Large tracks take more time and memory; original stereo PCM is cached, while the seven waveform histories are bounded.

Composition and Files/View share the upper-left sidebar. Its vertical Lprog is the progress/seek control: playback fills upward from the bottom. Each braid component carries the collective waveform in tandem with the tonal orbit; the braid frame stays fixed. Playback buttons and volume sit at the bottom of the same sidebar. The scene is centered in the area to its right; that placement stays stable as controls fade. Conventional menus are initially enabled and can be disabled under Settings. Tab reveals the controls.

| Action | Shortcut |
|---|---|
| Play/pause | Space |
| Open track | Ctrl+O |
| Seek 5 seconds | Left / Right |
| Switch Vis / Analysis | A |
| Keep/reveal controls; recover withdrawn interface | Tab |
| Fullscreen/windowed | F11 |
| Release focus | Esc |
| Close | Alt+F4 |

Right-click a planet's center to focus it; all planets shift together to the exact authored locus. Right-click the focused planet again to release. View → Focus planet is the alternative when projected objects overlap.

Vis has amplitude-positioned glow, peak-triggered frozen sheds, slow orbital movement, and background hue changes. Analysis retains audio and waveform travel while removing these decorative effects. Analysis shape progression has its own pause control.

Carrier sizing uses the authored `w` expansion variable. Planet carriers taper from 3.71 at the locus to 2.12 on the opposite orbital arc, a 6% increase over the previous preview. Planet and ring waveform displacement is independently reduced by 25%; Sun/tonal displacement and stroke widths are retained. The Sun smoothly targets a carrier radius 15% larger than the largest complete planet frame, including assigned rings, with its previous minimum size retained. This ring-inclusive comparison is an explicit implementation assumption for this review. Each 0.25 shape increment still takes 2.5 seconds. See `docs/TUNING_U4.md` for tuning and limits.

The creator's follow-up doubles the orbital carrier layout and its planet anchor path. Arc spacing, the exact source locus parameter and the orbital period are retained. Camera distance, target and focal calibration scale together to accommodate the larger layout while retaining the saved view angles and local body sizing. Selected-focus framing is based on its actual curves. The original JSON assets remain unchanged.

When the cursor leaves for 17 seconds, the outer window fades and its input region withdraws to the stable orbital envelope. Empty space inside that envelope remains interactive. A selected focus receives additional stable clearance; other planets can be clipped while withdrawn. Returning to the envelope restores the window. Hovering the former outer rectangle does not restore it. Tab is a keyboard recovery route; standard OS close access remains available. Always-on-top is optional under View.

Planet colors form two moving halves of a paired palette, cycling in 18 seconds of audio playback with narrow smooth color seams. Both branches and rings share their planet's pair. In Vis, rear planets fade gently toward 55% waveform opacity; selected focus keeps at least 93%. Analysis holds the color phase fixed and disables depth fading. Glow response and brightness are retained.

The orbital envelope is now centered vertically as well as within the scene area to the right of the sidebar. Default three-planet slots are asymmetric: 0, 0.556640625 and 0.7783203125 of the full arc. These were selected by a reproducible projected-spacing search; other counts retain regular spacing where the search found no material improvement. Focus still moves all anchors together to the exact authored locus. Original JSON geometry is unchanged.

## Mathematical and audio contract

The five supplied JSON exports are the source definitions. They are evaluated as local expressions and composed through their parent frames; file-local IDs are namespaced through separate geometry instances. Scope axes and debug colors are not production geometry. The two authored planetary branches are retained; one band drives both. Only the Sun has two independent core bands.

Seven fixed bands are used: 20–60, 60–250, 250–500, 500–2,000, 2,000–4,000, 4,000–6,000, and 6,000–20,000 Hz. Every planet-count layout represents all seven bands. The shared tonal carrier uses the collective signed signal. Visual gain never changes playback volume.

Propagation reads continuous signed history with fractional frame-relative offsets. Initial full-path traversal times are Sun 12 s, core 8 s, ring 6 s, and tonal carrier 16 s. These clocks follow playback and freeze during pause. Phase/coherence features are computed using KissFFT; the optional phase-dependent delay adjustment is initially disabled. There is no three-book architecture, C/R progression, duration-derived layer count, or forced k reset.

The original 12π exports are retained. Production orbit placement uses its verified 4π positional period, cumulative arc-length lookup with count-specific placement slots, and exact locus t=21.987. The saved camera states are retained. Local rotations currently apply X, then Y, then Z, followed by parent composition, with a Z-up spherical camera. The orbital silhouette was compared visually with the provided reference. Exact numerical TG evaluator parity has not been independently established because no TG evaluator/golden coordinate samples were supplied. Perspective framing is calibrated for ring clearance; resizing does not alter the world-space path.

This is an exploratory visualization, not a calibrated measurement instrument. Signed bands use cascaded fourth-order high/low Butterworth boundaries at a 48 kHz analysis rate, and envelopes use 10 ms peak windows with a 25 ms release. Filter transitions overlap and have frequency-dependent phase/latency. Individual band references and the 1.075 global visual headroom are separate. Near-silent bands are gated against false normalization/events.

Playback remains stereo. Visualization uses a fixed complete-track principal stereo component, with deterministic polarity and normalized weights. This avoids automatic cancellation of antiphase stereo; it is a documented one-dimensional stereo projection, not a complete representation of both independent speaker signals.

Seconds-long waveform histories contain more cycles than the screen can resolve. Display sampling therefore retains signed interval extrema as a waveform-coverage ribbon; sparse raw samples are not used to invent aliased low-frequency oscillations. The averaged center stroke and all unmodulated carrier highlights are suppressed: only available audio-bound waveforms are drawn, with rings receiving thicker waveform strokes. Waveform displacement uses the original eightfold multiplier for Sun/tonal paths and sixfold for planetary cores/rings; carrier expansion is independent. Raw signed histories and spectral features remain separate from that display reduction. A narrow smooth visual attenuation at each closed-path seam makes displacement continuous; it does not alter playback or claim unchanged displayed samples at the seam. Seeks invalidate old history and rebuild correct pre-roll.

## Optional effects in this build

- Crisp saturated strokes, with rings modestly thicker than all other scene lines. Full-line bloom is not added; the specified localized glow remains.
- Shatter: captured shed samples partitioned by branch into alternating groups of two and three, with seeded drift/rotation and expansion.
- Shimmer: the dying shed becomes drifting points at 15% opacity.
- Comets were removed following the creator's live review. Lprog remains the playback progress art.

Both optional motions clear in Analysis. Shed geometry and waveform data are frozen at departure; only captured fragment placement changes afterward.

## Build from source

The source package includes pinned dependencies, the authored assets, tests, and build tools. Install Visual Studio with Desktop development with C++, a Windows SDK, CMake, and Ninja. Run `tools\build.cmd` from a command prompt. The script locates the installed Visual Studio toolchain and produces `out\build\Fibrolyzer_X-1.exe`; it also runs the core contract tests. If your installation is in a nonstandard location, set the `VSROOT` selection in the script or use CMake directly from an x64 developer prompt.

```powershell
cmake -S . -B out/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build out/build
ctest --test-dir out/build --output-on-failure
```

The included `background.png` is a format conversion of the original supplied WebP, avoiding a WebP-codec requirement on the destination computer. The original WebP remains in the source package. Redistributable C/C++ runtimes are statically linked. Dependency versions and downloaded archive SHA-256 values are recorded in `third_party/versions.json`. No runtime downloads occur.

Developer checks:

```powershell
out/build/fibro_tests.exe --fixture out/verification/seven_band_fixture.wav
out/build/audio_probe.exe out/verification/seven_band_fixture.wav out/verification/audio_wav.json
out/build/Fibrolyzer_X-1.exe --benchmark out/verification/seven_band_fixture.wav --seconds 30 --report out/verification/benchmark.json
```

The benchmark is explicitly muted and exercises modes/counts. Add `--fullscreen` for the display's full resolution and `--export-frames` to export an owned render frame; frame export is disabled during ordinary performance measurement. These diagnostic arguments are not required for normal use. The synthetic fixture is test audio, not the application's source of visual motion. See `docs/VALIDATION.md` and included verification reports for actual results and limits.

## Authorship and distribution

Mathematical design and concept: **Flegrund Banchstein**.

Software implementation: **AI-assisted development (Astra), with planning assistance from ChatGPT**.

Creator-supplied citation: Banchstein, F. (2026). *Banksian Fibron Space Reciprocal Winding and Hierarchical Geometric Construction.* https://doi.org/10.5281/ZENODO.24075512

The creator intends an open Creative Commons release. Exact creator-work license selection remains pending before public publication; see `LICENSE.md`. Third-party licenses remain separate and are included in `THIRD_PARTY_NOTICES.md` and `third_party`.
