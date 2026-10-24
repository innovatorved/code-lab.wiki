# Headless Runtime (No UI Execution — `v0.2.0`)

You can use `@innovatorved/code-lab/runtime` (for JavaScript and TypeScript) and `compileAndRunCpp` from `@innovatorved/code-lab/extensions/cpp` (for C++20) to execute code, test suites, or bash pipelines programmatically without rendering the Monaco editor or any UI components.

---

## 1. Importing the Headless Runtime

```js
// JavaScript & TypeScript (Node.js v22 + Bun v1.1)
import { executeInWorker, executeInVirtualRuntime, cancelWorkerExecution } from '@innovatorved/code-lab/runtime';

// Real C++20 in WebAssembly (Clang/LLVM + WASI Preview 1)
import { compileAndRunCpp } from '@innovatorved/code-lab/extensions/cpp';
```

---

## 2. Running JS / TS Scripts & Test Suites (`executeInWorker`)

```js
import { executeInWorker } from '@innovatorved/code-lab/runtime';

const res = await executeInWorker({
  mode: 'test',
  entry: 'test.js',
  files: {
    'math.js': 'module.exports = { add: (a, b) => a + b };',
    'test.js': `
      const { test } = require('node:test');
      const assert = require('node:assert/strict');
      const { add } = require('./math');

      test('adds two numbers', () => {
        assert.equal(add(2, 3), 5);
      });
    `
  }
});

console.log(res.ok, res.testResults);
```

---

## 3. Running Headless C++20 Code & Unit Tests (`compileAndRunCpp`)

```js
import { compileAndRunCpp } from '@innovatorved/code-lab/extensions/cpp';

const res = await compileAndRunCpp({
  mode: 'test',
  entry: 'test.cpp',
  std: 'c++20',
  optLevel: '-O2',
  files: {
    'solution.hpp': `
      #pragma once
      #include <bits/stdc++.h>
      int twoSumCount(const std::vector<int>& nums, int target) {
        std::unordered_set<int> seen;
        int pairs = 0;
        for (int x : nums) {
          if (seen.count(target - x)) ++pairs;
          seen.insert(x);
        }
        return pairs;
      }
    `,
    'test.cpp': `
      #include <codelab/test.hpp>
      #include "solution.hpp"
      int main() {
        DESCRIBE("twoSumCount", {
          TEST("counts matching pairs", {
            ASSERT_EQ(twoSumCount({1, 5, 7, -1}, 6), 2);
          });
        });
        return CODELAB_TEST_EXIT_CODE();
      }
    `
  }
});

console.log('Passed:', res.ok);
console.log('Tests:', res.testResults);
```

---

## 4. Cancelling In-Flight Execution

```js
import { cancelWorkerExecution } from '@innovatorved/code-lab/runtime';

cancelWorkerExecution('User cancelled operation');
```
