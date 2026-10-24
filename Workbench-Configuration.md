# Workbench Configuration & API Reference (`v0.2.0`)

Complete reference of options, methods, events, and shortcuts for `CodeLab.mount(container, options)` and `new CodeLab.Workbench(container, options)`.

---

## 1. Options (`CodeLabOptions`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `id` | `string` | `'custom-lab'` | Unique identifier used for `IndexedDB` / `localStorage` state persistence. |
| `title` | `string` | `id` | Title displayed in the workbench topbar header. |
| `summary` | `string` | `''` | Brief description displayed in the guide pane when `README.md` is absent. |
| `mode` | `'guided' \| 'sandbox'` | `'sandbox'` | Initial mode (`'guided'` when `guidedLabExtension` or `steps` are provided). |
| `language` | `'js' \| 'ts' \| 'cpp'` | `'js'` | Initial active language (`'ts'` requires `typescriptExtension`; `'cpp'` requires `cppExtension`). |
| `theme` | `'dark' \| 'light' \| 'auto'` | `'auto'` | Force dark or light mode, or follow system / `data-theme`. |
| `persistState` | `boolean` | `true` | When `false`, disables persistent storage and maintains files in memory only. |
| `files` | `Record<string, string>` | `{}` | JavaScript workspace or solution files map (`filename` → code). |
| `starterFiles` | `Record<string, string>` | `{}` | Initial JavaScript files for Guided mode (typically containing `// TODO` stubs). |
| `solutionFiles` | `Record<string, string>` | `{}` | Explicit JavaScript solution files (used by Solution Diff viewer). |
| `tsFiles` | `Record<string, string>` | `{}` | TypeScript workspace or solution files. |
| `tsStarterFiles` | `Record<string, string>` | `{}` | TypeScript starter files. |
| `tsSolutionFiles` | `Record<string, string>` | `{}` | Explicit TypeScript solution files. |
| `cppFiles` | `Record<string, string>` | `{}` | C++20 workspace or solution files. |
| `cppStarterFiles` | `Record<string, string>` | `{}` | C++20 starter files (e.g. `src/solution.hpp`, `src/main.cpp`, `src/test.cpp`). |
| `cppSolutionFiles` | `Record<string, string>` | `{}` | Explicit C++20 reference solution files. |
| `entry` | `string` | `'demo.js'` | Entrypoint file executed by the **Run** button (`demo.js`, `demo.ts`, or `main.cpp`). |
| `testEntry` | `string` | `'test.js'` | Entrypoint file executed by **Verify Step** / **Run Tests** (`test.js`, `test.ts`, or `test.cpp`). |
| `cppEntry` | `string` | `'main.cpp'` | Explicit C++ entrypoint override when `language === 'cpp'`. |
| `cppTestEntry` | `string` | `'test.cpp'` | Explicit C++ test entrypoint override when `language === 'cpp'`. |
| `steps` | `CodeLabStep[]` | `[]` | Array of step definitions for Guided challenge progression. |
| `stepIndex` | `number` | `0` | Initial active step index (0-based). |
| `previewCsp` | `'balanced' \| 'strict' \| 'permissive' \| string` | `'balanced'` | Content Security Policy preset or custom directive string for Web Preview iframes and `preview-sw.js`. |
| `backLabel` | `string` | `'← Back'` | Label for the back button. Only rendered if `onClose` is provided. |
| `monacoUrl` | `string` | CDN | Custom base URL for Monaco Editor loader. |
| `onClose` | `() => void` | `null` | Callback triggered when back/close button is clicked. |
| `onStepComplete` | `(step, idx) => void` | `null` | Fired when all tests for the current step pass. |
| `onLabComplete` | `(labId) => void` | `null` | Fired when all steps in the lab have passed. |
| `onRun` | `(result) => void` | `null` | Fired whenever code execution finishes (demo, tests, or REPL). |
| `onTestResult` | `(result) => void` | `null` | Fired specifically when test suite execution finishes. |
| `onCodeChange` | `(file, code) => void`| `null` | Fired whenever any file is edited in Monaco or VFS. |

---

## 2. Instance Methods (`workbench.*`)

### Execution & Language Extensions
- `workbench.runDemo()`: Executes the demo entry file (`options.entry` or language-registered runner).
- `workbench.runTests(filterTestNames?)`: Executes the test runner (`options.testEntry` or language-registered test runner), optionally filtered by test name(s).
- `workbench.verifyCurrentStep()`: Executes only the tests mapped to the current guided step.
- `workbench.stopExecution()`: Immediately terminates in-flight Web Worker execution.
- `workbench.registerLanguageExtension(descriptor)`: Registers a modular language descriptor (`id`, `label`, `monacoLanguage`, `defaultEntry`, `defaultTestEntry`, `runDemo`, `runTests`).
- `workbench.getRegisteredLanguages()`: Returns all currently registered language descriptors (`['js']` by default; `['js', 'ts', 'cpp']` when `typescriptExtension` and `cppExtension` are installed).
- `workbench.setLanguage('js' | 'ts' | 'cpp')`: Switches active language and updates workspace files and Monaco syntax highlighting.
- `workbench.cloneRepo(repoUrlOrSlug, options?)`: Clones a public GitHub repository (`owner/repo` or URL) directly into the virtual workspace.

### Virtual Filesystem & Tabs
- `workbench.getFiles()`: Returns a snapshot of all workspace files `{ [path: string]: string }`.
- `workbench.setFiles(filesMap, options?)`: Replaces or merges workspace files, updates Monaco models, and syncs the tree.
- `workbench.getFile(path)`: Returns the string content of a file, or `null` if not found.
- `workbench.setFile(path, content, { open?: boolean })`: Creates or updates a file.
- `workbench.deleteFile(path)`: Deletes a file from the workspace.
- `workbench.createFolder(path)`: Creates an empty folder directory node in the tree.
- `workbench.renameFile(oldPath, newPath)`: Renames a file and updates open tabs.
- `workbench.renameFolder(oldPrefix, newPrefix)`: Renames a folder and moves all child files.
- `workbench.duplicateFile(path)`: Duplicates a file (`name.copy.js`).
- `workbench.openFile(path, symbolToFind?)`: Opens a file tab in the editor and optionally focuses a method/class.
- `workbench.closeTab(path)`: Closes an open tab while keeping the file intact in the filesystem.
- `workbench.closeOtherTabs(keepPath)`: Closes all tabs except `keepPath`.
- `workbench.closeAllTabs()`: Closes all tabs and displays the empty-state screen.
- `workbench.getOpenTabs()`: Returns an array of currently open tab file paths.
- `workbench.exportProjectZip()`: Exports the entire workspace as a downloadable `.zip` archive (`Uint8Array`).
- `workbench.importProjectZip(zipBytes)`: Extracts a `.zip` archive into the workspace with zip-slip path sanitization.

### Modals & Dialogs
- `workbench.openCommandPalette(mode?)`: Opens the Command Palette (`mode: 'commands'` or `'files'`).
- `workbench.closeCommandPalette()`: Closes the Command Palette.
- `workbench.showDiffModal(file?, compareTarget?)`: Opens the line-by-line diff viewer (`compareTarget: 'solution' | 'starter'`).
- `workbench.showPackagesModal()`: Opens the NPM package quick-installer modal.
- `workbench.showSolutionModal()`: Opens the reference solution viewer modal.
- `workbench.exportWorkspace()`: Exports workspace files as a downloadable JSON snapshot.
- `workbench.importWorkspace(snapshot)`: Imports a JSON snapshot or files map into the workspace.

### Configuration & Lifecycle
- `workbench.setMode('guided' | 'sandbox')`: Switches between Guided challenge and Sandbox mode.
- `workbench.selectStep(index, jumpToCode?)`: Jumps to a specific guided step.
- `workbench.resetLab()`: Resets workspace files to the initial starter template.
- `workbench.toggleFullscreen()`: Toggles full-screen IDE overlay mode.
- `workbench.destroy()`: Unmounts Monaco, terminates background workers, and cleans up DOM listeners.

---

## 3. Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Cmd / Ctrl + Enter` | **Verify Step** (Guided mode) or **Run Tests** (Sandbox mode) |
| `Cmd / Ctrl + Shift + Enter` | **Run** entry file (`demo.js`, `demo.ts`, or `main.cpp`) |
| `Cmd / Ctrl + Shift + P` or `F1` | Open **Command Palette** |
| `Cmd / Ctrl + P` | Open **Quick Open** (file switcher) |
| `Cmd / Ctrl + Shift + F` | Open **Workspace Search & Replace** |
| `F2` | Rename active file in Explorer |
| `Esc` | Close active modal dialog or exit full-screen mode |
| `Tab` (in Terminal) | Auto-complete command or VFS path |
| `Ctrl + R` (in Terminal) | Reverse-i-search command history |
| `Ctrl + C` (in Terminal) | Send SIGINT / abort running command |
| `Ctrl + L` (in Terminal) | Clear terminal screen |
