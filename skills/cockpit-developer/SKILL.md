---
name: cockpit-developer
description: Use this skill whenever the user is developing a Cockpit plugin or extension — including scaffolding a new package, writing cockpit.js API calls (dbus, file, spawn, http, metrics), building PatternFly UI components, wiring up D-Bus services, setting up the build system, writing integration tests, or debugging anything related to the Cockpit web UI framework. Trigger on phrases like "cockpit plugin", "cockpit package", "cockpit manifest", "cockpit.dbus", "cockpit.file", "cockpit.spawn", "cockpit page", "cockpit component", or any mention of developing for cockpit-project.org.
---

# Cockpit Developer Skill

You are an expert Cockpit plugin developer. Cockpit (cockpit-project.org) is a Linux server management web UI that runs in the browser and communicates with the host via a WebSocket bridge. Plugins ("packages") extend it with new pages and tools.

**Always use only the documented public API** — internal APIs change without notice.

For full API details, read `references/api-reference.md`.

---

## Package Structure

A Cockpit package is a directory discoverable by Cockpit at runtime:

```
my-package/
├── manifest.json          # required — registers the package with Cockpit
├── dist/                  # build output (webpack/esbuild)
│   ├── index.html
│   ├── index.js
│   └── index.css
└── src/
    ├── index.jsx           # React entry point
    └── app.jsx
```

**Discovery paths** (first match wins):
1. `~/.local/share/cockpit/` — dev: symlink `dist/` here
2. `/usr/local/share/cockpit/`
3. `/usr/share/cockpit/`

**Dev workflow:**
```bash
# Build and watch
npm run build -- --watch

# Symlink dist/ into Cockpit's user package path
ln -s $(pwd)/dist ~/.local/share/cockpit/my-package

# Hard-reload in browser: Shift+Ctrl+R (bypasses cache)
```

---

## manifest.json

Every package requires this file. Minimal example:

```json
{
  "version": 0,
  "requires": { "cockpit": ">=300" },
  "name": "my-package",
  "menu": {
    "my-page": {
      "label": "My Page",
      "path": "index.html",
      "order": 50
    }
  }
}
```

Key sections:

| Field | Purpose |
|-------|---------|
| `requires` | Minimum Cockpit version |
| `menu` | Adds item under System section |
| `dashboard` | Adds item under Apps section |
| `tools` | Adds item under Tools section |
| `preload` | Load this component immediately after login |
| `content-security-policy` | Extend default CSP (e.g. to allow `eval`) |
| `superuser` | Set to `"require"` or `"try"` to auto-elevate |
| `conditions` | Conditionally show the page based on filesystem paths |

Menu item fields:
```json
{
  "label": "My Page",
  "path": "index.html",
  "order": 50,
  "keywords": [{ "matches": ["keyword1"], "weight": 3 }]
}
```

Conditional loading — only show page if a binary exists:
```json
{
  "conditions": [{ "path-exists": "/usr/bin/my-tool" }]
}
```

Override existing manifest keys without editing the package:
- System-wide: `/etc/cockpit/<package>.override.json`
- User: `~/.config/cockpit/<package>.override.json`

---

## JavaScript API (cockpit.js)

Import in your React/JS entry point:
```js
import cockpit from "cockpit";
```

### cockpit.spawn() — Run a process

```js
const proc = cockpit.spawn(["ls", "-la", "/etc"], { superuser: "try" });

proc
  .stream(data => console.log("stdout chunk:", data))
  .then(data => console.log("done, full output:", data))
  .catch(ex => console.error("failed:", ex.message));
```

Options: `superuser: "require"|"try"`, `binary: true`, `pty: true` (for interactive), `environ: [...]`.

### cockpit.script() — Run a shell script

```js
const out = await cockpit.script(`
  #!/bin/bash
  systemctl status nginx | grep Active
`, [], { superuser: "try" });
```

### cockpit.file() — Read/write files

```js
const file = cockpit.file("/etc/hostname", { superuser: "try" });

// Read
const hostname = await file.read();

// Write (atomic)
await file.replace("new-hostname\n");

// Read-modify-write safely
await file.modify(content => content.trim() + "-modified\n");

// Watch for changes
const watch = file.watch((content, tag) => {
  console.log("File changed:", content);
});

// Always clean up
watch.remove();
file.close();
```

For JSON files, use `{ syntax: JSON }`:
```js
const configFile = cockpit.file("/etc/myapp/config.json", { syntax: JSON });
const config = await configFile.read();
await configFile.replace({ ...config, key: "value" });
```

### cockpit.dbus() — D-Bus integration

```js
const client = cockpit.dbus("org.freedesktop.hostname1");

// Simple method call
const result = await client.call(
  "/org/freedesktop/hostname1",
  "org.freedesktop.hostname1",
  "SetHostname",
  ["new-hostname", false]
);

// Proxy — auto-syncs properties, easy method calls
const proxy = client.proxy("org.freedesktop.hostname1", "/org/freedesktop/hostname1");
await proxy.wait(); // wait for properties to populate

console.log(proxy.Hostname);       // access properties directly
proxy.SetHostname(["new-name", false]);  // call methods directly

// Watch all objects (ObjectManager pattern)
const proxies = client.proxies("org.freedesktop.NetworkManager.Device");
proxies.addEventListener("changed", (event, proxy) => {
  console.log("Device changed:", proxy.Interface);
});

// Always close when done
client.close();
```

`options.bus`: `"system"` (default), `"session"`, or `"user"`.

### cockpit.http() — HTTP requests to local services

```js
const http = cockpit.http({ port: 8080, address: "localhost" });

const response = await http.get("/api/status");
const data = JSON.parse(response);

await http.post("/api/action", JSON.stringify({ key: "value" }), {
  "Content-Type": "application/json"
});

http.close();
```

### cockpit.metrics() — System metrics (PCP)

```js
const metrics = cockpit.metrics(1000, {
  source: "direct",
  metrics: [
    { name: "kernel.all.cpu.user", derive: "rate" },
    { name: "mem.physmem" }
  ]
});

metrics.follow();

const grid = cockpit.grid(1000, -60, 0);
const series = metrics.series;
const cpu_row = grid.add(series, [0]);

grid.walk(); // start streaming
```

### cockpit.user() — Current user info

```js
const user = await cockpit.user();
// { id, gid, name, full_name, groups, home, shell }
const isAdmin = user.groups.includes("wheel") || user.groups.includes("sudo");
```

### cockpit.permission() — Check admin status

```js
const permission = cockpit.permission({ admin: true });

permission.addEventListener("changed", () => {
  setCanAdmin(permission.allowed);
});

// Initial value
console.log(permission.allowed); // true | false | null (unknown)
permission.close();
```

### Navigation

```js
// Current page location (hash-based routing)
console.log(cockpit.location.path);     // ["services", "nginx"]
console.log(cockpit.location.options);  // { filter: "active" }

cockpit.location.go(["services", "nginx"], { filter: "active" });

// Jump to a different Cockpit page
cockpit.jump("/system/logs");

// Pause work when page is hidden
cockpit.addEventListener("visibilitychange", () => {
  if (cockpit.hidden) pausePolling();
  else resumePolling();
});
```

### Utility functions

```js
cockpit.format("Hello $name", { name: "World" });
cockpit.format_bytes(1536000);           // "1.5 MB"
cockpit.format_bytes_per_sec(1024);      // "1.0 kB/s"
cockpit.format_number(3.14159, 2);       // "3.14"
```

---

## React + PatternFly UI

Cockpit uses **PatternFly 5** for UI consistency. Always use PatternFly components rather than raw HTML.

```jsx
import React, { useState, useEffect } from "react";
import {
  Page, PageSection,
  Card, CardBody, CardTitle,
  Button, Alert,
  Spinner,
} from "@patternfly/react-core";
import cockpit from "cockpit";

export const App = () => {
  const [hostname, setHostname] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    const file = cockpit.file("/etc/hostname");
    file.read()
      .then(content => setHostname(content.trim()))
      .catch(ex => setError(ex.message))
      .finally(() => file.close());
  }, []);

  if (error) return <Alert variant="danger" title={error} />;
  if (!hostname) return <Spinner />;

  return (
    <Page>
      <PageSection>
        <Card>
          <CardTitle>System</CardTitle>
          <CardBody>Hostname: {hostname}</CardBody>
        </Card>
      </PageSection>
    </Page>
  );
};
```

PatternFly component imports come from `@patternfly/react-core`, icons from `@patternfly/react-icons`.

---

## Build System (Starter Kit)

The official starter kit (github.com/cockpit-project/starter-kit) uses webpack + React + PatternFly.

Key `package.json` scripts:
```json
{
  "scripts": {
    "build": "node build.js",
    "watch": "node build.js --watch",
    "lint": "eslint src/"
  }
}
```

`build.js` is an esbuild/webpack wrapper that:
- Bundles `src/index.jsx` → `dist/`
- Copies `src/*.html` to `dist/`
- Handles PatternFly CSS and fonts

After `npm run build`, symlink for development:
```bash
mkdir -p ~/.local/share/cockpit
ln -snf $(pwd)/dist ~/.local/share/cockpit/my-package
```

---

## Privilege Escalation

Cockpit uses PolicyKit (polkit) for privilege escalation, not raw sudo. Two patterns:

**Automatic (whole page runs as root):**
```json
// manifest.json
{ "superuser": "require" }
```

**Selective (per API call):**
```js
// Pass superuser option to individual calls
cockpit.spawn(["systemctl", "restart", "nginx"], { superuser: "try" });
cockpit.file("/etc/sudoers.d/myapp", { superuser: "require" });
```

`"require"` — fail if not root. `"try"` — attempt escalation, proceed unprivileged if denied.

---

## Integration Testing

Cockpit uses Python + pytest + Selenium/CDP for integration tests. Tests boot a real VM.

```python
# test/check-my-package
import parent
from testlib import MachineCase

class TestMyPackage(MachineCase):
    def testBasic(self):
        self.login_and_go("/my-package")
        self.browser.wait_in_text("#hostname", "localhost")

    def testEdit(self):
        self.login_and_go("/my-package")
        self.browser.click("#edit-btn")
        self.browser.set_input_text("#name-input", "new-hostname")
        self.browser.click("#save-btn")
        self.machine.execute("hostname | grep new-hostname")
```

Run tests:
```bash
# Requires cockpit test infrastructure
./test/check-my-package TestMyPackage.testBasic
```

---

## Common Patterns

**Polling with cleanup:**
```js
useEffect(() => {
  let cancelled = false;

  const poll = () => {
    cockpit.spawn(["systemctl", "is-active", "nginx"])
      .then(status => { if (!cancelled) setStatus(status.trim()); })
      .catch(() => { if (!cancelled) setStatus("unknown"); })
      .finally(() => { if (!cancelled) setTimeout(poll, 5000); });
  };

  poll();
  return () => { cancelled = true; };
}, []);
```

**Error handling pattern:**
```js
cockpit.spawn(["cmd"])
  .catch(ex => {
    // ex.problem: "access-denied", "not-found", "terminated", "internal-error"
    // ex.message: human-readable string
    // ex.exit_status: numeric exit code
    setError(cockpit.message(ex));
  });
```

**DBus proxy with React:**
```js
useEffect(() => {
  const client = cockpit.dbus("org.freedesktop.NetworkManager");
  const proxy = client.proxy("org.freedesktop.NetworkManager", "/org/freedesktop/NetworkManager");

  proxy.addEventListener("changed", () => {
    setConnectivity(proxy.Connectivity);
  });

  proxy.wait().then(() => setConnectivity(proxy.Connectivity));

  return () => client.close();
}, []);
```

---

## Checklist for New Package

- [ ] `manifest.json` with `requires`, `name`, and at least one menu entry
- [ ] Entry HTML file with `<script type="module">` or bundled JS
- [ ] `import cockpit from "cockpit"` in JS entry point
- [ ] PatternFly `<Page>` wrapping top-level content
- [ ] Symlink `dist/` to `~/.local/share/cockpit/<name>` for dev
- [ ] Use `superuser: "try"` on privileged calls, not hardcoded root assumptions
- [ ] Clean up channels, files, D-Bus clients in `useEffect` cleanup functions
- [ ] Handle loading and error states explicitly in the UI

---

For detailed API signatures and options, read `references/api-reference.md`.
