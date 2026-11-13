# HTTP Servers & Networking

CodeLab provides an in-memory virtual loopback network stack so users can build, test, benchmark, and preview real HTTP and TCP servers completely inside the browser.

---

## How Virtual Networking Works

1. **Port Registration**: Whenever a Node.js server, Bun server, or the built-in static dev server listens on a port, CodeLab registers that listener in an in-memory port table.
2. **Loopback Routing**: Requests sent to localhost from terminal utilities, user-code Fetch calls, or the embedded Web Preview route directly into the running worker server with sub-millisecond latency.
3. **External Requests**: Requests targeting public HTTPS URLs pass cleanly through the browser's native Fetch API.
4. **Zero-Bundler Dev Server**: Running the built-in dev server transpiles TypeScript and JSX files on the fly and injects an automatic CDN import map so React, Preact, Vue, and vanilla frontend projects render without a slow bundling step.

---

## Starting & Testing a Background Server

Launch a server in the background so your terminal stays free for interactive requests, load generation, or chaos testing:

```bash
# Start a server in the background
node server.js &

# List active listening ports and process IDs
ports

# Send a JSON POST request to the virtual server
curl -X POST -H "Content-Type: application/json" -d '{"hello":"world"}' http://localhost:3000/items

# Stop the background server by PID
kill 101
```

---

## Networking Panels in the Bottom Drawer

- **Web Preview**: Embedded browser viewport with address bar, navigation controls, responsive device frames, Content Security Policy protection, and an option to pop the preview out into a standalone browser tab via the preview Service Worker. The tab stays hidden on pure backend or algorithm projects until web files or a listening server are detected.
- **Ports**: Live list of bound localhost ports paired with an interactive HTTP client for crafting requests and inspecting formatted JSON, raw bodies, and response headers.
- **Network**: Real-time HTTP and TCP request waterfall showing status codes, methods, latency bars, and full request/response payloads.
- **Virtual Disk & HTTP**: Side-by-side inspector for browsing raw virtual filesystem contents (UTF-8 text and hex dumps) alongside recent network traces.
