# HTTP Servers, Networking & Web Preview (`v0.4.0`)

CodeLab includes an in-memory virtual loopback network stack and Service Worker bridge so learners can run, load-test, and preview real HTTP and TCP servers directly in the browser.

---

## 1. Virtual Loopback Architecture

1. **Virtual Port Table**: Calling `http.createServer().listen(3000)`, `Bun.serve({ port: 3000, fetch })`, or `serve --port 5173` binds the port in an in-memory port table.
2. **Loopback Routing**: Requests to `http://localhost:3000/...` via terminal `curl`, `hey`, user-code `fetch()`, or the **Web Preview** tab route directly to the in-worker server handler.
3. **Zero-Bundler ESM Dev Server (`serve`)**: Transpiles `.ts`, `.tsx`, and `.jsx` on the fly and injects a jsDelivr `+esm` import map for bare module specifiers (`react`, `react-dom/client`, etc.).
4. **Popped-Out Browser Preview (`preview-sw.js`)**: Serving `@innovatorved/code-lab/preview-sw.js` enables opening `/__preview/:port/*` in a standalone browser tab.

---

## 2. Background Servers, Load Testing & Chaos Injection

```bash
# Start a Bun or Node HTTP server in the background
bun run server.ts &

# Inspect listening sockets
ports

# Query with curl
curl -i http://localhost:3000/health

# Run an HTTP load test (200 requests, concurrency 20)
hey -n 200 -c 20 http://localhost:3000/health

# Inject 150ms artificial latency on port 3000
chaos latency 3000 150ms
```

---

## 3. Networking Drawer Tabs

- **Web Preview**: Embedded browser frame with URL bar, reload, device viewport presets, CSP enforcement (`previewCsp`), and pop-out tab button (automatically hidden until web files or a listening HTTP server are present).
- **Ports**: Live listening port registry + interactive **Mini HTTP Client** (method, URL, headers, body, and formatted response).
- **Network**: Real-time HTTP/TCP loopback waterfall with status badges, latency bars, and payload inspector.
- **Virtual Disk & HTTP**: Live POSIX VFS browser (UTF-8 & 16-byte hex dump) alongside HTTP trace cards.
