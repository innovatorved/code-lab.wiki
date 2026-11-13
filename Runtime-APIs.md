# Runtime APIs (`v0.4.0`)

`@innovatorved/code-lab` executes **JavaScript**, **TypeScript**, **C++20 WebAssembly**, and **Python 3.12 WebAssembly** inside isolated Web Workers with zero backend server dependencies.

---

## 1. Node.js v22 Built-In Modules (50 Modules)

All 50 Node.js built-in modules (`require('fs')` or `import fs from 'node:fs'`) are shimmed in pure JavaScript against the POSIX Virtual Filesystem:

`fs`, `fs/promises`, `path`, `crypto`, `events`, `stream`, `stream/promises`, `stream/web`, `stream/consumers`, `http`, `https`, `http2`, `net`, `tls`, `dgram`, `zlib`, `util`, `util/types`, `assert`, `assert/strict`, `buffer`, `url`, `querystring`, `timers`, `timers/promises`, `perf_hooks`, `string_decoder`, `dns`, `dns/promises`, `os`, `child_process`, `worker_threads`, `vm`, `readline`, `readline/promises`, `async_hooks`, `diagnostics_channel`, `v8`, `domain`, `cluster`, `repl`, `inspector`, `trace_events`, `wasi`, `tty`, `constants`, `console`, `module`, `process`, and `node:test`.

| Module Group | Capabilities |
| :--- | :--- |
| `fs` & `fs/promises` | Sync, callback, promise, and `ReadStream`/`WriteStream` APIs backed by `/workspace` and `/tmp`. |
| `http`, `https`, `http2`, `net` | In-memory loopback servers and clients (`createServer`, `request`, `connect`) registered in the Virtual Port Table (`:3000`, `:8080`). |
| `crypto` & `zlib` | `createHash`, `createHmac`, `randomUUID`, `randomBytes`, `scryptSync`, `pbkdf2Sync`, `gzipSync`, `deflateSync`, `crc32`. |
| `node:test` & `assert/strict` | `describe`, `test`, `it`, lifecycle hooks, subtests, and structured per-test timing telemetry. |
| `node:wasi` | Full **WASI Preview 1** host (`fd_read`, `fd_write`, `path_open`, `clock_time_get`, `proc_exit`) wired to the VFS. |

---

## 2. Bun v1.1 APIs (`Bun`, `'bun'`, `'bun:test'`, `'bun:sqlite'`)

- **`Bun.serve({ port, fetch, error })`** — Loopback HTTP server reachable from `curl`, `fetch()`, and Web Preview.
- **`Bun.file(path)` & `Bun.write(dest, data)`** — Web `Blob` / `Response` VFS file IO.
- **`bun:sqlite`** — In-memory and VFS-persisted relational SQLite engine with transactions, aggregates, and parameterized queries.
- **`bun:test`** — `expect()` matchers (`toBe`, `toEqual`, `toContain`, `toThrow`), `describe`, `test`, `it`, and `mock()`.
- **`Bun.password`, `Bun.hash()`, `Bun.sleep()`, `Bun.spawn()`** — Native Bun runtime helpers.

---

## 3. Real C++20 in WebAssembly (`@innovatorved/code-lab/extensions/cpp`)

On-demand WebAssembly **Clang/LLVM + LLD (`wasm-ld`) + WASI `libc++`** toolchain (`~35 MB`, downloaded only when used and cached in `IndexedDB`):

- **Standards & Flags**: `-std=c++17`, `-std=c++20` *(default)*, `-std=c++23`, `-O0`..`-O3`.
- **Pre-Mounted Headers**:
  - `<bits/stdc++.h>` — Complete STL competitive-programming umbrella header.
  - `<codelab/dsa.hpp>` — `ListNode`, `TreeNode`, `buildLinkedList`, `buildBinaryTree`.
  - `<codelab/test.hpp>` — `DESCRIBE`, `TEST`, `ASSERT_EQ`, `ASSERT_TRUE`, `CODELAB_TEST_EXIT_CODE()`.
- **Diagnostics**: Live Clang stderr parser (`applyClangStderrDiagnostics`) maps compiler errors directly to wavy editor squiggles and the Problems drawer.

---

## 4. Python 3.12 in WebAssembly (`@innovatorved/code-lab/extensions/python`)

On-demand **CPython 3.12** WebAssembly runtime powered by Pyodide and cached in `IndexedDB`:

- **Bidirectional VFS Sync**: Reads and writes files seamlessly in `/workspace`.
- **Built-in DSA & Test Helpers (`/usr/lib/python/`)**:
  - `codelab_dsa.py` — `ListNode`, `TreeNode`, `MinHeap`, `MaxHeap`, list/tree builders.
  - `codelab_test.py` — `describe`, `it`, `assert_equal` structured test runner + `pytest` CLI compatibility.
- **Language Service**: Traceback-to-squiggle diagnostics (`applyPythonTracebackDiagnostics`), static linting (`analyzePythonSource`), and formatting (`formatPythonSource`).

---

## 5. Package Management (`npm`, `pnpm` & `bun add`)

Run `npm i <pkg>`, `pnpm add <pkg>`, or `bun add <pkg>` in the terminal to resolve and fetch real packages (plus transitive dependencies and `exports` subpaths) from jsDelivr into `/workspace/node_modules/<pkg>` and update `package.json`.
