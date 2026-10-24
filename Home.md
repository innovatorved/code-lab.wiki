# CodeLab Documentation & Wiki (`v0.2.0`)

`@innovatorved/code-lab` is a browser-native code IDE, modular guided challenge engine (`@innovatorved/code-lab/extensions/guided-lab`), modular language extension system (`javascript`, `typescript`, and real WebAssembly `cpp`), POSIX shell with 67 UNIX coreutils, public GitHub repository cloner (`git clone`), and Web Worker execution runtime for **Node.js v22**, **Bun v1.1** (JavaScript & TypeScript), and **C++20 (Clang/LLVM + WASI)** with Zod type safety and zero backend server dependencies.

It runs entirely inside the client browser with zero backend server dependencies, zero Docker containers, and zero `SharedArrayBuffer` / COOP / COEP requirements.

---

## Key Capabilities

- **Modular Architecture (`v0.2.0`)**: Pure, general-purpose browser IDE (`code-lab`) by default with File Explorer, Monaco Editor, PTY Terminal, and zero-dependency **JavaScript + Node.js/Bun** execution out of the box. Additional languages (`@innovatorved/code-lab/extensions/typescript` and `@innovatorved/code-lab/extensions/cpp`) and curriculum features (`@innovatorved/code-lab/extensions/guided-lab`) are opt-in modular extensions.
- **Real C++20 in WebAssembly (`@innovatorved/code-lab/extensions/cpp`)**: Compile and run real C++17/C++20/C++23 code natively in the browser via a WebAssembly Clang/LLVM + LLD (`wasm-ld`) + WASI `libc++` sysroot toolchain (~35 MB downloaded on demand only when the C++ extension is used and cached in `IndexedDB`). Includes `<bits/stdc++.h>`, `<codelab/dsa.hpp>` (`ListNode`, `TreeNode`, `buildLinkedList`, `buildBinaryTree`), and `<codelab/test.hpp>` (`DESCRIBE`, `TEST`, `ASSERT_EQ`) wired directly into the Test Suite drawer and Guided Lab step verification.
- **Interactive IDE Workbench**: Multi-file Monaco editor, hierarchical file tree with drag-and-drop, workspace folder switcher, decoupled editor tabs, command palette (`Cmd+Shift+P`), quick open (`Cmd+P`), breadcrumbs, diff viewer, and Geist monochrome dark/light themes.
- **Interactive PTY Terminal**: Full terminal emulator with inline prompt (`codelab:/workspace$ `), cursor navigation, history (`Up`/`Down`), `Ctrl+R` reverse-i-search, `Tab` auto-completion, `Ctrl+C` interrupt, `Ctrl+L` clear, and 256-color / TrueColor ANSI support.
- **POSIX Shell & 67 UNIX Coreutils**: Pure-JS AST interpreter supporting pipelines (`|`), redirects (`>`, `>>`, `<`, `2>&1`, `<<<`, `<<EOF`), control flow (`if`/`for`/`while`/`case`), functions, arithmetic `$((...))`, brace expansion `{1..5}`, and 67 UNIX commands (`g++`, `clang++`, `c++`, `git`, `ls`, `cat`, `grep`, `find`, `sed`, `awk`, `jq`, `tar`, `curl`, `hey`, `ab`, `wrk`, `chaos`, `sqlite3`, `redis-cli`, `nc`, `lsof`, `tsc`, `serve`, etc.) plus direct `./a.out` WASI binary execution.
- **Dual Runtime Support (Node.js v22 & Bun v1.1)**:
  - **Node.js**: 50 built-in modules (`fs`, `fs/promises`, `http`, `https`, `net`, `stream`, `events`, `crypto`, `zlib`, `vm`, `worker_threads`, `readline`, `module`, `node:test`, `assert`, etc.).
  - **Bun**: Native `.ts` transpilation, `Bun.serve()`, `Bun.file()`, `Bun.write()`, `Bun.spawn()`, `Bun.password`, `Bun.hash()`, `bun:test`, and VFS-backed `bun:sqlite`.
- **Persistent HTTP/TCP Servers & Dual Web Preview**: Start background servers (`node server.js &` or `bun run server.ts &`), test them with `curl http://localhost:3000` or global `fetch()`, and preview responses in the Ports table, an embedded **Web Preview** tab, or a popped-out browser tab backed by `preview-sw.js`.
- **NPM, pnpm & Bun Package Management**: `npm i <pkg>`, `pnpm add <pkg>`, and `bun add <pkg>` fetch real packages and transitive dependencies from jsDelivr into virtual `/workspace/node_modules/<pkg>`.
- **Step-by-Step Guided Challenges**: TutorialKit / Codedamn-style curriculum extension with targeted instructions, hints, automated test verification per step (across JS, TS, and C++20), and reference solutions.
- **Headless Runtime**: Programmatic execution engine (`@innovatorved/code-lab/runtime` and `compileAndRunCpp` from `@innovatorved/code-lab/extensions/cpp`) for running untrusted code and test suites without any DOM or UI.

---

## Installation (NPM & CDN — `v0.2.0`)

### NPM / Bun
```bash
bun add @innovatorved/code-lab
# or
npm install @innovatorved/code-lab
```

### CDN — jsDelivr (`v0.2.0`)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

### CDN — unpkg (`v0.2.0`)
```html
<link rel="stylesheet" href="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

---

## Documentation Index

1. **[Quick Start](https://github.com/innovatorved/code-lab/wiki/Quick-Start)** — Get running in 60 seconds via CDN (`jsDelivr` / `unpkg`) or NPM.
2. **[Integration Guide](https://github.com/innovatorved/code-lab/wiki/Integration-Guide)** — Embed CodeLab in React, Next.js, Vite, or static HTML.
3. **[Workbench Configuration & Options](https://github.com/innovatorved/code-lab/wiki/Workbench-Configuration)** — Complete options, instance methods, and events reference.
4. **[POSIX Shell & Coreutils](https://github.com/innovatorved/code-lab/wiki/POSIX-Shell-and-Coreutils)** — Syntax, pipelines, redirects, and 67 UNIX command reference (`g++`, `clang++`, `git clone`, `hey`, `chaos`, etc.).
5. **[Runtime APIs (Node, Bun & WASI C++20)](https://github.com/innovatorved/code-lab/wiki/Runtime-APIs)** — 50 Node built-ins, Bun APIs, TypeScript support, C++20 WASI toolchain, and package installation.
6. **[HTTP Servers & Networking](https://github.com/innovatorved/code-lab/wiki/HTTP-Servers-and-Networking)** — Port table, background servers, `curl`, and dual Web Preview.
7. **[Headless Runtime](https://github.com/innovatorved/code-lab/wiki/Headless-Runtime)** — Run JS/TS and C++20 code programmatically without mounting an editor.
8. **[Authoring Guided Labs](https://github.com/innovatorved/code-lab/wiki/Authoring-Guided-Labs)** — Schema and instructions for creating step-by-step coding challenges in JS, TS, and C++20.
9. **[Plugin System & Modular Extensions](https://github.com/innovatorved/code-lab/wiki/Plugin-System)** — Built-in language extensions (`javascript`, `typescript`, `cpp`), `guidedLabExtension`, `.use(plugin)`, and `.on()` event hooks.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                       Browser Window                        │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │               CodeLab Workbench (UI)                  │  │
│  │   • Monaco Editor (JS / TS / C++20)                   │  │
│  │   • Hierarchical File Tree & Breadcrumbs              │  │
│  │   • PTY Terminal Emulator (ANSI, Tab completion)      │  │
│  │   • 6-Tab Drawer: Tests, Terminal, Ports, Preview,    │  │
│  │                   Network, Virtual Disk (VFS)         │  │
│  └───────────────────────────┬───────────────────────────┘  │
│                              │ postMessage                   │
│                              ▼                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │            Web Worker Sandbox (Isolated)              │  │
│  │   • POSIX Shell AST Engine & 67 Coreutils             │  │
│  │   • Virtual Filesystem (/workspace, /tmp, /usr/include)│ │
│  │   • 50 Node.js Built-in Shims + Buffer + Crypto       │  │
│  │   • Bun Runtime Engine (Bun.serve, bun:test, sqlite)  │  │
│  │   • Real C++20 Clang/LLVM + LLD + WASI Preview 1      │  │
│  │   • Loopback HTTP & TCP Port Table (:3000, :8080)     │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```
