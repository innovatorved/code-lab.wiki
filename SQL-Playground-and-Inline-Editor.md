# SQL Playground & Inline Editor (`@innovatorved/code-lab/sql`)

`@innovatorved/code-lab/sql` is a zero-dependency **PostgreSQL 18** and **SQLite 3** editor and playground (`~16.5 KB` gzipped JS + CSS combined, zero WASM boot of its own) built for interactive SQL lessons, query sandboxes, and multi-step SQL Guided Labs.

---

## 1. Entrypoint & CDN

```ts
import {
  createSqlEditor,
  formatSql,
  highlightSql,
  completeSql,
  extractTableAliases,
  parseSqlEngineError
} from '@innovatorved/code-lab/sql';
import '@innovatorved/code-lab/sql.css';
```

Or via UMD/CDN (`window.CodeLabSql`, and `window.CodeLab.createSqlEditor` when the full bundle is present):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab-sql.css" />
<script src="https://cdn.jsdelivr.net/npm/@innovatorved/code-lab@0.4.0/dist/code-lab-sql.umd.js"></script>
```

---

## 2. Modes (`inline` | `playground` | `workbench`)

| Mode | Description |
| :--- | :--- |
| `'inline'` | Compact auto-sizing editor (`minLines`–`maxLines`) with line numbers and header/footer slots. Safe to mount 5–10 runnable blocks on a single lesson page while preserving Mobile Lighthouse ≥ 90. |
| `'playground'` | Split or stacked SQL studio layout with pluggable results, schema explorer, and visual `EXPLAIN` slots (`>= 16px` mobile-safe input sizing so iOS Safari never auto-zooms on focus). |
| `'workbench'` | Full `CodeLab.mount()` Guided Lab shell (`lang: 'sql'`) with step instructions, hints, diff viewer, and `sqlRunner` verification; automatically hides multi-file tree and POSIX terminal noise on single-file SQL challenges. |

---

## 3. Full Playground Example (Schema Autocomplete & Engine Diagnostics)

```ts
import { createSqlEditor, formatSql, parseSqlEngineError } from '@innovatorved/code-lab/sql';
import '@innovatorved/code-lab/sql.css';

const editor = createSqlEditor(document.getElementById('sql-studio')!, {
  mode: 'playground',
  dialect: 'postgres', // 'postgres' (PostgreSQL 18) | 'sqlite' (SQLite 3)
  theme: 'auto',       // 'dark' | 'light' | 'auto' (tracks <html data-theme>)
  minLines: 4,
  maxLines: 18,
  value: formatSql(
    'select o.id, o.total_cents from customers c join orders o on o.customer_id = c.id where o.total_cents > 1000;',
    { dialect: 'postgres', indent: 2, keywordCase: 'upper' }
  ),
  schema: {
    dialect: 'postgres',
    tables: [
      {
        name: 'customers',
        rowCount: 12000,
        columns: [
          { name: 'id', type: 'bigint', pk: true },
          { name: 'email', type: 'text' }
        ]
      },
      {
        name: 'orders',
        rowCount: 84000,
        columns: [
          { name: 'id', type: 'bigint', pk: true },
          { name: 'customer_id', type: 'bigint', fk: 'customers.id' },
          { name: 'total_cents', type: 'integer' }
        ]
      }
    ]
  },
  async onRun({ sql, selectedSql, effectiveSql }) {
    try {
      editor.clearDiagnostics();
      // Pass effectiveSql to PGlite, SQLite WASI / wa-sqlite, or fetch():
      console.log('Executing:', effectiveSql);
    } catch (err) {
      editor.setDiagnostics([parseSqlEngineError(err, effectiveSql, 'postgres')]);
    }
  }
});

// Insert table/column names when clicking external schema pills:
editor.insertAtCursor('orders.total_cents');
```

---

## 4. Dialect Highlights (`PostgreSQL 18` & `SQLite 3`)

- **Core SQL**: DDL/DML clauses, `WITH RECURSIVE` CTEs, window frames (`OVER (PARTITION BY ... ROWS BETWEEN ...)`), subqueries, and aggregates.
- **PostgreSQL 18**: `::type` casts, `$1` parameters, `$$` dollar-quoted strings, `ILIKE`, `LATERAL`, `RETURNING`, `FILTER (WHERE ...)`, `JSONB` operators (`->`, `->>`, `@>`, `<@`, `?`), and `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`.
- **SQLite 3**: `PRAGMA`, `WITHOUT ROWID`, `STRICT`, `ON CONFLICT DO UPDATE`, `GLOB`, backtick / `[bracket]` identifiers, and `EXPLAIN QUERY PLAN`.

---

## 5. Editor Methods & Pure Utilities

- **Instance API**: `getValue()`, `setValue(sql)`, `getSelection()`, `insertAtCursor(text)`, `format(opts?)`, `setSchema(schema)`, `setDialect(dialect)`, `setTheme(theme)`, `setDiagnostics(list)`, `clearDiagnostics()`, `focus()`, `destroy()`.
- **Pure Helpers**:
  - `formatSql(sql, { dialect?, indent?, keywordCase? })`
  - `tokenizeSql(sql, dialect?)` & `highlightSql(sql, dialect?)`
  - `extractTableAliases(sql)` & `completeSql(sql, cursorOffset, schema?)`
  - `parseSqlEngineError(error, sql, dialect?)`

---

## 6. Keyboard Shortcuts & WCAG 2.1 AA Accessibility

| Shortcut | Behavior |
| :--- | :--- |
| `Cmd / Ctrl + Enter` | Execute query (`selectedSql` when text is selected, otherwise full `sql` as `effectiveSql`) |
| `Shift + Alt + F` or `Cmd / Ctrl + Shift + F` | Format SQL buffer |
| `Cmd / Ctrl + /` | Toggle `-- ` line comments |
| `Ctrl + Space` or `alias.` | Open `role="listbox"` schema & keyword autocomplete (`PK`/`FK` badges + row counts) |
| `Esc` then `Tab` | Releases `Tab` indentation capture so focus advances cleanly to the next page control (no keyboard trap, WCAG 2.1.2) |

---

## 7. SQL Guided Labs (`mode: 'workbench'`)

```ts
import CodeLab from '@innovatorved/code-lab';
import '@innovatorved/code-lab/code-lab.css';

const sqlLab = CodeLab.mount('#sql-guided-lab', {
  lang: 'sql',
  sqlDialect: 'postgres',
  code: 'SELECT id, email FROM customers ORDER BY id;',
  steps: [
    {
      id: 'step-1',
      title: 'Order customers by ID',
      instructions: 'Return `id` and `email` ordered ascending by `id`.'
    }
  ],
  async sqlRunner({ sql, mode }) {
    return {
      columns: ['id', 'email'],
      rows: [
        [1, 'ada@analytical.org'],
        [2, 'grace@compiler.org']
      ],
      rowCount: 2,
      durationMs: 1.2,
      verification: { passed: true, message: 'All rows verified!' }
    };
  }
});
```
