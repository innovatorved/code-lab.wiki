# POSIX Shell & Coreutils Reference (`v0.4.0`)

`@innovatorved/code-lab` ships a pure-JavaScript POSIX shell AST interpreter and **71 UNIX coreutils** backed by the Virtual Filesystem (VFS) and multi-session PTY terminal.

---

## 1. Shell Grammar & Terminal Features

- **Pipelines & Redirection**: `|`, `>`, `>>`, `<`, `<<<`, `<<EOF`, `2>&1`, `&>`.
- **Control Flow & Expansion**: `if`/`elif`/`else`/`fi`, `for`, `while`, `case`, shell functions, `$((...))` arithmetic, `{1..5}` brace expansion, and `$()` command substitution.
- **Foreground Locking & Background Jobs**: Foreground commands lock prompt input until completion or `Ctrl+C` (`SIGINT`), while `cmd &` jobs continue running independently in the background (`jobs`, `ps`, `kill`).
- **Public GitHub Cloning**:
  ```bash
  git clone https://github.com/owner/repo
  git clone owner/repo --branch main
  ```
- **WASI C++ & Python CLI Toolchains**:
  ```bash
  g++ -std=c++20 -O2 main.cpp -o app && ./app < input.txt
  python3 solution.py
  pytest test_solution.py
  ```

---

## 2. All 71 UNIX Coreutils

| Category | Commands | Highlights |
| :--- | :--- | :--- |
| **File & Directory (26)** | `ls`, `cat`, `head`, `tail`, `wc`, `cp`, `mv`, `rm`, `mkdir`, `rmdir`, `touch`, `ln`, `pwd`, `cd`, `find`, `tree`, `stat`, `file`, `du`, `df`, `chmod`, `chown`, `mktemp`, `basename`, `dirname`, `realpath` | Full POSIX path navigation, symlinks, permissions, and recursive file discovery. |
| **Text, JSON & Crypto (16)** | `grep`, `sed`, `awk`, `sort`, `uniq`, `cut`, `tr`, `tee`, `xargs`, `diff`, `jq`, `xxd`, `hexdump`, `base64`, `md5sum`, `sha256sum` | Regex filtering, stream transformations, `jq` JSON queries, hex dumps, and SHA-256 digests. |
| **Networking, Load Testing, Chaos & Data (16)** | `curl`, `hey` (`ab`, `wrk`), `chaos`, `sqlite3`, `redis-cli`, `nc`, `ping`, `dig`, `nslookup`, `lsof`, `netstat`, `ss`, `ps`, `top`, `kill`, `jobs`, `fg`, `bg` | Loopback HTTP client (`curl`), concurrency load tester (`hey`), latency/error fault injection (`chaos`), and interactive `sqlite3` / `redis-cli`. |
| **Toolchains, SCM & Archives (13)** | `node`, `bun`, `npm`, `pnpm`, `npx`, `bunx`, `tsc`, `g++`, `clang++`, `c++`, `python`, `python3`, `pytest`, `pip`, `git`, `serve`, `tar`, `gzip`, `gunzip` | Node.js v22, Bun v1.1, TypeScript (`tsc`), WASI C++20 (`g++` + `./a.out`), Python 3.12 (`python3`/`pytest`/`pip`), Git SCM, and zero-bundler ESM dev server (`serve`). |
