# LibreCAD Architecture Deep Dive + AXCAD Improvement Plan

## Scope

This document explains:

1. LibreCAD repository structure and technology stack.
2. Canvas/viewport/world-coordinate architecture.
3. Tool/action system and event routing.
4. Rendering architecture and component layering.
5. A practical comparison framework and phased roadmap to improve AXCAD.

> Note: AXCAD code is not part of this repository workspace, so AXCAD sections are framework- and plan-oriented.

---

## 1) Repository Structure (High-Level)

### Root-level build and project files

- `/home/runner/work/LibreCAD/LibreCAD/CMakeLists.txt`
- `/home/runner/work/LibreCAD/LibreCAD/CMakePresets.json`
- `/home/runner/work/LibreCAD/LibreCAD/README.md`
- `/home/runner/work/LibreCAD/LibreCAD/librecad.pro` (legacy qmake artifacts still exist)

### Main source tree

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src`

Major organization under `/home/runner/work/LibreCAD/LibreCAD/librecad/src`:

- `lib/engine` — domain model and CAD entities/documents.
- `lib/gui` — viewport state, coordinate mapping, event handling.
- `lib/gui/render` — render orchestration and painter abstraction.
- `actions` — concrete drawing/modification/snap/zoom action implementations.
- `ui` — Qt widgets, application shell, toolbars/docks/action wiring.
- `cmd` — command aliases and command/action mapping.
- `plugins` — plugin interfaces and integration.
- `main` — startup and app bootstrap.
- `test` — unit tests.

---

## 2) Key Technologies

- **Language**: C++17
- **Framework**: Qt6 (Gui/Core/Widgets/PrintSupport/Svg/Network)
- **Build**: CMake (primary), qmake compatibility remnants
- **Dependencies**: Boost, Freetype
- **CAD I/O ecosystem**: libdxfrw integration via `/home/runner/work/LibreCAD/LibreCAD/libraries/libdxfrw`
- **Plugins**: Qt plugin interface (`QC_PluginInterface`) + document adapter APIs

Reference:

- `/home/runner/work/LibreCAD/LibreCAD/CMakeLists.txt`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/plugins/qc_plugininterface.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/plugins/document_interface.h`

---

## 3) Canvas, Viewport, and Coordinate System Model

### 3.1 Core viewport owner

Primary viewport state is centralized in:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_graphicviewport.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_graphicviewport.cpp`

`LC_GraphicViewport` owns:

- zoom factors (`factor.x`, `factor.y`)
- pan offsets (`offsetX`, `offsetY`)
- viewport size (`m_width`, `m_height`)
- borders
- relative zero
- UCS context (through mapper inheritance)
- zoom/pan behavior (`zoomAuto`, `zoomWindow`, `zoomIn`, `zoomPan`, `zoomScroll`, `zoomPrevious`)

### 3.2 World/UCS/UI transformations

Base transformation math lives in:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_coordinates_mapper.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_coordinates_mapper.cpp`

Key roles:

- **WCS ↔ UCS** conversion (origin shift + rotation)
- UCS and world angle conversion helpers
- bounding-box conversion under UCS rotation

Viewport adds **UCS ↔ UI** mapping via:

- `toGuiX`, `toGuiY`
- `toUcsX`, `toUcsY`
- `toWorldFromUi`
- `toUCSFromGui`

### 3.3 Update propagation

Viewport notifies listeners when state changes:

- `fireViewportChanged()`
- `fireRedrawNeeded()`
- `fireUcsChanged()`
- `fireRelativeZeroChanged()`

Listener interface:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_graphicviewportlistener.h`

View implementation receives updates and redraws:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/rs_graphicview.cpp`

---

## 4) Tool/Action System Architecture

### 4.1 Action contract

All tools derive from:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/actions/rs_actioninterface.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/actions/rs_actioninterface.cpp`

Core behavior:

- state machine via `status`
- lifecycle (`init`, `suspend`, `resume`, `finish`)
- input handlers (`mouseMove/Press/Release`, `keyPress/Release`, `commandEvent`, `coordinateEvent`)
- command integration
- snap/context support

### 4.2 Event routing

View routes input into event handler:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/rs_graphicview.cpp`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_eventhandler.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/lc_eventhandler.cpp`

Event handler is responsible for:

- current/default action management
- predecessor action chaining
- coordinate parsing dispatch
- command forwarding and action completion transitions

### 4.3 Action creation and command mapping

- Action trigger/UI entrypoint:
  - `/home/runner/work/LibreCAD/LibreCAD/librecad/src/ui/qg_actionhandler.cpp`
- Action factory:
  - `/home/runner/work/LibreCAD/LibreCAD/librecad/src/ui/lc_actionhandlerfactory.cpp`
- Command-to-action dictionary and aliases:
  - `/home/runner/work/LibreCAD/LibreCAD/librecad/src/cmd/rs_commands.cpp`

Practical flow:

1. UI command/shortcut/menu -> `RS2::ActionType`.
2. Factory creates concrete `RS_Action...`.
3. Event handler installs and drives action until finished.

---

## 5) Rendering Pipeline and Component Rendering

### 5.1 Rendering orchestration

Top-level renderer abstraction:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/lc_graphicviewportrenderer.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/lc_graphicviewportrenderer.cpp`

Responsibilities:

- prepare world clip rectangle
- render pass orchestration
- renderer-specific entity drawing path
- pen/style setup via document variables

### 5.2 Widget renderer layering

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/widget/lc_widgetviewportrenderer.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/widget/lc_widgetviewportrenderer.cpp`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/widget/lc_graphicviewrenderer.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/widget/lc_graphicviewrenderer.cpp`

Layer model:

1. **Background/grid layer**
2. **Entity layer** (normal + selected pass)
3. **Overlay layer** (snap markers, action previews, info cursor, rel-zero/UCS marks)

Composition:

- buffered pixmap layers (classical buffered path) and final blit to paint device

### 5.3 Entity traversal and draw invocation

Entity container traversal:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/engine/document/container/rs_entitycontainer.cpp`

Container draw loops through entities and calls:

- `RS_Painter::drawEntity(...)`

Painter delegates render decision to renderer:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/rs_painter.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/lib/gui/render/rs_painter.cpp`

### 5.4 WCS->UI conversion in hot path

`RS_Painter` duplicates some transform calculations intentionally for performance, caching:

- viewport factor
- offsets
- UCS rotation/origin

This minimizes repeated virtual/interface overhead in tight draw loops.

### 5.5 Performance patterns currently visible

- Bounding-clip checks before draw.
- Draft rendering modes.
- Separate overlay channels.
- Selective redraw invalidation (`RedrawGrid`, `RedrawDrawing`, `RedrawOverlay`).

---

## 6) Main Window and Application Orchestration

Bootstrap entry:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/main/main.cpp`

Main shell:

- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/ui/main/qc_applicationwindow.h`
- `/home/runner/work/LibreCAD/LibreCAD/librecad/src/ui/main/qc_applicationwindow.cpp`

Main window responsibilities:

- document/view lifecycle
- action and menu wiring
- dock/widget orchestration
- status/action icon updates
- startup file handling, auto-save, UI mode toggles

---

## 7) AXCAD Comparison Framework (Apply Directly)

Use these five axes to compare AXCAD against LibreCAD:

### A. Coordinate Architecture

- Is there exactly one viewport state owner?
- Are WCS/UCS/UI transforms centralized?
- Are roundtrip transforms deterministic and testable?

### B. Action Architecture

- Is each tool a formal state machine?
- Is lifecycle behavior uniform across all tools?
- Do UI/menu/shortcut/CLI map to one canonical action ID type?

### C. Rendering Architecture

- Are grid, entities, overlays separated into explicit passes?
- Is clipping centralized and consistent?
- Are preview/snap/selection overlays isolated from core entity draw?

### D. Domain Model

- Is entity container hierarchy clear and composable?
- Are selection semantics centralized and predictable?

### E. Extension Boundary

- Is plugin API stable and minimal?
- Are internals hidden behind document/action-level interfaces?

---

## 8) AXCAD Phased Improvement Roadmap

### Phase 1 — Architecture Baseline

- Inventory AXCAD modules into `engine / viewport / renderer / actions / UI shell`.
- Build a dependency map.
- Identify cross-layer coupling and circular dependencies.

### Phase 2 — Coordinate & Viewport Hardening

- Introduce one viewport state object (size/factor/offset/UCS).
- Centralize WCS/UCS/UI transforms.
- Add roundtrip and zoom/pan determinism tests.

### Phase 3 — Action System Normalization

- Standardize a single base action interface.
- Consolidate to one event router and one action factory.
- Ensure all entrypoints resolve to canonical action IDs.

### Phase 4 — Rendering Refactor

- Split passes into background/grid, entities, overlays.
- Add centralized viewport clipping and redraw invalidation policy.
- Move previews/snaps/handles fully into overlay channels.

### Phase 5 — Performance & UX

- Cache transform data per render frame.
- Introduce quality modes for panning/preview/draft.
- Add render profiling checkpoints around hot loops.

### Phase 6 — Extension Boundary

- Define a stable plugin/document API surface.
- Restrict plugins from deep renderer internals.
- Preserve backward compatibility policy for plugin interfaces.

### Phase 7 — Quality Gates

- Add tests for transform correctness and action transitions.
- Add command/action mapping tests.
- Add visual regression checks for render layer correctness.

---

## 9) Suggested Deliverables for AXCAD Team

1. **Architecture map**: module boundaries + dependencies.
2. **Viewport spec**: single source-of-truth coordinate model.
3. **Action spec**: lifecycle/state conventions.
4. **Renderer spec**: pass/layer contract and invalidation policy.
5. **Plugin contract**: versioned API with compatibility guarantees.
6. **Quality checklist**: transform/action/render regression suite.

This sequence keeps risk controlled: stabilize architecture boundaries first, then optimize rendering behavior and extensibility.
