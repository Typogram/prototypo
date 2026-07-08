# SvelteKit Migration Plan for Prototypo Font Editor

## Overview

Prototypo is a parametric font editor. Users pick a font template (e.g. Spectral, Elzevir), adjust mathematical parameters (x-height, serif width, weight, etc.), and see the glyphs update in real time on an HTML Canvas. They can also do manual node editing directly on the canvas. The output is a downloadable `.otf`/`.woff` font file.

This document analyzes the core editor's architecture and what a modern SvelteKit port would look like.

---

## Current Stack Analysis

### Framework & Build
- **React 16** with class components throughout (no hooks)
- **Webpack 3** + **Gulp 3** build pipeline
- **Babel** with custom `#if dev / #if prod` preprocessor directives in source
- **SCSS** for styles

### State Management — Nexus-Flux / Remutable
The most unusual piece. The app uses a bespoke event-bus called **nexus-flux** with **remutable** immutable stores.

- `creation.stores.jsx` — defines four `Remutable` store objects: `undoableStore`, `fastStuffStore`, `fontInstanceStore`, `prototypoStore`
- `LocalServer` (`nexus-flux Server`) wraps them and dispatches events
- `LocalClient` (`nexus-flux Client`) is used by every React component to `.getStore()` and `.dispatchAction()`
- Components subscribe with a `lifespan` object (which auto-unsubscribes on unmount) and call `this.setState()` on store updates

This is an early Flux-style architecture — conceptually similar to Redux but without a reducer. Every action is a string path like `'/change-tab-font'`, `'/change-glyph-node-manually'`, etc.

### Font Processing — Three-layer pipeline
1. **`prototypo.js/precursor/`** — Pure JS math engine (no DOM/browser deps)
   - `FontPrecursor.js`: Parses the `.ptf` JSON template (a parameterized font description)
   - `Glyph.js`, `Path.js`, `Node.js`, `Component.js`, `Formula.js`, `Constant.js`: Model classes that evaluate bezier math from parametric formulas
   - `utils/linear.js`, `updateUtils.js`, `generic.js`: Vector math helpers
   - This layer is **framework-agnostic** — can be extracted as a library with zero changes

2. **`worker/worker.js` + `worker-pool.js`** — Web Worker pool
   - Each worker imports `FontPrecursor` and runs `constructFont(params)` off the main thread
   - Serializes results back as binary (`ArrayBuffer`), font values array, and CFF table data
   - `WorkerPool` distributes font rebuilds across `Math.min(4, hardwareConcurrency - 1)` workers

3. **`opentype/`** — Custom OpenType binary serializer (not the npm `opentype.js` package)
   - `font.js`, `table.js`, `encode.js`, `check.js`, `os2.js`
   - Takes the computed glyph data and builds a binary OpenType font buffer
   - Sends it to the browser as a `Blob` URL so CSS `@font-face` can use it in the text preview

### Canvas Rendering — Toile
- **`toile/toile.js`** — A fully custom 2D canvas renderer (~1600 lines)
- Draws glyph outlines, bezier handles, selection boxes, spacing handles, guides, ruler, component menus
- Uses `requestAnimationFrame` loop with hit-testing for interactive editing
- Pure `CanvasRenderingContext2D` — no third-party graphics library
- Exports constants: `mState`, `toileType`, `appState`, `canvasMode`, `specialKey`

### Canvas / Editor Component
- `glyph-canvas.components.jsx` (~2500 lines): The main interactive canvas component
  - Manages mouse/keyboard event handling, point selection, dragging, snapping, undo
  - Uses `ManualChangeBatcher` to coalesce node changes before dispatching
  - Instantiates `Toile` and calls its draw methods inside an RAF loop
- `prototypo-canvas.components.jsx`: Outer wrapper that subscribes to stores and coordinates glyph/word/text panels

### Backend / Auth (not core to the editor)
- **GraphCool** (GraphQL BaaS) for user accounts, font storage — via `react-apollo`
- **AWS Lambda** for font template delivery and Twitter OAuth
- **Hoodie API** service (`hoodie.services.js`) wraps all auth mutations
- Stripe for subscriptions

---

## What Is "Core Editor"

The core interactive font editor consists of:

| Module | Files | Lines |
|---|---|---|
| Parametric math engine | `prototypo.js/precursor/*`, `prototypo.js/utils/*` | ~3,000 |
| Web Worker pool | `worker/worker.js`, `worker/worker-pool.js` | ~300 |
| OpenType serializer | `opentype/*.js` | ~2,000 |
| Canvas renderer (Toile) | `toile/toile.js` | ~1,600 |
| Glyph canvas component | `glyph-canvas.components.jsx` | ~2,500 |
| Canvas outer wrapper | `prototypo-canvas.components.jsx` | ~600 |
| Font controls UI | `font-controls.components.jsx`, `controls-tabs.components.jsx`, `indivMode/*` | ~800 |
| Glyph list & grid | `glyph-list.components.jsx`, `glyph-panel.components.jsx`, `glyph-grid.components.jsx` | ~400 |
| Font updater | `font-updater.components.jsx` | ~200 |
| Flux state (core stores) | `stores/creation.stores.jsx`, `stores/local-*.stores.jsx` | ~150 |

Everything else (auth, account, payments, library, academy, onboarding) is peripheral.

---

## Migration Feasibility

### Easy to migrate (zero refactoring needed)
- **`prototypo.js/precursor/`** — Pure math. Drop it in verbatim.
- **`prototypo.js/utils/`** — Pure math helpers. Drop in verbatim.
- **`opentype/`** — Pure binary serialization. Drop in verbatim.
- **`toile/toile.js`** — Canvas drawing code, no framework deps. Drop in verbatim.
- **`worker/worker.js`** — Web Worker, no framework deps. Drop in verbatim.

### Moderate effort (rewrite the glue)
- **`worker/worker-pool.js`** — Uses `worker-loader` webpack syntax (`require('worker-loader?inline!...')`). Replace with Vite's `?worker` URL import: `import WorkerModule from './worker.js?worker'`. The pool logic itself is straightforward JS.
- **`stores/creation.stores.jsx`** — Replace `Remutable` + `nexus-flux` with Svelte stores (`writable`, `derived`). The shape of the state is already documented in the Remutable initializers — copy the structure into store objects.
- **Action handlers** (all `actions/*.actions.jsx`) — Currently registered as event listeners on the nexus-flux server. In Svelte these become plain functions that call `store.update()`. The logic inside each action is pure and can be copied.

### Significant rewrite
- **`glyph-canvas.components.jsx`** — This is the largest single component (~2500 lines). It is a React class component with heavy `this.state` and lifecycle methods. Port to a Svelte component using `onMount`/`onDestroy` for lifecycle, and reactive statements (`$:`) to replace `componentDidUpdate`. The canvas interaction logic (mouse/keyboard handlers, RAF loop) can be moved nearly verbatim — it's not framework-specific. The main change is replacing `this.setState({...})` calls with `$store.update()` / local `let` variables.
- **`prototypo-canvas.components.jsx`** — Replace store subscriptions (Lifespan + LocalClient pattern) with Svelte store subscriptions (`$store` auto-subscriptions). Much simpler.
- **`font-controls.components.jsx`** and slider components — React class components with many props. Svelte replacements will be considerably shorter thanks to two-way binding.

---

## Proposed SvelteKit Architecture

### Project Structure
```
src/
  lib/
    engine/          ← prototypo.js/precursor/* (copied verbatim)
    opentype/        ← opentype/* (copied verbatim)
    toile/           ← toile/toile.js (copied verbatim)
    worker/
      font.worker.js ← worker/worker.js with ?worker import fix
      WorkerPool.js  ← worker/worker-pool.js, rewritten for Vite
    stores/
      font.ts        ← undoableStore (controlsValues, guides)
      ui.ts          ← prototypoStore (glyphSelected, canvasMode, etc.)
      instance.ts    ← fontInstanceStore
  components/
    GlyphCanvas.svelte       ← glyph-canvas + prototypo-canvas merged
    FontControls.svelte      ← font-controls + controls-tabs
    GlyphList.svelte         ← glyph-list + glyph-panel
    TextPreview.svelte       ← prototypo-text + prototypo-word
    FontUpdater.svelte       ← font-updater
    CanvasBar.svelte         ← canvasTools/
    EditNodeProperties.svelte
  routes/
    +layout.svelte   ← App shell, store initialization
    +page.svelte     ← Main editor view
    dashboard/+page.svelte
```

### State Management with Svelte Stores
Replace the nexus-flux + Remutable pattern with idiomatic Svelte stores:

```js
// src/lib/stores/font.ts
import { writable, derived } from 'svelte/store';

export const controlsValues = writable({});
export const guides = writable([]);
export const undoEventList = writable([]);
export const undoAt = writable(-1);

// Actions become plain exported functions
export function changeControlValue(name, value) {
  controlsValues.update(v => ({ ...v, [name]: value }));
  // also push to undo stack
}
```

Components subscribe with the `$store` syntax — no lifecycle boilerplate needed.

### Worker Pool (Vite)
```js
// src/lib/worker/WorkerPool.js
import FontWorker from './font.worker.js?worker';

// ... same pool logic, replacing require('worker-loader?inline!...') with new FontWorker()
```

### Canvas Component Pattern
```svelte
<!-- GlyphCanvas.svelte -->
<script>
  import { onMount, onDestroy } from 'svelte';
  import Toile from '$lib/toile/toile';
  import { controlsValues, glyphSelected } from '$lib/stores/font';

  let canvas;
  let toile;
  let rafId;

  onMount(() => {
    toile = new Toile(canvas);
    rafId = requestAnimationFrame(drawLoop);
  });

  onDestroy(() => cancelAnimationFrame(rafId));

  $: if ($glyphSelected) resetGlyphView();

  function drawLoop() {
    toile.draw(/* current glyph, state */);
    rafId = requestAnimationFrame(drawLoop);
  }
</script>

<canvas bind:this={canvas} />
```

### Routing
SvelteKit file-based routing replaces `react-router` v3 + `hashHistory`. Routes map cleanly:
- `/` → dashboard
- `/editor` → main font editor
- `/account/...` → account pages (can be deferred)

### Build Tooling
- Vite replaces Webpack 3 + Gulp. No configuration needed for SCSS, workers, SVG imports.
- Web Workers via `?worker` URL params (built-in Vite).
- CSS modules or Svelte's scoped styles replace SCSS with `@import`.
- TypeScript optional but recommended for the engine layer.

---

## Migration Phases

### Phase 1: Extract & validate the engine (no UI)
1. Copy `prototypo.js/`, `opentype/`, `toile/` into a new SvelteKit project under `src/lib/`
2. Fix the `worker-pool.js` worker import for Vite (`?worker`)
3. Write a minimal test harness: load a `.ptf` template, call `constructFont(defaultParams)`, verify a glyph is produced
4. Run the existing jest tests against the extracted code to confirm no regressions

### Phase 2: Core Svelte stores
1. Define the store shape from `creation.stores.jsx` initializers
2. Port action handlers from `actions/*.actions.jsx` to plain store-mutating functions
3. Implement undo stack logic (`undoStack.actions.jsx` → store action)

### Phase 3: GlyphCanvas component
1. Port `glyph-canvas.components.jsx` to a Svelte component
2. The RAF loop, mouse/keyboard handlers, hit-testing, and ManualChangeBatcher copy nearly verbatim
3. Replace `this.setState` / `LocalClient.dispatchAction` calls with store function calls
4. Test: glyph renders, nodes are draggable, controls update the canvas

### Phase 4: Font controls & parameters UI
1. Port slider and parameter components
2. Connect to stores — two-way binding simplifies this significantly vs React class components

### Phase 5: Glyph list, text preview, export
1. Glyph list / grid panel
2. Text preview (live font injection via Blob URL + `@font-face`)
3. Export flow (download `.otf` / `.woff`)

### Phase 6: Routing & shell (optional for MVP)
1. SvelteKit routes for dashboard, editor, account
2. Authentication (can use a simpler backend than GraphCool — e.g. Auth.js + any DB)

---

## Key Dependencies to Bring In

| Current | SvelteKit equivalent |
|---|---|
| `react`, `react-dom` | Svelte / SvelteKit |
| `webpack` + `gulp` | Vite (built into SvelteKit) |
| `nexus-flux` + `remutable` | Svelte writable/derived stores |
| `lifespan` | Svelte onDestroy / store auto-subscriptions |
| `react-router` v3 | SvelteKit file-based routing |
| `worker-loader` | Vite `?worker` |
| `react-scrollbar` | CSS `overflow-y: auto` or `svelte-scrollable` |
| `react-draggable` | Svelte `use:draggable` action or native pointer events |
| `react-apollo` | `@urql/svelte` or `graphql-request` |
| `classnames` | Svelte `class:` directive |
| `lodash` | Keep (used heavily in engine code) |
| `memoize-immutable` | Keep (used in engine) |
| `opentype.js` (npm) | Not actually used — custom opentype serializer is used instead |
| `please-wait` | Remove; use a Svelte loading component |
| Font `.ptf` templates | Keep as-is; fetch from AWS |

---

## Risk Areas

1. **`glyph-canvas.components.jsx` size** — At ~2500 lines it is the largest single file and contains all canvas interaction logic. Must be ported carefully. Consider splitting into sub-modules: `selection.js`, `dragging.js`, `keyboard.js`.

2. **`nexus-flux` event ordering** — The flux architecture guarantees that actions process in order. Svelte stores with synchronous `update()` calls preserve this, but async actions (e.g. font rebuilds that go through the worker pool) need care to avoid race conditions. The existing worker-pool result callback pattern can be preserved.

3. **`#if dev / #if prod` preprocessor** — Webpack config uses `if-loader` for conditional compilation. In Vite, replace with `import.meta.env.DEV` checks.

4. **SCSS glob imports** — `import-glob-loader` is used in SCSS. Vite supports `@use` with Sass natively; reorganize styles as Svelte scoped styles or CSS modules.

5. **Binary font data** — The worker communicates via `ArrayBuffer`. This pattern works identically in Vite; no changes needed.

---

## Conclusion

The migration is **feasible**. The engine (math, worker, OpenType, canvas drawing) is ~7,000 lines of framework-agnostic code that can be copied verbatim. The framework-coupled surface is mainly:
- React class components → Svelte components (rewrite, but structure is clear)
- nexus-flux + Remutable → Svelte stores (rewrite, but shape is known)
- Webpack + worker-loader → Vite + `?worker` (one-line fix per worker import)

A working MVP of the core editor (load template → adjust parameters → see glyph canvas → download font) is achievable in ~4–6 weeks of focused development.
