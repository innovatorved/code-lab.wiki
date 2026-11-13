# Architecture & Monorepo (`v0.4.0`)

`@innovatorved/code-lab` is organized as a strict 4-layer TypeScript workspace monorepo with one-way dependency rules enforced in CI by `bun run check:boundaries` and gzip bundle budgets enforced by `bun run check:size`.

---

## 1. 4-Layer Workspace DAG

Dependencies flow strictly downward (`0` circular imports, `0` upward imports):

1. **Layer 0 — Core (`packages/core`, `@code-lab/core`)**: Pure TypeScript primitives with zero DOM globals (`IDisposable`, `DisposableStore`, typed `Emitter<T>`, `ServiceCollection` DI container, `createDecorator`, and `CodeLabError`).
2. **Layer 1 — Platform (`packages/fs`, `packages/settings`, `packages/commands`)**:
   - `@code-lab/fs`: Pluggable Virtual Filesystem (`MemoryBackend`, `IndexedDBBackend`, `OPFSBackend`) with atomic writes, path-traversal guards, and debounced watch events.
   - `@code-lab/settings`: JSONC parser, JSON Schema validator, and 4-scope `ConfigurationService` (`default < user < workspace < override`).
   - `@code-lab/commands`: `CommandRegistry`, `when`-clause evaluator, and chord-aware `KeybindingService`.
3. **Layer 2 — Domain Services (`packages/sql`, `packages/editor`, `packages/runtime`, `packages/terminal`, `packages/preview`)**:
   - `@code-lab/sql`: Zero-dependency `PostgreSQL 18` & `SQLite 3` tokenizer, formatter, alias-aware completer, error parser, and `inline`/`playground` UI.
   - `@code-lab/editor`: Swappable `IEditorAdapter` (`MonacoEditorAdapter` + zero-dependency `TextareaEditorAdapter` fallback).
   - `@code-lab/runtime`, `@code-lab/terminal`, `@code-lab/preview`: Worker sandbox host, PTY terminal service, and CSP-guarded preview service.
4. **Layer 3 — Workbench UI & Shell (`packages/ui`, `apps/web`)**:
   - `@code-lab/ui`: `ThemeService` (`dark`, `light`, `high-contrast`, custom JSON), `<dialog>` Settings modal, and lazy `PluginHost`.
   - `apps/web`: Embeddable `createModularIde` composition root.

---

## 2. Gzip Bundle Size Budgets

Enforced on every build via `bun run check:size`:

| Bundle | Gzipped Size | Budget |
| :--- | :--- | :--- |
| `@innovatorved/code-lab/sql` (`code-lab-sql.esm.js` + `code-lab-sql.css`) | `~16.5 KB` | `< 35 KB` |
| `@innovatorved/code-lab/terminal` (`terminal.esm.js`) | `~10.2 KB` | `< 25 KB` |
| `@innovatorved/code-lab/runtime` (`runtime.esm.js`) | `~83.0 KB` | `< 120 KB` |
| `@innovatorved/code-lab` (`code-lab.esm.js` + `code-lab.css`) | `~506 KB` | `< 600 KB` |

---

## 3. Quality & CI Gates

Every push and pull request runs across **Bun**, **Node.js 20 / 22 / 24**, and **Playwright (Chromium, Firefox, WebKit)**:

- `bun run build` — Deterministic ESM/CJS/UMD bundles + hoisted `.d.ts` declarations.
- `bun run check:boundaries` & `bun run check:size` — Architectural DAG and gzip size enforcement.
- `bun run typecheck` & `bun run typecheck:strict` — Strict TypeScript verification across all workspace packages.
- `node tests/run-all.js` — 47 automated unit, integration, security, and stress test suites.
- `bun run test:browser:all` — Real browser E2E, XSS/CSP sandbox isolation, and WCAG keyboard navigation across Chromium, Firefox, and WebKit.
