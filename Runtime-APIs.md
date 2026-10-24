# Node.js v22, Bun v1.1 & WASI C++20 Runtime APIs (`v0.2.0`)

`@innovatorved/code-lab` executes JavaScript, TypeScript, and WebAssembly C++20 binaries inside an isolated Web Worker sandbox with zero backend server dependencies.

---

## 1. Node.js Built-In Modules (50 Modules)

All 50 Node.js built-in modules (`require('fs')` or `import fs from 'node:fs'`) are shimmed in pure JavaScript:

`fs`, `fs/promises`, `path`, `crypto`, `events`, `stream`, `stream/promises`, `stream/web`, `stream/consumers`, `http`, `https`, `http2`, `net`, `tls`, `dgram`, `zlib`, `util`, `util/types`, `assert`, `assert/strict`, `buffer`, `url`, `querystring`, `timers`, `timers/promises`, `perf_hooks`, `string_decoder`, `dns`, `dns/promises`, `os`, `child_process`, `worker_threads`, `vm`, `readline`, `readline/promises`, `async_hooks`, `diagnostics_channel`, `v8`, `domain`, `cluster`, `repl`, `inspector`, `trace_events`, `wasi`, `tty`, `constants`, `console`, `module`, `process`, and `node:test`.

| Module | Key Methods & Classes Supported |
| :--- | :--- |
| `fs` & `fs/promises` | `readFileSync`, `writeFileSync`, `appendFileSync`, `readdirSync`, `statSync`, `lstatSync`, `existsSync`, `mkdirSync`, `rmdirSync`, `rmSync`, `unlinkSync`, `renameSync`, `copyFileSync`, `cpSync`, `symlinkSync`, `readlinkSync`, `openSync`, `readSync`, `writeSync`, `fsyncSync`, `closeSync`, `createReadStream`, `createWriteStream`, plus full `fs/promises`. |
| `http`, `https`, `http2` | In-memory loopback HTTP server and client: `createServer`, `request`, `get`, `Agent`, `Server`. Registers virtual listening ports (`:3000`, `:8080`) reachable via `curl`, `fetch()`, and the Web Preview tab. |
| `net`, `tls`, `dgram` | In-memory virtual TCP/UDP loopback: `createServer`, `connect`, `createConnection`, `Socket`, `Server`, `isIP`. |
| `crypto` & `zlib` | `createHash('sha256' \| 'sha512' \| 'md5')`, `createHmac`, `randomUUID`, `randomBytes`, `timingSafeEqual`, `scryptSync`, `pbkdf2Sync`, and `zlib` (`gzipSync`, `gunzipSync`, `deflateSync`, `inflateSync`, `crc32`). |
| `node:test` & `assert/strict` | Structured test harness with `describe`, `test`, `it`, `before`, `after`, `beforeEach`, `afterEach`, subtests, assertions, and per-test timing capture. |
| `wasi` (`node:wasi`) | Full **WASI Preview 1** host implementation (`args_get`, `environ_get`, `fd_read`, `fd_write`, `fd_seek`, `fd_close`, `path_open`, `clock_time_get`, `random_get`, `proc_exit`) backed directly by the POSIX Virtual File System. |

---

## 2. Bun v1.1 Runtime APIs (`Bun`, `'bun'`, `'bun:test'`, `'bun:sqlite'`)

- **`Bun.serve({ port, fetch, error })`**: Starts an HTTP server bound directly to the shared `VirtualPortTable`.
- **`Bun.file(path)` & `Bun.write(dest, data)`**: Reads and writes files directly to the POSIX VFS using Web standard `Blob` / `Response` streams.
- **`bun:sqlite` (`new Database(':memory:' | '/workspace/app.db')`)**: Relational SQL engine supporting `CREATE TABLE`, `DROP TABLE`, `INSERT`, `UPDATE`, `DELETE`, `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `LIMIT`, `OFFSET`, aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), parameterized queries, and `db.transaction(fn)`.
- **`bun:test`**: Jest/Vitest-compatible `expect()` matchers (`toBe`, `toEqual`, `toContain`, `toThrow`, `toHaveLength`, etc.) plus `describe`, `test`, `it`, `beforeAll`, `afterAll`, `beforeEach`, `afterEach`, and `mock()`.
- **`Bun.password`, `Bun.hash()`, `Bun.sleep()`, `Bun.spawn()`**: Native Bun utility shims.

---

## 3. Real C++20 in WebAssembly (`@innovatorved/code-lab/extensions/cpp`)

CodeLab `v0.2.0` ships an opt-in WebAssembly Clang/LLVM + LLD (`wasm-ld`) + WASI `libc++` sysroot toolchain (`~35 MB` downloaded on demand and cached in `IndexedDB`):

- **Standards Supported**: `-std=c++17`, `-std=c++20` *(default)*, `-std=c++23`.
- **Optimization Levels**: `-O0`, `-O1`, `-O2` *(default)*, `-O3`.
- **Pre-Mounted Headers in VFS**:
  - `<bits/stdc++.h>`: Competitive programming STL header umbrella.
  - `<codelab/dsa.hpp>`: `ListNode`, `TreeNode`, `buildLinkedList`, `linkedListToVector`, `buildBinaryTree`.
  - `<codelab/test.hpp>`: `DESCRIBE`, `TEST`, `ASSERT_TRUE`, `ASSERT_EQ`, `ASSERT_NE`, `CODELAB_TEST_EXIT_CODE()` for unit testing and Guided Lab step verification.

---

## 4. Package Management (`npm`, `pnpm` & `bun add`)

Run `npm i <pkg>`, `pnpm add <pkg>`, or `bun add <pkg>` in the terminal to fetch real packages and transitive dependencies from jsDelivr into `/workspace/node_modules/<pkg>` and update `/workspace/package.json`.
