# Integration Guide (`v0.4.0`)

Embed `@innovatorved/code-lab` or the lightweight `@innovatorved/code-lab/sql` editor in React, Next.js (App Router), Vite, Astro, or static HTML pages.

---

## 1. React Component (Full IDE Workbench)

```tsx
// CodeLabEditor.tsx
import React, { useEffect, useRef } from 'react';
import CodeLab, { CodeLabWorkbench, CodeLabOptions } from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { pythonExtension } from '@innovatorved/code-lab/extensions/python';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';
import '@innovatorved/code-lab/code-lab.css';

interface CodeLabProps extends CodeLabOptions {
  enableTypeScript?: boolean;
  enableCpp?: boolean;
  enablePython?: boolean;
  className?: string;
  style?: React.CSSProperties;
}

export const CodeLabEditor: React.FC<CodeLabProps> = ({
  enableTypeScript = true,
  enableCpp = false,
  enablePython = false,
  className,
  style,
  ...options
}) => {
  const containerRef = useRef<HTMLDivElement>(null);
  const workbenchRef = useRef<CodeLabWorkbench | null>(null);

  useEffect(() => {
    if (!containerRef.current) return;

    const wb = CodeLab.mount(containerRef.current, {
      ...options,
      persistState: options.persistState ?? true
    });

    if (enableTypeScript) wb.use(typescriptExtension);
    if (enableCpp) wb.use((inst) => cppExtension(inst, { std: 'c++20' }));
    if (enablePython) wb.use((inst) => pythonExtension(inst, { cacheInIndexedDB: true }));
    if (options.steps && options.steps.length > 0) {
      wb.use((inst) => guidedLabExtension(inst, options));
    }

    workbenchRef.current = wb;
    return () => {
      wb.destroy();
      workbenchRef.current = null;
    };
  }, [options.id]);

  return (
    <div
      ref={containerRef}
      className={className}
      style={{ width: '100%', height: '100%', minHeight: '600px', ...style }}
    />
  );
};
```

---

## 2. React Component (Lightweight SQL Block)

```tsx
// SqlBlock.tsx
import React, { useEffect, useRef } from 'react';
import { createSqlEditor, SqlEditorOptions } from '@innovatorved/code-lab/sql';
import '@innovatorved/code-lab/sql.css';

export const SqlBlock: React.FC<SqlEditorOptions> = (props) => {
  const ref = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!ref.current) return;
    const editor = createSqlEditor(ref.current, props);
    return () => editor.destroy();
  }, []);

  return <div ref={ref} />;
};
```

---

## 3. Next.js (App Router / SSR)

Monaco and Web Workers run on the client (`window`, `Worker`), so load the wrapper dynamically with `ssr: false`:

```tsx
// app/labs/[slug]/page.tsx
'use client';

import dynamic from 'next/dynamic';

const CodeLabEditor = dynamic(
  () => import('./CodeLabEditor').then((mod) => mod.CodeLabEditor),
  { ssr: false }
);

export default function LabPage({ params }: { params: { slug: string } }) {
  return (
    <main style={{ height: '100vh' }}>
      <CodeLabEditor
        id={`lab-${params.slug}`}
        title={`Lab: ${params.slug}`}
        enableTypeScript
        language="ts"
        files={{
          'index.ts': 'console.log("Next.js + CodeLab v0.4.0");\n'
        }}
      />
    </main>
  );
}
```

---

## 4. Vite / Vanilla TypeScript + Loopback Preview Service Worker

To support popped-out browser preview tabs (`/__preview/:port/*`), copy `@innovatorved/code-lab/preview-sw.js` to your site root (`public/preview-sw.js`):

```ts
import CodeLab from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import '@innovatorved/code-lab/code-lab.css';

CodeLab.mount(document.getElementById('app')!, {
  id: 'vite-sandbox',
  title: 'Vite Embedded IDE',
  language: 'ts',
  files: {
    'index.ts': 'console.log("Vite + CodeLab v0.4.0");\n'
  }
}).use(typescriptExtension);
```
