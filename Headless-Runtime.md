# Headless Runtime (`v0.4.0`)

Execute untrusted JavaScript, TypeScript, C++20 WASI, or Python 3.12 WASI code and unit test suites programmatically with **zero DOM or editor UI** — ideal for automated grading, benchmarks, and background verification.

---

## 1. JavaScript & TypeScript (`@innovatorved/code-lab/runtime`)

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

Cancel an in-flight worker at any time (for example on a timeout):

```ts
cancelWorkerExecution('Execution timed out');
```

---

## 2. Headless C++20 WASI (`compileAndRunCpp`)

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

## 3. Headless SQL Formatting & Diagnostics (`@innovatorved/code-lab/sql`)

All SQL intelligence helpers are pure functions usable in Node, Bun, or Web Workers without a DOM:

```ts
import { formatSql, completeSql, parseSqlEngineError } from '@innovatorved/code-lab/sql';

const formatted = formatSql('select id, email from users where active = true;', {
  dialect: 'postgres',
  keywordCase: 'upper'
});
```
