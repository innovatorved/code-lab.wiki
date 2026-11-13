# Authoring Guided Labs

The Guided Lab extension turns the workbench into an interactive, step-by-step challenge environment across JavaScript, TypeScript, C++20, Python 3.12, and SQL. Each step focuses the learner on a target file and symbol, renders Markdown instructions and collapsible hints, and verifies only the unit tests mapped to that step.

---

## Step Definition Schema

Every step in a Guided Lab accepts the following properties:

```ts
interface CodeLabStep {
  id: string;            // Unique identifier for persistence and events
  title: string;         // Heading displayed in the step progress bar
  concept?: string;      // Optional short concept summary callout
  instructions: string;  // GitHub-Flavored Markdown instructions for the step
  targetFile?: string;   // File opened automatically when the step becomes active
  targetSymbol?: string; // Function, class, or marker scrolled into view
  hint?: string;         // Optional collapsible hint Markdown
  testNames?: string[];  // Specific test names required to pass this step
}
```

---

## Creating a Multi-Language Challenge

Attach language extensions alongside the Guided Lab extension so learners can switch freely between JavaScript, TypeScript, C++20, and Python 3.12 while solving the same step progression:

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
          title: 'Step 1: Logarithmic Binary Search',
          targetFile: 'src/solution.py',
          targetSymbol: 'search',
          instructions: 'Return the zero-based index of target in the sorted array, or -1 when absent.',
          hint: 'Bisect the low and high bounds at the midpoint on each iteration.',
          testNames: ['finds target']
        }
      ]
    })
  );
```

---

## Creating a SQL Guided Lab

For SQL curriculum challenges, set the language to SQL and pass an async query runner. Single-file SQL challenges automatically present a focused editor and tabular result pane without multi-file or POSIX terminal clutter:

```ts
const sqlLab = CodeLab.mount('#sql-lab', {
  lang: 'sql',
  sqlDialect: 'postgres',
  code: 'SELECT id, email FROM customers;',
  steps: [
    {
      id: 'step-1',
      title: 'Sort customers by ID',
      instructions: 'Select id and email ordered ascending by id.'
    }
  ],
  async sqlRunner({ sql, mode }) {
    return {
      columns: ['id', 'email'],
      rows: [
        [1, 'ada@analytical.org'],
        [2, 'grace@compiler.org']
      ],
      rowCount: 2,
      durationMs: 1.4,
      verification: { passed: true, message: 'Row order matches expected output.' }
    };
  }
});
```
