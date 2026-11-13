# Authoring Guided Labs (`v0.4.0`)

CodeLab provides an opt-in step-by-step challenge engine (`@innovatorved/code-lab/extensions/guided-lab`) supporting progressive coding labs across **JavaScript**, **TypeScript**, **C++20 (WASI)**, **Python 3.12 (WASI)**, and **SQL (`PostgreSQL 18` / `SQLite 3`)**.

---

## 1. `CodeLabStep` Schema

Each step in `steps` defines targeted instructions, editor focus, hints, and automated verification filters:

```ts
interface CodeLabStep {
  id: string;            // Unique step identifier
  title: string;         // Step title shown in the stepper header
  concept?: string;      // Optional concept callout summary
  instructions: string;  // GFM Markdown instructions (tables, [!TIP] alerts, code blocks)
  targetFile?: string;   // File automatically opened when selecting the step
  targetSymbol?: string; // Function, class, or TODO symbol focused in the editor
  hint?: string;         // Collapsible hint markdown
  testNames?: string[];  // Test names required to pass this step
}
```

---

## 2. Multi-Language Guided Lab (`JS` / `TS` / `C++20` / `Python 3.12`)

```ts
import CodeLab from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { pythonExtension } from '@innovatorved/code-lab/extensions/python';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';

const ide = CodeLab.mount('#container', {
  id: 'binary-search-lab',
  title: 'Binary Search',
  language: 'py'
})
  .use(typescriptExtension)
  .use((wb) => cppExtension(wb, { std: 'c++20' }))
  .use((wb) => pythonExtension(wb, { cacheInIndexedDB: true }))
  .use((wb) =>
    guidedLabExtension(wb, {
      starterFiles: {
        'src/solution.js': 'module.exports = { search: (nums, target) => -1 };\n',
        'src/test.js': 'const { test } = require("node:test");\nconst assert = require("node:assert/strict");\nconst { search } = require("./solution");\ntest("finds target", () => assert.equal(search([-1,0,3,5,9,12], 9), 4));\n'
      },
      cppStarterFiles: {
        'src/solution.hpp': '#pragma once\n#include <bits/stdc++.h>\nint search(const std::vector<int>& nums, int target) { return -1; }\n',
        'src/test.cpp': '#include <codelab/test.hpp>\n#include "solution.hpp"\nint main() {\n  DESCRIBE("Binary Search", {\n    TEST("finds target", { ASSERT_EQ(search({-1,0,3,5,9,12}, 9), 4); });\n  });\n  return CODELAB_TEST_EXIT_CODE();\n}\n'
      },
      pyStarterFiles: {
        'src/solution.py': 'def search(nums: list[int], target: int) -> int:\n    return -1\n',
        'src/test_solution.py': 'from codelab_test import describe, it, assert_equal\nfrom solution import search\nwith describe("Binary Search"):\n    with it("finds target"):\n        assert_equal(search([-1,0,3,5,9,12], 9), 4)\n'
      },
      steps: [
        {
          id: 'step-1',
          title: 'Step 1: O(log N) Binary Search',
          targetFile: 'src/solution.py',
          targetSymbol: 'search',
          instructions: 'Return the 0-based index of `target` in sorted `nums`, or `-1` if absent.',
          hint: 'Bisect `[lo, hi]` with `mid = (lo + hi) // 2`.',
          testNames: ['finds target']
        }
      ]
    })
  );
```

---

## 3. SQL Guided Labs (`lang: 'sql'` + `sqlRunner`)

Single-file SQL Guided Labs streamline the workbench UI (hiding multi-file explorer and POSIX shell tabs) while providing step instructions, hints, diffs, and tabular result verification:

```ts
const sqlLab = CodeLab.mount('#sql-lab', {
  lang: 'sql',
  sqlDialect: 'postgres',
  code: 'SELECT id, email FROM customers;',
  steps: [
    {
      id: 'step-1',
      title: 'Sort customers by ID',
      instructions: 'Return `id` and `email` ordered ascending by `id`.'
    }
  ],
  async sqlRunner({ sql, mode }) {
    return {
      columns: ['id', 'email'],
      rows: [[1, 'ada@analytical.org'], [2, 'grace@compiler.org']],
      rowCount: 2,
      durationMs: 1.4,
      verification: { passed: true, message: 'Row order matches expected output.' }
    };
  }
});
```
