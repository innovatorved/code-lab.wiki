# Plugin System & Modular Extensions (`v0.2.0`)

`@innovatorved/code-lab` provides a modular extension architecture (`instance.use(plugin, options)`) and a dual event bus (imperative `.on()` / `.off()` subscriptions + DOM `CustomEvent` bubbling) for extending the workbench with language runtimes (`javascript`, `typescript`, `cpp`), guided challenges (`guided-lab`), telemetry, LMS grading hooks, and custom workspace snapshotting.

---

## 1. Built-In Modular Extensions (`@innovatorved/code-lab/extensions/*`)

By default, `@innovatorved/code-lab` boots as a lean, zero-dependency browser IDE with JavaScript (`node` v22 & `bun` v1.1) enabled out of the box. Additional languages and curriculum features are opt-in subpath extensions:

| Subpath Import | Exported Functions | Bundle Impact | Description |
| :--- | :--- | :--- | :--- |
| `@innovatorved/code-lab/extensions/javascript` | `javascriptExtension`, `createJavascriptExtension` | `0 MB` (Built-in) | Zero-dependency JavaScript (Node.js v22 & Bun v1.1) language registration (`id: 'js'`, `entry: 'demo.js'`, `testEntry: 'test.js'`). Pre-registered by default. |
| `@innovatorved/code-lab/extensions/typescript` | `typescriptExtension`, `createTypescriptExtension` | `0 MB` (Built-in transpiler) | Opt-in TypeScript language registration (`id: 'ts'`, `entry: 'demo.ts'`, `testEntry: 'test.ts'`) with in-worker TS/TSX transpilation and `tsc` diagnostics. |
| `@innovatorved/code-lab/extensions/cpp` | `cppExtension`, `createCppExtension`, `compileAndRunCpp`, `CPP_BUILTIN_HEADERS` | `~35 MB` on demand (Cached in `IndexedDB`) | Opt-in **Real C++20 in WebAssembly** toolchain (`Clang/LLVM` + `wasm-ld` + WASI `libc++` sysroot) with `<bits/stdc++.h>`, `<codelab/dsa.hpp>`, `<codelab/test.hpp>`, and POSIX shell `g++` / `clang++` / `c++` + `./a.out` execution. |
| `@innovatorved/code-lab/extensions/guided-lab` | `guidedLabExtension`, `createGuidedLabExtension` | `0 MB` | Opt-in TutorialKit / Codedamn-style step-by-step challenge drawer, hints, solution diffing, and multi-language (`JS` / `TS` / `C++20`) switcher. |

### Using Language & Guided Lab Extensions Together

```ts
import CodeLab from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';

const lab = CodeLab.mount('#ide', {
  id: 'lru-cache-lab',
  title: 'LRU Cache (JS / TS / C++20)',
  language: 'cpp'
})
  .use(typescriptExtension)
  .use((wb) =>
    cppExtension(wb, {
      std: 'c++20',          // 'c++17' | 'c++20' | 'c++23'
      optLevel: '-O2',       // '-O0' | '-O1' | '-O2' | '-O3'
      cacheInIndexedDB: true // Persist ~35 MB Clang/WASI assets in IndexedDB
    })
  )
  .use((wb) =>
    guidedLabExtension(wb, {
      steps: [
        {
          id: 'step-1',
          title: 'Step 1: O(1) get and put',
          targetFile: 'src/lru.hpp',
          instructions: 'Implement `LRUCache::get` and `LRUCache::put` using `std::list` and `std::unordered_map`.',
          testNames: ['evicts least recently used key']
        }
      ],
      cppStarterFiles: {
        'src/lru.hpp': '#pragma once\n#include <bits/stdc++.h>\nclass LRUCache {\npublic:\n  LRUCache(int cap) {}\n  int get(int key) { return -1; }\n  void put(int key, int val) {}\n};\n',
        'src/test.cpp': '#include <codelab/test.hpp>\n#include "lru.hpp"\nint main() {\n  DESCRIBE("LRUCache", {\n    TEST("evicts least recently used key", {\n      LRUCache cache(2);\n      cache.put(1, 10);\n      cache.put(2, 20);\n      ASSERT_EQ(cache.get(1), 10);\n      cache.put(3, 30);\n      ASSERT_EQ(cache.get(2), -1);\n    });\n  });\n  return CODELAB_TEST_EXIT_CODE();\n}\n'
      }
    })
  );
```

### Built-In C++20 Headers (`CPP_BUILTIN_HEADERS`)

When `cppExtension` is installed (or `compileAndRunCpp` is called), the virtual filesystem automatically mounts:
- `<bits/stdc++.h>`: Competitive programming umbrella header (`<iostream>`, `<vector>`, `<string>`, `<algorithm>`, `<map>`, `<unordered_map>`, `<set>`, `<unordered_set>`, `<queue>`, `<stack>`, `<deque>`, `<list>`, `<numeric>`, `<functional>`, `<memory>`, `<optional>`, `<variant>`, `<tuple>`, `<cmath>`, `<climits>`, `<cassert>`, etc.).
- `<codelab/dsa.hpp>`: Standard LeetCode/DSA structures and builders:
  - `struct ListNode { int val; ListNode *next; ... }`
  - `struct TreeNode { int val; TreeNode *left; TreeNode *right; ... }`
  - `ListNode* buildLinkedList(const std::vector<int>& vals)` & `std::vector<int> linkedListToVector(ListNode* head)`
  - `TreeNode* buildBinaryTree(const std::vector<std::optional<int>>& vals)`
- `<codelab/test.hpp>`: Structured test harness (`DESCRIBE(suite, block)`, `TEST(name, block)`, `ASSERT_TRUE(cond)`, `ASSERT_EQ(a, b)`, `ASSERT_NE(a, b)`, `CODELAB_TEST_EXIT_CODE()`) that streams structured JSON test events directly into CodeLab's **Test Suite** drawer and **Verify Step** engine.

---

## 2. Registering Custom Plugins

Plugins can be passed either at initialization time via `options.plugins` or dynamically via `instance.use(plugin, options)`.

A plugin can be:
- A **function**: `(workbench, options) => void`
- Or an **object** with an `install` method: `{ install(workbench, options): void }`

### Passing Plugins at Mount Time

```js
import { CodeLab } from '@innovatorved/code-lab';

const telemetryPlugin = (lab) => {
  lab.on('run', ({ mode, entry, result }) => {
    console.log(`[Telemetry] ${lab.labId} ran ${entry} (${mode}) in ${result.durationMs}ms`);
  });

  lab.on('step-complete', ({ stepId, stepIndex, completedSteps }) => {
    console.log(`[Telemetry] Step ${stepIndex + 1} (${stepId}) passed!`, completedSteps);
  });
};

const lab = CodeLab.mount('#ide', {
  labId: 'rate-limiter-lab',
  title: 'Token-Bucket Rate Limiter',
  files: {
    'index.js': 'exports.allow = () => true;\n',
    'test.js': 'const assert = require("assert");\n'
  },
  plugins: [telemetryPlugin]
});
```

---

## 3. Event Bus Reference (`lab.on` / `lab.off`)

Every event can be subscribed to using either its short name (e.g. `'run'`) or its namespaced name (e.g. `'codelab:run'`). `lab.on(event, handler)` returns an `unsubscribe()` function.

| Event Name | Short Alias | Payload Properties | Description |
| :--- | :--- | :--- | :--- |
| `codelab:run` | `run` | `{ labId, mode: 'run' \| 'test', entry, result }` | Fired whenever a demo script or test suite finishes executing. |
| `codelab:change` / `codelab:code-change` | `change` / `code-change` | `{ labId, filename, path, code, content }` | Fired when a file is edited in Monaco or updated via `setFile()`. |
| `codelab:file-open` | `file-open` | `{ labId, filename }` | Fired when a file tab is opened and focused in the editor. |
| `codelab:file-create` | `file-create` | `{ labId, filename, content }` | Fired when a new file is created in the workspace. |
| `codelab:file-delete` | `file-delete` | `{ labId, filename }` | Fired when a file is deleted from the workspace. |
| `codelab:step-complete` / `codelab:step:pass` | `step-complete` / `step:pass` | `{ labId, step, stepId, stepIndex, index, completedSteps }` | Fired when all target tests for a guided step pass. |
| `codelab:lab-complete` | `lab-complete` | `{ labId, completedSteps }` | Fired when all guided steps in the lab have been completed. |
| `codelab:cpp-toolchain-status` | `cpp-toolchain-status` | `{ status, progress, message }` | Fired while downloading, caching, or compiling with the WASI C++20 toolchain. |
| `codelab:csp-violation` | `csp-violation` | `{ blockedURI, violatedDirective, effectiveDirective }` | Fired when a resource in Web Preview is blocked by Content Security Policy. |
