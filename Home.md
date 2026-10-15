# CodeLab Documentation & Wiki

`@innovatorved/code-lab` is a browser-native code IDE, step-by-step guided challenge engine, and Web Worker execution runtime for **Node.js** and **Bun** (JavaScript & TypeScript) with zero backend server dependencies.

It runs entirely in the client browser with no Docker, no backend containers, and no `SharedArrayBuffer` / COOP / COEP restrictions.

---

## Key Capabilities

- **Interactive IDE Workbench**: Multi-file Monaco editor, collapsible hierarchical file tree with drag-and-drop, decoupled editor tabs, Command Palette (`Cmd+Shift+P`), Quick Open (`Cmd+P`), breadcrumbs, and line-by-line solution diff viewer.
- **Interactive PTY Terminal**: Inline prompt (`codelab:/workspace$ `), cursor navigation, history (`Up`/`Down`), `Tab` auto-completion, `Ctrl+C` interrupt, `Ctrl+L` clear, and 256 ANSI colors.
- **POSIX Shell & 40+ Coreutils**: Pure-JS AST interpreter supporting pipelines (`|`), redirects (`>`, `>>`, `2>&1`), logical operators (`&&`, `||`, `;`), background jobs (`&`), globs (`*.js`), environment variables, and 40+ UNIX commands (`ls`, `cat`, `grep`, `find`, `sed`, `awk`, `cut`, `sort`, `uniq`, `diff`, `curl`, `tree`, etc.).
- **Dual Runtime Support (Node.js & Bun)**:
  - **Node.js**: 24 built-in modules (`fs`, `fs/promises`, `http`, `net`, `stream`, `events`, `crypto`, `buffer`, `util`, `url`, `timers`, `node:test`, `assert`).
  - **Bun**: Native `.ts` transpilation, `Bun.serve()`, `Bun.file()`, `Bun.write()`, `Bun.sleep()`, `Bun.hash()`, `bun:test`, and in-memory `bun:sqlite`.
- **Persistent HTTP/TCP Servers & Port Preview**: Start background servers (`node server.js &` or `bun run server.ts &`), test them with `curl http://localhost:3000` or global `fetch()`, and preview responses in the Ports / HTTP Preview tab.
- **NPM & Bun Package Management**: `npm i <pkg>` and `bun add <pkg>` resolve dependencies from npm / esm.sh into virtual `/workspace/node_modules/<pkg>` and update `package.json`.
- **Step-by-Step Guided Challenges**: TutorialKit / Codedamn-style curriculum with targeted instructions, hints, automated test verification per step, and reference solutions.
- **Headless Runtime**: Programmatic execution engine (`@innovatorved/code-lab/runtime`) for grading, testing, or automated evaluation with zero UI.

---

## Documentation Chapters

1. **[[Quick Start|Quick-Start]]** — Get running in 60 seconds via CDN or NPM.
2. **[[Integration Guide|Integration-Guide]]** — Embed CodeLab in React, Next.js, Vite, or static HTML.
3. **[[Workbench Configuration & Options|Workbench-Configuration]]** — Complete options, instance methods, and events reference.
4. **[[POSIX Shell & Coreutils|POSIX-Shell-and-Coreutils]]** — Syntax, pipelines, redirects, and 40+ UNIX command reference.
5. **[[Runtime APIs (Node & Bun)|Runtime-APIs]]** — Node built-ins, Bun APIs, TypeScript support, and package installation.
6. **[[HTTP Servers & Networking|HTTP-Servers-and-Networking]]** — Port table, background servers, `curl`, and port preview.
7. **[[Headless Runtime|Headless-Runtime]]** — Run code programmatically without mounting an editor.
8. **[[Authoring Guided Labs|Authoring-Guided-Labs]]** — Schema and instructions for creating step-by-step coding challenges.

---

## Quick Example (HTML / CDN)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab/dist/code-lab.css">
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab/dist/code-lab.js"></script>

<div id="editor" style="height: 600px;"></div>

<script>
  CodeLab.mount('#editor', {
    id: 'demo-lab',
    title: 'Bun HTTP Server',
    mode: 'sandbox',
    language: 'ts',
    entry: 'server.ts',
    files: {
      'server.ts': `Bun.serve({
  port: 3000,
  fetch: () => Response.json({ status: 'ok', runtime: 'bun' })
});
console.log('Server listening on http://localhost:3000');
`
    }
  });
</script>