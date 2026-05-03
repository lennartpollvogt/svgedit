# Development Guide for svg-edit

A comprehensive guide for developers wanting to extend or build on top of svg-edit.

---

## Table of Contents

1. [Essential Technologies](#1-essential-technologies)
2. [How to Run Things](#2-how-to-run-things)
3. [Key Files to Understand](#3-key-files-to-understand)
4. [Architecture Overview](#4-architecture-overview)
5. [Extension System](#5-extension-system)
6. [Configuration System](#6-configuration-system)
7. [Loading Custom Extensions](#7-loading-custom-extensions)
8. [Testing](#8-testing)
9. [Building for Production](#9-building-for-production)
10. [Useful Docs & Resources](#10-useful-docs--resources)
11. [Key Design Decisions](#11-key-design-decisions)

---

## 1. Essential Technologies

| Technology | Purpose |
|------------|---------|
| **Vite 7.x** | Build system and dev server |
| **Vitest** | Unit testing (in `tests/unit/`) |
| **Playwright** | End-to-end testing (in `tests/e2e/`) |
| **StandardJS** | Linting (configured in `package.json`) |
| **React 18** | UI components (vanilla JSX-style, no JSX compiler) |
| **JavaScript (ES Modules)** | Language throughout |

---

## 2. How to Run Things

```bash
# Setup (first time)
source ~/.nvm/nvm.sh && nvm use node
npm install

# Development
npm start                    # Start dev server (source mode)
npm run start:e2e            # Preview pre-built files
npm run start:iife           # Build + preview standalone bundle

# Testing
npm test                     # Run unit + E2E tests
npm run lint                 # Check code style

# Building
npm run build                # Build everything for production
npm run build-docs           # Build JSDoc documentation

# Editor URLs
# Dev mode:      http://localhost:8000/src/editor/index.html
# Preview mode:  http://localhost:8000/
```

> **Note:** The `npm start` command outputs the available URL after startup.

---

## 3. Key Files to Understand

| File | Purpose |
|------|---------|
| `src/editor/Editor.js` | Main editor initialization and orchestration |
| `src/editor/EditorStartup.js` | Startup logic and configuration |
| `packages/svgcanvas/svgcanvas.js` | Canvas module exports & entry point |
| `packages/svgcanvas/svgcanvas.d.ts` | TypeScript definitions for the canvas API |
| `vite.config.mjs` | Build configuration for all packages |
| `src/editor/ConfigObj.js` | Configuration handling |
| `src/editor/MainMenu.js` | Menu bar implementation |
| `svgedit.css` | Main editor styles |
| `package.json` | Project scripts and dependencies |

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `packages/svgcanvas/` | Core drawing engine (SVG manipulation logic) |
| `packages/svgcanvas/core/` | Canvas modules (path, draw, select, history, etc.) |
| `src/editor/components/` | React UI components (buttons, pickers, menus) |
| `src/editor/dialogs/` | Modal dialogs (export, preferences, etc.) |
| `src/editor/panels/` | Side panels (top, left, bottom, layers) |
| `src/editor/extensions/` | Plugin extensions (shapes, connectors, etc.) |
| `src/editor/locale/` | Internationalization files (50+ languages) |
| `tests/unit/` | Vitest unit tests |
| `tests/e2e/` | Playwright end-to-end tests |
| `archive/` | Legacy docs, examples, untested extensions |

---

## 4. Architecture Overview

### Two-Layer Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Your Custom Code                         │
│           (Extensions / Features / Customizations)          │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  Extension API                                │
│                                                              │
│   svgCanvas methods:                                        │
│     • addSvgElementFromJson()                               │
│     • setStrokeAttr()                                       │
│     • getSelectedElements()                                 │
│     • changeSelectedAttribute()                             │
│     • getSvgContent()                                       │
│                                                              │
│   svgEditor methods (via this):                             │
│     • updateCanvas()                                       │
│     • showPalette()                                         │
│     • setConfig()                                           │
│     • addExtension()                                        │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│             packages/svgcanvas (Core Engine)                 │
│                                                              │
│   • SVG DOM manipulation                                    │
│   • Drawing operations                                       │
│   • History management (undo/redo)                          │
│   • Selection handling                                       │
│   • Path operations                                          │
│   • Transform calculations                                   │
└─────────────────────────────────────────────────────────────┘
```

### Monorepo Structure

```
svgedit/
├── packages/
│   ├── svgcanvas/           # Core drawing engine (logic layer)
│   │   ├── core/            # SVG manipulation modules
│   │   ├── common/          # Shared utilities
│   │   └── dist/            # Built output
│   └── react-test/          # React integration test
├── src/
│   └── editor/              # UI layer (React components, panels)
├── dist/                    # Built output
├── tests/                   # Unit + E2E tests
├── archive/                 # Legacy docs and examples
├── vite.config.mjs          # Build configuration
└── package.json             # Project scripts
```

### Module Initialization Pattern

Canvas modules use an `init()` function pattern that sets up internal state and returns a method bundle:

```javascript
// Example from history.js
export const init = () => {
  // Setup internal state
  // Return methods
  return { undo, redo, getHistory }
}
```

This allows lazy initialization and dependency injection.

---

## 5. Extension System

The recommended way to add functionality is via the extension system.

### Basic Extension Structure

Create your extension in `src/editor/extensions/ext-yourcname/`:

```
ext-yourname/
├── ext-yourname.js         # Main extension file
├── ext-yourname-icon.xml    # SVG icons for toolbar
└── locale/
    └── en.js               # English locale strings
```

### Extension Template

```javascript
// ext-yourname.js
export default {
  name: 'yourname',  // Unique identifier (can be omitted, derived from filename)

  init(svgCanvas) {
    // svgCanvas: methods from the canvas engine
    // this: Editor instance with UI methods

    return {
      svgicons: 'extensions/yourname-icon.xml',

      // Buttons to add to toolbar
      buttons: [
        {
          id: 'tool_yourcname',
          icon: 'yourname-icon',
          title: 'Your Tool',
          key: 'y'  // Shortcut key
        }
      ],

      // Mouse event handlers
      mouseDown(opts) {
        // Called when mouse is pressed
      },

      mouseUp(opts) {
        // Called when mouse is released
      },

      mouseMove(opts) {
        // Called when mouse moves
      },

      // Context tools (shown when element is selected)
      context_tools: [
        { /* ... */ }
      ],

      // Internationalization
      addLangData({ importLocale }) {
        return importLocale().then(langData => ({ en: langData }))
      }
    }
  }
}
```

### Reference Extensions

| Extension | Purpose |
|-----------|---------|
| `ext-helloworld` | Minimal example - start here! |
| `ext-shapes` | Rectangle, ellipse, polygon tools |
| `ext-connector` | Connection lines between elements |
| `ext-polystar` | Polygon and star tools |
| `ext-storage` | Local storage save/load |
| `ext-grid` | Grid overlay |
| `ext-eyedropper` | Color picker tool |
| `ext-markers` | Arrow markers |
| `ext-panning` | Pan/scroll canvas |

### Extension API Reference

Available via the `svgCanvas` parameter in `init()`:

```javascript
// Element operations
svgCanvas.addSvgElementFromJson({ element: 'rect', attributes: {...} })
svgCanvas.getSelectedElements()
svgCanvas.getSvgContent()
svgCanvas.clear()
svgCanvas.deleteSelectedElements()
svgCanvas.changeSelectedAttribute(attr, val)

// Selection
svgCanvas.selectAll()
svgCanvas.clearSelection()
svgCanvas.addToSelection(elems)
svgCanvas.removeFromSelection(elems)

// History
svgCanvas.undo()
svgCanvas.redo()

// Drawing
svgCanvas.setMode('select')  // select, rect, circle, path, text, etc.

// Properties
svgCanvas.setStrokeAttr({ color: '#000', width: 2 })
svgCanvas.setFillAttr('#fff')
```

Available via `this` (Editor instance):

```javascript
this.updateCanvas()
this.showPalette(callback)
this.setConfig({ ... })
this.addExtension('namespace', extension)
this.curConfig   // Current configuration
this.uiStrings   // Current locale strings
```

---

## 6. Configuration System

### svgedit-config-iife.js

For customizations that run before the editor loads, create `svgedit-config-iife.js` in the project root:

```javascript
svgEditor.setConfig({
  // Canvas dimensions
  dimensions: [800, 600],

  // Default fill/stroke
  initFill: { color: 'FF0000' },
  initStroke: { color: '000000', width: 2 },

  // Extensions to load
  extensions: ['ext-yourname.js'],

  // Custom stylesheets
  stylesheets: ['@default', 'my-custom.css'],

  // Prevent local storage loading
  noStorageOnLoad: true
})

// Load an extension programmatically
svgEditor.addExtension('my_namespace', async () => ({
  name: 'myaction',
  callback() { console.log('loaded!') }
}))
```

### Configuration Options

Full list of options available in `docs/tutorials/ConfigOptions.md` and the API docs.

Key options:
- `dimensions` - Canvas size `[width, height]`
- `initFill` / `initStroke` - Default colors
- `extensions` - Array of extension paths to load
- `stylesheets` - CSS files to include
- `noStorageOnLoad` - Prevent loading from localStorage
- `canvas_expansion` - Expand canvas outside viewport
- `border` - Canvas border size

---

## 7. Loading Custom Extensions

### Option A: Via svgedit-config-iife.js

```javascript
svgEditor.setConfig({
  extensions: ['ext-yourname.js']
})
```

### Option B: Via URL Parameter

```
http://localhost:8000/?extensions=ext-yourname.js
```

### Option C: Programmatically

```javascript
svgEditor.addExtension('my_namespace', async () => ({
  name: 'myaction',
  callback() {
    // Your extension code
  }
}))
```

### Option D: Direct Import

```javascript
// In svgedit-config-iife.js
import MyExtension from './extensions/ext-myname/ext-myname.js'
svgEditor.addExtension('myname', MyExtension)
```

---

## 8. Testing

### Unit Tests (Vitest)

```bash
# Run all unit tests
npm test

# Run specific test file
npx vitest run tests/unit/path.test.js

# Run with coverage
npx vitest run --coverage

# Watch mode (auto-reload on changes)
npx vitest
```

Tests are in `tests/unit/` and follow the pattern `*.test.js`.

### End-to-End Tests (Playwright)

```bash
# Run E2E tests
node scripts/run-e2e.mjs

# Or with preview server
npm run start:e2e &
node scripts/run-e2e.mjs
```

Tests are in `tests/e2e/` and use Playwright's page/expect API.

### Running All Tests

```bash
npm test
```

This runs linting, unit tests, and E2E tests in sequence.

---

## 9. Building for Production

### Build All

```bash
npm run build
```

This builds:
1. `packages/svgcanvas` → `dist/svgcanvas.js`
2. `packages/react-test` → `dist/react-test.js`
3. `src/editor` → `dist/editor/`
4. Extensions → `dist/editor/extensions/`

### Output Structure

```
dist/
├── svgcanvas.js              # Canvas library bundle
├── react-test.js            # React test bundle
└── editor/
    ├── index.html            # Main editor
    ├── Editor.js             # Editor module
    ├── iife-Editor.js        # Standalone bundle
    ├── css/                  # Styles
    ├── images/               # Icons
    ├── locale/               # Translations
    └── extensions/           # Built extensions
```

### Preview Built Version

```bash
npm run start:e2e
# Then open http://localhost:8000/
```

---

## 10. Useful Docs & Resources

| Document | Description |
|----------|-------------|
| `docs/tutorials/ExtensionDocs.md` | Complete guide to creating extensions |
| `docs/tutorials/ConfigOptions.md` | All configuration options |
| `docs/tutorials/Events.md` | Event system documentation |
| `docs/tutorials/LocaleDocs.md` | Internationalization guide |
| `docs/tutorials/EditorAPI.md` | Editor API reference |
| `packages/svgcanvas/svgcanvas.d.ts` | TypeScript definitions for canvas API |
| `archive/untested-extensions/` | Historical extensions for reference |
| `archive/examples/` | Example SVG files |

### Key Classes & Modules

| Module | Purpose |
|--------|---------|
| `svgcanvas.svg-exec.js` | Main SVG document operations |
| `svgcanvas.path.js` | Path data parsing/generation |
| `svgcanvas.draw.js` | Drawing context |
| `svgcanvas.select.js` | Selection management |
| `svgcanvas.history.js` | History stack |
| `svgcanvas.utilities.js` | Utility functions |

---

## 11. Key Design Decisions

| Decision | Why It Matters |
|----------|---------------|
| **No JSX** | React uses `React.createElement()` calls directly |
| **Extension pattern** | Don't modify core files; extend via the extension API |
| **Two-layer separation** | UI (React) → Canvas (SVG logic) → SVG DOM |
| **i18n system** | Extensions should support multiple languages |
| **CSS naming** | UI components use `se-` prefix (e.g., `seButton`, `seMenu`) |
| **No localStorage by default** | Config `noStorageOnLoad` to prevent auto-save loading |

### Code Style

- Uses **StandardJS** for linting
- ES Modules (import/export)
- No semicolons at statement ends
- 2-space indentation

### Best Practices

1. **Create extensions, not forks** - Keep your changes in extensions where possible
2. **Respect the module pattern** - Use `init()` functions correctly
3. **Support i18n** - Add locale support for any user-facing strings
4. **Use SVG icons** - Create icon files in SVG format for consistency
5. **Test your extension** - Add unit tests in `tests/unit/`
6. **Follow CSS conventions** - Use `se-` prefix for custom UI elements

---

## Quick Start Checklist

- [ ] Fork/clone the repository
- [ ] `source ~/.nvm/nvm.sh && nvm use node`
- [ ] `npm install`
- [ ] `npm run build`
- [ ] `npm run start:e2e` → Open http://localhost:8000
- [ ] Read `docs/tutorials/ExtensionDocs.md`
- [ ] Create your first extension in `src/editor/extensions/ext-myname/`
- [ ] Run tests: `npm test`
- [ ] Build for production: `npm run build`

---

## Questions?

- GitHub Issues: https://github.com/SVG-Edit/svgedit/issues
- Documentation: `docs/tutorials/`