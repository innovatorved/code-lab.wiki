# Quick Start

Get `@innovatorved/code-lab` (`v0.2.0`) up and running in your project.

---

## 1. Installation

### Via NPM / Bun
```bash
bun add @innovatorved/code-lab
# or
npm install @innovatorved/code-lab
```

### Via CDN — jsDelivr (`v0.2.0`, Zero Build Tools)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

### Via CDN — unpkg (`v0.2.0`, Zero Build Tools)
```html
<link rel="stylesheet" href="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

---

## 2. Minimal Example (JavaScript & Bun HTTP Server)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>CodeLab Demo</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
  <style>
    body { margin: 0; background: #0a0a0a; }
    #editor { width: 100vw; height: 100vh; }
  </style>
</head>
<body>
  <div id="editor"></div>

  <script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
  <script>
    const workbench = CodeLab.mount('#editor', {
      id: 'my-first-lab',
      title: 'HTTP Rate Limiter',
      mode: 'sandbox',
      language: 'js',
      entry: 'server.js',
      files: {
        'server.js': `const server = Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response(JSON.stringify({ status: 'ok', time: Date.now() }), {
      headers: { 'Content-Type': 'application/json' }
    });
  }
});

console.log(\`Server listening on http://localhost:\${server.port}\`);
`,
        'README.md': `# Rate Limiter Lab\n\nRun the server and test it using the integrated terminal:\n\`\`\`bash\nbun run server.js &\ncurl -i http://localhost:3000\n\`\`\`\n`
      }
    });
  </script>
</body>
</html>
```

---

## 3. Modular Language Extensions (TypeScript & Real C++20 in WebAssembly)

JavaScript (`node` and `bun` zero-dependency runtime) is active out of the box. Opt into TypeScript (`@innovatorved/code-lab/extensions/typescript`) and/or Real C++20 in WebAssembly (`@innovatorved/code-lab/extensions/cpp`):

```js
import CodeLab from '@innovatorved/code-lab';
import '@innovatorved/code-lab/code-lab.css';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';

const lab = CodeLab.mount('#editor', {
  id: 'dsa-binary-search',
  title: 'Binary Search (JS / TS / C++20)',
  language: 'cpp'
})
  .use(typescriptExtension)
  .use((wb) => cppExtension(wb, { std: 'c++20', cacheInIndexedDB: true }))
  .use((wb) =>
    guidedLabExtension(wb, {
      starterFiles: { 'src/solution.js': 'module.exports = { search: () => -1 };\n' },
      tsStarterFiles: { 'src/solution.ts': 'export const search = (nums: number[], target: number): number => -1;\n' },
      cppStarterFiles: {
        'src/solution.hpp': '#pragma once\n#include <bits/stdc++.h>\nint search(const std::vector<int>& nums, int target) { return -1; }\n',
        'src/test.cpp': '#include <codelab/test.hpp>\n#include "solution.hpp"\nint main() {\n  DESCRIBE("Binary Search", {\n    TEST("finds target", {\n      ASSERT_EQ(search({-1, 0, 3, 5, 9, 12}, 9), 4);\n    });\n  });\n  return CODELAB_TEST_EXIT_CODE();\n}\n'
      },
      steps: [
        {
          id: 'step-1',
          title: 'Implement O(log N) binary search',
          targetFile: 'src/solution.hpp',
          instructions: 'Return the index of `target` in `nums`, or `-1` if not found.',
          testNames: ['finds target']
        }
      ]
    })
  );
```

---

## 4. Web Component (`<code-lab>`)

CodeLab registers a custom element `<code-lab>` automatically:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>

<code-lab mode="sandbox" language="js" style="height: 650px;">
  <script type="application/json">
    {
      "id": "rate-limiter",
      "title": "Sliding Window Rate Limiter",
      "entry": "demo.js",
      "testEntry": "test.js",
      "files": {
        "limiter.js": "class RateLimiter { constructor(max) { this.max = max; } } module.exports = { RateLimiter };",
        "demo.js": "const { RateLimiter } = require('./limiter'); console.log('Limiter ready');",
        "test.js": "const { test } = require('node:test'); const assert = require('node:assert/strict'); test('passes', () => assert.ok(true));"
      }
    }
  </script>
</code-lab>
```

---

## 5. Headless Execution (No Editor / UI)

To run code, tests, or bash pipelines programmatically without rendering Monaco:

```js
import { executeInWorker } from '@innovatorved/code-lab/runtime';

const result = await executeInWorker({
  mode: 'test',
  entry: 'test.js',
  files: {
    'math.js': 'module.exports = { add: (a, b) => a + b };',
    'test.js': `
      const { test } = require('node:test');
      const assert = require('node:assert/strict');
      const { add } = require('./math');

      test('adds two numbers correctly', () => {
        assert.equal(add(2, 3), 5);
      });
    `
  }
});

console.log('Passed:', result.ok);
console.log('Test Count:', result.testResults.length);
console.log('Duration:', result.durationMs, 'ms');
```
