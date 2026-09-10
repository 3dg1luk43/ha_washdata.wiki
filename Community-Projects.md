# Community Projects

Home Assistant has a large ecosystem around appliance monitoring, and WashData is only one
way to solve the problem. This page collects community-built projects that either **work
alongside WashData** or offer a **different take on something WashData also does**, so you can
pick whatever fits your setup.

Everything listed here is built and maintained by its own author. WashData is not affiliated
with these projects and does not review their code. Support questions, bug reports, and
feature requests belong in each project's own tracker, not in the WashData issue tracker.

**Relation tags used below:**

| Tag | Meaning |
|-----|---------|
| **Works with WashData** | Reads WashData entities or events. Designed to run together. |
| **Alternative** | Covers a job WashData also does, in a different way. Pick one, or run them on different appliances. |

---

## Maintenance and service reminders

### [Maintenance Supporter](https://github.com/iluebbe/maintenance_supporter)

**Maintainer:** [@iluebbe](https://github.com/iluebbe) · **Type:** Custom integration (HACS default) · **License:** MIT · **Relation:** Works with WashData

A general household maintenance tracker. Tasks can be **time-based** (fixed intervals, or
calendar patterns like "first Saturday of the month") or **usage-based**, driven by any sensor
that accumulates: runtime hours, counters, thresholds, or state changes. It adds notifications,
cost and history tracking, document attachments, a spare-parts inventory, QR-code quick actions,
and adaptive scheduling that learns your real maintenance intervals.

**With WashData:** it ships a pre-wired `ha_washdata` signature, so a WashData appliance is
recognised automatically and three tasks are offered out of the box, mirroring WashData's own
reminder cadence:

| Task | Every |
|------|-------|
| Descaling | 30 cycles |
| Filter Cleaning | 50 cycles |
| Clean Tub | 100 cycles |

They are driven by WashData's `cycle_count` sensor. WashData counts those cycles and shows the
state of each task in its panel (Advanced → Maintenance → Service Status), but it deliberately exposes no due
entity and sends no maintenance notifications. Maintenance Supporter is what turns that count
into a real, notifying reminder, and its tasks are appliance-agnostic on purpose because
WashData offers the same maintenance types for dryers, dishwashers, air fryers, and the rest.

> **Upgrading to WashData 0.5.6:** the `cycle_count` sensor used to report the number of stored
> cycle records, which stopped rising at 200 and fell when a record was deleted. From 0.5.6 the
> same entity reports a monotonic lifetime odometer (the old value moved to the `stored_cycles`
> attribute), so its value jumps once on that upgrade. If you set up usage tasks on 0.5.5 or
> earlier, hit **Reset** on them once afterwards to re-anchor the interval.

---

## Notifications and cycle alerts

### [Appliance Notifications and Actions](https://gist.github.com/Blackshome/42586b567d243d432887cadf54e18906)

**Maintainer:** Blacky ([@Blackshome](https://github.com/Blackshome)) · **Type:** Automation blueprint · **Relation:** Alternative

A single, heavily configurable Home Assistant **blueprint** (no custom component to install)
that watches a power sensor and notifies you when an appliance starts, is running, and finishes.
Detection is threshold-based: configurable start and end power levels with time delays, a dead
zone to stop a mid-cycle lull from being read as the end, and a repeat-count check before the
finish fires.

Beyond notifications it can track energy, cost, runtime, and cycle count into helper entities,
show status on a dashboard through a dropdown helper, run custom actions at start/end/watchdog,
restrict alerts by time of day or by whether you are home, and nag you until the laundry is
actually dealt with. Notification options go deep on both platforms: iOS interruption levels,
Android channels, priority, sticky notifications, icons, tags, and click-through URLs.

**Compared to WashData:** the blueprint is the lighter-weight option. It answers "did it start
and has it finished", with no profile learning, no program identification, and no time-remaining
estimate, but it also needs no custom integration and lives entirely in your automations. If all
you want is a start and finish ping on a plug, it may be all you need. It works fine on a second
appliance alongside WashData too.

**Discussion thread:** [Blueprints Exchange](https://community.home-assistant.io/t/appliance-notifications-actions-washing-machine-clothes-dryer-dish-washer-etc/650166)

---

## Suggest a project

Know something that belongs here? Open a
[Discussion](https://github.com/3dg1luk43/ha_washdata/discussions) or an
[issue](https://github.com/3dg1luk43/ha_washdata/issues) with:

- a link to the project,
- its maintainer,
- one or two sentences on what it does,
- which category it fits.

Self-nominations are welcome. Listing criteria are simple: it must be publicly available, free
to use, related to Home Assistant appliance monitoring, and currently maintained.

Categories are added as entries arrive. Ones we are actively collecting:

- **Maintenance and service reminders**
- **Notifications and cycle alerts**
- **Dashboards and Lovelace cards**
- **Appliance-native integrations** (manufacturer cloud or local APIs, where a plug is not needed)
- **Energy and cost tracking**
- **Cycle detection alternatives**
- **Tools and scripts**

---

## Related WashData documentation

- [[Notifications-and-Events]] - WashData's own notification options, cycle events, and automation templates
- [[Community-Store]] - Share and adopt appliance profiles with other WashData users
- [Matrix / Element chat](https://matrix.to/#/#washdata:matrix.org) - Questions, tips, and discussion
