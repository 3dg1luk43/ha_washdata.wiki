![Installs](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=Installations&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.ha_washdata.total)
![Latest](https://img.shields.io/github/v/release/3dg1luk43/ha_washdata)
![Hassfest](https://img.shields.io/github/actions/workflow/status/3dg1luk43/ha_washdata/hassfest.yml?label=hassfest)
![HACS](https://img.shields.io/github/actions/workflow/status/3dg1luk43/ha_washdata/validate.yml?label=HACS)
[![](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://ko-fi.com/3dg1luk43)
[![Translations](https://gitlocalize.com/repo/10819/whole_project/badge.svg)](https://gitlocalize.com/repo/10819?utm_source=badge)

# WashData Wiki

Welcome to the WashData documentation. WashData is a Home Assistant custom integration that monitors appliances via smart power plugs, detects cycles, learns power-consumption profiles, and estimates time remaining.

---

## User Documentation

| Page | Description |
|------|-------------|
| [[Notifications-and-Events]] | Every notification option, automation templates, event payload reference, and entity attributes |
| [[Settings-Visual-Guide]] | Visual graphs explaining what each detection/matching setting actually does |
| [[Panel-Walkthrough]] | Screenshot tour of every panel tab |
| [[Community-Store]] | Browse, adopt, and share appliance setups with other WashData users |
| [[Export-and-Import]] | Backing up a device, transferring one, or moving a single program |
| [[Community-Projects]] | Community-built projects that work alongside WashData, or offer a different take on what it does |

---

## Reference

| Page | Description |
|------|-------------|
| [[Implementation-Details]] | Deep dive into the NumPy matching pipeline, state machine logic, phase system, and learning algorithms |
| [WebSocket API](https://github.com/3dg1luk43/ha_washdata/blob/main/docs/WS_API.md) | Full WebSocket API reference for all panel commands |
| [[ML-Subsystem]] | The experimental on-device ML subsystem: feature flags, modules, training, and inference |

---

## Development

| Page | Description |
|------|-------------|
| [[Testing]] | Test suite overview, how to run tests, mock MQTT socket, and the Playwright E2E harness |
| [[Developer-Tools]] | Offline diagnostic analyser and other development utilities |

---

## Repository Links

- [README](https://github.com/3dg1luk43/ha_washdata#readme) — Installation, getting started, and quick reference
- [CHANGELOG](https://github.com/3dg1luk43/ha_washdata/blob/main/CHANGELOG.md) — Version history and release notes
- [ROADMAP](https://github.com/3dg1luk43/ha_washdata/blob/main/docs/plans/ROADMAP.md) — Feature roadmap
- [WebSocket API](https://github.com/3dg1luk43/ha_washdata/blob/main/docs/WS_API.md) — Full WS API reference
- [CONTRIBUTING](https://github.com/3dg1luk43/ha_washdata/blob/main/CONTRIBUTING.md) — How to contribute
- [SECURITY](https://github.com/3dg1luk43/ha_washdata/blob/main/SECURITY.md) — Reporting security vulnerabilities
- [CODE OF CONDUCT](https://github.com/3dg1luk43/ha_washdata/blob/main/CODE_OF_CONDUCT.md)
- [LICENSE](https://github.com/3dg1luk43/ha_washdata/blob/main/LICENSE) — AGPL-3.0-or-later
- [Releases](https://github.com/3dg1luk43/ha_washdata/releases)
- [Issues](https://github.com/3dg1luk43/ha_washdata/issues)
