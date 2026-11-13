# CodeLab Documentation (`v0.4.0`)

`@innovatorved/code-lab` (`v0.4.0`) is a modular, browser-native IDE workbench, Web Worker execution runtime (**Node.js v22**, **Bun v1.1**, **TypeScript**, **C++20 Clang/LLVM WASI**, **Python 3.12 CPython WASI**), POSIX shell with **71 UNIX coreutils**, public GitHub cloner (`git clone`), and standalone **SQL Inline Editor & Playground** (`@innovatorved/code-lab/sql`).

Everything runs inside the client browser with zero backend containers and zero `SharedArrayBuffer` / COOP-COEP header requirements.

- **Live Cloud IDE**: [https://code-lab-3dr.pages.dev](https://code-lab-3dr.pages.dev)
- **npm Package**: [`@innovatorved/code-lab`](https://www.npmjs.com/package/@innovatorved/code-lab)

---

## Core Capabilities

- **4-Layer Modular Architecture (`v0.4.0`)**: Strict one-way workspace DAG (`core` → `platform` → `services` → `ui` → `apps/web`) with Dependency Injection (`ServiceCollection`), `.codelab/settings.json` + `.codelab/keybindings.json`, `<dialog>` Settings UI (`Cmd+,`), Dark / Light / High-Contrast themes, and declarative plugins.
- **SQL Playground & Inline Editor (`@innovatorved/code-lab/sql`)**: `~16.5 KB` gzipped zero-dependency `PostgreSQL 18` + `SQLite 3` pack supporting `'inline'`, `'playground'`, and `'workbench'` modes, `formatSql`, schema-aware table-alias autocomplete, engine error squiggles, and WCAG 2.1 AA keyboard navigation.
- **Node.js v22, Bun v1.1 & WebAssembly Languages**:
  - **JavaScript & Bun**: Active out of the box with 50 Node.js built-in modules, `Bun.serve()`, `bun:test`, `bun:sqlite`, and `npm`/`pnpm`/`bun add`.
  - **TypeScript (`extensions/typescript`)**: Workspace TS models, `tsc` diagnostics, and in-worker TS/TSX execution.
  - **Real C++20 (`extensions/cpp`)**: On-demand Clang/LLVM + LLD + WASI `libc++` sysroot cached in `IndexedDB` with `<bits/stdc++.h>`, `<codelab/dsa.hpp>`, and `<codelab/test.hpp>`.
  - **Python 3.12 (`extensions/python`)**: On-demand Pyodide CPython 3.12 cached in `IndexedDB` with bidirectional VFS sync, `pytest`, `codelab_dsa.py`, and `codelab_test.py`.
- **POSIX Shell & 71 UNIX Coreutils**: Multi-session PTY terminal with pipelines (`|`), redirects (`>`, `>>`, `<`, `2>&1`, `<<<`, `<<EOF`), background jobs (`&`), foreground command locking (`Ctrl+C`), `git clone` from public GitHub repos, `curl`, `hey`, `chaos`, `sqlite3`, `redis-cli`, and `serve`.
- **Guided Labs & Headless Runtime**: Step-by-step curriculum stepper (`extensions/guided-lab`) with hints, Monaco side-by-side diffs, and headless worker execution (`@innovatorved/code-lab/runtime`).

---

## Wiki Pages

| Page | Summary |
| :--- | :--- |
| **[Quick Start](Quick-Start)** | NPM, Bun, `<code-lab>` custom element, and CDN setup |
| **[SQL Playground & Inline Editor](SQL-Playground-and-Inline-Editor)** | `@innovatorved/code-lab/sql` modes, dialects, autocomplete, formatter & SQL Guided Labs |
| **[Integration Guide](Integration-Guide)** | React, Next.js (App Router), and Vite recipes |
| **[Workbench Configuration](Workbench-Configuration)** | Options, `.codelab/*` settings/keybindings, instance methods, events, and shortcuts |
| **[Runtime APIs](Runtime-APIs)** | Node.js v22 (50 built-ins), Bun v1.1, C++20 WASI, and Python 3.12 WASI |
| **[POSIX Shell & Coreutils](POSIX-Shell-and-Coreutils)** | Shell AST syntax and all 71 UNIX commands |
| **[HTTP Servers & Networking](HTTP-Servers-and-Networking)** | Loopback port table, background servers, `curl`, and Web Preview |
| **[Headless Runtime](Headless-Runtime)** | Zero-UI grading and programmatic test execution |
| **[Authoring Guided Labs](Authoring-Guided-Labs)** | Step-by-step challenges across JS, TS, C++20, Python 3.12, and SQL |
| **[Plugin System](Plugin-System)** | Declarative plugins, language packs, and event hooks |
| **[Architecture & Monorepo](Architecture-and-Monorepo)** | Workspace packages, DI container, and VFS storage backends |

---

## System Overview

```
┌───────────────────────────────────────────────────────────────────┐
│                          Browser Main Thread                      │
│                                                                   │
│  ┌──────────────────────────────┐  ┌───────────────────────────┐  │
│  │   CodeLab Workbench (IDE)    │  │  @innovatorved/code-lab   │  │
│  │ • EditorAdapter (Monaco/Text)│  │           /sql            │  │
│  │ • File Explorer & Diff Modal │  │ • inline | playground     │  │
│  │ • Multi-Tab PTY Terminal     │  │ • PostgreSQL 18 / SQLite 3│  │
│  │ • Settings Dialog & Plugins  │  │ • formatSql & Autocomplete│  │
│  │ • 6-Tab Drawer & Web Preview │  │ • ~16.5 KB gzip (0 WASM)  │  │
│  └──────────────┬───────────────┘  └───────────────────────────┘  │
│                 │ postMessage + Service Worker (/preview-sw.js)   │
│                 ▼                                                 │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                Isolated Web Worker Sandbox                  │  │
│  │ • POSIX Shell AST + 71 UNIX Coreutils + git clone           │  │
│  │ • Virtual Filesystem (Memory / IndexedDB / OPFS)            │  │
│  │ • Node.js v22 (50 built-ins) + Bun v1.1 (serve/test/sqlite) │  │
│  │ • C++20 Clang/LLVM WASI + Python 3.12 Pyodide WASI          │  │
│  │ • Virtual Loopback HTTP/TCP Port Table (:3000, :8080)       │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```
