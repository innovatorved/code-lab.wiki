# Authoring Guided Labs & Step-by-Step Challenges (`v0.2.0`)

CodeLab provides a structured, Codedamn and TutorialKit-style guided curriculum workflow (`@innovatorved/code-lab/extensions/guided-lab`) where learners solve progressive algorithmic or system design steps with automated test verification across **JavaScript**, **TypeScript**, and **C++20 (WebAssembly)**.

---

## 1. Step Schema (`CodeLabStep`)

Each guided step in `options.steps` defines:

```ts
interface CodeLabStep {
  /** Unique step ID */
  id: string;

  /** Title displayed in the step progress header */
  title: string;

  /** Theoretical concept summary displayed in the highlight box */
  concept?: string;

  /** Detailed markdown instructions explaining requirements & invariants */
  instructions: string;

  /** File to automatically open when this step is selected */
  targetFile?: string;

  /** Class/function name or TODO marker to focus in Monaco editor */
  targetSymbol?: string;

  /** Collapsible code hint or mathematical formula */
  hint?: string;

  /** Array of test names from test.js / test.ts / test.cpp required to mark this step complete */
  testNames?: string[];
}
```

---

## 2. Modular Extension Architecture (`@innovatorved/code-lab/extensions/guided-lab`)

In CodeLab `v0.2.0`, the guided stepper, hint panel, and multi-language (`JS` / `TS` / `C++20`) switcher are packaged as an opt-in modular extension (`@innovatorved/code-lab/extensions/guided-lab`). When omitted, CodeLab boots as a lean, general-purpose browser IDE.

```ts
import CodeLab from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';

const ide = CodeLab.mount('#container', {
  id: 'binary-search-lab',
  title: 'Binary Search (JS / TS / C++20)',
  language: 'cpp'
})
  .use(typescriptExtension)
  .use((wb) => cppExtension(wb, { std: 'c++20' }))
  .use((wb) =>
    guidedLabExtension(wb, {
      starterFiles: {
        'src/solution.js': 'module.exports = { search: (nums, target) => -1 };\n',
        'src/test.js': 'const { test } = require("node:test");\nconst assert = require("node:assert/strict");\nconst { search } = require("./solution");\ntest("finds target", () => assert.equal(search([-1,0,3,5,9,12], 9), 4));\n'
      },
      tsStarterFiles: {
        'src/solution.ts': 'export function search(nums: number[], target: number): number { return -1; }\n',
        'src/test.ts': 'import { test } from "node:test";\nimport assert from "node:assert/strict";\nimport { search } from "./solution";\ntest("finds target", () => assert.equal(search([-1,0,3,5,9,12], 9), 4));\n'
      },
      cppStarterFiles: {
        'src/solution.hpp': '#pragma once\n#include <bits/stdc++.h>\nint search(const std::vector<int>& nums, int target) {\n  return -1;\n}\n',
        'src/test.cpp': '#include <codelab/test.hpp>\n#include "solution.hpp"\nint main() {\n  DESCRIBE("Binary Search", {\n    TEST("finds target", {\n      ASSERT_EQ(search({-1, 0, 3, 5, 9, 12}, 9), 4);\n    });\n  });\n  return CODELAB_TEST_EXIT_CODE();\n}\n'
      },
      steps: [
        {
          id: 'step-1',
          title: 'Step 1: O(log N) Binary Search',
          targetFile: 'src/solution.hpp',
          targetSymbol: 'search',
          instructions: 'Return the 0-based index of `target` in sorted vector `nums`, or `-1` if not present.',
          hint: 'Maintain `lo = 0` and `hi = (int)nums.size() - 1` and bisect with `mid = lo + (hi - lo) / 2`.',
          testNames: ['finds target']
        }
      ]
    })
  );
```

---

## 3. How Verification Works Across JS, TS, and C++20

When the learner clicks **Verify Step** (`Cmd / Ctrl + Enter`):
1. CodeLab gathers the `testNames` declared on the active step.
2. Depending on the active language (`js`, `ts`, or `cpp`):
   - **JavaScript / TypeScript**: The Web Worker executes `testEntry` (`test.js` or `test.ts`) filtering only those test names.
   - **C++20 (`cppExtension`)**: The WebAssembly Clang/LLVM + LLD toolchain compiles `cppTestEntry` (`test.cpp` or `src/test.cpp`) to a WASI binary, executes it, parses `<codelab/test.hpp>` assertions, and filters by `testNames`.
3. If all target tests for the step pass:
   - The step progress badge turns green.
   - `onStepComplete(step, index)` and `codelab:step-complete` fire.
   - If it is the final step, `onLabComplete(labId)` and `codelab:lab-complete` fire.
