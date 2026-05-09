# Cockpit Developer Skill for Claude Code

A Claude Code skill that makes Claude an expert Cockpit plugin developer. Describe what you want to build — Claude scaffolds packages, writes `cockpit.js` API calls, wires up D-Bus services, builds PatternFly UIs, and guides you through the full development workflow.

---

## What It Does

When you are working on a Cockpit plugin, Claude automatically applies this skill to:

1. Scaffold a complete package structure with `manifest.json` and build system
2. Write correct `cockpit.js` API calls — D-Bus, file I/O, process execution, HTTP, metrics
3. Build PatternFly 5 UI components that match Cockpit's native look and feel
4. Handle privilege escalation via PolicyKit (`superuser: "try"` / `"require"`)
5. Set up the webpack/esbuild build system and dev symlink workflow
6. Write Python-based integration tests using Cockpit's test infrastructure
7. Follow all documented conventions — manifest overrides, XDG discovery paths, content negotiation

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI, desktop app, or IDE extension)
- An active Claude subscription (Pro or Team recommended)
- The Claude Code plugin system (available in Claude Code v2+)

---

## Installation

### Option 1 — Clone and symlink (recommended for development)

```bash
git clone https://github.com/dl-romero/cockpit-developer-skill.git
```

Then place or symlink the plugin directory where Claude Code can find it:

```bash
ln -s $(pwd)/cockpit-developer-skill \
  ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/cockpit-developer
```

### Option 2 — Copy directly

```bash
git clone https://github.com/dl-romero/cockpit-developer-skill.git
cp -r cockpit-developer-skill \
  ~/.claude/plugins/marketplaces/claude-plugins-official/plugins/cockpit-developer
```

### Verify installation

Start a new Claude Code session and mention Cockpit development. The skill triggers automatically — you do not need to invoke a slash command.

---

## How to Use

Just describe what you want to build. The skill activates whenever you mention Cockpit plugin development, `cockpit.js` APIs, `manifest.json`, D-Bus integration, or any Cockpit-related task.

**Example prompts:**

```
Scaffold a new Cockpit package that shows running systemd services
```

```
Write a cockpit.dbus() call to get the hostname from org.freedesktop.hostname1
```

```
How do I read and write /etc/myapp.conf from a Cockpit plugin?
```

```
Add a PatternFly table that lists all active network interfaces
```

```
My cockpit.spawn() call is failing with access-denied — how do I fix it?
```

```
Set up the webpack build and dev symlink workflow for my new package
```

---

## What the Skill Covers

### Package Structure
- Directory layout and file naming rules
- `manifest.json` — all fields: `requires`, `menu`, `dashboard`, `tools`, `superuser`, `conditions`, `content-security-policy`, `preload`
- Manifest overrides via `/etc/cockpit/*.override.json`
- XDG Base Directory discovery paths
- Dev workflow: build, symlink, hard-reload

### cockpit.js APIs
| API | Purpose |
|-----|---------|
| `cockpit.spawn()` | Run system processes with streaming output |
| `cockpit.script()` | Execute shell scripts inline |
| `cockpit.file()` | Atomic file read/write/watch with JSON support |
| `cockpit.dbus()` | D-Bus client — proxies, method calls, signals, ObjectManager |
| `cockpit.http()` | HTTP client for local services and Unix sockets |
| `cockpit.metrics()` | PCP time-series metrics and graphing |
| `cockpit.user()` | Current user info and group membership |
| `cockpit.permission()` | Admin/group capability checks for UI display |
| `cockpit.location` | Hash-based routing and navigation |
| `cockpit.jump()` | Navigate between Cockpit pages |
| `cockpit.cache()` | Share data across components without redundant fetches |
| `cockpit.transport` | Transport-level info (CSRF token, origin, host) |
| Format utilities | `format_bytes`, `format_number`, `format_bits_per_sec`, etc. |

### UI Development
- React + PatternFly 5 component patterns
- `Page`, `PageSection`, `Card`, `Alert`, `Spinner`, `Table`, `Button`
- Loading and error state handling

### Privilege Escalation
- PolicyKit integration — `superuser: "require"` vs `"try"`
- Per-call vs whole-page escalation

### Build System
- Starter kit (webpack + esbuild + React)
- `npm run build`, `npm run watch`
- Dev symlink setup

### Testing
- Python + pytest integration test structure
- `MachineCase` — `login_and_go`, `browser.wait_in_text`, `machine.execute`

### Common Patterns
- Polling with `useEffect` cleanup (no memory leaks)
- Error handling with `ex.problem` codes
- D-Bus proxy with React state
- File watching with cleanup

---

## Sample Outputs

### Scaffold a new package

**Prompt:**
```
Scaffold a Cockpit package called "my-services" that lists systemd services
```

**Output:**

```
my-services/
├── manifest.json
├── package.json
├── build.js
└── src/
    ├── index.html
    └── index.jsx
```

`manifest.json`:
```json
{
  "version": 0,
  "requires": { "cockpit": ">=300" },
  "name": "my-services",
  "menu": {
    "my-services": {
      "label": "My Services",
      "path": "index.html",
      "order": 50
    }
  }
}
```

`src/index.jsx`:
```jsx
import React, { useState, useEffect } from "react";
import {
  Page, PageSection, Card, CardBody, CardTitle,
  Spinner, Alert
} from "@patternfly/react-core";
import cockpit from "cockpit";

export const App = () => {
  const [services, setServices] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    cockpit.spawn(["systemctl", "list-units", "--type=service", "--no-pager", "--plain"])
      .then(output => setServices(output.trim().split("\n")))
      .catch(ex => setError(cockpit.message(ex)));
  }, []);

  if (error) return <Alert variant="danger" title={error} />;
  if (!services) return <Spinner />;

  return (
    <Page>
      <PageSection>
        <Card>
          <CardTitle>Active Services</CardTitle>
          <CardBody>
            {services.map((s, i) => <div key={i}>{s}</div>)}
          </CardBody>
        </Card>
      </PageSection>
    </Page>
  );
};
```

---

### D-Bus hostname integration

**Prompt:**
```
Write a cockpit.dbus() call to read and set the system hostname
```

**Output:**
```js
const client = cockpit.dbus("org.freedesktop.hostname1");
const proxy = client.proxy(
  "org.freedesktop.hostname1",
  "/org/freedesktop/hostname1"
);

await proxy.wait();
console.log("Hostname:", proxy.StaticHostname);

// Set hostname (requires superuser)
await proxy.SetStaticHostname(["new-hostname", false]);

client.close();
```

---

### Atomic file read/write with JSON

**Prompt:**
```
Read /etc/myapp/config.json, change the port, and write it back atomically
```

**Output:**
```js
const file = cockpit.file("/etc/myapp/config.json", {
  syntax: JSON,
  superuser: "try",
});

await file.modify(config => ({ ...config, port: 8443 }));
file.close();
```

---

## Official Documentation

| Resource | Link |
|----------|------|
| Cockpit Developer Guide | https://cockpit-project.org/guide/latest/development.html |
| Package & Manifest Reference | https://cockpit-project.org/guide/latest/packages.html |
| cockpit.js API Reference | https://cockpit-project.org/guide/latest/api-base1.html |
| Starter Kit (GitHub) | https://github.com/cockpit-project/starter-kit |
| PatternFly 5 Components | https://www.patternfly.org/components/all-components |
| Cockpit Project Homepage | https://cockpit-project.org |

---

## Tips

- **Be specific about privilege** — mention whether your operation needs root. Claude will use `superuser: "try"` vs `"require"` appropriately.
- **Name your D-Bus service** — if you know the D-Bus service name (e.g., `org.freedesktop.NetworkManager`), include it. Claude will write correct proxy and call code.
- **Ask for cleanup** — say "include useEffect cleanup" and Claude will always close channels, files, and D-Bus clients correctly.
- **PatternFly by default** — Claude uses PatternFly 5 components. Mention if you need a specific component (Table, Wizard, Modal, etc.) and Claude will use it.
- **Starter kit** — if you're starting from scratch, ask Claude to scaffold from the official starter kit for a production-ready build setup.

---

## Disclaimer

This is a community skill and is not affiliated with or endorsed by the Cockpit Project or Red Hat. Always verify generated code and manifest configurations against the [official Cockpit documentation](https://cockpit-project.org/guide/latest/) before deploying.

---

*Built with [Claude Code](https://claude.ai/code)*
