# N.E.P.A. — Network Environmental Perception & Analysis

**A standalone Python research platform that treats radio-frequency measurements, network telemetry, biosignals, environmental feeds, and optional brain-computer-interface hardware as one unified sensory fabric.** N.E.P.A. reconstructs what those instruments can honestly measure into navigable dashboards, telemetry terminals, detail windows, a flyable 3D world, a GPU world view, forensic provenance records, and an AI-overseer view of the fused scene.

> **Prime directive: NO FALSE DATA, EVER.**
> Every displayed value must be measured, derived from measured data, or explicitly labeled as estimated, inferred, simulated, proxy, predicted, rewound, penetration-limited, unavailable, or assumption-only. N.E.P.A. is designed to report a physical or hardware barrier instead of inventing data.

## Current program snapshot

| Property | Current state |
|---|---|
| Executable | `N.E.P.A.py` |
| Runtime sibling | `_nepa_3d_worker.py` (v537 off-process 3D rasterizer — the one file that must sit beside the monolith) |
| Recommended launcher | `python run_nepa.py` |
| Current size | ~17.0 MB / ~288,692 lines |
| Language/runtime | Python 3.12+ |
| Main UI | Matplotlib/Tk dashboard with native navigation, enlarged scrollable workspace, outer Notebook tabs, a colour-grouped 112-button tab rail covering every view, and dedicated pop-out windows |
| Embedded Boxmon | `Boxmon — Full Monitor` tab embeds the GNA Tracer process/window when launched from N.E.P.A. |
| AI overseer | `CS — AI Overseer` tab and related overseer views integrate the consciousness-simulator-derived `GlobalAIOverseer` |
| 3D viewers | matplotlib fly-through world, instrument mesh viewer, fused/detail world views, and optional PyVista/VTK GPU world |
| Reality renderer | Purpose-built pyglet/OpenGL renderer at the end of `N.E.P.A.py`, launched as `--sim-render`; the old verbatim Simulation.py blob has been excised |
| BCI | Unified BCI-connection registry, EEG/LSL/BrainFlow paths, RF-derived physiological and behavioral proxies, band analysis, motor-intent estimation, and dedicated BCI views |
| Verification | Current project notes report 179/179 self-test checks; 111/111 detail render surfaces clean; 113/113 pop-out windows verified responsive in real OS windows through the actual button path (launch, raise-on-reclick, relaunch-after-close); 112/112 tab-bar buttons wired to launchable views; v553 live sweep exercised all 114 rail buttons — 34 pop-out launches clean, zero crashes, zero Tcl noise |
| Folder layout | Runtime = `N.E.P.A.py` + `_nepa_3d_worker.py` + `run_nepa.py`; all dev/patch/verify tooling archived under `_dev/` |
| Honesty model | `REAL`, `MEASURED`, `INFERRED`, `ESTIMATED`, `SIMULATED`, `PROXY`, `SYNTHESIZED`, `PREDICTED`, `REWIND`, `PENETRATION-LIMITED`, `UNAVAILABLE` |
| Goal | Build the closest physically honest, navigable, measured reconstruction of the sensed world and use an AI overseer for humanitarian situational awareness |

---

## Table of contents

1. [What N.E.P.A. is](#what-nepa-is)
2. [The grand goal](#the-grand-goal)
3. [What the program is doing right now](#what-the-program-is-doing-right-now)
4. [How the system works](#how-the-system-works)
5. [Feature atlas](#feature-atlas)
6. [The BCI system explained](#the-bci-system-explained)
7. [The AI overseer](#the-ai-overseer)
8. [The 3D world and rendering stack](#the-3d-world-and-rendering-stack)
9. [Telemetry, tabs, and detail windows](#telemetry-tabs-and-detail-windows)
10. [Boxmon/GNA integration](#boxmongna-integration)
11. [Data provenance and honesty](#data-provenance-and-honesty)
12. [Hardware and deployment model](#hardware-and-deployment-model)
13. [Running N.E.P.A.](#running-nepa)
14. [Verification and regression checks](#verification-and-regression-checks)
15. [Physics and hard limits](#physics-and-hard-limits)
16. [Roadmap and success criteria](#roadmap-and-success-criteria)
17. [Safety, privacy, and ethics](#safety-privacy-and-ethics)
18. [FAQ](#faq)

---

## What N.E.P.A. is

N.E.P.A. is a **multi-instrument environmental perception platform**. It starts from the idea that reality leaves traces in many kinds of signals:

- WiFi channel state and RSSI variation.
- Router, access-point, ARP, packet, device, and protocol telemetry.
- SDR IQ samples, passive radar reflections, Doppler shifts, and direction-of-arrival measurements.
- EEG, ECG, EMG, EOG, respiration, HRV, LSL bio-streams, and other contact biosignals when hardware is present.
- Wireless physiological proxies such as breathing or movement inferred from RF/CSI variation.
- GPS/GNSS, NTP, satellite, aircraft, weather, geological, astronomical, map, terrain, and public sensor feeds.
- Optional external instruments and services that can provide real measured streams.

The program gathers those streams into a central fusion engine, correlates them, organizes them by provenance and confidence, and renders the result as a persistent, navigable representation of the sensed environment.

The closest conceptual analogy is a sensory cortex:

1. **Sensors** provide partial, noisy measurements.
2. **Signal processing** extracts physical features.
3. **Fusion** correlates sources across time, space, frequency, identity, and confidence.
4. **Reconstruction** produces a coherent world model only where evidence exists.
5. **Visualization** lets a human fly through, inspect, query, and replay the measured model.
6. **An overseer** watches the whole fused state for anomalies, patterns, threats, missing coverage, and recommended actions.

N.E.P.A. is not a finished planetary surveillance network. It is the software architecture and instrument-fusion substrate intended to approach that objective as far as connected sensors, compute, and physics allow.

---

## The grand goal

The long-term goal is to create a **navigable, measured, time-aware digital mirror of the physical world** built from all reachable sensing channels.

The intended final experience is:

- A user opens N.E.P.A. and sees a live dashboard of every reachable sensor stream.
- Detected instruments are incorporated automatically rather than requiring a purpose-built integration for each device.
- The measured environment is rendered as a real 3D space, not as symbolic dots.
- The user can fly through that space, inspect objects, open telemetry windows, view waveforms and matrices, and see what is measured versus estimated.
- People, bodies, movement, breathing, posture, and activity are represented only to the level actually supported by data.
- A BCI layer reads legitimate neural or physiological signals when hardware supports it, while RF-derived cognitive indicators remain clearly labeled as indirect proxies.
- The AI overseer maintains situational awareness and can flag humanitarian concerns, unusual motion, possible distress, missing coverage, device anomalies, or patterns worth human review.
- Sessions can be recorded, replayed, audited, and exported with provenance preserved.

The humanitarian purpose is to turn normally invisible signal-space into useful awareness: safety monitoring, disaster support, device discovery, local environmental reconstruction, health instrumentation, forensic analysis, and better understanding of complex sensor data.

The program's own planning documents describe the ambition in stronger terms — eventually evolving toward a protective, planet-scale sensing nervous system. The software is written to scale toward that vision, but this README keeps a strict distinction between:

- what is implemented now,
- what becomes real when additional hardware is attached,
- what is possible with a distributed deployment,
- and what is physically impossible and therefore never claimed.

---

## What the program is doing right now

At launch, N.E.P.A. performs roughly the following sequence:

1. **Bootstrap dependencies and launcher**
   - `run_nepa.py` imports `N.E.P.A.py` as a module so Python's bytecode cache avoids recompiling the entire monolith every launch.
   - The bootstrap provisions missing Python dependencies when allowed.
   - Optional packages are detected rather than required.

2. **Detect hardware and available instruments**
   - Network interfaces, WiFi state, process information, GPS/NTP availability, LSL/BrainFlow paths, SDRs, serial devices, display backends, GPU/CUDA, PyVista/VTK, Open3D, BrainFlow, pylsl, and related capabilities are probed.
   - Missing instruments are marked unavailable rather than replaced with fabricated measurements.

3. **Start capture and discovery workers**
   - Network inventory, WiFi/AP discovery, packet/device telemetry, spectrum/radar components, environmental feeds, BCI adapters, and optional monitor processes begin publishing state.

4. **Fuse measurements**
   - The central `MultiAgentWirelessBCIFuser` combines snapshots from many engines into a common scene and provenance ledger.
   - Spatial, spectral, temporal, identity, physiological, and environmental layers are organized so downstream views can consume one coherent state.

5. **Build the UI**
   - The primary dashboard opens with navigation, charts, panels, overlays, scrollable controls, and status rails.
   - The outer Notebook adds the Boxmon and CS overseer pages.
   - Dedicated views can be opened for telemetry, instruments, signal, fused/raw data, BCI, depth construct, planet/sky, terrain, motion, reality render, world views, and many other surfaces.

6. **Render the world**
   - The matplotlib fly-through viewer draws the reconstructed voxel field, entities, range rings, instruments, fixes, labels, ground truth when present, and controls.
   - The optional PyVista path creates a GPU scene from fused voxel data and refreshes it on a timer.
   - The pyglet reality renderer can run as a separate process and load `nepa_reality_map.json`.

7. **Run the overseer**
   - `GlobalAIOverseer` consumes the fused state and produces awareness metrics, decisions, recommended actions, sensory coverage, and an overseer report.

8. **Continuously validate**
   - Built-in checks, focused verifiers, render checks, and provenance rules keep inferred values labeled and prevent missing data from silently becoming fake measurements.

---

## How the system works

### 1. Acquisition layer

The acquisition layer tries real paths first:

- WiFi/Nexmon/ESP32 CSI parsers.
- Passive packet capture and forwarded CSI streams.
- Router and AP scan results.
- ARP and network device inventories.
- Native Windows WLAN APIs where appropriate.
- SDR IQ sources where libraries and hardware are present.
- GPSD/GNSS and NTP time discipline.
- Public or network-accessible environmental feeds.
- BCI devices through BrainFlow, LSL, serial, Bluetooth, WiFi, or other supported adapters.
- Embedded Boxmon network/spectrum monitor processes.

The rule is that a sensor path must either return data or honestly report itself unavailable. It must not produce a synthetic number and present it as live.

### 2. Signal-processing layer

Raw measurements are converted into physical features:

- CSI amplitude and phase histories.
- Welch power spectral density and band powers.
- Doppler, range, bearing, CAF, CFAR, ECA/Wiener clutter cancellation, MUSIC direction finding, and SAR/omega-k imaging.
- RSSI-to-range estimates and multilateration fixes.
- Emitter fingerprints and co-occurrence graphs.
- Time-series histories for spectrum, motion, vitals, entities, and environmental channels.
- Correlation matrices and cross-layer feature vectors.
- Voxel grids and fused spatial fields.

### 3. Fusion layer

The fusion layer combines independent partial observations into a single scene:

- Each source contributes a measured or inferred quantity.
- Provenance travels with the value.
- Cross-validation checks inferred values against held-out or independent measurements where possible.
- Missing channels remain absent; they are not filled with pretend values.
- Entity records can combine position estimates, movement, biometric proxies, RF fingerprints, device identity, and historical behavior.

### 4. Reconstruction layer

The reconstruction layer turns the fused state into geometry and fields:

- Voxel occupancy/intensity grids.
- Dense-field interpolation.
- Range rings, reflector chains, receiver/instrument nodes, and entity markers.
- Surface or mesh approximations when enough geometry exists.
- Body/skeleton proxies when supported by measured blobs and model assumptions.
- Planet, terrain, sky, room, and instrument-context layers.

### 5. Presentation layer

The presentation layer provides several different renderers because each has a different strength:

- **Main dashboard:** dense live status, charts, image panels, navigation, and controls.
- **Detail windows:** on-demand analytical surfaces for one subsystem.
- **Instrument mesh:** per-instrument sight grids and fix/sidebar information.
- **Matplotlib fly-through:** interactive navigable world with keyboard and mouse controls.
- **PyVista world:** GPU/VTK voxel world for heavier 3D presentation when available.
- **Reality renderer:** pyglet/OpenGL standalone window that renders an exported measured map.
- **Boxmon page:** embedded network/GNA monitor GUI inside the N.E.P.A. tab strip.
- **CS overseer page:** AI-overseer status and interaction surface.

### 6. Audit and honesty layer

Every stage is bounded by the honesty model:

- No hidden promotion from estimated to real.
- No claiming RF through-the-skull thought reading.
- No hidden conversion of predicted, replayed, or assumed data into measurements.
- No fabricated detail when a sensor is absent.
- Rendering may visualize inferred/estimated structure only when the label remains visible.

---

## Feature atlas

### RF, WiFi, and spectrum sensing

- WiFi CSI capture and parsers for Nexmon-style and ESP32-style streams.
- Passive packet and forwarded-sensor capture paths.
- Per-subcarrier amplitude/phase handling where hardware provides it.
- Spectrum surveys across supported bands.
- Cyclostationary and energy-detection analysis.
- Emitter fingerprinting and co-occurrence identity tracking.
- Spectrum-as-light visualization and spectrum sonification.
- Time-frequency waterfalls and band-power displays.
- Honest fallback when a requested band is outside attached hardware reach.

### Passive radar and spatial imaging

- Cross-ambiguity functions for range/Doppler processing.
- CFAR detection.
- ECA/Wiener-style clutter suppression.
- MUSIC direction-of-arrival estimation.
- Holographic and omega-k synthetic-aperture imaging paths.
- Multipath, micro-Doppler, and motion history analysis.
- Range-resolution calculations bounded by `c/(2·bandwidth)` or `c/bandwidth` depending on path geometry.

### Network and device intelligence

- ARP/device inventory.
- WiFi AP and client discovery.
- Network-location confidence scoring.
- Device behavior, beaconing, periodicity, and threat indicators.
- Protocol/service identification logic for many network services.
- GeoIP and enrichment paths where available.
- Embedded Boxmon/GNA monitor for deeper network and spectrum observation.

### Environmental and planetary context

- Planet maps built from real map, satellite, terrain, and building data where available.
- Observed-sky catalogues, Sun/Moon/planet/galaxy context, and light-delay labeling.
- Weather, seismic, ionospheric, satellite, and public environmental channels where reachable.
- WGS-84 geodesy for placement and distances.
- Curvature-aware elevation and disciplined GNSS/NTP/wall-clock time.

### Reconstruction and visualization

- Voxel world fields.
- Dense-field interpolation.
- Surface/mesh reconstruction paths.
- Gaussian-splat-style presentation layers.
- Volumetric/see-inside rendering.
- Planet, terrain, room, and far-field context.
- Per-instrument views, fused maps, raw data views, reflector/depth-construct views, and dedicated analytical windows.
- Export paths for geometry/data where implemented.

### People, movement, and physiology

- RF/CSI motion and occupancy indicators.
- Breathing, heart-rate, HRV, tremor, sleep/apnea/cough-style proxies when supported by data.
- Body pose/skeleton or blob-based representations.
- Pattern-of-life and motion analytics.
- Entity persistence and confidence-scored tracking.
- Digital resonance twins for measured signature persistence and replay — not mind copies.

### Prediction, rewind, and forensic analysis

- Kinetic prediction and rewind engines.
- Velocity-Verlet-style extrapolation for tracked objects.
- `[PREDICTED]` and `[REWIND]` labels for non-present states.
- Historical snapshots and evidence packaging.
- Tamper-evident hashing and provenance reporting where implemented.
- Cross-validated inference ledger.

### AI and organization

- GlobalAIOverseer and CS-derived consciousness/integration model.
- Sensory-channel coverage reports.
- Decision and recommendation logs.
- Unified reality reports.
- Capability atlas and program-state views.
- Multi-layer correlation and perceptual organization engines.
- Object permanence and tracked-object overlays.

### UI and platform engineering

- Native dashboard navigation.
- Scrollable enlarged dashboard.
- Colour-grouped tab-bar rail with a button for every launchable view.
- Embedded Boxmon page.
- CS overseer page.
- First-paint rasterization so windows do not open as black slates.
- Dirty-gated canvas redraws and adaptive animation intervals so pop-outs cannot starve the shared event queue.
- PIL-cached variables rails that avoid hundreds of per-glyph text rasterizations.
- Real-metre field-size annotations on log-compressed 3D field overlays.
- Focus/occlusion-aware render pausing.
- Snapshot fingerprinting to avoid needless redraws.
- Auto-provisioning launcher and managed-environment handling.
- Headless Agg verification paths for render regression tests.

---

## The BCI system explained

N.E.P.A. uses the term **BCI** carefully. It covers several physically different things, and the documentation/UI must not blur them together.

### Real contact BCI

The strongest form is real neural hardware:

- EEG headsets.
- BrainFlow-compatible boards.
- LSL streams.
- OpenBCI-style or similar devices.
- Other contact/near-contact bio-signal devices supported by adapters.

When connected, these can provide genuine neural or physiological channels. The program can then calculate:

- Band powers across standard EEG ranges.
- Absolute and relative band distributions.
- Focus, restfulness, mindfulness, stress/arousal-style derived metrics.
- Motor-intent or motor-imagery confidence through covariance/Riemannian-style classifiers.
- Signal quality and connection state.
- Per-channel waveforms, histories, and diagnostic views.

This is the only path that can legitimately be called direct neural measurement.

### Wireless/RF physiological proxy BCI

N.E.P.A. also explores RF-derived body and cognitive-state proxies. These are not direct thought reading.

RF/CSI can potentially sense:

- Gross movement.
- Fine body displacement.
- Breathing-induced chest movement.
- Heartbeat-related micro-motion in favorable setups.
- Posture/gait changes.
- Occupancy and activity level.
- Signal patterns correlated with rest, agitation, attention, or other states only as indirect, confidence-scored estimates.

Those results are proxies. They may be useful for situational awareness, presence detection, physiology, and behavioral context, but they are not a decoded internal monologue.

### Unified BCI connection registry

The BCI subsystem is organized to accept many connection kinds:

- Serial/UART.
- Bluetooth/BLE.
- WiFi/network streams.
- USB or vendor SDK adapters.
- LSL streams.
- BrainFlow boards.
- Synthetic/test adapters when explicitly labeled.
- Future instrument types through a common registry rather than one-off UI patches.

The goal is that every detected or manually attached stream becomes another input to the same fusion fabric.

### What BCI cannot do

N.E.P.A. does **not** claim to:

- Read literal thoughts remotely.
- Decode words, images, memories, or consciousness from WiFi.
- Capture a mind into a file.
- Reanimate or clone a person.
- Infer private thought content from router traffic.
- Convert behavioral proxies into verified internal intent.

`mind_content` is intentionally absent/`None` in honest paths. A label such as `STATE`, `FOCUS`, or `MOTOR-INTENT` is an interpretation of measurable signal features, not access to thought content.

### Why RF-BCI is still useful

Even without literal thought decoding, RF-derived physiological and behavioral context can support:

- Contactless presence and occupancy detection.
- Breathing/heart-rate proxies.
- Distress or unusual-motion indicators.
- Sleep and activity monitoring.
- Gait/posture analytics.
- Correlation between room activity and device/entity state.
- Humanitarian alerting when combined with other evidence.

Those uses are real but narrower than science-fiction BCI. The program's job is to maximize that honest envelope.

---

## The AI overseer

The AI overseer is a system-level observer over the fused scene.

It does not magically know more than the sensors. Its role is to:

- Read the current fusion snapshot.
- Track which sensory channels are live, estimated, simulated, or absent.
- Maintain an awareness/integration score.
- Detect anomalies, coverage gaps, unusual entities, distress-like patterns, and evidence combinations.
- Recommend actions or further inspection rather than declare certainty.
- Keep decision records for audit.

The overseer includes concepts inherited from the consciousness simulator, such as awareness state, integration metrics, self-model-like bookkeeping, and decision routing. In N.E.P.A., “consciousness” means an engineering metric over integrated sensory state — **not a claim that the program is sentient**.

### Overseer outputs

Depending on available data, the overseer can surface:

- Coverage and channel counts.
- Awareness and integration scores.
- Confidence and evidence summaries.
- Recent decisions.
- Recommended next actions.
- Per-category sensory status.
- Scene/object/render-stack awareness.
- CS viewer interaction surfaces.

### Overseer limits

- It cannot infer data that never reached an instrument.
- It should not call a pattern a confirmed crime or emergency.
- Recommendations remain reviewable and evidence-based.
- Missing channels lower honest coverage rather than being filled in.

---

## The 3D world and rendering stack

N.E.P.A. currently has multiple complementary world renderers.

### Matplotlib fly-through world

This is the portable interactive world:

- WASD movement.
- Q/E or related vertical controls.
- Arrow-key look controls.
- Mouse orbit/zoom interactions.
- Voxel/entity/instrument/fix/ring/room/far-field layers.
- Persistent variables rail and labels.
- Navigation and scale modes.
- First-frame rasterization before the window can be paused by focus/visibility logic.

This path is reliable on systems without a GPU/OpenGL stack and is heavily regression-tested.

### PyVista/VTK GPU world

When PyVista and VTK are available, N.E.P.A. can open a GPU world:

- Builds a voxel scene from `fused_voxel`, then `voxel`, then the fuser voxel grid.
- Adds meshes, labels, beacons, variable text, rails, and render actors.
- Uses timer callbacks to refresh and poll controls.
- Falls back cleanly when VTK/PyVista is unavailable.

The recent render fix removed a NumPy truth-value crash that previously killed the refresh before actors were added.

### Reality renderer

The old approach of embedding the entire `Simulation.py` verbatim was replaced. Current `N.E.P.A.py` ends with a purpose-built Reality Renderer region guarded by `_NEPA_SIM_RENDER_MODE`.

- Runs as a subprocess: `python run_nepa.py --sim-render nepa_reality_map.json`.
- Uses pyglet/OpenGL.
- Loads an exported measured map.
- Separates real/measured, estimated, predicted, and rewound state.
- Can hot-reload the map when the parent re-exports it.
- Avoids running unrelated physics/chemistry/simulation code inside normal N.E.P.A. launches.

This is the preferred path for a dedicated reality-viewer process.

### First-paint invariant

A major source of previous blank windows was that `_draw(0)` created artists but did not flush the canvas before the window could become inactive. The current invariant is:

```python
self._draw(0)
self._fig.canvas.draw()
show()
```

That guarantees a real first frame exists before focus or occlusion can pause the animation timer.

---

## Telemetry, tabs, and detail windows

N.E.P.A. has many dedicated surfaces. Recent verification explicitly covered the dashboard, tab host, pop-out viewers, telemetry, instrument mesh, world view, fly-through, GPU world, and all enumerated dedicated detail renderers.

### Main dashboard

The dashboard provides the primary live summary:

- Navigation and controls.
- Main charts and panels.
- Sensor/fusion status.
- Data rails and diagnostics.
- Boxmon/CS page switching.
- Scrollable enlarged workspace.

The dashboard stays in its original parent and is hidden/restored by the outer tab controller rather than reparenting Tk widgets inside a Notebook page. This avoids the blank clipping bug caused by non-descendant widgets.

### Tab-bar button rail

Across the top of the dashboard sits a colour-grouped button rail — the primary way to open views. Verified coverage:

- **112 buttons**, one per launchable view, organized into six colour-coded groups: `CORE`, `WORLD3D`, `RF`, `SKY`, `ENGINES`, `META`.
- On Windows/TkAgg the rail is a native Tk button strip; on other backends it falls back to matplotlib axes buttons (`NEPA_MPL_TABS=1` forces the fallback).
- Both paths iterate the same `_tabs` registry, so coverage is identical.
- `entitydetail` is the only launchable kind without a static button — by design, because its windows are per-entity-keyed and opened by `_open_entity_windows` (the `P` key).
- Keyboard shortcuts exist for many views, but several hints are shadowed by earlier key handlers (e.g. `r`=rotation, `p`=pause); the buttons are the guaranteed entry point.
- Every button click routes through `MultiAgentWirelessBCIFuser._open_tab`, which implements the full lifecycle: first click launches, re-click while open raises the existing window (no duplicates), and clicking again after the window was closed relaunches a fresh one — dead-window registration entries are detected and replaced automatically.

### Detail windows

`DetailTabWindow` hosts analytical views for individual systems. These windows may include:

- Tables.
- Time-series trends.
- Distributions and comparisons.
- Ranked values and data-quality summaries.
- Signal/spectrum views.
- Entity/fused/raw maps.
- BCI metrics.
- Planet/sky/terrain/city/world surfaces.
- Depth construct, reflector, RF map, reality render, motion, signal, and many other specialized panels.

A broad automated audit now opens all enumerated detail renderers and checks the actual raster buffer instead of assuming artists imply visible output.

### Pop-out responsiveness machinery

Pop-out windows share a Tcl event queue with the whole application. The earlier "Not Responding" ghosting was traced to `FuncAnimation` calling `canvas.draw_idle()` unconditionally every tick — a full re-raster could outlast the animation interval, so the queue never drained and Windows ghosted the windows. The current invariants:

- **Dirty-gated `draw_idle`** — ticks that rebuild nothing skip the raster entirely.
- **Adaptive animation interval** — each window's interval grows to ~1.4× its measured raster time so the queue always drains.
- **Shared draw-slot stamped at raster end** — heavy rasters (not just artist rebuilds) throttle each other across all windows.
- **`_nepa_prime` first-paint bypass** — the very first draw always happens even under rapid-succession launches.
- **PIL-cached variables rail** — the definitions rail (up to ~640 entries) rasterizes once via PIL into a cached `AxesImage` instead of re-rasterizing hundreds of `fig.text` glyphs every frame.
- Each detail window draws a real first frame before showing.
- Focus/occlusion can pause repaint timers to prevent backlog; data engines keep running while repaint is paused.
- Snapshot fingerprints avoid expensive redraws when content has not changed.

### Field-size estimation labels

The fused 3D world views paint field overlays (dense-field cells, depth-construct occupancy) onto a **log-compressed** ground plane — a ~10 m field can read as a ~10⁵ m landmass. Each painted field now carries a dashed bounding box and a real-metre span label computed *before* the log remap, e.g. `FIELD ~ 5.0x5.0 m est (1353 cells · grid 12 m)`. The shared `_dc_overlay3d` helper applies the same annotation in every world view that uses it.

---

## Boxmon/GNA integration

The Boxmon/GNA monitor is embedded in the outer tab system as **Boxmon — Full Monitor**.

### What happens when the tab is selected

1. N.E.P.A. starts the Boxmon/GNA process if needed.
2. The launcher may relaunch into a managed Python environment, so the visible GUI can belong to a child PID rather than the original process ID.
3. `_NepaBoxmonTab` now enumerates the complete descendant process tree.
4. It finds all owned visible `GNA Tracer*` top-level windows.
5. It selects the largest menu-bearing monitor window.
6. It reparents that window into the N.E.P.A. tab page.
7. On close, it cleans up descendant windows/processes so no orphan monitor remains.

This descendant-aware attach path fixed the issue where GNA appeared as a separate external window instead of embedded content.

### Why this design exists

The Boxmon monitor is a full GUI process rather than a simple matplotlib figure. Embedding it safely requires Win32 window discovery, reparenting, resize management, lifecycle cleanup, and logging to `nepa_boxmon_session.log`.

---

## Data provenance and honesty

N.E.P.A.'s central invariant is that **visual richness must never outrun evidence**.

### Common provenance labels

| Label | Meaning |
|---|---|
| `REAL` / `MEASURED` / `LIVE` | Directly observed by a real instrument or feed. |
| `INFERRED` | Derived from measured evidence using an explicit model. |
| `ESTIMATED` | A modeled approximation with assumptions stated. |
| `SIMULATED` | Generated by an internal simulator or test mode. |
| `PROXY` / `DERIVED` | An indirect stand-in based on measured signatures. |
| `SYNTHESIZED` | Presentation detail not treated as measured evidence. |
| `PREDICTED` | Forward extrapolation from prior measured state. |
| `REWIND` | Reconstructed past state from measured history. |
| `PENETRATION-LIMITED` | Signal physics prevents deeper observation. |
| `UNAVAILABLE` | Instrument/feed is absent or failed. |
| `ASSUMPTION-ONLY` | Rendered for context with zero claimed information content. |

### Hard honesty rules

- Do not promote `[ESTIMATED]` to `REAL`.
- Do not silently fall back to synthetic values.
- Do not call RF physiological proxies “thoughts.”
- Do not claim global coverage from one local receiver.
- Do not pretend penetration, bandwidth, aperture, or noise limits do not exist.
- Do not render a black surface and call it “no data”; show an explicit unavailable/waiting state.

---

## Hardware and deployment model

N.E.P.A. is hardware-agnostic. It runs on a normal Python installation and becomes more capable as real devices are attached.

### Runs with minimal hardware

- Laptop/desktop Python environment.
- Built-in WiFi/network visibility.
- Matplotlib/Tk UI.
- Optional feeds and simulated/test adapters clearly labeled.

### Becomes substantially stronger with

- ESP32 or Nexmon CSI sources.
- Coherent SDR arrays such as KrakenSDR.
- RTL-SDR/HackRF/Soapy-compatible receivers.
- mmWave radar.
- GPS/GNSS.
- EEG/ECG/EMG/EOG or LSL streams.
- Additional N.E.P.A. nodes for multilateration.
- More compute/GPU for high-resolution live reconstruction.
- Real terrain, satellite, AIS/ADS-B, weather, and public sensor feeds.

### Deployment direction

The architecture is intended to scale from one receiver toward a distributed mesh:

- Each node measures its local environment.
- Nodes publish measurements and provenance.
- Fusion correlates overlapping observations.
- Localization and scene completeness improve with aperture, bandwidth, geometry, and node count.
- The overseer sees a larger but still honest picture.

---

## Running N.E.P.A.

### Recommended launch

```powershell
python run_nepa.py
```

Use `run_nepa.py` rather than executing `N.E.P.A.py` directly. The launcher imports the monolith as a module so the bytecode cache works; direct execution pays a very large compile cost every launch.

### Direct launch

```powershell
python N.E.P.A.py
```

This is supported but slower to start.

### Useful commands

```powershell
python run_nepa.py --self-test
python run_nepa.py --profile
python run_nepa.py --no-profile
python run_nepa.py --sim-render nepa_reality_map.json
python -c "import py_compile; py_compile.compile(r'N.E.P.A.py', doraise=True)"
python _dev/_import_test.py
python _dev/_v301_test.py
python _dev/_check_render_surfaces_v527.py
python _dev/_check_black_slates.py
python _dev/_check_all_detail_surfaces.py
python _dev/_verify_popouts_live.py            # real-window sweep through the button path
python _dev/_audit_tab_buttons.py             # tab-bar coverage vs launchable kinds
python _dev/_verify_tab_buttons.py            # executes the real tab-bar block, fires callbacks
python _dev/_exercise_tabs.py                 # Win32 click sweep of every rail button
python -m unittest discover -s tests -p test_boxmon_embedding.py -v
```

> All `_`-prefixed tooling (patch scripts, verifiers, benchmarks, screenshot
> artifacts, logs) lives under `_dev/` after the 2026-12-25 folder cleanup;
> the root holds runtime files, docs, and live app state only.

### Environment controls

| Variable/flag | Purpose |
|---|---|
| `NEPA_NO_AUTOINSTALL=1` | Disable dependency auto-install. |
| `NEPA_INSTALL_OPTIONAL=0` | Restore warn-only optional dependency behavior. |
| `NEPA_IMPORT_PROFILE=1` | Print launcher import timing. |
| `NEPA_PROF=1` / `--profile` | Enable runtime profiling. |
| `NEPA_PROF=0` / `--no-profile` | Disable runtime profiling. |
| `NEPA_NO_PYVISTA=1` | Force the matplotlib world path instead of PyVista. |
| `NEPA_NO_BLIT=1` | Revert dashboard compositing to fuller draws. |
| `NEPA_MPL_TABS=1` | Force the matplotlib-axes tab buttons instead of the native Tk button strip. |

---

## Verification and regression checks

### Current verification status

- Monolith byte-compilation passes.
- Module import test passes.
- Recent focused render audit: **5/5 surfaces populated at launch**.
- Recent black-slate audit: **34/34 surfaces render content**.
- Broad dedicated detail audit covered **111 surfaces**; the last `signal` failure was fixed and revalidated.
- Live pop-out sweep through the real button path: **113/113 windows healthy** — launch, content, and `IsHungAppWindow`-clean, including raise-on-reclick and relaunch-after-close.
- Tab-bar button audit: **112/112 buttons wired to launchable views** (only the intentionally dynamic per-entity `entitydetail` is unbuttoned).
- **v553/v554 live sweep** (`_dev/_exercise_tabs.py`, real-cursor clicks): all 114 rail buttons exercised — **34 pop-out launches opened and closed cleanly**, 79 buttons route to in-window actions, zero Tcl/`__del__` noise, zero fatal errors (the `PyEval_RestoreThread` destroy-race crash on `spatialxref` is fixed); VTK texture spam eliminated.
- **v555 scroll-back replay pass**: every scroll-back panel (11 surfaces) has a `▶ LIVE` pill + double-click return to live; recording no longer freezes during replay (the `<< REPLAY -885s` runaway is gone), replay JPEGs are cached (~1 Hz re-composite, no flicker) and re-encoded at quality 72; verified live via `[UI] LIVE pill`/`replay cleared` log lines.
- **v558 GPU-world clarity pass**: measured voxel field renders as nested iso-shells (faint halo → bright core, all real data) instead of a single opaque threshold blob; first open frames the measured extent (sky shell via V/1–5); auto-expand baselines on first sight; stale-black GL windows self-heal via periodic rebuild + draw-slot starvation bypass. Verified live.
- **v559 GPU-world far map + present fix**: FAR view is an honest powers-of-ten radial map (adaptive ceiling, per-decade ruler rings, below-horizon objects restored dimmed, mag-prioritized labels — 97 objects, max 53 Mly). The intermittent black window is root-caused and fixed: this GL driver only presents renders issued inside VTK's Win32 WndProc, so `_pv_tick` nudges a real WM_PAINT every ~4 s. Verified live: window opens rendered with zero keypresses.
- **v560 real-CSI ingest fix**: ESP32/Nexmon CSI frames on UDP :5500 were misrouted to the nexmon binary parser (text-as-int16 garbage) and the method label was stomped to `netsh_wlan` by the fallback chain — real streams now hold `esp32_udp`/`nexmon_udp` and flip `vitals_mode=real`. Verified live: real-format frames produce `REAL vitals/pose/BCI (CSI sensor)` + resolved breathing band in Micro-Doppler.
- Boxmon embedding test suite: **20/20 passed**.
- Current project notes report **179/179 self-test checks** on the latest full suite.

### What is checked

- Source parses and byte-compiles.
- Module imports under headless Agg.
- First visible canvas buffer contains actual rendered variation.
- Telemetry/detail windows do not open as black slates.
- Fly-through world draws a populated scene.
- GPU world builds actors and reaches `render()`/`show()`.
- Boxmon child-process windows can be discovered and attached.
- Optional/incomplete snapshot fields do not abort rendering.
- Provenance rules prevent synthetic data from pretending to be measured.

### Useful generated artifacts

Depending on the check run, the repository may produce:

- `_dev/_v527_telemetry.png`
- `_dev/_v527_depthconstruct.png`
- `_dev/_v527_mesh.png`
- `_dev/_v527_world.png`
- `_dev/_v525_dashboard_verify.png`
- `_dev/_boxmon_tab_verify.png`
- `nepa_reality_map.json`
- `nepa_boxmon_session.log`

---

## Physics and hard limits

N.E.P.A. is intentionally explicit about the difference between software ambition and physical possibility.

### Physically possible but hardware-gated

- High-resolution RF imaging with coherent multi-channel receivers.
- Through-light-wall motion/body sensing.
- Real BCI through EEG/physiological hardware.
- Distributed room/building reconstruction.
- Passive radar with real reference/surveillance channels.
- More accurate localization with more receivers and geometry.
- Larger-scale sensing through many deployed nodes.

### Physically impossible or not credibly achievable by this software alone

- Literal remote mind reading through WiFi.
- Copying a mind or consciousness.
- Seeing through metal/deep earth with ordinary WiFi.
- A perfect 1:1 instantaneous replica of the entire universe.
- Faster-than-light awareness or correlation.
- Resolution beyond bandwidth/aperture/noise limits.
- Planetary visibility from a single consumer device.

N.E.P.A. does not treat these walls as UI problems. It reports them.

---

## Roadmap and success criteria

### Near-term engineering priorities

- Continue stabilizing and visually verifying every render surface.
- Improve auto-detection of real instruments and unify their streams.
- Increase live reconstruction fidelity and frame efficiency.
- Strengthen BCI adapter coverage and derived metrics.
- Expand Boxmon/NEPA/CS data sharing without duplicating monitor instances.
- Improve distributed multi-node fusion.
- Continue replacing stale or oversized embedded reference code with focused implementations.
- Keep documentation synchronized with the actual monolith.

### Definition of success

Success is not “the UI looks busy.” Success is:

1. Every visible number traces to a real measurement or a labeled model.
2. Every render surface draws real content or an explicit unavailable state.
3. The 3D world is navigable and spatially coherent.
4. BCI claims remain physically honest.
5. The overseer helps a human understand the fused scene.
6. Adding hardware increases fidelity rather than requiring a rewrite.
7. Missing hardware degrades gracefully, not deceptively.
8. The software remains standalone, auditable, and reproducible.

---

## Safety, privacy, and ethics

This project deals with sensitive domains: location, physiology, behavior, networks, and potentially biometric context.

### Intended use

- Research and education.
- Defensive security and authorized network analysis.
- Humanitarian monitoring and safety tooling.
- Scientific sensing experiments.
- Personal/lab environments where participants understand what is being measured.

### Not intended use

- Covert surveillance of unwilling people.
- Claims of mind reading, guilt, intent, diagnosis, or identity certainty.
- Operational law-enforcement targeting without independent evidence and lawful authority.
- Bypassing consent, privacy, or access controls.

### Safety posture

- Humanitarian and defensive use only.
- Evidence-cited recommendations rather than unsupported assertions.
- Hard-coded boundaries around impossible/privacy-forbidden claims.
- Provenance and audit trails for forensic use.

---

## FAQ

### Does N.E.P.A. see through walls?

It can exploit RF/CSI effects that sometimes penetrate materials such as drywall, wood, and some interior structures. Penetration is frequency-, material-, geometry-, and hardware-limited. It cannot honestly image through arbitrary metal, thick concrete, earth, or long distances with consumer WiFi.

### Does it read minds?

No. It can process real neural signals when compatible hardware is connected, and it can derive indirect physiological/behavioral proxies from RF. It cannot decode literal thought content remotely.

### Is the AI overseer conscious?

No. “Consciousness” is used as an integration/awareness metric for a sensor-fusion system. It is not a claim of sentience or subjective experience.

### Why are there multiple 3D views?

Different backends answer different needs:

- matplotlib is portable and easy to verify.
- PyVista/VTK provides heavier GPU rendering.
- pyglet Reality Renderer runs a dedicated measured-map subprocess.
- Detail views expose analytical layers that would clutter a single 3D window.

### Why does it sometimes show estimated or simulated data?

Some engines are designed to remain useful while hardware is absent. The requirement is that those values stay labeled and are not mistaken for live measurements.

### What gives the biggest improvement?

Real sensors. In approximate order of impact:

1. Real CSI with phase.
2. Coherent multi-channel SDR.
3. Additional N.E.P.A. nodes.
4. mmWave radar or better physiological sensors.
5. EEG/LSL/BrainFlow BCI hardware.
6. GPU/compute for reconstruction.
7. Public/global feeds for planetary context.

### What file actually runs?

`N.E.P.A.py` is the monolith. `run_nepa.py` is the preferred launcher because it uses the Python module/bytecode-cache path and gives a better startup experience. `_nepa_3d_worker.py` must sit beside the monolith — it is the v537 off-process 3D rasterizer imported at runtime; it is itself self-contained. Everything else the program needs is either embedded in the monolith, auto-installed by the dependency bootstrap, or regenerated on launch — verified by an isolated-directory import test containing only these three files.

---

## Deep feature encyclopedia

This section expands the feature list into the actual operational layers inside the monolith. Not every capability is active on every machine; the correct interpretation is **implemented and integrated**, then **live only when its required source exists**.

### A. Instrument intake and auto-detection

N.E.P.A. is designed around the idea that any reachable instrument should become another input to the same fusion fabric rather than a separate, isolated application.

Implemented intake families include:

- **Local operating-system/network inventory:** ARP records, interface state, process/socket relationships, WiFi adapter state, visible APs, and host/device metadata.
- **Router and access-point telemetry:** RSSI, channel, band, security, BSSID/SSID identity, device presence, and related fields exposed by platform/network APIs.
- **CSI feeds:** Nexmon-style capture, ESP32 `CSI_DATA` parsing, passive packet feeds, and forwarded UDP streams.
- **SDR/RF paths:** IQ capture where compatible hardware and libraries exist, spectrum survey data, emitter/channel metrics, and passive-radar processing.
- **Network services:** service/protocol identification, device fingerprints, connection inventory, packet/domain associations, and embedded Boxmon enrichment.
- **Biosignal transports:** LSL, BrainFlow, UDP, TCP, serial/UART, Bluetooth heart-rate profiles, file replay, rPPG camera, thermal camera, and adapter-style physiological streams.
- **Environmental feeds:** map/terrain/building layers, astronomical catalogues, satellite/aircraft feeds, weather, seismic, ionosphere, and other reachable public data.
- **Time and location:** GPS/GNSS through GPSD-style clients, NTP discipline, wall-clock fallback, WGS-84 geodetic conversion, and observer-reference frames.

The desired end-state is automatic incorporation: when a source is detected, it registers, publishes typed data, receives a provenance label, and becomes available to every relevant renderer and correlation engine.

### B. Signal processing engines

The monolith contains many DSP and inference engines. The major categories are:

- **Spectral analysis:** FFT/PSD/waterfall histories, Welch estimates, band powers, noise-floor estimates, occupancy, peaks, and spectral entropy.
- **Radar:** cross-ambiguity functions, CFAR, clutter cancellation, matched filtering, Doppler processing, SAR/omega-k imaging, persistent CIR tracks, and range/Doppler views.
- **Direction and localization:** MUSIC-style pseudospectra where a coherent array exists, RSSI range estimation, trilateration/multilateration, receiver meshes, and geometry-aware constraints.
- **Multipath and depth:** channel impulse response analysis, bounce-chain construction, terminal reflectors, occupancy grids, reflectivity, silhouette maps, and penetration hypotheses.
- **Super-resolution:** synthetic bandwidth, compressed sensing, CLEAN deconvolution, aperture synthesis, coherent integration, multi-frame super-resolution, and deconvolution helpers.
- **Correlation:** total correlation matrices, high-order correlation organizers, multi-layer correlation, cross-modal and cross-lag analysis, causality/forecast views, and persistent correlation memories.
- **World reconstruction:** dense fields, tomography, point clouds, surface/mesh construction, RF splats, voxel occupancy, persistent world maps, scene exporter, and provenance-colored geometry.
- **Prediction:** kinetic models, rewind/predict overlays, track extrapolation, forecast surfaces, and temporal coherence engines.

These engines are additive. A new source does not need to recreate the whole system; it joins the same snapshot and can participate in existing views.

### C. Biosignal and physiological intake

The current BCI/bio-signal architecture separates genuine neural input from physiological and remote proxy measurements.

#### Genuine neural-compatible paths

- LSL EEG streams.
- BrainFlow-supported boards.
- UDP/TCP EEG packet streams.
- File replay of previously measured EEG.
- Generic ExG streams when classified appropriately.

These sources can be treated as `neural_eeg` or related neural kinds only when they actually carry EEG/ExG-like measured samples.

#### Physiological paths

- rPPG camera vitals.
- Thermal-camera respiration.
- Serial/UART vitals adapters.
- UDP/TCP vitals packets.
- BLE heart-rate devices.
- LSL physiological streams such as ECG, PPG, respiration, EMG, EOG, GSR/EDA, gaze, IMU, temperature, and markers.
- WiFi/CSI, acoustic, Doppler, mmWave/UWB, or other contactless body proxies when the appropriate source exists.

#### Feature extraction

Depending on stream type, the program can compute:

- ECG/PPG inter-beat intervals, heart rate, and HRV metrics.
- Respiration rate and respiration RMS.
- EMG activity and RMS.
- EOG blink events.
- EDA tonic/phasic features.
- fNIRS-style oxygenation indices when supported by stream metadata.
- Gaze fixation/saccade counts.
- IMU/audio/temperature statistics.
- EEG band powers and derived metrics.

#### EEG-derived metrics

For real EEG buffers, the implementation can derive:

- Standard band powers.
- Hjorth activity, mobility, and complexity.
- Spectral entropy.
- Aperiodic/1-f-style slope estimates.
- Signal-quality flags such as flatline, clipping, and high-frequency noise.
- Phase-amplitude coupling metrics where supported.
- Focus/restfulness/mindfulness-style scores.
- Motor-imagery intent confidence where classifier conditions are met.

These are numerical interpretations of measured signals, not semantic thought decoding.

### D. Unified BCI registry

`BCIConnectionRegistry` is the single organized list of live neural/physiological/lifeform connections.

A registry record can include:

- Connection ID.
- Kind/type.
- Label.
- Subject class.
- Transport.
- Source.
- Provenance.
- Data fields.
- First/last seen timestamps.

Connections are organized into neural, physiological, animal/lifeform, markers, and unknown/other families. Stale sources are pruned so the registry describes what is live now rather than what once existed.

The key rule is that a router, Bluetooth adapter, WiFi stream, or relay can **transport** neural data but is not itself a neural sensor. Transport and measurement are separate concepts.

### E. Vitals fusion

`VitalsFusionEngine` stacks physiological measurements across all live channels rather than trusting a single stream.

Its role is to:

- Collect heart-rate and breathing-rate candidates.
- Pool inter-beat interval histories.
- Compute consensus values.
- Report source agreement, spread, and HRV summaries.
- Preserve provenance for each contributing channel.

This is the “cumulative stacking” model: more independent sensors should increase confidence or reveal disagreement, not just add redundant widgets.

### F. Entity, lifeform, and twin systems

The project includes persistent representations for detected or measured lifeforms/entities.

- Entity tracks can combine spatial, temporal, physiological, RF, and behavioral evidence.
- Digital resonance twins store measured signatures and summaries for replay/comparison.
- Lifeform animation uses measured gait/motion/vitals proxies to animate a behavioral representation.
- Animal lifeforms can be registered as sensed lifeforms, but no animal “mind read” is claimed.
- Cross-session merging and persistent world-state systems preserve data where implemented.

These systems model measured signatures. They are not consciousness copies.

### G. World construction and depth-construct imaging

The 3D world is built from layers rather than one monolithic guess.

Important layers include:

- Voxel occupancy/intensity.
- Dense interpolated fields.
- Persistent world maps.
- Receiver/instrument nodes.
- Entity tracks and fixes.
- Range rings and geometry constraints.
- Bounce-chain/depth-construct occupancy.
- Reflectivity and visibility silhouettes.
- Terrain/city/global context.
- Sky and far-field objects.

`BounceChainDepthConstructor` treats multipath taps as successive interaction evidence. With geometry and phase correction, it can build an occupancy-style map where stronger reflection paths and terminal reflectors are candidates for surfaces or penetrated structure. The result remains confidence/provenance-aware and is bounded by aperture, bandwidth, geometry, and noise.

### H. Render surfaces and views

The program has more than one hundred dedicated drawing surfaces. They fall into broad families:

#### Core data and telemetry

- `telemetry`
- `signal`
- `raw`
- `fused`
- `instrument`
- `entities`
- `entitydetail`
- `worldentity`
- `entityarchive`
- `livesources`
- `sessions`
- `intake`
- `provenance`
- `temporal`
- `anomaly`
- `partial`
- `capability`
- `info`
- `atlas`
- `commandcenter`

#### RF/radar/spectrum

- `spectrum_radar`
- `spectrumwave`
- `radar`
- `rangedoppler`
- `hfradar`
- `carrier`
- `rfmap`
- `rfperturb`
- `netspectrum`
- `multispec`
- `multispectral`
- `freqres`
- `xcorrpca`
- `xcorrlag`
- `xcorrmatrix`
- `corrnet`
- `granger`
- `forecast`
- `gbsar`
- `tuner`
- `sigint`
- `remote`

#### World, geometry, and reconstruction

- `scene3d`
- `pointcloud3d`
- `fusedworld3d`
- `trueview3d`
- `liveworld`
- `worldfeed`
- `splat`
- `rfsplat`
- `tomography`
- `tomoview`
- `depthconstruct`
- `subsurface`
- `deepscan`
- `planettomo`
- `geo3d`
- `city3d`
- `terrain3d`
- `planetview`
- `planetmap`
- `planetphysics`
- `planetscan`
- `globalview`
- `realityrender`
- `motion`
- `kinvis`
- `kinetic`
- `kineticprop`

#### Environmental and astronomical

- `observedsky`
- `ionosphere`
- `extsat`
- `earthobs`
- `spaceweather`
- `satscan`
- `satbands`
- `orbsync`
- `aqmesh`
- `seismic`
- `acoustic`
- `vlfelf`
- `oceanmesh`
- `globatmos`
- `goeswatch`
- `geocurrent`

#### BCI, cognition, and physiology

- `bci`
- `bci_real_eeg`
- `bciconnections`
- `neuralband`
- `medical`
- `mindproxy`
- `aimind`
- `resonance`
- `nsessreplay`
- `bleview`
- `univision`
- `xmodal`

#### Organization and AI

- `overseer`
- `sight`
- `fusedcanvas`
- `layerschema`
- `layercorr`
- `emitgraph`
- `spatialxref`
- `instrbus`
- `receivers`
- `worldreplay`
- `projection`

This inventory is why the automated check enumerates `_draw_*` methods instead of hard-coding only a few windows.

### I. Dashboard interaction model

The main dashboard is no longer treated as one fixed-size figure. It supports:

- Enlarged virtual layout.
- Vertical scroll viewport.
- Native navigation.
- Outer tab pages.
- Dedicated pop-outs.
- Dynamic rails and variable definitions.
- Focus/occlusion-aware paint scheduling.
- First-paint rasterization.
- Snapshot signature checks to avoid redundant redraw.

The objective is a dense but readable instrument panel, not a stripped-down demo.

### J. Variables and definitions rail

Recent UI work adds a rail to dashboards/detail surfaces that explains live variables and definitions. It is designed to:

- Fit measured column space.
- Shrink or split columns instead of clipping.
- Show live/dormant totals.
- Ellipsise definitions honestly rather than dropping values.
- Toggle quickly through `Alt+R` or related controls depending on surface.
- Exist on detail modes, instrument mesh, matplotlib world, and PyVista world where implemented.

This matters because N.E.P.A. exposes many technical metrics; without local definitions the UI becomes unreadable.

---

## Full runtime flow — expanded

A single successful frame can be understood as:

1. **Poll sources**
   - Native API calls, sockets, serial streams, LSL pulls, packet listeners, optional monitor adapters, and public feed readers gather data.

2. **Normalize packets**
   - Parsers classify payloads as EEG, vitals, marker, network, RF, or unknown.
   - Malformed input is ignored or recorded as failed rather than converted into plausible-looking values.

3. **Update histories**
   - Ring buffers accumulate fixed-size windows for EEG, vitals, CSI, spectrum, motion, and other time series.

4. **Compute features**
   - DSP engines derive band powers, heart/breathing rates, HRV, spectral entropy, CIR taps, Doppler, correlation, occupancy, and other features.

5. **Register connections**
   - The BCI registry and related registries update live source records and remove stale records.

6. **Fuse state**
   - `MultiAgentWirelessBCIFuser` merges fields into a shared frame and updates world/entity/twin state.

7. **Cross-check and label**
   - Provenance fields, confidence scores, unavailable states, and inferred labels are attached.

8. **Publish to consumers**
   - Dashboard, detail windows, rails, overseer, world viewers, exporters, and test harnesses consume the same frame.

9. **Draw**
   - Each active surface renders only what its snapshot supports. A window should draw content or an explicit unavailable state immediately.

10. **Sleep/schedule**
   - Heavy work is cadence-gated or moved off hot paths where possible; repaint can pause while data workers continue.

---

## How the BCI works — full signal path

### Step 1: Find a real source

The BCI layer can discover or accept streams through:

- BrainFlow board adapters.
- LSL stream resolution.
- UDP/TCP packet listeners.
- Serial/UART adapters.
- BLE heart-rate/profile adapters.
- File replay.
- Camera-based rPPG and thermal sources.
- RF/CSI-derived physiological channels.

Each source is classified by transport and measurement type. The source type determines what it is allowed to claim.

### Step 2: Accumulate samples

Streams maintain bounded windows, usually several seconds long. Windows are used for:

- Spectral estimates.
- Peak detection.
- Inter-beat intervals.
- Blink/motion features.
- Quality metrics.
- Classifier features.
- Trend/history display.

Modern implementations use ring buffers and growth checks so unchanged windows are not repeatedly reprocessed.

### Step 3: Extract features

Examples:

- EEG → PSD, bands, entropy, Hjorth parameters, SQI, PAC, intent confidence.
- ECG/PPG → beats, intervals, HR, RMSSD/SDNN-style HRV.
- Respiration → breath peaks/rate/RMS.
- EMG → RMS/activity.
- EOG → blink-like events.
- EDA/GSR → tonic/phasic features.
- rPPG → optical pulse waveform.
- Thermal → respiration-related intensity oscillation.
- RF/CSI → motion/breathing/vitals proxies.

### Step 4: Classify and label

The BCI registry assigns a kind such as:

- `neural_eeg`
- `neural_exg`
- `neural_meg`
- `neural_fnirs`
- `physiological_*`
- `animal_lifeform`
- `markers`
- `lsl_*`

A transport like `udp` or `bluetooth` does not by itself make a source neural. Only the stream content does.

### Step 5: Fuse and present

Derived fields move into the fusion frame and appear in:

- BCI tab.
- Real-EEG tab.
- BCI connection registry.
- Neural-band views.
- Medical/vitals surfaces.
- Variables rail.
- Overseer sensory coverage.
- Entity/twin state where appropriate.

### Step 6: Preserve the boundary

The output can say:

- “EEG stream live”
- “alpha power elevated”
- “motor-imagery confidence = X”
- “heart-rate consensus = Y”
- “RF breathing proxy = Z”
- “no neural sensor connected”

It should not say:

- “the user is thinking this sentence”
- “the router read a mind”
- “intent is confirmed”
- “a person’s consciousness was copied”

---

## The goal decomposed into engineering objectives

The program goal can be decomposed into eight concrete objectives.

### Objective 1 — Universal instrument ingestion

Every reachable device should become a typed stream. Auto-detection should cover direct hardware, network adapters, serial paths, forwarded streams, public feeds, and embedded monitor processes.

### Objective 2 — Maximum-accuracy reconstruction

All usable measurements should improve the spatial/temporal model. Accuracy must be bounded by real sensor resolution, calibration, geometry, bandwidth, noise, and cross-validation — not by decorative resolution settings.

### Objective 3 — Persistent world memory

The system should accumulate a persistent map/history so reality is not redrawn from scratch every frame. Predicted or rewound states remain labeled rather than replacing measured present state.

### Objective 4 — Fully navigable scene

The user should be able to move through the reconstructed environment in 3D, inspect entities/instruments, and choose between portable and GPU backends. Navigation must remain responsive enough to be usable.

### Objective 5 — Legitimate BCI and physiology

The BCI layer should support real neural hardware and many physiological transports. RF-derived methods should maximize contactless physiological awareness while never pretending to decode thought content.

### Objective 6 — AI-overseer situational awareness

The overseer should understand what is live, what is missing, what changed, and what deserves attention. It should recommend based on evidence and preserve uncertainty.

### Objective 7 — Auditable UI

Every visible value should have a definition, provenance, and quality interpretation. Blank windows and unexplained numbers are both failures.

### Objective 8 — Scalable deployment

The architecture should grow from a laptop to multiple nodes and specialized hardware without replacing its core fusion model.

---

## What is currently real versus aspirational

### Real now in code

- Monolithic runtime and launcher.
- Many sensing/DSP/rendering engines.
- BCI registry and physiological intake.
- Embedded Boxmon and CS pages.
- 3D matplotlib and optional PyVista world paths.
- Dedicated detail windows and rails.
- Provenance labels and self-tests.
- Depth-construct and world-map subsystems.
- Reality-renderer subprocess.
- Automated raster-buffer render checks.

### Real only with attached hardware/feeds

- Genuine EEG/MEG/fNIRS metrics.
- Coherent DoA.
- High-quality passive radar.
- mmWave/UWB/thermal/contactless vitals.
- Multi-node trilateration.
- Rich public/environmental overlays.
- High-speed GPU reconstruction.

### Aspirational/deployment-scale

- A planetary sensor mesh.
- Continuous global coverage.
- High-fidelity reconstruction at all scales.
- Persistent distributed world memory across many nodes.
- Humanitarian alerting at national scale.

### Never claimed honestly

- Literal remote thought decoding.
- Mind copying or reanimation.
- Perfect 1:1 universe replication.
- Seeing through all materials.
- Bypassing physical bandwidth/aperture/noise limits.

---

## Bottom line

N.E.P.A. is best understood as a **maximum-honesty sensory operating system for signal-space**. It tries to turn every reachable instrument into one coherent, inspectable, navigable model of the measured world. It does not pretend that router WiFi gives it omniscience. It builds the strongest truthful reconstruction possible from the sensors actually present, labels every level of certainty, and keeps the interface oriented toward the goal: a real, navigable, continuously improving picture of reality.