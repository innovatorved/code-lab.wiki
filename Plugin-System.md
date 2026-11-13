# Plugin System & Modular Extensions (`v0.4.0`)

`@innovatorved/code-lab` supports both **declarative VS Code-style plugins** (`ide.registerPlugin(manifest)` with lazy activation events) and **imperative extensions** (`ide.use(plugin)` + `CodeLab.extensions` + `.on()` event hooks).

---

## 1. Official Modular Extensions (`@innovatorved/code-lab/extensions/*`)

| Subpath Import | Exports | Description |
| :--- | :--- | :--- |
| `@innovatorved/code-lab/extensions/javascript` | `javascriptExtension` | Built-in Node.js v22 & Bun v1.1 language pack (registered by default). |
| `@innovatorved/code-lab/extensions/typescript` | `typescriptExtension` | TypeScript workspace models, `tsc` diagnostics, and TS/TSX execution. |
| `@innovatorved/code-lab/extensions/cpp` | `cppExtension`, `compileAndRunCpp`, `CPP_BUILTIN_HEADERS` | Real C++17/20/23 Clang/LLVM + LLD WASI toolchain & `<codelab/test.hpp>`. |
| `@innovatorved/code-lab/extensions/python` | `pythonExtension` | Python 3.12 WASI (Pyodide) runtime, `pytest`, and `codelab_dsa.py` helpers. |
| `@innovatorved/code-lab/extensions/guided-lab` | `guidedLabExtension` | Step-by-step challenge UI, hints, `testNames` verification, and solution diffs. |

When loaded via the browser UMD bundle, official extensions also attach under the `CodeLab.extensions` namespace (`CodeLab.extensions.guidedLab`, etc.).

---

## 2. Declarative Plugins (`ide.registerPlugin`)

Plugins declare `activationEvents` (`'*'`, `'onStartupFinished'`, `'onCommand:<id>'`, `'onLanguage:<lang>'`, `'onView:<id>'`) and `contributes` (`commands`, `keybindings`, `configuration`, `panels`, `themes`) and receive a scoped `PluginContext` whose `subscriptions` dispose cleanly on deactivation:

```ts
ide.registerPlugin({
  id: 'acme.explain-visualizer',
  name: 'SQL EXPLAIN Visualizer',
  version: '1.0.0',
  activationEvents: ['onView:explain-plan', 'onCommand:acme.showPlan'],
  contributes: {
    commands: [
      { id: 'acme.showPlan', title: 'SQL: Show Visual Query Plan', category: 'SQL' }
    ],
    configuration: {
      'acme.explain.buffers': {
        type: 'boolean',
        default: true,
        description: 'Include BUFFERS in EXPLAIN ANALYZE'
      }
    },
    panels: [
      {
        id: 'explain-plan',
        title: 'Query Plan',
        location: 'drawer',
        render(container) {
          container.textContent = 'Visual EXPLAIN tree ready.';
        }
      }
    ]
  },
  activate(ctx) {
    ctx.subscriptions.push(
      ctx.commands.register('acme.showPlan', () => {
        console.log('Buffers enabled:', ctx.configuration.get('acme.explain.buffers'));
      })
    );
  }
});
```

---

## 3. Imperative Plugins (`ide.use`) & Event Bus (`ide.on`)

`ide.on(event, handler)` subscribes to workbench lifecycle events and returns an `unsubscribe()` disposer:

```ts
const telemetryPlugin = (lab) => {
  lab.on('run', ({ mode, entry, result }) => {
    console.log(`[Telemetry] ${entry} (${mode}) finished in ${result.durationMs}ms`);
  });

  lab.on('step-complete', ({ stepId, stepIndex }) => {
    console.log(`[Telemetry] Completed step ${stepIndex + 1}: ${stepId}`);
  });
};

ide.use(telemetryPlugin);
```

### Core Events
- `codelab:run` (`run`) — `{ labId, mode, entry, result }`
- `codelab:change` (`change` / `code-change`) — `{ labId, filename, path, code }`
- `codelab:file-open` / `codelab:file-create` / `codelab:file-delete`
- `codelab:step-complete` (`step-complete`) & `codelab:lab-complete` (`lab-complete`)
- `codelab:cpp-toolchain-status` & `codelab:csp-violation`
