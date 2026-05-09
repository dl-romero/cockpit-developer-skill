# Cockpit API Reference

Full reference for cockpit.js public APIs. Official docs: https://cockpit-project.org/guide/latest/api-base1.html

---

## cockpit.channel(options)

Low-level channel to the bridge. Rarely used directly — prefer higher-level APIs.

```js
const channel = cockpit.channel({
  payload: "fsread1",
  path: "/etc/hosts",
  binary: false,           // true for binary data
  superuser: "try",        // "require" | "try"
  host: "remote.host",     // for multi-host setups
});

channel.addEventListener("message", (event, data) => console.log(data));
channel.addEventListener("ready", (event, options) => console.log("ready", options));
channel.addEventListener("close", (event, options) => {
  if (options.problem) console.error("closed with problem:", options.problem);
});

channel.send("message data");
channel.close();
```

---

## cockpit.spawn(args, [options]) → Promise

Execute a process on the host.

```js
cockpit.spawn(["cat", "/etc/os-release"], {
  superuser: "try",    // "require" | "try"
  binary: false,       // true = receive Buffer
  pty: false,          // true = allocate a PTY (for interactive programs)
  directory: "/tmp",   // working directory
  environ: ["KEY=val"],// additional environment variables
  err: "out",          // "out" merges stderr into stdout; "ignore" discards
})
```

**Streaming:**
```js
const proc = cockpit.spawn(["journalctl", "-f"]);
proc.stream(chunk => process_chunk(chunk));

// Cancel
proc.close("cancelled");
```

**Problem codes:** `"access-denied"`, `"not-found"`, `"terminated"`, `"internal-error"`

---

## cockpit.script(script, [args], [options]) → Promise

Like `spawn()` but takes a script string as the first argument.

```js
await cockpit.script(`
  set -e
  HOSTNAME=$(hostname)
  echo "Host: $HOSTNAME"
  ip route show default
`, [], { superuser: "try" });
```

---

## cockpit.file(path, [options])

Read/write files atomically. Always call `.close()` when done.

```js
const file = cockpit.file("/etc/myapp.conf", {
  syntax: null,      // null=raw string, JSON=auto-parse/stringify
  binary: false,     // true = ArrayBuffer
  superuser: "try",
});
```

**Methods:**

```js
// Read
const [content, tag] = await file.read();
// tag is a change-detection token (etag-like)

// Write (replace entirely, atomic)
await file.replace("new content");
await file.replace("new content", tag); // conditional write — fails if changed

// Read-modify-write (handles race conditions)
await file.modify(old => old + "\nnew line\n");
await file.modify((old, tag) => [modified, tag]); // conditional variant

// Watch for external changes
const handle = file.watch((content, tag) => {
  if (content === null) console.log("file deleted");
});
handle.remove(); // stop watching

file.close();
```

---

## cockpit.dbus(name, [options])

Create a D-Bus client.

```js
const client = cockpit.dbus("org.freedesktop.hostname1", {
  bus: "system",      // "system" (default) | "session" | "user"
  superuser: "try",
  track: false,       // true = close client when service disappears
});
```

**Direct method call:**
```js
const [result] = await client.call(
  "/org/freedesktop/hostname1",           // object path
  "org.freedesktop.hostname1",            // interface
  "SetStaticHostname",                    // method
  ["new-hostname", false],                // args (array)
  { type: "sb" }                          // optional DBus signature
);
```

**Proxy (recommended for property access):**
```js
const proxy = client.proxy(
  "org.freedesktop.hostname1",
  "/org/freedesktop/hostname1"
);

await proxy.wait(); // resolves when properties are populated

// Access properties as JS properties
console.log(proxy.Hostname, proxy.StaticHostname, proxy.OperatingSystemName);

// Call methods as JS methods
await proxy.SetStaticHostname(["new-name", false]);

// Listen for property changes
proxy.addEventListener("changed", (event, changes) => {
  console.log("Changed:", changes);
});
```

**Proxy collection (ObjectManager pattern):**
```js
const devices = client.proxies("org.freedesktop.NetworkManager.Device");
await devices.wait();

// Iterate all instances
Object.values(devices).forEach(dev => console.log(dev.Interface));

// Events
devices.addEventListener("added", (e, proxy) => console.log("added", proxy.path));
devices.addEventListener("removed", (e, proxy) => console.log("removed"));
devices.addEventListener("changed", (e, proxy) => console.log("changed", proxy.path));
```

**Signal subscription:**
```js
const sub = client.subscribe(
  { interface: "org.freedesktop.NetworkManager", member: "StateChanged" },
  (path, iface, signal, args) => console.log("signal:", signal, args)
);
sub.remove();
```

**Variant helper:**
```js
client.call(path, iface, "SetProperty", [
  cockpit.variant("s", "string value"),   // 's' = string
  cockpit.variant("u", 42),               // 'u' = uint32
  cockpit.variant("b", true),             // 'b' = boolean
  cockpit.variant("as", ["a", "b"]),      // 'as' = array of strings
]);
```

Always: `client.close()` when done (in `useEffect` cleanup).

---

## cockpit.http(endpoint, [options])

HTTP client. `endpoint` can be a port number, a `{ port, address }` object, or a Unix socket path.

```js
const http = cockpit.http({ port: 9090, address: "127.0.0.1" });
// or: cockpit.http("/run/myservice.sock")
// or: cockpit.http(8080)

// GET
const body = await http.get("/api/status", { param1: "value" });

// POST
const result = await http.post("/api/action",
  JSON.stringify({ key: "value" }),
  { "Content-Type": "application/json" }
);

// Streaming response
const req = http.get("/api/stream");
req.stream(chunk => handle(chunk));
await req;

// Full control
const req2 = http.request({
  method: "PUT",
  path: "/api/resource/1",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(data),
});

http.close();
```

---

## cockpit.metrics(interval, sources, [cache])

Time-series metrics via PCP or internal sources.

```js
const metrics = cockpit.metrics(1000 /* ms */, {
  source: "direct",    // "direct" | "pmcd" | archived path
  metrics: [
    { name: "kernel.all.cpu.user", units: "millisec", derive: "rate" },
    { name: "kernel.all.cpu.sys",  units: "millisec", derive: "rate" },
    { name: "mem.physmem" },
  ],
  omit_instances: ["cpu0"],   // optional filter
});

const grid = cockpit.grid(1000, -300, 0);  // 5 min window
const cpu_user = grid.add(metrics, [0]);   // first metric
const cpu_sys  = grid.add(metrics, [1]);

grid.addEventListener("notify", (event, index) => {
  // cpu_user[index] is the value at that time slot
  updateChart(cpu_user, cpu_sys);
});

metrics.follow();   // start streaming live
grid.walk();        // advance time window automatically

// Cleanup
grid.close();
metrics.close();
```

**Deriving rates:**
- `derive: "rate"` — per-second rate (good for counters)
- `derive: "delta"` — absolute change per interval

---

## cockpit.user() → Promise<User>

```js
const user = await cockpit.user();
// {
//   id: 1000,
//   gid: 1000,
//   name: "alice",
//   full_name: "Alice Smith",
//   groups: ["wheel", "docker"],
//   home: "/home/alice",
//   shell: "/bin/bash"
// }
```

---

## cockpit.permission([options])

```js
const perm = cockpit.permission({ admin: true });
// or: cockpit.permission({ group: "docker" })

// Initial state (may be null while determining)
console.log(perm.allowed); // true | false | null

perm.addEventListener("changed", () => {
  console.log("admin:", perm.allowed);
});

perm.close();
```

Use for **UI display only** (show/hide buttons). Actual enforcement is done by polkit on the server.

---

## cockpit.location

Hash-based routing state. Paths map to URL hashes: `/services/nginx` ↔ `#/services/nginx`.

```js
cockpit.location.path      // ["services", "nginx"]
cockpit.location.options   // { tab: "logs", filter: "error" }
cockpit.location.href      // full hash string

// Navigate
cockpit.location.go(["services", "nginx"], { tab: "logs" });
cockpit.location.replace(["services"], {});  // no back-button entry

// Encode/decode manually
const href = cockpit.location.encode(["a", "b"], { x: "1" });

cockpit.addEventListener("locationchanged", () => {
  // re-render for new location
});
```

---

## cockpit.jump(path, [host])

Navigate to a different Cockpit component (different package/page).

```js
cockpit.jump("/system/logs");
cockpit.jump("/network", "192.168.1.10");  // on a different managed host
```

---

## cockpit.transport

Low-level transport info. Rarely needed.

```js
cockpit.transport.origin   // "https://myserver:9090"
cockpit.transport.host     // current host
cockpit.transport.csrf_token  // for embedding scenarios

await cockpit.transport.wait();  // wait until transport is ready
cockpit.transport.close("disconnecting");
```

---

## cockpit.cache(key, provider, consumer)

Share data between components on the same page without redundant fetches.

```js
const cache = cockpit.cache("hostname", (emit) => {
  // provider: called once, emit updates
  cockpit.file("/etc/hostname").watch((content) => emit(content));
}, (value, key) => {
  // consumer: called in each component that opens this cache
  setHostname(value.trim());
});

cache.close();
```

---

## Utility Functions

```js
cockpit.format("$0 of $1 bytes used", [used, total]);
cockpit.format("Hello $name", { name: "World" });

cockpit.format_bytes(1536000);           // "1.5 MB"
cockpit.format_bytes(1536000, { base2: true });  // "1.5 MiB"
cockpit.format_bytes_per_sec(2048);      // "2.0 kB/s"
cockpit.format_bits_per_sec(1000000);    // "1.0 Mbps"
cockpit.format_number(3.14159, 2);       // "3.14"

cockpit.message("access-denied");        // "Access denied"
cockpit.message(exception);              // human string from exception

cockpit.base64_encode(arrayBuffer);
cockpit.base64_decode("aGVsbG8=");
```

---

## Problem Codes

Standard problem strings returned in `ex.problem`:

| Code | Meaning |
|------|---------|
| `access-denied` | Permission refused |
| `not-found` | File or service not found |
| `terminated` | Process killed / channel closed |
| `internal-error` | Bridge or system error |
| `no-cockpit` | Bridge not available on remote host |
| `authentication-failed` | Login/auth failure |
| `disconnected` | Lost connection to bridge |
