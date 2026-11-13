# Headless Runtime

When you want to grade learner submissions, run background test suites, or benchmark solutions without mounting an editor or terminal in the DOM, import the headless runtime entrypoints directly.

---

## Running JavaScript & TypeScript Suites

Execute scripts or structured unit tests inside an isolated Web Worker and inspect pass/fail results, console output, and execution duration:

```ts
import { executeInWorker, cancelWorkerExecution } from '@innovatorved/code-lab/runtime';

const res = await executeInWorker({
  mode: 'test',
  entry: 'test.js',
  files: {
    'math.js': 'module.exports = { add: (a, b) => a + b };',
    'test.js': `
      const { test } = require('node:test');
      const assert = require('node:assert/strict');
      const { add } = require('./math');

      test('adds numbers', () => {
        assert.equal(add(2, 3), 5);
      });
    `
  }
});

console.log(res.ok, res.durationMs, res.testResults);
```

If untrusted code enters an infinite loop, terminate the worker cleanly at any point:

```ts
cancelWorkerExecution('Execution timed out');
```

---

## Running Headless C++20 Suites

Compile and test C++20 solutions headlessly using the WebAssembly Clang/LLVM toolchain:

```ts
import { compileAndRunCpp } from '@innovatorved/code-lab/extensions/cpp';

const cppRes = await compileAndRunCpp({
  mode: 'test',
  entry: 'test.cpp',
  std: 'c++20',
  optLevel: '-O2',
  files: {
    'solution.hpp': '#pragma once\n#include <bits/stdc++.h>\nint square(int x) { return x * x; }\n',
    'test.cpp': `
      #include <codelab/test.hpp>
      #include "solution.hpp"
      int main() {
        DESCRIBE("square", {
          TEST("squares negative integers", { ASSERT_EQ(square(-4), 16); });
        });
        return CODELAB_TEST_EXIT_CODE();
      }
    `
  }
});

console.log(cppRes.ok, cppRes.testResults);
```

---

## Pure SQL Intelligence Utilities

All SQL formatting, tokenization, table-alias completion, and engine error parsing functions run without a DOM and can be used inside Web Workers, Node, or Bun test harnesses:

```ts
import { formatSql, completeSql, parseSqlEngineError } from '@innovatorved/code-lab/sql';

const formatted = formatSql('select id, email from users where active = true;', {
  dialect: 'postgres',
  keywordCase: 'upper'
});
```
