# Development Roadmap

The release plan for FactoPlanno. This page is a summary, see [`development-roadmap.md`](../blob/main/docs/development-roadmap.md) in the repo for the full version with deliverables, dependencies, and reasoning.

For the project's identity, scope, and design principles, see the [Project Charter](Project-Charter).

Each release is tagged on the [Releases](../releases) page when it lands.

---

## The releases at a glance

### **v0.1.0 · · · · __Foundations**  <sub><sup>*(Released)*</sup></sub>
Build the canvas with a universal object model: a single object store, the camera (pan/zoom-to-cursor/home), the infinite blueprint grid, a three-resolution snap system (block<sup>[8x8u]</sup>/unit<sup>[1x1u]</sup>/half-step<sup>[0.5x0.5u]</sup>), the input model (right-drag pan etc.), a building-select palette with in-game-accurate footprints, single-select with a context widget, and drag-to-move.

### **v0.2.0 · · · · __Selection and Navigation**
Discrete multi-select (Ctrl+click), rect-select with intersection + pixel buffer, move-many, individual lock toggle, copy/cut/paste with Ghost-mode paste. Plus the smaller items that naturally go with selection: half-step modifier (LShift), custom locators with their side-panel submenu, and stamps and labels.

### **v0.3.0 · · · · __Grouping**
Flat object collection (modeled so nesting can be enabled later without rework), persistent Group identity, and three lock/access modes: Unlocked, Group Locked, Grid Locked with double-click-to-enter and the focus/dim mode. Tiered lock behavior (Group actions override individual locks).

### **v0.4.0 · · · · __Save and Load**
Plans persist to versioned JSON files. Load with validation. New-plan/clear-canvas action. Prioritized in the sequence because losing work is annoying while testing, and serialization also forces the data model to stay consistent.

### **v0.5.0 · · · · __Belts and Pipes**
Segment & Run model. A Segment is an object bounded by the in-game length limit; a Run is a specialized Group of connected segments. Auto-break: while drawing a continuous long run or inserting splitters. Endpoint extend: continue a belt or pipe Run from one of its endpoints by clicking and dragging. Pipe junctions and belt splitters/mergers. Ctrl+drag spawn gesture on structures, belts/pipes always render beneath structures, split-on-delete of mid-run segments. Overlaps/cross-overs are purely visual and do not auto-connect. Is-a-belt/is-a-pipe toggle: widget toggle that swaps a whole run's visual between "belt" or "pipe". Belts and pipes just line objects wearing different jackets, use the toggle to change jackets.

### **v0.6.0 · · · · __Flow Direction**
Per-run material movement direction indicators, chevrons appear along a run when the cursor hovers over it, flip-direction button in the context widget. (This release is small, so there is room to include some additional relevant features if any pop up).

### **v0.7.0 · · · · __Layers and Foundations**
Four built-in layers: Foundations / Machines / Belts & Pipes / Annotations, visibility and active-interaction toggles. Foundation tiles as real objects, placed via a +/− paint brush at block-snap and moved at unit-snap. Potentially other cosmetic features for planning roads, catwalks, paths, stairs, and so on, and a color-picker to re-color labels, groups, foundations and walls.

### **v0.8.0 · · · · __Undo and Redo**
Gesture-level granularity (one continuous user gesture = one undo step). Only plan changes are in the history. Pan, zoom, and selection are excluded. ~100-step cap, standard redo-clearing.

---

## Why this order

A few principles have influenced this sequence:

- **Foundations before features that depend on them.** The universal object model, the selection system, and the belt model are foundations; everything else relies on them existing first.
- **One refactor at a time.** Selection, belts, and layers are each substantial system changes. These are kept in separate releases so the previous can be tested, checked for bugs, and polished before the next system is added.
- **Save/load sooner rather than later.** Once work begins on developing this tool, not being able to save test configurations will land O.D. in a mental institute (again).
- **Undo last.** Building it once when many of the primary/essential actions are in place will make testing/debugging easier than retrofitting every new action with undo support.

---

## Deferred:

Action items that O.D. has held back from the above planned releases. They are not un-wanted features, rather they are either non-essential, or uncategorized/don't have a perfect release home. They're available to pull forward if a clear reason emerges or if someone has the time to develop and implement on their own:

- **Settings / keybind menu** - remappable inputs, paste-mode toggle, preferences
- **UI personalization** - custom colors, fonts, and text accessibility features
- **Sharing / export of plans** - once save/load exists - let your friends roast your builds!
- **Rotation of objects** - you spin me right 'round like a hurricane
- **Real recipe data** - in-game throughput, recipes, derived numbers on placed machines - "how much will this build cost" before you build in-game
- **Nested groups** - the data model already supports it; only the UI restriction needs lifting, deferred because necessity and user-desire isn't immediately known. Not immediately included to avoid over-complication and bloat. Possibly a future setting toggle.

---

## How releases work

A release is **done** when its deliverables are fully implemented, the tool is in a coherent and usable state, and a complimentary dev-log entry has been written. Releases are designed so the tool stays usable between them, and never a "half-refactored, nothing works" state.

Version numbers follow the usual `major.minor.patch` pattern. Each planned release bumps the middle number (v0.1.0 >> v0.2.0). Bug fixes between releases bump the last number (v0.1.0 >> v0.1.1). The project stays below v1.0.0 while the roadmap is being polished and fleshed out.

The order above is the **recommended sequence**, not a mandate. If real use surfaces a different priority, and it's agreed that the releases should be reordered, it should be done deliberately and with the reason recorded. O.D. gets final say.

---

## Want to contribute?

Pick a completed release or the one that's currently in progress (see the [issue tracker](../issues) or pinned discussions) and dig into the deliverables list in the [full roadmap](../blob/main/docs/development-roadmap.md). Each deliverable is scoped so it can be tackled mostly independently within its release.

For the *why* behind any design decision, the [Project Charter](Project-Charter) is the source of truth.