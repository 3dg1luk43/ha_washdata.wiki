# Community Projects

Community-built projects that **work with WashData** or offer **another way** to do something
WashData does. Each is built and supported by its own author: report bugs and ask questions in
that project's tracker, not WashData's.

| Tag | Meaning |
|-----|---------|
| **Works with WashData** | Reads WashData entities or events. |
| **Alternative** | Does a job WashData also does, differently. Pick one, or use each on a different appliance. |

---

## Maintenance and service reminders

### [Maintenance Supporter](https://github.com/iluebbe/maintenance_supporter)

**Maintainer:** [@iluebbe](https://github.com/iluebbe) · **Type:** Custom integration (HACS default) · **License:** MIT · **Relation:** Works with WashData

A household maintenance tracker. Tasks run on time (fixed intervals or patterns like "first
Saturday of the month") or on usage from any sensor: runtime hours, counters, thresholds or state
changes. It adds notifications, cost and history tracking, attachments, a spare-parts inventory,
QR-code quick actions and schedules that adapt to your real intervals.

**With WashData:** it recognises a WashData appliance and offers three tasks out of the box,
driven by WashData's cycle counter, `sensor.<name>_cycle_count`:

| Task | Every |
|------|-------|
| Descaling | 30 cycles |
| Filter Cleaning | 50 cycles |
| Clean Tub | 100 cycles |

WashData never lowers the counter: deleting a cycle record does not change it. You can correct it
by hand in **Cycles > Maintenance**.

WashData also has its own simple maintenance reminders and a "Maintenance due" binary sensor; see [[Panel-Walkthrough]].

---

## Notifications and cycle alerts

### [Appliance Notifications and Actions](https://gist.github.com/Blackshome/42586b567d243d432887cadf54e18906)

**Maintainer:** Blacky ([@Blackshome](https://github.com/Blackshome)) · **Type:** Automation blueprint · **Relation:** Alternative

A configurable Home Assistant **blueprint** (nothing to install) that watches a power sensor and
notifies you when an appliance starts, runs and finishes. Detection uses start and end power
levels with delays, a dead zone for mid-cycle lulls and a repeat check before "finished" fires.

It can also track energy, cost, runtime and cycle count in helpers, show status through a dropdown
helper, run your own actions at start, end or on a watchdog, limit alerts by time or presence,
and remind you until the laundry is emptied. Notification options cover iOS and Android in depth.

**Compared to WashData:** lighter. It tells you "started" and "finished", with no program
recognition, learning or time remaining, but needs no integration. Good enough if a start and
finish ping is all you want, and fine on a second appliance next to WashData.

**Discussion:** [Blueprints Exchange](https://community.home-assistant.io/t/appliance-notifications-actions-washing-machine-clothes-dryer-dish-washer-etc/650166)

---

## Dashboards and cards

### [WashData Card (animated drum)](https://github.com/mb26-dev/washdata-card)

**Maintainer:** [@mb26-dev](https://github.com/mb26-dev) · **Type:** Dashboard card (YAML, needs button-card) · **License:** MIT · **Relation:** Works with WashData

A dashboard card for a WashData washing machine. While a wash runs it shows an animated drum with
a progress ring, the program's expected power curve, time left and live power; when idle it shows
the last wash. It has views for heating, paused, finished and maintenance due, plus an optional
smart-plug overload chip.

**Install:** add [button-card](https://github.com/custom-cards/button-card) from HACS, then paste
`washdata-card.yaml` into a manual card on your dashboard.

### [WashData Card (compact)](https://github.com/Gessink/WashData-card)

**Maintainer:** [@Gessink](https://github.com/Gessink) · **Type:** Dashboard card (HACS custom repository) · **License:** MIT · **Relation:** Works with WashData

A compact card for any WashData appliance. It shows the running program, progress, time left, the
clock time it finishes and the last few cycles, with pause, resume and stop buttons. Colours follow
the cycle state, and a visual editor picks the device. It can also show Samsung appliances
connected through SmartThings.

**Install:** in HACS add `https://github.com/Gessink/WashData-card` as a custom repository
(category Dashboard), then add a card with `type: custom:washdata-card`. No other cards needed.

---

## Suggest a project

Open a [Discussion](https://github.com/3dg1luk43/ha_washdata/discussions) or an
[issue](https://github.com/3dg1luk43/ha_washdata/issues) with the link, the maintainer, one or two
sentences on what it does, and its category. Self-nominations are welcome. It must be public, free,
related to Home Assistant appliance monitoring, and maintained.

Categories we collect: maintenance reminders, notifications and alerts, dashboards and cards,
appliance-native integrations (manufacturer cloud or local APIs, no plug needed), energy and cost
tracking, cycle detection alternatives, tools and scripts.

---

## See also

- [[Notifications-and-Events]]: WashData's own notifications, events and automation templates.
- [[Community-Store]]: share and adopt appliance setups with other WashData users.
- [Matrix / Element chat](https://matrix.to/#/#washdata:matrix.org): questions, tips and discussion.
