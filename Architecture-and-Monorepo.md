# Architecture & Monorepo

CodeLab is structured as a strict four-layer TypeScript workspace monorepo. Dependencies flow strictly downward from pure logic to UI components, with zero circular imports and zero upward layer violations enforced automatically in continuous integration.

---

## Four-Layer Workspace Structure

1. **Core Layer**: Pure TypeScript primitives with no DOM dependencies, including disposable lifecycle stores, typed event emitters, a constructor/decorator dependency injection container, and structured error classes.
2. **Platform Layer**:
   - **Virtual Filesystem**: Pluggable storage backends for in-memory, IndexedDB, and Origin Private File System (OPFS) persistence with atomic writes, path-traversal protection, and debounced file-watch events.
   - **Settings Service**: Comment-aware JSON parser, JSON Schema validator, and four-scope configuration cascade across default, user, workspace, and override scopes.
   - **Command & Keybinding Service**: Central command registry, boolean context expression evaluator, and cross-platform keyboard chord dispatcher.
3. **Domain Services Layer**:
   - **SQL Package**: Zero-dependency PostgreSQL 18 and SQLite 3 lexer, formatter, alias-aware autocomplete engine, engine error parser, and inline/playground editor surface.
   - **Editor Adapter**: Clean editor interface decoupling workbench state from Monaco Editor, paired with a zero-dependency textarea adapter for lightweight embeds and headless tests.
   - **Runtime, Terminal & Preview Services**: Isolated Web Worker execution host, PTY terminal service, and Content Security Policy preview coordinator.
4. **Workbench UI & Application Layer**:
   - **UI Package**: Theme service (Dark, Light, High-Contrast, and custom JSON palettes), native modal Settings dialog, and lazy plugin host.
   - **Web App Shell**: Composition root wiring all services into an embeddable browser IDE.

---

## Gzip Bundle Size Budgets

Every build verifies gzipped bundle sizes so lightweight embeds stay fast on mobile networks:

| Package Surface | Gzipped Size | Maximum Budget |
| :--- | :--- | :--- |
| Standalone SQL Editor (JS + CSS) | ~16.5 KB | 35 KB |
| PTY Terminal Engine | ~10.2 KB | 45 KB |
| Headless Worker Runtime | ~83.4 KB | 250 KB |
| Full Multi-File IDE Workbench (JS + CSS) | ~506.1 KB | 650 KB |

---

## Continuous Integration Matrix

Every commit is verified across Bun, Node.js 20, 22, and 24, and real headless browsers:

- Deterministic CommonJS, ES module, UMD, and TypeScript declaration builds.
- Static layer-boundary verification and bundle size budget checks.
- Strict TypeScript compilation across all workspace packages.
- 47 unit, integration, security, and stress test suites executed under both Bun and Node.js.
- Cross-browser Playwright end-to-end suites (Chromium, Firefox, and WebKit) covering workbench execution, XSS/CSP isolation, and keyboard accessibility.
