# Quick Start (`v0.4.0`)

Get `@innovatorved/code-lab` running via Bun/npm, ESM bundlers, CDN `<script>` tags, or the `<code-lab>` Web Component.

---

## 1. Installation

### NPM / Bun
```bash
bun add @innovatorved/code-lab
# or
npm install @innovatorved/code-lab
```

### CDN — jsDelivr (`v0.4.0`, Zero Build Step)
```html
<!-- Full Browser IDE Workbench -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab.css" />
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab.js"></script>

<!-- Standalone Lightweight SQL Pack (~16.5 KB gzipped JS + CSS) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab-sql.css" />
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab-sql.umd.js"></script>
```

---

## 2. Mount the Full IDE Workbench

```ts
import CodeLab from '@innovatorved/code-lab';
import '@innovatorved/code-lab/code-lab.css';

const lab = CodeLab.mount('#editor', {
  id: 'http-rate-limiter',
  title: 'HTTP Rate Limiter',
  mode: 'sandbox',
  language: 'js',
  entry: 'server.js',
  files: {
    'server.js': `const server = Bun.serve({
  port: 3000,
  fetch() {
    return Response.json({ status: 'ok', time: Date.now() });
  }
});
console.log('Listening on http://localhost:' + server.port);
`
  }
});
```

---

## 3. Mount the Lightweight SQL Editor (`@innovatorved/code-lab/sql`)

```ts
import { createSqlEditor } from '@innovatorved/code-lab/sql';
import '@innovatorved/code-lab/sql.css';

const sqlEditor = createSqlEditor(document.getElementById('sql-block')!, {
  mode: 'inline', // 'inline' | 'playground'
  dialect: 'postgres',
  value: 'SELECT id, email FROM customers ORDER BY id LIMIT 10;',
  async onRun({ effectiveSql }) {
    console.log('Running SQL:', effectiveSql);
  }
});
```

See **[SQL Playground & Inline Editor](SQL-Playground-and-Inline-Editor)** for schema autocomplete, `formatSql`, error diagnostics, and SQL Guided Labs.

---

## 4. Enable TypeScript, C++20 WASI, Python 3.12 WASI & Guided Labs

JavaScript (`node` and `bun`) runs out of the box with zero extra downloads. Opt into additional language packs via `.use()`:

```ts
import CodeLab from '@innovatorved/code-lab';
import '@innovatorved/code-lab/code-lab.css';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { pythonExtension } from '@innovatorved/code-lab/extensions/python';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';

const lab = CodeLab.mount('#editor', {
  id: 'dsa-binary-search',
  title: 'Binary Search (JS / TS / C++20 / Python 3.12)',
  language: 'cpp'
})
  .use(typescriptExtension)
  .use((wb) => cppExtension(wb, { std: 'c++20', cacheInIndexedDB: true }))
  .use((wb) => pythonExtension(wb, { cacheInIndexedDB: true }))
  .use((wb) =>
    guidedLabExtension(wb, {
      starterFiles: { 'src/solution.js': 'module.exports = { search: () => -1 };\n' },
      cppStarterFiles: {
        'src/solution.hpp': '#pragma once\n#include <bits/stdc++.h>\nint search(const std::vector<int>& nums, int target) { return -1; }\n',
        'src/test.cpp': '#include <codelab/test.hpp>\n#include "solution.hpp"\nint main() {\n  DESCRIBE("Binary Search", {\n    TEST("finds target", { ASSERT_EQ(search({-1, 0, 3, 5, 9, 12}, 9), 4); });\n  });\n  return CODELAB_TEST_EXIT_CODE();\n}\n'
      },
      steps: [
        {
          id: 'step-1',
          title: 'Implement O(log N) binary search',
          targetFile: 'src/solution.hpp',
          instructions: 'Return the index of `target` in `nums`, or `-1` if absent.',
          testNames: ['finds target']
        }
      ]
    })
  );
```

---

## 5. Declarative `<code-lab>` Custom Element

```html
<code-lab mode="sandbox" language="js" style="height: 600px;">
  <script type="application/json">
    {
      "id": "quick-demo",
      "title": "Token Bucket Demo",
      "entry": "demo.js",
      "files": {
        "demo.js": "console.log('Hello from <code-lab> custom element!');"
      }
    }
  </script>
</code-lab>
```
