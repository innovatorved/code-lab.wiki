# Workbench Configuration & API Reference (`v0.4.0`)

Complete reference of mount options, `.codelab/*` workspace dotfiles, extension slots, instance methods, and keyboard shortcuts for `CodeLab.mount(container, options)`.

---

## 1. Mount Options (`CodeLabOptions`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `'custom-lab'` | Unique identifier used for `IndexedDB` / `localStorage` state persistence. |
| `title` | `string` | `id` | Title displayed in the workbench topbar header. |
| `summary` | `string` | `''` | Brief description displayed in the guide pane when `README.md` is absent. |
| `mode` | `'guided' \| 'sandbox'` | `'sandbox'` | Initial mode (`'guided'` when `guidedLabExtension` or `steps` are provided). |
| `language` / `lang` | `'js' \| 'ts' \| 'cpp' \| 'python' \| 'sql'` | `'js'` | Initial active language (`ts`, `cpp`, `python` register via `.use()` extensions; `sql` runs SQL Guided Labs). |
| `theme` | `'dark' \| 'light' \| 'high-contrast' \| 'auto'` | `'auto'` | Active color theme or system / `data-theme` sync. |
| `persistState` | `boolean` | `true` | Persist workspace files in browser storage across reloads. |
| `files` | `Record<string, string>` | `{}` | Workspace files map (`filename` → source code). |
| `starterFiles` / `solutionFiles` | `Record<string, string>` | `{}` | Starter stubs and reference solution files for JavaScript Guided Labs. |
| `tsFiles` / `tsStarterFiles` / `tsSolutionFiles` | `Record<string, string>` | `{}` | TypeScript workspace, starter, and solution files. |
| `cppFiles` / `cppStarterFiles` / `cppSolutionFiles` | `Record<string, string>` | `{}` | C++20 WASI workspace, starter, and solution files. |
| `pyFiles` / `pyStarterFiles` / `pySolutionFiles` | `Record<string, string>` | `{}` | Python 3.12 WASI workspace, starter, and solution files. |
| `entry` / `testEntry` | `string` | `'demo.js'` / `'test.js'` | Entrypoint executed by **Run Code** and **Run Tests** / **Verify Step**. |
| `sqlDialect` | `'postgres' \| 'sqlite'` | `'postgres'` | SQL dialect when `lang: 'sql'`. |
| `sqlRunner` | `({ sql, mode }) => Promise<SqlRunResult>` | `undefined` | Pluggable query & verification callback for SQL Guided Labs. |
| `steps` | `CodeLabStep[]` | `[]` | Step definitions for Guided Lab progression. |
| `previewCsp` | `'balanced' \| 'strict' \| 'permissive' \| string` | `'balanced'` | Content Security Policy applied to Web Preview iframes and `preview-sw.js`. |
| `plugins` | `CodeLabPlugin[]` | `[]` | Extensions or declarative plugins installed at mount time (`ide.use(...)`). |
| `onRun` / `onTestResult` | `(result) => void` | `null` | Fired when script or test execution completes. |
| `onStepComplete` / `onLabComplete` | `Function` | `null` | Fired when a step or the entire Guided Lab passes verification. |
| `onCodeChange` | `(file, code) => void` | `null` | Fired whenever any workspace file changes. |

---

## 2. `.codelab/*` Workspace Settings & Keybindings

CodeLab resolves settings across 4 scopes (`default < user < workspace < override`) and syncs live with `.codelab/` JSONC files in the virtual filesystem:

- **`.codelab/settings.json`**: Configure `workbench.colorTheme`, `editor.fontSize`, `editor.tabSize`, `editor.wordWrap`, `editor.formatOnSave`, `sql.dialect`, and plugin settings.
- **`.codelab/keybindings.json`**: Customize or unbind (`-commandId`) keyboard chords gated by `when`-clauses (`editorFocus && !editorReadonly`, `terminalFocus`).
- **`.codelab/tasks.json` & `.codelab/extensions.json`**: Workspace shell tasks and recommended plugins.
- **Settings Dialog (`Cmd+,` / `ide.openSettings()`)**: Schema-driven `<dialog closedby="any">` UI with live search, User/Workspace scope toggle, and raw JSONC view.

---

## 3. Extension Slots & Public GitHub Cloning (`cloneRepo`)

The workbench exposes modular UI extension slots (`topbar`, `sidebar`, `drawer`, `statusbar`) populated via `ide.use(extension)` or `ide.registerPlugin(manifest)`.

Clone any public GitHub repository directly into `/workspace` with streaming progress via `onProgress`:

```ts
await ide.cloneRepo('owner/repo', {
  branch: 'main',
  targetDir: '/workspace/project',
  onProgress({ phase, loaded, total, percent, path }) {
    console.log(`[${phase}] ${percent}% ${path || ''}`);
  }
});
```

---

## 4. Instance Methods (`ide.*`)

- **Execution**: `runDemo()`, `runTests(filterNames?)`, `verifyCurrentStep()`, `stopExecution()`, `setLanguage(lang)`, `registerLanguageExtension(desc)`, `registerPlugin(manifest)`, `use(plugin)`.
- **Filesystem & Tabs**: `getFiles()`, `setFiles(map)`, `getFile(path)`, `setFile(path, content, opts?)`, `deleteFile(path)`, `createFolder(path)`, `renameFile(oldPath, newPath)`, `openFile(path, symbol?)`, `closeTab(path)`, `exportProjectZip()`, `importProjectZip(bytes)`.
- **Git & Search**: `getGitStatus()`, `stageGitFile(path)`, `unstageGitFile(path)`, `stageAllGitFiles()`, `commitGitChanges(msg)`, `replaceInWorkspace(query, replacement, opts?)`.
- **Modals & Lifecycle**: `openSettings()`, `openCommandPalette(mode?)`, `showDiffModal(file?, target?)`, `resetLab()`, `toggleFullscreen()`, `destroy()`.

---

## 5. Default Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Cmd / Ctrl + Enter` | **Verify Step** (Guided mode) or **Run Code** (Sandbox mode) |
| `Cmd / Ctrl + ,` | Open **Settings Dialog** |
| `Cmd / Ctrl + Shift + P` or `F1` | Open **Command Palette** |
| `Cmd / Ctrl + P` | Open **Quick Open** file switcher |
| `Cmd / Ctrl + Shift + F` | Open **Workspace Search & Replace** |
| `Shift + Alt + F` | **Format Document** (JS / TS / C++ / Python / SQL) |
| `Ctrl + C` / `Ctrl + R` / `Ctrl + L` | Terminal `SIGINT` interrupt, reverse history search, and clear screen |
