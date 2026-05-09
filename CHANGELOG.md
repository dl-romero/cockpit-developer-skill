# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-05-08

### Added

- Initial release of the `cockpit-developer` Claude Code skill
- `SKILL.md` — main skill covering:
  - Package structure and XDG discovery paths
  - `manifest.json` — all fields including `requires`, `menu`, `dashboard`, `tools`, `superuser`, `conditions`, `content-security-policy`, `preload`, and overlay overrides
  - Full `cockpit.js` API coverage: `spawn`, `script`, `file`, `dbus`, `http`, `metrics`, `grid`, `series`, `user`, `permission`, `location`, `jump`, `cache`, `transport`, and format utilities
  - React + PatternFly 5 UI patterns
  - Privilege escalation via PolicyKit (`superuser: "try"` / `"require"`)
  - Webpack/esbuild build system and dev symlink workflow
  - Python + pytest integration test structure (`MachineCase`)
  - Common patterns: polling with cleanup, error handling, D-Bus proxy with React, file watching
  - New-package checklist
- `references/api-reference.md` — detailed API reference loaded on demand:
  - Full signatures and option tables for every `cockpit.js` API
  - D-Bus variant type helper examples
  - `cockpit.metrics` + `cockpit.grid` usage for PCP time-series data
  - Complete problem code table (`access-denied`, `not-found`, `terminated`, etc.)
- `README.md` — full project documentation with installation instructions, sample outputs, and official documentation links
- `CHANGELOG.md` — this file
- `.claude-plugin/plugin.json` — Claude Code plugin manifest

[1.0.0]: https://github.com/dl-romero/cockpit-developer-skill/releases/tag/v1.0.0
