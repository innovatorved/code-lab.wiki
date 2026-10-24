# Integration Guide (`v0.2.0`)

How to integrate `@innovatorved/code-lab` (`v0.2.0`) into React, Next.js, Vite, Astro, and static HTML / CDN environments.

---

## Package & CDN Installation (`v0.2.0`)

### NPM / Bun
```bash
bun add @innovatorved/code-lab
# or
npm install @innovatorved/code-lab
```

### Static HTML / CDN — jsDelivr (`v0.2.0`)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

### Static HTML / CDN — unpkg (`v0.2.0`)
```html
<link rel="stylesheet" href="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.css">
<script src="https://unpkg.com/@innovatorved/code-lab@0.2.0/dist/code-lab.js"></script>
```

---

## 1. React Integration (with TypeScript & C++20 Extensions)

```tsx
// CodeLabEditor.tsx
import React, { useEffect, useRef } from 'react';
import CodeLab, { CodeLabWorkbench, CodeLabOptions } from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import { cppExtension } from '@innovatorved/code-lab/extensions/cpp';
import { guidedLabExtension } from '@innovatorved/code-lab/extensions/guided-lab';
import '@innovatorved/code-lab/code-lab.css';

interface CodeLabProps extends CodeLabOptions {
  enableTypeScript?: boolean;
  enableCpp?: boolean;
  className?: string;
  style?: React.CSSProperties;
}

export const CodeLabEditor: React.FC<CodeLabProps> = ({
  enableTypeScript = true,
  enableCpp = false,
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

## 2. Next.js (App Router / SSR)

Because Monaco Editor and Web Workers require browser APIs (`window`, `Worker`, `Blob`), use dynamic client loading with `ssr: false`:

```tsx
// app/labs/[slug]/page.tsx
'use client';

import dynamic from 'next/dynamic';

const CodeLabEditor = dynamic(
  () => import('./CodeLabEditor').then((mod) => mod.CodeLabEditor),
  { ssr: false, loading: () => <div style={{ background: '#0a0a0a', height: '100vh', color: '#888', display: 'flex', alignItems: 'center', justifyContent: 'center' }}>Loading CodeLab IDE...</div> }
);

export default function LabPage({ params }: { params: { slug: string } }) {
  return (
    <main style={{ height: '100vh' }}>
      <CodeLabEditor
        id={`lab-${params.slug}`}
        title={`Lab: ${params.slug}`}
        enableTypeScript
        enableCpp
        language="cpp"
        cppFiles={{
          'main.cpp': '#include <bits/stdc++.h>\nint main() { std::cout << "Hello C++20\\n"; }\n'
        }}
      />
    </main>
  );
}
```

---

## 3. Vite / Vanilla ESM

```ts
import CodeLab from '@innovatorved/code-lab';
import { typescriptExtension } from '@innovatorved/code-lab/extensions/typescript';
import '@innovatorved/code-lab/code-lab.css';

const container = document.getElementById('app')!;

const lab = CodeLab.mount(container, {
  id: 'vite-sandbox',
  title: 'Vite Embedded CodeLab',
  mode: 'sandbox',
  language: 'ts',
  files: {
    'index.ts': 'console.log("Vite + CodeLab v0.2.0");'
  }
}).use(typescriptExtension);
```
