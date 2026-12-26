# N.E.P.A. — About, Architecture, and Verification

## Executive summary

**N.E.P.A.** — Network Environmental Perception & Analysis — is a single-file Python platform for fusing network, RF, radar, environmental, physiological, and BCI-adjacent measurements into a provenance-aware model of the sensed world. It renders that model through a live dashboard, a large family of dedicated detail windows, embedded Boxmon/CS pages, a portable matplotlib fly-through world, an optional PyVista/VTK GPU world, and a dedicated pyglet/OpenGL reality-rendering subprocess.

The project is deliberately monolithic: `N.E.P.A.py` is the runnable system. `run_nepa.py` is the preferred launcher because it imports the monolith through Python's module machinery, enabling bytecode caching and providing startup diagnostics. The only other file the runtime needs beside it is `_nepa_3d_worker.py` — an isolated-directory import test (temp dir containing only these three files) passes cleanly, confirming everything else is embedded, auto-installed, or regenerated. All dev/patch/verify tooling is archived under `_dev/`; the project root holds runtime files, docs, and live app state.

Current source snapshot:

- `N.E.P.A.py`: approximately **17.0 MB / 288,692 lines**
- `_nepa_3d_worker.py`: required sibling — the v537 off-process 3D rasterizer imported at runtime; itself fully self-contained
- `run_nepa.py`: generated/self-synchronizing launcher
- Renderer mode: `_NEPA_SIM_RENDER_MODE`
- Reality renderer class: `RealityRenderer`
- Main fusion class: `MultiAgentWirelessBCIFuser`
- Main overseer class: `GlobalAIOverseer`
- Main matplotlib world: `World3DViewer`
- Detail-window host: `DetailTabWindow`
- Instrument view: `InstrumentMeshViewer`
- Embedded Boxmon host: `_NepaBoxmonTab`

The governing rule is unchanged and non-negotiable:

> **NO FALSE DATA, EVER.**  
> If a value was not measured, its label must say exactly what it is: inferred, estimated, simulated, proxy, predicted, rewound, penetration-limited, unavailable, or assumption-only.

---

## 1. What N.E.P.A. is doing

N.E.P.A. converts many partial, noisy sensor streams into one coherent state and then makes that state inspectable.

At a high level, it performs six jobs:

1. **Discover instruments and feeds**
   - Detect network interfaces, WiFi/AP data, process/device inventory, GPS/NTP availability, serial/network adapters, optional SDR libraries, LSL/BrainFlow sources, GPU/VTK support, and other reachable inputs.

2. **Acquire measurements**
   - Pull real data first. Only after real acquisition fails may an engine use a clearly labeled estimate, simulation, or unavailable state.

3. **Extract physical features**
   - Convert raw streams into CSI histories, spectra, Doppler, range estimates, bearings, device identities, motion indicators, physiological proxies, entity tracks, and environmental channels.

4. **Fuse and organize evidence**
   - Combine measurements into a central snapshot with confidence, provenance, spatial structure, temporal history, and cross-source correlation.

5. **Render and expose the result**
   - Draw dashboards, telemetry terminals, charts, maps, voxel fields, world views, instrument views, and overseer reports.

6. **Audit and preserve honesty**
   - Keep synthetic values visibly synthetic, prevent missing instruments from becoming fake live data, and verify that render surfaces actually rasterize.

---

## 2. Current architecture

### 2.1 Monolith and launcher

`N.E.P.A.py` contains the application. `run_nepa.py` exists to avoid repeatedly compiling the entire monolith as a script. It sets `sys.argv`, marks `_NEPA_VIA_LAUNCHER`, creates a module spec for `N.E.P.A.py`, and executes it as `__main__`.

Benefits:

- Bytecode cache engagement.
- Boot spinner and import diagnostics.
- Optional import timing via `NEPA_IMPORT_PROFILE=1`.
- Better managed-environment handling.

Direct execution still works:

```powershell
python N.E.P.A.py
```

Recommended launch:

```powershell
python run_nepa.py
```

### 2.2 Dependency provisioning

`_nepa_bootstrap_deps()` installs or repairs missing dependencies when permitted. It distinguishes required modules from optional modules, handles managed Python environments, and can repair version-broken packages such as `tokenizers>=1.0`.

Important controls:

- `NEPA_NO_AUTOINSTALL=1` disables auto-install.
- `NEPA_INSTALL_OPTIONAL=0` restores warn-only behavior.
- Optional heavy imports remain optional; the monolith should continue operating with graceful degradation.

### 2.3 Central fusion

`MultiAgentWirelessBCIFuser` is the primary integration point. It collects the outputs of sensing, network, physiological, environmental, BCI, and reconstruction engines and publishes the live frame/snapshot consumed by UI and overseer components.

The fusion contract is not just a list of numbers. It carries:

- Measurement values.
- Provenance labels.
- Confidence and quality fields.
- Spatial grids/voxel fields.
- Entity and fix records.
- Histories.
- Optional engine outputs.
- Coverage/absence information.

### 2.4 Overseer

`GlobalAIOverseer` wraps the CS-derived consciousness/integration core and consumes the fused state. It produces:

- Awareness/integration metrics.
- Sensory coverage.
- Recent decisions.
- Recommended actions.
- Overseer reports and live status surfaces.

“Consciousness” in this context is a technical score over integrated information and internal state, not a claim of sentience.

### 2.5 Rendering

N.E.P.A. deliberately uses multiple rendering paths:

- Matplotlib/TkAgg for portable dashboards and analytical windows.
- Matplotlib 3D for a fly-through world.
- PyVista/VTK for GPU-accelerated voxel scenes when available.
- pyglet/OpenGL for the standalone reality renderer.
- Native Win32 window embedding for the external GNA/Boxmon GUI.

---

## 3. The 2026 renderer/UI correction series

A significant portion of recent work fixed blank screens and incorrect assumptions about when a window had actually rendered.

### 3.1 Outer Notebook blank-dashboard defect

The first tabbed-UI implementation attempted to pack existing TkAgg dashboard widgets inside a `ttk.Notebook` page using `pack(in_=...)`. Tk could report the widgets as managed even though the Notebook did not own their visual clipping path, leaving the dashboard page gray/blank.

The current design keeps the original dashboard, toolbar, and navigation widgets in their original parent. The outer Notebook is used as a tab strip and page host. Selecting Boxmon or CS hides the original widgets; returning to the dashboard restores them.

Invariant:

- Do not reparent pre-existing Tk widgets into a `ttk.Notebook` page unless they are actually created as descendants of that Notebook.

### 3.2 Boxmon child-process attach defect

`run_nepa.py --boxmon` may relaunch into a managed Python environment. The actual GNA Tracer window can therefore belong to a child or grandchild PID, not the process originally stored in `self.process.pid`.

`_NepaBoxmonTab` now:

- Enumerates the descendant process tree through Toolhelp32.
- Enumerates owned top-level windows.
- Selects the largest visible `GNA Tracer*` window with a menu.
- Reparents it into the tab page.
- Tracks the attached HWND and process.
- Cleans up descendant windows/processes on closure.

This fixed the case where the Boxmon monitor launched successfully but appeared as an external window.

### 3.3 First-paint black-slate defect

Several viewers previously called `_draw(0)` before `show()` but did not force the Agg canvas to rasterize. If the window then lost focus or became occluded, the animation timer could pause before the first real frame was drawn, leaving a black/dark window with artists created but no pixels.

The current invariant for matplotlib pop-outs is:

```python
self._draw(0)
self._fig.canvas.draw()
self._fig.show()
```

This applies to the detail window, instrument mesh viewer, and matplotlib world path.

### 3.4 PyVista voxel truth-value defect

The GPU world path previously selected voxel input with an expression equivalent to:

```python
snapshot_array or fallback
```

That is unsafe for NumPy arrays because multi-element arrays have ambiguous truth value. The refresh callback could abort before scene actors were added.

The corrected order is:

1. `snap["fused_voxel"]`
2. `snap["voxel"]`
3. `self.fuser.voxel_grid`

Each step uses an explicit `is None` check.

### 3.5 Optional-field render hardening

The broad detail audit exposed several assumptions that could abort a first frame:

- Ground-truth entries without `id`.
- Fix records with voxel coordinates but no `x`/`y`.
- Per-instrument grids that are 2-D rather than 3-D.
- Fused/raw node dictionaries missing optional `rssi`/`range_m` fields.
- `_spectrum_wf_history` being `None` rather than an empty list.

These are now guarded so malformed optional entries are skipped or normalized instead of killing the entire draw.

### 3.6 Pop-out "Not Responding" starvation defect

The most severe UI defect was windows ghosting as "Not Responding" shortly after launch. Profiling showed a single `tk.update()` call spinning for minutes inside glyph rasterization — not a slow frame, a permanently starved event queue.

Root cause chain:

1. `FuncAnimation` fires every interval (~250 ms) and its `_post_draw` calls `canvas.draw_idle()` **unconditionally every tick** — even when the `_draw` handler early-returns because the snapshot signature is unchanged or a shared draw slot is denied.
2. Each `draw_idle` re-rasterizes the whole figure. Heavy views (e.g. `bci` with ~60 individual `ax.text` calls plus the variables rail) cost ~0.5–0.8 s per raster.
3. `tk.update()` and Tk's mainloop return only when the event queue is *momentarily* empty. When raster time exceeds the tick interval, a new idle-draw is always pending — the queue never drains, the thread never returns to `GetMessage`, and Windows' `IsHungAppWindow` ghosts the window.
4. An independent amplifier: the variables rail rendered up to ~640 definition rows as native `fig.text` at ~5–30 ms per line — up to ~18 s inside a single Tk callback.

The fix, applied to every pop-out canvas via `_nepa_responsive_canvas()`:

- `draw_idle` is dirty-gated — a tick that rebuilt nothing costs ~0 instead of a full re-raster.
- `draw` is timed; the shared draw-slot stamp (`_NEPA_GUI_DRAW_STAMP`) moved to raster **end** so the inter-window gap covers real raster cost, not just the cheap artist rebuild.
- The animation interval adapts to ~1.4× measured raster time, guaranteeing the queue drains.
- `_nepa_prime` bypasses the draw slot for the first paint so rapid-succession launches still rasterize frame one.
- The variables rail is a PIL-rendered cached `AxesImage` (`_nepa_rail_image`) — hundreds of glyph rasterizations collapse into one image blit.
- Lifecycle repair: `_nepa_popout_alive`/`_nepa_popout_raise` detect closed windows so re-clicking a button relaunches instead of silently doing nothing; `FocusOut` no longer freezes visible-but-unfocused windows; the `<Visibility>` handler compares the integer state correctly; dead PyVista plotters fall back to matplotlib.

Verified: 113/113 pop-out windows healthy in real TkAgg windows (`IsHungAppWindow` clean, non-background pixels, worst draw 687 ms down from a ~10-minute hang on `bci`).

### 3.7 Tab-bar coverage defect

An audit of the `_tabs` registry against every launchable kind found **105 buttons for 113 launchable views**. `aimind`, `atlas`, `bci_real_eeg`, `commandcenter`, `mindproxy`, `realityrender`, and `spectrumwave` had no button — and three were unreachable by keyboard too, because their `elif key ==` handlers were shadowed by earlier bindings (`r`→rotation toggle, `p`→pause, `M`→multispectral).

The tab-bar registry is now maintained as an invariant: every `DetailTabWindow._draw_*` kind plus `world`/`instruments` must have a `_tabs` entry and a `_TAB_GROUPS` membership. `entitydetail` is the sole intentional exception — its windows are per-entity-keyed (`entitydetail:<ekey>`) and opened by `_open_entity_windows`, not by a static button. Both button loops (native Tk strip and mpl fallback) were widened to 19 columns so 112 buttons still fit six rows without clipping the plot grid.

### 3.8 Log-scaled field overlays with no size reference

The fused 3D world view paints dense-field cells and depth-construct occupancy onto a log-compressed ground plane. A ~10 m real field read visually as a ~10⁵ m landmass with no cue to its true size. Each painted field now carries a dashed bounding box and a real-metre span label computed before the log remap (`FIELD ~ 5.0x5.0 m est (cells · grid 12 m)`), so the display states what the field actually measures.

### 3.9 Live button-sweep and destroy-race fixes (v553/v554)

A full live audit exercised all 114 rail buttons through real-cursor Win32 input (`_dev/_exercise_tabs.py`; `BM_CLICK`/posted clicks do not fire `tk.Button` handlers — the harness uses `SetCursorPos`+`mouse_event` against a topmost-pinned `Figure 1`).

Defects found and fixed:

- **Orphan `after` timers survived `destroy()`** — the `_bind_window_active` watchdog rescheduled via `top.after(...)`; interpreter-scoped timers outlived their toplevel, fired dead Tcl commands (`invalid command name "..._watch"`), and most likely caused the observed fatal `PyEval_RestoreThread` NULL-tstate crash on pop-out close (the `spatialxref` button). The after-id is now tracked and cancelled on `<Destroy>`; the crash button passes cleanly.
- **`vtkOpenGLTexture "No scalar values found for texture input!"` spammed ~20×/s** from pyvista's empty-scalar widget textures (checkbox button + label actors), flooding both stderr and the bridged app log. `vtkObject.GlobalWarningDisplayOff()` after plotter creation silences VTK diagnostics; Python-side try/except still catches real failures.
- **Per-frame artist costs**: the heatmap's 64 `Rectangle` artists became a single `PolyCollection`; churning in-axes captions converted to `_pil_text` proxies. `ax_heatmap:Rectangle`/`Text` dropped off the top-offender list.
- **Enrichment thread ran `reconstruct_surface` back-to-back** under the latest-wins scheduler; a min-interval throttle at the callsite cut busy time ~12 s → ~5 s per minute.
- **mpl destroy trace-race** (`_window_dpi.trace_remove` TclError) and unraisable `__del__` noise on pop-out close — guarded.

Result: 34 pop-out launches opened and closed cleanly, 79 buttons route to in-window actions (still exercised), 1 late-closing pop-out (`instrbus` ignores WM_CLOSE while its first draw blocks the GIL), zero Tcl noise, zero fatal errors, memory stable ~1.6 GB under open/close churn. Residual cosmetic noise: a matplotlib `TimerTk` orphan line on some closes; Open3D PoissonRecon "bad average roots" numerical warnings (harmless).

### 3.10 Scroll-back replay: LIVE-return pills and glitch fixes (v555)

Every scroll-back panel on the dashboard (`phist` JPEG ring: 3d/heat/vit/bci/diag; `imhist` frame ring: amp/holo/vox/comp; delayed-live windows: waterfall + doppler spectrogram — 11 surfaces) got stuck in replay once wheeled back: offsets could only return one wheel notch at a time (~6 frames), so a pinned offset showed `<< REPLAY -885s` with no way back to live. Defects found and fixed:

- **No return-to-live UI** — a gold `▶ LIVE` pill now renders at a replaying panel's top-right (`_livebtn_make`/`_livebtn_sync`/`_on_dash_click`); a **double-click** anywhere on the panel also jumps to live (`_jump_panel_live`). Pills are appended after the `rep_*` overlays in dyn order (zorder 10001) and self-heal after an axes `cla()`.
- **Recording froze during replay** — `if not any(_phist_off.values())` paused the ring while any offset was active, so frozen timestamps aged forever (`-885s` runaway). The ring now records continuously; offsets index from the newest entry (delayed-live semantics).
- **Per-frame flicker** — `_phist_apply` re-decoded the JPEG + `set_data` every frame, churning the axes content signature → full re-composite every frame. A decode cache keyed `(offset, ts, age_sec, span)` re-renders ~1×/sec.
- **"Filler image" look** — two causes: replay snapshots were JPEG quality 55 (now 72), and the doppler `Enlace estable` annotation described *live* flatness while a *past* frame showed (annotation now hidden during replay).
- **Axes3D pill** — `ax3d.text()` needs 3-D coords, so the 3D panel's pill silently never existed; it is now a figure Text parented to `ax3d.transAxes` (cla()-proof, draws above `rep_3d`).
- **Hitbox** — `Text.contains()` covers glyphs only; clicks get an expanded-rect fallback. `_jump_panel_live` skips work + logging when nothing was in replay.
- **Transition audit** — `[UI] LIVE pill <key>: shown/hidden` + `[UI] LIVE: replay cleared on <key>` log lines record enter/exit (one per state change).

Verified live (own instrumented instance): wheel-up on heat/dop/wf/3d → `pill <k>: shown` in the log + gold pill rendered → single click on the pill or double-click on the panel → `replay cleared on <k>` + pill hidden → live feed resumes. Pop-out windows (`DetailTabWindow`) use a separate identity-anchored registry rail with scrollbar + `End`=live — unchanged.

### 3.11 Manual-blit draw-order audit (v556)

`_composite_frame` draws each axes' dyn artists in **append order** (`artist.draw(renderer)`), not mpl zorder. Two inversions were making content invisible on every fast frame:

- **`ax_heatmap`**: the opaque `hm_bars` PolyCollection was appended *after* `hm_snap` (the amplitude line) and the PIL overlay → pink bars painted over the line and the "uniform subcarrier field" caption ~always; the line only surfaced on rare full `ax.draw()` paths. Reordered bars → line → overlay.
- **`ax_img_voxel`**: `vox_im` was appended *after* the 4 blob ellipses and `vox_rings` → image covered them. Reordered image → rings/ellipses → rx/gt scatter → overlay.
- **Latent**: `_pa_ensure` rebuilt `self._dyn` after `cla()` without resetting `_dyn_groups`/`_dyn_groups_len` — a same-length rebuild would keep drawing dead artist objects (groups only rebuild on length change). Now resets both.

All 18 dyn append sites audited; the other 8 axes were already correctly ordered (image → lines → text → scrollbar → rep_* → pill). Verified live: continuous cyan line across the heatmap's pink bars, 98% column coverage.

### 3.12 Missing X/Y ticks and axis labels (v557)

All 2-D dashboard panels rendered titles but no tick marks, tick values, axis labels, or spines. Root cause: the pre-data INITIALIZING path calls `cla()` + `axis('off')` on every 2-D axes; `cla()` resets `axison` but the explicit `axis('off')` persists, and `_pa_ensure` never re-enabled it. `axison=False` suppresses all axis furniture (titles render regardless — which is why only titles survived). The 3-D panel kept ticks because its init branch never calls `axis('off')`. Fix: `set_axis_on()` inside `_static_deco` (covers six panels) + holo/voxel; `ax_bci`/`ax_diag` stay axis-off intentionally (own gauges / full-bleed text bitmap). `_hm_ylim` was also added to `_static_sig` so a y-scale change recaptures the frozen background instead of leaving stale tick values. Verified live: heatmap shows 0.00–0.30 y-ticks + 0–60 x-ticks, waterfall shows the "Subcarrier" y-label + values.

### 3.13 GPU world field unreadable + stale-black window (v558)

The measured voxel field in "N.E.P.A. — 3D WORLD (GPU)" rendered as a massive dark-purple voxelated mass, off-centre and clipped. Root causes: (1) the field was drawn as a single `threshold(0.45*max)` surface at uniform opacity — everything below the cutoff dropped, interior structure invisible; (2) `_pv_frame_home` used a fixed offset from grid centre, so an off-centre measured extent rendered clipped; (3) the auto-expand counted the FIRST sight of far-shell content as "growth" and yanked the camera out on every open, shrinking the field to a speck; (4) on some boots the GL framebuffer stayed black until any scene rebuild re-uploaded actor state — a converged field produces a stable fingerprint, so no rebuild ever came (pressing `v` revived it instantly).

Fixes: the field now renders as **nested iso-shells** — `grid.threshold()` at (0.16/0.40/0.70)·vmax with opacity (0.14/0.30/0.85) and per-shell `clim`, so the faint halo, mid layer and bright core are all visible at once (a `pyvista add_volume` volumetric path was tried first but rendered a black box on this driver's GL context across all mappers — plain mesh iso-shells are deterministic and still 100% measured data). Framing fits the measured bounding box (`_pv_field_cen`/`_pv_field_ext`) with halo margin instead of a fixed offset. Auto-expand now baselines on first sight and only fires on genuine new reach (>8%); the first build frames the field, with V/1–5 reaching the shell. The fingerprint gate rebuilds every ~8 s even when unchanged and bypasses the shared draw-slot after 15 s of starvation, so the window self-heals under boot load. Verified live: window opens on a readable layered field, `VIEW FAR | 77 far objects` intact.

### 3.14 Far map honesty + the black-window root cause (v559)

The GPU world's FAR view previously read as a squished constellation: the distance ceiling `_FAR_MAX_M` (3.2 Mly) sat below the deepest catalog object (M87, 53 Mly), so every deep-sky object past the ceiling clamped to an identical outer radius — M81, M51, M64, M101, M104 and M87 literally stacked — and the sky engine silently dropped every below-horizon object, so half the real catalog was absent.

The far map is now an honest powers-of-ten layout: the log-radial ceiling adapts to the actual deepest object (nothing ever clamps; radius is strictly monotone in true distance), faint labelled ruler rings mark every populated distance decade, and below-horizon catalog objects render as a dimmed group (real positions, honestly marked) instead of vanishing. Labels prioritize brightest-by-magnitude with a 96-label budget, so stars carry names. HUD reports `VIEW FAR | N far objects (M below-horizon dim) | log-radial TRUE-ORDER | decade rings`. `r` re-frames whichever map is active (field or shell).

Separately, the intermittent pure-black GPU window was finally root-caused: **timer-driven `Render()` calls draw to a back buffer that never swaps on this GL driver — only renders dispatched inside VTK's Win32 WndProc (WM_PAINT, real input) present to screen.** Instrumentation showed healthy rebuilds, correct camera state, and zero exceptions on a black window; a synthetic `SendMessageW(WM_PAINT)` presents it instantly while posted key events do not. The fix nudges a real paint (`InvalidateRect` + `SendMessageW WM_PAINT` on the render HWND) every ~4 s from `_pv_tick`, which also keeps idle frames live. Rebuild/tick exceptions — previously swallowed to `log.debug` (filtered) — now log at warning level.

---

### 3.15 Real-CSI ingest routing fixed (v560)

The body-sensing stack (ESP32/Nexmon CSI ingest, micro-Doppler, CSI vitals, pose/person detection) existed end-to-end but three bugs silently downgraded real CSI streams to the `netsh_wlan` fallback: `CSI_DATA` text frames were parsed as int16 garbage by the nexmon reader, an async slow-probe stomped the method label every ~10th frame, and per-frame polling overwrote it to `netsh_wlan` on every empty-packet poll. All three are fixed — UDP-sourced CSI now holds its real method (`esp32_udp`/`nexmon_udp`/`espectre_stream`) for the life of the stream. Verified live: real-format ESP32 frames flip the dashboard to `REAL RF ... via esp32_udp · REAL vitals/pose/BCI (CSI sensor)` with the breathing band resolved in Micro-Doppler. A stock Windows WiFi driver physically cannot emit per-subcarrier CSI — real CSI needs an ESP32-CSI node, Nexmon radio, or mmWave radar attached to the already-listening UDP lanes (:5500/:6969).

---

---

## 4. Rendering stack in detail

### 4.1 Main dashboard

The main dashboard is a scrollable, enlarged Tk/matplotlib workspace with native navigation, overlays, controls, and the outer Notebook tab host. It remains a normal packed Tk layout; the Notebook does not own its canvas.

Recent work added:

- Native navigation controls.
- Scrollable enlarged layout.
- Dashboard hide/restore behavior for outer tabs.
- First-paint guarantees for pop-outs.
- Snapshot fingerprints to reduce redundant redraw.
- Occlusion/focus-aware repaint pausing.
- Persistent artist/blit optimizations in the hot path.

### 4.2 `DetailTabWindow`

`DetailTabWindow` hosts dedicated analytical renderers. It supports telemetry-like tab families and dedicated views for specific subsystems.

Current guarantees:

- The first frame is rasterized before `show()` (`_nepa_prime` bypasses the shared draw slot for it).
- The canvas is wrapped by `_nepa_responsive_canvas`: dirty-gated `draw_idle`, timed raster, adaptive animation interval.
- The variables rail is a PIL-cached `AxesImage`, not hundreds of live `fig.text` artists.
- Missing optional data should produce a clear empty/awaiting state rather than a traceback.
- A canvas buffer check is used in automated tests to detect genuinely blank output.
- Renderer-error text is treated as a failure in audits, not as visible content.
- Close/relaunch is correct: the owning `_detail_tabs` entry is dropped on window close so the button relaunches rather than pointing at a dead figure.

### 4.3 `InstrumentMeshViewer`

The per-instrument window draws measured grids, instrument/sensor context, fix metadata, and side information. It supports 2-D and 3-D grids:

- `ndim >= 3` may be projected with `max(axis=2)`.
- 2-D grids render directly.
- Malformed fix entries are skipped safely.
- Fix metadata uses `.get()` fallbacks for optional fields.

### 4.4 `World3DViewer` — matplotlib fly-through

The portable world view draws:

- Voxel field/scene geometry.
- Receiver/instrument nodes.
- Entities and fixes.
- Range rings and room bounds.
- Ground-truth markers when available.
- Labels and a persistent variables rail.
- Real-metre field-size annotations: dense-field and depth-construct overlays get a dashed bounding box and span label computed before the log-space remap.
- Navigation and scale information.

Controls include WASD movement, Q/E or vertical controls, arrow-key look, mouse orbit/zoom, and reset/follow/scale behavior depending on the current implementation state.

This path is portable and is the fallback when PyVista/VTK is unavailable.

### 4.5 `World3DViewer` — PyVista/VTK GPU path

When PyVista is available and `NEPA_NO_PYVISTA` is not set, the GPU world path:

- Builds voxel geometry from fused/voxel/fuser data.
- Adds scene meshes, labels, variable text, beacons, and related actors.
- Registers timer callbacks through `add_timer_event` or a compatible legacy callback.
- Polls keyboard state for navigation.
- Calls `render()` and `show()`.

The recent fake-backend audit verified the scene reaches mesh creation, text creation, render, timer, and show calls.

### 4.6 `RealityRenderer` — pyglet/OpenGL subprocess

The old embedded verbatim `Simulation.py` region was replaced. The current `_NEPA_SIM_RENDER_MODE` block contains a purpose-built `RealityRenderer` region at the end of the monolith.

Launch shape:

```powershell
python run_nepa.py --sim-render nepa_reality_map.json
```

Characteristics:

- Separate subprocess because GUI event loops cannot safely share one main thread.
- Loads a parent-exported measured map.
- Draws the measured environment with provenance-aware presentation.
- Can hot-reload the map when the parent writes a newer export.
- Does not execute unrelated simulation/chemistry/physics reference code during normal N.E.P.A. launches.

---

## 5. Sensing and feature extraction

### 5.1 WiFi/CSI

N.E.P.A. includes real parsing paths for CSI-like data, including Nexmon-style packets and ESP32 CSI streams where available. Depending on the source, it can extract:

- Amplitude.
- Phase.
- Subcarrier histories.
- RSSI and metadata.
- Motion-sensitive variation.
- Time-series features for downstream engines.

CSI quality is hardware-gated. Ordinary WiFi RSSI cannot provide the same spatial resolution or phase information as a true CSI source.

### 5.2 Passive radar and RF imaging

Implemented paths include or have included:

- Cross-ambiguity processing.
- CFAR detection.
- ECA/Wiener-style clutter cancellation.
- MUSIC direction-of-arrival.
- Holographic/SAR imaging.
- omega-k/range-migration processing.
- Micro-Doppler and carrier tracking.
- Range-resolution accounting.

These algorithms are implemented with honest assumptions about available channels. For example, MUSIC direction finding requires a coherent multi-channel geometry; a single ordinary receiver cannot be claimed to produce a true bearing.

### 5.3 Spectrum organization

The system organizes spectrum-derived information across bands, emitters, identities, histories, and correlation layers. It can expose:

- Band surveys.
- Waterfalls.
- Emitter fingerprints.
- Co-occurrence relationships.
- Spectrum-as-light visualizations.
- Spectrum sonification.
- Multi-layer correlation metrics.

### 5.4 Network and device discovery

N.E.P.A. and the embedded Boxmon paths gather network intelligence from reachable sources:

- ARP and host inventories.
- WiFi access points/clients.
- Process/socket relationships.
- Packet-level observations where capture permissions and dependencies allow.
- Service/protocol fingerprints.
- GeoIP/enrichment where configured.
- Device behavior and periodicity.

The `NetworkLocationEngine`/Boxmon-related paths can estimate device locations or confidence regions from RSSI and multilateration when enough geometry exists. A single antenna is not treated as a magic geolocator.

### 5.5 Environmental and astronomical feeds

The platform can incorporate public and local data such as:

- Planet/map/terrain/building layers.
- Satellite and aircraft feeds.
- Weather/seismic/ionospheric/environmental channels.
- Star/sky catalogs with time-delay labeling.
- GPS/GNSS and NTP time discipline.

Public astronomy data is real data, but it is explicitly not the same as N.E.P.A. actively scanning the universe.

---

## 6. BCI architecture

### 6.1 Scope

The BCI layer covers:

- Real EEG/physiological hardware.
- BrainFlow and LSL integrations.
- Serial/network/Bluetooth-style adapters.
- EEG-derived metrics.
- RF/CSI physiological proxies.
- Unified connection discovery and registry.

It is not a thought-reading system.

### 6.2 `WirelessBCIEngine`

The wireless/RF-derived BCI path computes signal features from CSI-like or related time-series data. Implemented or documented capabilities include:

- Welch PSD.
- Band-power extraction.
- Relative/absolute band distribution.
- ICA-style processing when optional dependencies exist.
- Covariance features.
- Riemannian-style distance/classification.
- Motor-intent class confidence.
- Mindfulness/restfulness-style derived scores.

These outputs depend on the quality and physical meaning of the incoming signal. RF-derived cognitive labels remain indirect.

### 6.3 EEG and LSL processors

Recent additions expanded LSL/bio-stream handling and EEG-derived metrics. Depending on stream availability, the system can process:

- EEG band powers and derived states.
- ECG heart-rate/HRV features.
- EOG/EMG/respiration and related channels.
- Multi-stream monitoring.
- Signal-quality and history buffers.
- Remote or forwarded EEG processing paths.

### 6.4 Unified BCI connection registry

The BCI connection architecture accepts multiple kinds of sources and normalizes them into a common registry. This avoids requiring each new device to have a bespoke UI path.

A connection can be:

- Direct neural hardware.
- A bio-signal stream.
- A network-forwarded device.
- A synthetic/test adapter.
- An RF-derived proxy stream.
- An unavailable candidate with an explicit reason.

### 6.5 What RF-BCI can and cannot mean

RF can physically respond to motion, chest displacement, occupancy, and some micro-motion under favorable conditions. It cannot transduce neural activity at a distance in a way that recovers thoughts.

Therefore:

- `breathing`, `heart-rate proxy`, `motion`, `posture`, `activity`, `focus estimate`, and `motor-intent confidence` can be valid labels when backed by evidence.
- `thought`, `memory`, `inner speech`, `mind content`, and `remote intent certainty` are not valid claims.

The honesty boundary is enforced by keeping `mind_content` absent/`None` and labeling RF-derived cognitive results as proxies/estimates.

---

## 7. AI overseer and CS integration

### 7.1 Purpose

The overseer watches the fused sensory state and translates it into a machine-readable situational assessment. It is intended to be useful for:

- Coverage awareness.
- Anomaly detection.
- Humanitarian alerting.
- Decision support.
- Evidence review.
- Understanding what the system can and cannot currently perceive.

### 7.2 Inputs

The overseer can consume a broad sensory registry covering categories such as:

- RF/spectrum.
- CSI/radar.
- BCI/vitals.
- Network/device inventory.
- Reconstruction/world state.
- Environmental/satellite/planetary feeds.
- Correlation and render-stack summaries.
- Entity/scene status.

### 7.3 Outputs

Typical overseer outputs include:

- Awareness/integration score.
- Sensory coverage.
- Live/total channel counts.
- Category coverage.
- Awareness state.
- Recent decisions.
- Recommended actions.
- Evidence summaries.
- CS-viewer status.

### 7.4 Ethical boundary

The overseer should recommend review, not declare guilt or certainty. It may flag patterns such as possible distress or unusual convergence only when evidence exists and should preserve uncertainty labels.

---

## 8. Physics, geodesy, and time discipline

### 8.1 Constants and units

The monolith centralizes exact SI constants where implemented, including:

- `c = 299792458.0 m/s`.
- CODATA gravitational constant.
- Earth mass and standard gravitational parameter.
- WGS-84 ellipsoid parameters.

### 8.2 WGS-84

Geo-referenced paths use WGS-84 ellipsoid helpers where available:

- LLA→ECEF.
- ECEF→ENU.
- LLA→ENU.
- Prime-vertical radius of curvature.
- Vincenty inverse distance/bearing.
- Curvature-aware elevation.

This matters because global/planetary views should not silently use a spherical approximation when the data claims true geodetic placement.

### 8.3 Relativistic and Doppler handling

Satellite and high-speed Doppler paths use special-relativity formulas where implemented. The intent is not decorative physics; it keeps timing, Doppler, and object placement honest when the domain calls for it.

### 8.4 Time source

`true_time()` prefers:

1. GNSS.
2. NTP.
3. Wall clock.

The source is reported. Unknown synchronization is not silently reported as `0.0`.

### 8.5 Resolution ceilings

Resolution is bounded by physics:

- Bistatic radar-style range resolution: `c/(2·BW)`.
- One-way time-of-flight range resolution: `c/BW`.
- Angular resolution is aperture-limited.
- Doppler resolution is integration-time-limited.
- Deep penetration is frequency/material-limited.
- Noise floors bound correlation and inference.

Super-resolution methods can recover information jointly present in the measurements, but they cannot invent information that never reached the sensors.

---

## 9. Provenance and inference model

The provenance model is a core architectural layer, not a UI decoration.

### 9.1 Labels

- `REAL` / `MEASURED` / `LIVE`
- `INFERRED`
- `ESTIMATED`
- `SIMULATED`
- `PROXY` / `DERIVED`
- `SYNTHESIZED`
- `PREDICTED`
- `REWIND`
- `PENETRATION-LIMITED`
- `UNAVAILABLE`
- `ASSUMPTION-ONLY`

### 9.2 Cross-validation

The system includes a cross-validation philosophy: inferred values can be held out, retested against independent/real data where possible, and kept or discarded. Passing a check does not promote an inferred value into a direct measurement; it only increases justified confidence in the inference.

### 9.3 Prediction and rewind

Kinetic prediction and rewind are legitimate if clearly tagged:

- `[PREDICTED]` for forward extrapolation.
- `[REWIND]` for reconstructed past state.

Velocity-Verlet-style integration is used for physically consistent extrapolation where implemented.

### 9.4 Visual detail

A beautiful image is not evidence. Presentation layers may synthesize shape/shading for readability, but the provenance must distinguish visual polish from measured structure.

---

## 10. Verification status and evidence

### 10.1 Recent render verification

The current render verification stack has checked actual raster buffers, not just whether objects were created.

Latest focused result:

```text
ok telemetry
ok world view
ok instrument mesh
ok 3D world fly
ok GPU 3D world
5/5 render surfaces populated at launch
```

Latest smoke result:

```text
34/34 surfaces render content
```

Broad detail-surface audit:

- 111 dedicated detail renderers enumerated.
- One final `signal` failure was traced to `_spectrum_wf_history=None`.
- The field is normalized with `(getattr(...) or [])`.
- The focused signal render then passed.
- All dedicated renderers have now passed under the updated source.

Live pop-out sweep (real TkAgg windows through the actual `MultiAgentWirelessBCIFuser._open_tab` button path):

- **113/113 windows healthy** — launch, content pixels, `IsHungAppWindow`-clean.
- Re-click on an open window raises the same viewer object (no duplicates).
- Close then re-click relaunches a fresh live window (stale registration detection).
- Worst measured draw: `bci` at ~687 ms (previously a ~10-minute starvation hang).

Tab-bar coverage audit:

- **112 buttons / 112 unique kinds**, all wired to launchable views, zero duplicates.
- All buttons carry a colour-group membership; none fall through to the implicit tail.
- `entitydetail` remains unbuttoned by design (per-entity-keyed windows).

Live button sweep (v553/v554, real-cursor clicks via `_dev/_exercise_tabs.py`):

- All **114 rail buttons** exercised — **34 pop-out launches** opened and closed cleanly.
- **79** buttons route to in-window actions rather than pop-outs.
- **1 late close** (`instrbus` — ignores WM_CLOSE while its first draw blocks the GIL; closes once idle).
- **Zero** Tcl/`__del__` noise, **zero** fatal errors, **zero** VTK diagnostic lines; memory stable ~1.6 GB under churn.

Boxmon regression:

```text
20/20 tests passed
```

Compilation/import:

- `N.E.P.A.py` byte-compiles.
- `_import_test.py` imports the monolith headlessly.
- `N.E.P.A.cpython-312.pyc` has been refreshed after edits.

### 10.2 Self-test status

Project notes report the most recent complete suite at **179/179 checks**. The self-test suite evolves as subsystems are added, so the count in older documentation is intentionally not carried forward.

### 10.3 Useful verification commands

```powershell
python run_nepa.py --self-test
python _dev/_import_test.py
python _dev/_v301_test.py
python -c "import py_compile; py_compile.compile(r'N.E.P.A.py', doraise=True)"
python _dev/_check_render_surfaces_v527.py
python _dev/_check_black_slates.py
python _dev/_check_all_detail_surfaces.py
python _dev/_verify_popouts_live.py
python _dev/_audit_tab_buttons.py
python _dev/_verify_tab_buttons.py
python _dev/_exercise_tabs.py
python -m unittest discover -s tests -p test_boxmon_embedding.py -v
```

All `_`-prefixed verification/benchmark/patch tooling is archived under `_dev/` (folder cleanup, 2026-12-25); prefix paths accordingly.

### 10.4 Render verification artifacts

Recent checks generated visual evidence such as:

- `_v527_telemetry.png`
- `_v527_depthconstruct.png`
- `_v527_mesh.png`
- `_v527_world.png`
- `_v525_dashboard_verify.png`

The test harness reads `fig.canvas.buffer_rgba()` only after ensuring a renderer exists. It measures variation and non-background ratio rather than trusting window existence.

---

## 11. Known limitations

### 11.1 Hardware limits

A single laptop can:

- Analyze its reachable network and RF environment.
- Render real local data and public feeds.
- Run BCI adapters if devices exist.
- Maintain an honest world model.

A single laptop cannot:

- Globally sense all devices.
- Produce high-resolution through-wall imaging without suitable RF hardware.
- Provide true DoA without a coherent array.
- Decode neural content remotely.
- Replace distributed sensors.

### 11.2 PyVista verification boundary

Headless checks can prove that the PyVista path constructs meshes, actors, labels, timers, and calls `render()`/`show()` under a fake backend. They cannot fully prove hardware-specific OpenGL presentation on every GPU/driver. A real restart and manual PyVista window inspection remains the final hardware-specific confirmation.

### 11.3 Boxmon timing boundary

The descendant-process window attach path was verified against a live chain. Windows launched by older N.E.P.A. code are not retroactively attached; a fresh launch is needed.

### 11.4 BCI truth boundary

RF-derived cognitive metrics are proxy estimates. They may be useful but cannot be presented as direct neural decoding.

### 11.5 Performance boundary

The dashboard and renderers include aggressive caching, persistent artists, fingerprint checks, and focus-aware pausing, but a 286k-line monolith with many engines still has heavy startup and draw costs. Performance remains an active engineering concern.

---

## 12. Roadmap

### 12.1 Current technical direction

- Keep every render surface visible and verified.
- Continue auto-detecting real instruments and integrating them into the unified fusion fabric.
- Increase reconstruction fidelity without breaking provenance.
- Improve BCI adapter coverage and physiological signal quality.
- Refine the CS overseer into a reliable situational-awareness layer.
- Expand distributed sensing across multiple nodes.
- Keep the UI navigable and reduce redundant draw work.
- Keep documentation aligned with the actual monolith.

### 12.2 Highest-value hardware additions

1. ESP32/Nexmon CSI with phase.
2. Coherent multi-channel SDR.
3. Additional N.E.P.A. nodes.
4. mmWave radar.
5. Real EEG/LSL/BrainFlow devices.
6. GPS/GNSS time/location.
7. Real satellite, terrain, weather, AIS/ADS-B, and environmental feeds.
8. GPU compute for voxel, NeRF/splat, and correlation workloads.

### 12.3 Long-term target

The intended end-state is a distributed sensing fabric in which each node contributes measured evidence to a navigable world model. The software is being built so that more instruments and more nodes increase actual fidelity rather than merely increasing apparent detail.

---

## 13. Safety and responsible use

N.E.P.A. touches sensitive data classes: device presence, movement, physiology, behavioral indicators, network identity, and location.

Intended use:

- Authorized research.
- Defensive network/security analysis.
- Humanitarian monitoring.
- Personal and laboratory sensing.
- Scientific reconstruction and visualization.

Not intended use:

- Covert surveillance of unwilling subjects.
- Claims of remote mind reading or intent certainty.
- Operational targeting without independent evidence.
- Circumventing consent, privacy, or legal boundaries.

The prime directive and provenance model exist because the highest-risk failure mode is not a crash — it is a convincing display of data the system did not actually measure.

---

## 14. Deep implementation map

This section maps the conceptual system to the major classes and runtime paths currently present in `N.E.P.A.py`. Line numbers intentionally are not used because they shift after every patch.

### 14.1 Core runtime objects

| Component | Representative class/function | Responsibility |
|---|---|---|
| Launcher | `run_nepa.py`, `_NEPA_LAUNCHER_SRC` | Module import, bytecode cache, boot diagnostics, import profiling. |
| 3D worker sibling | `_nepa_3d_worker.py` | v537 off-process 3D rasterizer; the only required sibling file beside the monolith. |
| Dependency bootstrap | `_nepa_bootstrap_deps()` | Install/repair missing Python dependencies when allowed. |
| Main fuser | `MultiAgentWirelessBCIFuser` | Owns sensor engines, per-frame fusion, snapshots, published fields. |
| Overseer | `GlobalAIOverseer` | Consumes fused state, emits awareness/coverage/decisions. |
| Client shell | `ClientShell` / `NEPAClientBridge` | Platform/hardware detection and optional client window integration. |
| Self-test | `NEPASelfTestSuite` | Correctness/benchmark checks and suite reporting. |
| GPU/distribution helpers | `GPUKernelHub`, `ConcurrentFusionPipeline`, `DistributedReceiverMesh` | Optional acceleration and multi-node architecture. |
| World persistence | `PersistentWorldMap`, `NEPAEventStore` | Persistent state, event/history organization. |
| Validation | `RealWorldValidationHarness`, `PhysicsAccuracyHarness`, `RealityIntegrityGate` | Physics and real-world consistency checks. |
| Tab navigation | `_tabs`, `_TAB_GROUPS`, `_install_native_tabs` | 112-button colour-grouped rail; native Tk strip with mpl fallback. |
| View lifecycle | `MultiAgentWirelessBCIFuser._open_tab`, `_nepa_popout_alive`, `_nepa_popout_raise`, `_open_entity_windows` | Launch/raise/relaunch for every view; per-entity detail windows. |
| Pop-out responsiveness | `_nepa_responsive_canvas`, `_nepa_gui_draw_slot`, `_NEPA_GUI_DRAW_STAMP`, `_nepa_prime` | Dirty-gated `draw_idle`, adaptive animation interval, raster-end draw-slot, guaranteed first paint. |
| Rail raster | `_nepa_rail_image` | PIL-rendered cached `AxesImage` for the variables rail. |

### 14.2 Sensing and reconstruction engine families

The monolith contains a long capability chain of engines. Representative families include:

- **Radar/RF imaging:** `SuperResolutionRangeImager`, `DoAVerifier`, `PointSpreadFunctionEngine`, `SyntheticBandwidthFuser`, `CompressedSensingImager`, `ApertureSynthesisSAR`, `CoherentIntegrator`, `ClutterCancellationMTI`, `ThroughWallImager`, `SubsurfaceGPRImager`, `VolumetricTomographyImager`, `FlowDopplerImager`.
- **Propagation/penetration:** `PenetrationPhysics`, `FrequencyDomainReflectometer`, `MultiFrequencyPenetrationFusion`, `CarrierRelayNetwork`, `SubResolutionLocalizer`, `DeconvolutionEnhancer`, `ClarityEnhancementStack`.
- **Correlation and organization:** `TotalCorrelationMatrix`, `CrossValidatedInferenceEngine`, `ParallelCorrelationEngine`, `CorrelationBottleneckSolver`, `HighOrderCorrelationOrganizer`, `MultiLayerCorrelationEngine`, `CorrelationEigenModes`, `SpectrumCorrelationOrganizer`.
- **Render/reconstruction:** `SpectralPointCloudRenderer`, `DenseFieldRenderer`, `PhotorealisticSurfaceRenderer`, `ProceduralTextureSynthesizer`, `PBRMaterialRenderer`, `VolumetricDetailRenderer`, `MotionFlowRenderer`, `SpectrumAsLightRenderer`, `SpectrumLightPainter`, `RealTimeWorldConstruct`, `LiveEnhancedReconstruction`.
- **World and entity:** `DigitalResonanceTwin`, `GlobalInstrumentOrchestrator`, `PerceptualObjectTracker`, `PerceptualSceneOrganizer`, `SensoryHypercube`, `SensoryOrganizationHierarchy`, `LifeFormAnimator`, `GlobalScanOrchestrator`, `SceneExporter`.
- **Safety and audit:** `ThreatDetectionEngine`, `EthicalPrivacyLayer`, `ForensicTimelineReplay`, `AdversarialRobustnessSuite`, `SafetyPolicyEngine`, `PolicyComplianceAuditor`, `RealityIntegrityGate`, `IngestSecurityGuard`, `SecureMeshIngestServer`.
- **Prediction and scale:** `KineticPredictionEngine`, `PredictiveCausalReasoner`, `PatternOfLifeAnalyzer`, `LongTermSpectralMemory`, `PredictivePrefetchEngine`, `SparseVoxelOctree`, `ExtremeCompressionPipeline`, `DeltaWorldHistory`, `InMemoryComputeCache`, `ActiveSensingOptimizer`.
- **Calibration and uncertainty:** `ArrayCalibrationEngine`, `AutoCalibrationLoop`, `SelfCalibrationEngine`, `UncertaintyPropagator`, `UncertaintyPropagationEngine`, `RealTargetCalibration`.

These are not all live simultaneously in the sense of having hardware input; they are integrated software paths that become live as their prerequisites exist.

### 14.3 BCI and physiological classes

| Area | Representative implementation | Meaning |
|---|---|---|
| EEG profile/device catalog | `EEGDeviceProfileRegistry` | Device profiles, transport, channel/sample-rate metadata, BrainFlow board mapping. |
| Direct board ingest | `BrainFlowBoardAdapter` | Real BrainFlow `BoardShim` ingestion when available. |
| LSL ingest | `EEGStreamInletClient`, `LSLMultiStreamMonitor` | EEG and multi-type LSL stream handling. |
| Neural orchestration | `NeuralSensorManager` | Priority ordering, consent state, provenance, unified neural fields. |
| Modality registry | `NonInvasiveNeuralModalityRegistry` | Honest catalog of neural/physiological modalities and distance limits. |
| Remote vitals | `RPPGCameraVitals`, `ThermalCameraVitals`, `FlowDopplerImager` | Camera/thermal/RF-style physiological proxies when source exists. |
| Physical adapters | `SerialVitalsAdapter`, `UDPBiosignalListener`, `TCPBiosignalListener`, `BLEHeartRateAdapter`, `FileReplaySource` | Real transport intake for physiological/neural packets. |
| Packet parsing | `BiosignalPacketParser` | Classifies JSON/CSV/vitals/marker/EEG payloads. |
| EEG features | `_eeg_derived_features`, `_eeg_derived_cached` | Band powers, Hjorth, entropy, slope, SQI, PAC, caching. |
| Non-EEG features | `_lsl_stream_features` | ECG/PPG/resp/EMG/EOG/GSR/fNIRS/gaze/IMU/audio/temp features. |
| Vitals fusion | `VitalsFusionEngine` | Consensus HR/RR/HRV across stacked live physiological streams. |
| Registry | `BCIConnectionRegistry` | Unified live neural/physiological/lifeform connection list. |
| BCI validation | `BCIValidationEngine` | Correctness checks for BCI-related paths. |

### 14.4 BCI signal flow in code terms

A typical live EEG path looks like this:

1. `NeuralSensorManager` chooses the best available source.
2. `BrainFlowBoardAdapter` or `EEGStreamInletClient` receives real samples.
3. The stream maintains a bounded sample window.
4. `_eeg_derived_cached()` computes metrics only when the window advances and a minimum cadence has elapsed.
5. The adapter publishes neural fields with provenance and transport metadata.
6. `BCIConnectionRegistry` registers a `neural_eeg` connection.
7. `VitalsFusionEngine` receives only physiological fields, not raw EEG as a vital.
8. The fuser publishes `bci_connection_summary`, `eeg_real_*`, `neural_sensor_*`, and related fields.
9. Views such as `bci`, `bci_real_eeg`, `bciconnections`, `neuralband`, `mindproxy`, and `aimind` render the state.
10. The overseer counts the stream in sensory coverage and uses its fields in awareness/decision logic.

A typical physiological path is similar but ends in `physiological_*` rather than `neural_*` registration. RF/transport hardware that merely carries bytes never becomes a neural connection on its own.

### 14.5 Render-window inventory

`DetailTabWindow` exposes many `_draw_*` renderers. The current automated audit enumerates methods dynamically, so the list is not limited to a manually maintained registry.

Representative surfaces include:

- **Core:** `signal`, `instrument`, `fused`, `raw`, `telemetry`, `entities`, `entitydetail`, `worldentity`, `entityarchive`, `worldreplay`, `projection`, `livesources`, `sessions`, `intake`, `partial`, `anomaly`, `provenance`, `temporal`.
- **RF/radar:** `spectrum_radar`, `spectrumwave`, `radar`, `rangedoppler`, `hfradar`, `carrier`, `rfmap`, `rfperturb`, `netspectrum`, `multispec`, `multispectral`, `freqres`, `xcorrpca`, `xcorrlag`, `xcorrmatrix`, `corrnet`, `granger`, `forecast`, `gbsar`, `tuner`, `sigint`, `remote`.
- **World/geometry:** `scene3d`, `pointcloud3d`, `fusedworld3d`, `trueview3d`, `liveworld`, `worldfeed`, `splat`, `rfsplat`, `tomography`, `tomoview`, `depthconstruct`, `subsurface`, `deepscan`, `planettomo`, `geo3d`, `city3d`, `terrain3d`, `planetview`, `planetmap`, `planetphysics`, `planetscan`, `globalview`, `realityrender`, `motion`, `kinvis`, `kinetic`, `kineticprop`.
- **Environment:** `observedsky`, `ionosphere`, `extsat`, `earthobs`, `spaceweather`, `satscan`, `satbands`, `orbsync`, `aqmesh`, `seismic`, `acoustic`, `vlfelf`, `oceanmesh`, `globatmos`, `goeswatch`, `geocurrent`.
- **BCI/AI:** `bci`, `bci_real_eeg`, `bciconnections`, `neuralband`, `medical`, `mindproxy`, `aimind`, `resonance`, `nsessreplay`, `bleview`, `univision`, `xmodal`, `overseer`, `sight`, `fusedcanvas`, `layerschema`, `layercorr`, `emitgraph`, `spatialxref`, `instrbus`, `receivers`, `commandcenter`, `atlas`, `info`, `capability`.

The current checker opens every discovered renderer, draws the first frame, inspects the raster buffer, and rejects renderer-error overlays as pass conditions.

### 14.6 Detail workspace and rails

The detail workspace uses a shared geometry/rail engine so all modes can expose definitions without clipping:

- Original/detail views.
- Overview.
- Data table.
- Trend.
- Distribution.
- Compare.
- Ranked values.
- Data quality.

The rail logic:

- Measures available inches.
- Fits font size and columns.
- Formats variable definitions to the actual character budget.
- Splits into two columns before truncating.
- Shows an explicit overflow row if needed.
- Uses content-aware toggles (`Alt+R` or equivalent where implemented).
- Renders through PIL into a cached `AxesImage` (`_nepa_rail_image`): native `fig.text` costs ~5–30 ms per line and the rail can reach ~640 rows, so text artists were the single largest raster cost in detail windows.

The world and instrument viewers have their own rail implementations so they do not rely on the detail workspace alone.

### 14.7 Dashboard rendering internals

The dashboard uses several performance mechanisms:

- Persistent matplotlib artists where possible.
- Blit/static background capture.
- PIL-rendered text overlays for expensive dynamic text.
- Signature-based invalidation.
- 3D-region capture keyed by scene state.
- Scroll-aware figure geometry.
- Re-entrancy guards.
- Focus/occlusion activity flags.
- First-paint draw before timers can be paused.
- Snapshot fingerprints to skip unchanged redraws.

The main performance rule is that an artist included in the fast path must be tracked correctly; otherwise it can be composited twice or left behind during background capture.

### 14.8 Boxmon runtime details

Boxmon is integrated at two levels:

1. **Embedded source execution:** the complete Boxmon monitor source is stored in `_NEPA_BOXMON_SOURCE` and run in an isolated context by `--boxmon`.
2. **Native window embedding:** `_NepaBoxmonTab` locates the launched monitor's top-level Windows window and reparents it into the N.E.P.A. tab page.

The runtime must preserve ordering:

- Publish Boxmon device summary and threat-floor update before overseer update.
- Reuse the shared `boxmon_location` adapter for enrichment.
- Do not create a second separate connection-log adapter.
- Initialize the embedded runtime under a lock.
- Publish a runtime cache only after complete construction.
- Restore module state on failed initialization.
- Register its stop event with `atexit` on success.

### 14.9 CS overseer page

The `CS — AI Overseer` page mirrors a CS-style dashboard:

- Overview metrics and sparklines.
- Perception channel groups with provenance.
- Internal states and awareness FSM.
- Thought/decision logs.
- Entity dossier/state.
- Chat-like response path.

The response path is intentionally honest:

- Self-state questions answer from live overseer fields.
- Factual questions attempt local embedded knowledge retrieval.
- Teach interactions record data/decisions rather than silently updating model weights.
- Worker-thread replies are marshaled back to the UI thread through a queue; Tk `.after()` is not trusted from non-UI threads.

---

## 15. Goal interpretation and boundary conditions

### 15.1 The goal in engineering language

The goal is not “make a magical world scanner.” It is:

1. Build a universal measurement-ingestion and fusion substrate.
2. Maximize the useful information recovered from every reachable instrument.
3. Maintain a persistent, time-aware, spatially organized model.
4. Present that model in a navigable, inspectable interface.
5. Add legitimate BCI/physiology as another modality.
6. Add an AI overseer that understands coverage, uncertainty, and evidence.
7. Scale the architecture as hardware and nodes are added.
8. Never convert presentation detail into fabricated measurement.

### 15.2 What “100% reality copy” means safely

A literal perfect copy is not physically attainable. In engineering terms, the honest target is:

- Maximum recoverable fidelity.
- Complete use of reachable measurements.
- Correct uncertainty and provenance.
- No invented fill in the evidence layer.
- Optional visual interpolation clearly labeled as presentation/inference.

### 15.3 What “wireless BCI” means safely

There are three separate concepts:

- **Wireless transport of real neural data:** a real EEG device sends measured samples over Bluetooth/WiFi/LSL. This is legitimate wireless BCI.
- **Wireless physiological sensing:** RF/camera/acoustic methods measure motion or physiology at a distance. This is legitimate physiological sensing when evidence exists.
- **Remote thought reading:** no physical channel exists in the supported model. This is refused, not approximated.

### 15.4 What the AI overseer is for

The overseer exists to reduce human cognitive load across a very dense system. It should:

- Notice live/dead channels.
- Summarize state.
- Surface evidence.
- Recommend attention.
- Log decisions.
- Preserve uncertainty.

It should not replace judgment or convert weak evidence into certainty.

---

## 16. Failure-mode taxonomy and current defenses

| Failure mode | Current defense |
|---|---|
| Blank dashboard from Notebook reparenting | Keep dashboard widgets in original parent; hide/show rather than `pack(in_=notebook)`. |
| Boxmon appears externally | Descendant-process tree enumeration + real GNA window selection + reparenting. |
| Pop-out opens black | Explicit first-paint `_draw(0)` + `canvas.draw()` before `show()`. |
| NumPy array truth crash | Explicit `is None` voxel-source precedence. |
| Optional snapshot fields missing | `.get()` defaults, guards, skips, normalized empty histories. |
| 2-D instrument grids | Render directly; only project axis 2 when `ndim >= 3`. |
| Old pyc masks new self-tests | Refresh/inspect pyc after patches when results look short. |
| Tk worker-thread UI callback | Marshal replies to main thread through queue/poll. |
| Hidden repaint backlog | Activity flags pause paint while engines continue. |
| Tcl queue starvation ("Not Responding" ghost) | Dirty-gated `draw_idle` + adaptive animation interval sized to measured raster time. |
| Rail text raster dominates draws | PIL-rendered cached `AxesImage` instead of hundreds of `fig.text` artists. |
| Closed pop-out won't relaunch | `_nepa_popout_alive` detects dead windows; re-click raises or relaunches. |
| Launchable view without a button | `_tabs` coverage invariant audited by `_audit_tab_buttons.py`. |
| Dead key binding mistaken for access | Shadowed `elif key` handlers documented; buttons are the guaranteed path. |
| Log-compressed field reads as huge | Real-metre bounding box + span label computed before the log remap. |
| Unchanged full redraws | Snapshot fingerprints and cadence gates. |
| Synthetic data mistaken for real | Provenance labels and registry restrictions. |
| RF transport mistaken for neural | Only measured EEG/ExG-family streams can register neural kinds. |
| Renderer exception displayed as content | Audit rejects render-error overlays and checks buffers. |
| Orphan `after` timer fires dead Tcl command / fatal `PyEval_RestoreThread` | `after` ids tracked and cancelled on `<Destroy>` (v553). |
| VTK texture warnings flood stderr ~20×/s | `vtkObject.GlobalWarningDisplayOff()` at plotter creation (v554). |
| 64 per-frame `Rectangle` artists on heatmap | Single `PolyCollection` (v553). |
| Enrich thread back-to-back reconstruction | Min-interval throttle at the callsite (v553). |

---

## 17. Verification harness taxonomy

Different checks answer different questions (all `_`-prefixed harnesses now live under `_dev/`):

| Check | What it proves |
|---|---|
| `py_compile` | The monolith parses/compiles. |
| `_import_test.py` | Module-level import works headlessly. |
| `run_nepa.py --self-test` | Built-in correctness/benchmark suite. |
| `_v301_test.py` | Reality/kinetic integration snapshot tests. |
| `tests/test_boxmon_embedding.py` | Embedded source identity, process/window attach, cleanup, GUI preview. |
| `tests/test_dashboard_navigation.py` | Dashboard/native navigation layout behavior. |
| `_check_black_slates.py` | Representative surfaces produce non-background pixels. |
| `_check_render_surfaces_v527.py` | Five launch surfaces rasterize immediately. |
| `_check_all_detail_surfaces.py` | Every enumerated `_draw_*` detail surface executes and draws. |
| `_verify_popouts_live.py` | Real TkAgg windows through the actual `_open_tab` button path; `IsHungAppWindow`, pixel, per-draw-time, and raise/relaunch lifecycle checks. |
| `_audit_tab_buttons.py` | AST diff of the `_tabs` registry vs every launchable kind and `_TAB_GROUPS` membership. |
| `_verify_tab_buttons.py` | Executes the real tab-bar construction block against a live figure and fires every captured button callback. |
| `_verify_all_displays.py` | Real fuser/display runtime verification over live state. |
| `_verify_neural.py` | Neural-source registry/manager behavior. |
| `_verify_contactless.py` | Contactless modality honesty. |
| `_verify_bciconn.py` | Unified BCI registry behavior. |
| `_verify_lsl_multi.py` | Multi-type LSL classification and coverage. |
| `_verify_max_methods.py` | Physiological intake/fusion methods. |
| `_verify_v505.py` | Remaining biosignal intake transports. |
| `_verify_dashscroll.py` | Enlarged dashboard scroll layout/rendering. |

Each has a different confidence boundary. A raster-buffer pass proves visible content for the tested snapshot; it does not prove sensor accuracy. A fake-PyVista pass proves scene calls; it does not prove a physical GPU driver presents correctly.

---

## 18. Bottom line

N.E.P.A. is a large, experimental, actively evolving sensor-fusion system. Its current implementation already contains substantial RF, network, BCI, world-rendering, overseer, and verification infrastructure. The recent renderer work specifically eliminated the classes of bugs that produced blank tabs, external Boxmon windows, unpainted first frames, NumPy voxel-selection crashes, detail-window failures on incomplete startup data, Tcl-queue-starved "Not Responding" ghosts, and views with no tab-bar entry.

The project should now be judged on the live application after restart: the dashboard should remain visible, all 112 tab-bar buttons should be present and grouped, every pop-out should rasterize immediately and stay responsive, re-clicking a button should raise (not duplicate) its window, closed windows should relaunch cleanly, Boxmon should embed its real GNA monitor, the matplotlib world should be flyable, field overlays should carry real-metre size labels, and the PyVista world should construct a visible GPU scene when the local VTK/OpenGL stack supports it. The v553/v554 live sweep additionally confirmed every one of the 114 rail buttons fires without errors, pop-outs close without Tcl noise or the former `PyEval_RestoreThread` fatal, and VTK diagnostics no longer flood the logs.

The runtime file set is now exactly `N.E.P.A.py` + `_nepa_3d_worker.py` + `run_nepa.py` — verified by importing the monolith in an isolated directory containing only those files. All development tooling (patch scripts, verifiers, benchmarks, screenshots, logs) is archived under `_dev/`.