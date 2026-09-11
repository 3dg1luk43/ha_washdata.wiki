# Export and Import

WashData can back up a device, move one to another Home Assistant install, or transfer a single
program between installs. Everything lives under **Advanced -> Diagnostics -> Export / Import**
(admin only). Exports are always **per device** - one appliance per file.

---

Everything lives under **Advanced → Diagnostics → Export / Import** (admin only). Exports are always **per device** - one appliance per file - and come at two levels of control.

**Quick export everything** writes that device's complete store to JSON: every program, all three cycle lists, phase maps, groups, matcher tuning, ML models, lifetime totals and the raw settings. This is the backup to take before an experiment. **Advanced: replace all from JSON** is its mirror, and is destructive by design: it discards the target device's data and swaps in the file's. It is also the only path that carries lifetime totals and cycles recovered from imported power history.

**Export (choose data)** and **Import from JSON** are the granular pair. Both open a tri-state tree of 13 categories:

| Category | How finely you can pick |
| :--- | :--- |
| **Profiles (programs)** | per program |
| **Cycles (run history)** | per cycle, grouped by program |
| **Reference cycles (imported)** | per cycle |
| **Custom phases**, **Profile groups** | on / off |
| **Detection & matching settings**, **Matcher tuning**, **ML models** | on / off, appliance-type-specific |
| **Feedback & review labels**, **Suggestions** | on / off |
| **Maintenance log**, **History & change logs**, **Lifetime totals** | on / off |

So moving one program and two of its cycles to another install, touching nothing else, is a supported operation. Importing adds three more choices:

- **How to combine** - **Merge (keep mine)** adds imported items without losing anything local, or **Replace selected** wipes and refills only the ticked categories.
- **Where imported cycles go** - **Reference (shape only)** (the default) improves program matching but never affects your energy and usage statistics, or **Real history (counts in stats)** for genuinely moving an appliance to a new install.
- **Name clashes**, decided per program - **Import as copy** (the default, so "Cotton 40" arrives as "Cotton 40 (imported)"), **Keep mine**, or **Overwrite**.

Importing an export taken from a *different appliance type* is allowed, but the appliance-specific categories and the real-history option are disabled: programs and cycles come in as reference data only.

> 💡 **Tip:** Import also accepts an **HA diagnostics download** (Settings → Devices & Services → WashData → your device → **Download diagnostics**), so the file you would attach to a bug report doubles as a transfer file. Diagnostics redact entity ids and notification targets, so the power sensor, door/switch entities and notify settings are **not** restored from one - re-point those by hand afterwards.

Two limits worth knowing: **phase maps travel inside their program** rather than as a category of their own, and a *selective* export omits cycles recovered by **Import power history** (a full export keeps them).

---

## See also

- [[Community-Store]] - sharing programs with other users instead of moving files by hand
- [[Panel-Walkthrough]] - where the Export / Import card sits in the Diagnostics tab
