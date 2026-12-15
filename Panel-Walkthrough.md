# Panel Walkthrough

A quick tour of the WashData panel (sidebar > **WashData**; hidden from the sidebar, it opens from a
WashData device page or at `/ha-washdata`, see [[FAQ]]). The device bar at the top switches
appliances; **+ Add device** adds one. Settings are explained on [[Settings-Visual-Guide]].

Tabs: **Overview**, **Cycles**, **Profiles**, **Settings**, **Automations**, **Playground**, **Store**,
**Advanced**. Read-only users see Overview, Cycles, Profiles and Automations. The gear icon opens **Preferences**; admins also get **Logs**
(the last 500 WashData log lines).

---

## Overview

- **Status card**: state, power, progress, time remaining and the program's phases. "Paused
  (Stalled)" means the machine halted on its standby draw, for example on an unbalanced load.
- **Program**: Auto-detect, or pick the right one (picked while off, it applies to the next cycle).
  While unsure, WashData shows e.g. "Uncertain: Cotton 40 or Synthetics 30 · ~45% sure".
- **Pause / Resume** for the running cycle, **Finish** (the appliance is done but WashData missed
  it: saved as finished) and **Cancel** (you stopped it early: saved as interrupted, no finish
  notification), and a **Live Power** chart with the
  program's expected curve in orange.
- **Attention cards** lead to cycles to review, suggestions, setting conflicts, or a standby draw
  above the Stop Threshold.
- **Device Setup** card: the next step for a new device. **Manual Recording**: press Start just
  before a program starts and Stop when it ends, to save a clean reference cycle.

## Cycles

### Cycle list

Every cycle with program, status, date, duration, energy, cost and similarity (how closely it resembles its program, 0-1). Sort by column,
filter by program or status (Completed, Interrupted, Force stopped, Unlabelled, Needs review,
Imported). Hover the **Flags** icons for detail; a cost with a dotted underline is time-weighted.

**Auto-label cycles** names unlabelled cycles that clearly match. **Select** enables **Compare**,
**Merge**, **Relabel** and **Delete**.

![Cycles list - multi-select actions](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/cycles_multiselect.png)

### Cycle dialog

- **Inspect**: the trace over the program's expected curve, with anomalies (door opened, spikes,
  dips) and restart gaps shaded and listed. For a cycle waiting for your confirmation it also draws
  the "(suspected)" program and the "(runner-up)".
- **Recorder history around the cycle** (Off / 5 / 10 / 30 / 60 min, default 10, per device): the
  power sensor's own history before and after the cycle, in grey, so you see the idle draw before
  the start. Display only (duration, energy and matching do not change); it needs the recorder to
  still hold the data (10 days by default). **Curve Pre-roll** (Settings > Detection) instead stores
  pre-start readings in the cycle and changes its duration.

![Cycle dialog - Inspect with anomaly shading](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/cycle_inspect.png)

- **Trim**: drag the red handles or type offsets to cut a late start or a long tail.

![Cycle dialog - Trim](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/cycle_trim.png)

- **Split**: click to place split points or **Auto-detect** idle gaps; each part gets its own
  program.

![Cycle dialog - Split](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/cycle_split.png)

- **Review**: correct the program, rate quality (Good / Bad / Unusable), add tags and notes, mark it
  as a reference cycle, overlay other programs. A correct label is what teaches matching. A cycle
  waiting for feedback offers **Confirm**, **Correct…** or **Ignore**.

![Cycle dialog - Review](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/cycle_review.png)

### Maintenance

Log servicing and get reminded every N cycles; add your own tasks (every N cycles and/or N days) and
log them done in one click, or let a program do it: under **Done automatically** tick the programs
that do a task (the drum clean by Cotton 90), and a finished cycle of one logs it when its label is confident or you picked
the program (0.5.9). The
**Maintenance due** binary sensor is on while a task is due (`due_task_ids` lists them). To tick a
task off from a dashboard button, an NFC tag or an automation, call `ha_washdata.mark_maintenance_done`
with `device_id` and `task_id` (0.6.0); its `tasks` attribute lists every reminder with its progress
(0.6.3). The cycle total only goes up; correct it here if needed. Under it, how often the appliance runs
(per week, per month, every N days) for the period you pick (0.6.3); the Cycle Count sensor has the same
as attributes (`cycles_last_30_days`, `cycles_last_365_days`, `cycles_per_week_90d`,
`median_days_between_cycles_90d`).

On a dashboard, the WashData card's **Detail** layout can add a maintenance section at the top or the
bottom: the due reminders, or every reminder with its progress, each with **Mark done** (tap twice); it
can also show the elapsed time, when the cycle should be done, the last cycle while idle and the cycle
count with its pace (0.6.3).

## Profiles

- **Cards** show cycles, average duration and energy, and badges (poor fit, trending longer or
  using more energy, still learning, and for store programs how many of your cycles they matched).
- **Programs you have not created yet**: when recent unlabelled cycles look like one program, a
  banner offers **Create profile** with one of them preselected.
- **+ New Profile**, **+ New Group** (near-identical programs, e.g. same wash at another
  temperature, so matching can tell them apart), **Rebuild Envelopes**. A new device with no programs
  and no cycles gets **Browse community setups** while online features are on.
- **Phase Catalog** subtab: the named phases; add your own or reset an edited built-in.

Open a profile:

- **Overview**: stats, fit, trend, **Share to store**.
- **Phases**: map phases to minute ranges. The live phase uses them; outside them it is unknown.

![Profile dialog - Phases](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/profile_phases.png)

- **Cleanup**: all labelled cycles overlaid; tick outliers, then **Unlabel** (kept in history) or
  **Delete**.

![Profile dialog - Cleanup](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/profile_cleanup.png)

- **Manage**: rename, expected duration, rebuild envelope, delete.

![Profile dialog - Manage](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/profile_manage.png)

## Settings

- **Basic / Advanced**: Basic shows the essentials (name, type, power sensor, Minimum Power, Off
  Delay, energy price, notifications, quiet hours); Advanced shows everything.
- **Show internal settings** (Advanced) reveals low-level tuning such as start debounce, watchdog
  and match cadence. One with its own value, a conflict or a suggestion shows anyway; search always
  finds it.
- **Suggestions**: a pill on the field shows the value and what it changes. **Use** stages it, or
  stop suggesting it. The banner has **Show only**, **Apply all** (previews every change, old to new,
  before saving) and **Dismiss**. A **Required fix** (a Stop or Start Threshold that keeps cycles from
  ending or starting) has **Apply fix** instead of Use, which writes Stop and Start together; it
  cannot be muted and Dismiss keeps it.
- Energy price and Time-Weighted Cost are under **Basic**. Notifications: see
  [[Notifications-and-Events]].
- **Save Settings** reloads the integration. **Revert changes** restores the previous save;
  **Settings history** lists every change. Leaving with unsaved changes asks first.

![Settings - Notifications section](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/settings_notifications.png)

## Automations

Lists the automations that use this device, each with a link into Home Assistant's editor, and
starts a new one from a WashData trigger. The template library installs ready-made
[[Automation-Templates]] (needs online features). Everyone can browse; creating and installing is
for admins. Old custom actions from the removed actions editor can be converted or removed here.

## Playground

Try settings on your own cycles; nothing changes on the device until you publish.

- **Simulate**: pick a cycle and press **Run**. The integration's own detector and matcher replay it
  and show where it ends, the program, whether it would be auto-labelled, and notification markers.
  Change a setting (or drag its line), then **Update simulation**; **Publish** saves a value.
- **Test on history**: replay your newest cycles (up to 50); see how many were detected and matched
  correctly. Click a row to load it.
- **Optimize**: pick a setting and a goal (match accuracy, end delay, early ends, splits, ...). It
  never recommends a value that ends more cycles early, splits more or misses cycles, and says
  "keep the current value" when nothing is better. **Apply best** stages the winner.

Results are a little optimistic: these cycles also built the programs.

## Store

Shown when online features are on (Preferences > Online & Community). Search appliances, import
shared reference cycles, or **Download this setup** for your model. See [[Community-Store]].

## Advanced

- **Diagnostics**: storage stats, **Process History** (re-run matching, refresh suggestions, recost
  cycles), **Clear Debug Traces**, **Wipe All Data**.
- **Export / Import**: export everything or chosen data; import picks what to take. **Undo last
  import** (admins) restores what the last import replaced. See [[Export-and-Import]].
- **Import power history**: recover cycles from before WashData, from a file or the recorder.
- **ML Training**: status, the two switches, **Train now**, **Reset to built-in models**.
  It trains only the projected-energy model. See [[ML-Subsystem]].

## Preferences (gear icon)

- **My Preferences** (your account): default tab, date format, language, font size, chart overlays,
  Live Match Debug card.
- **Panel Settings** (admins): default tab and tabs hidden from non-admins.
- **Access Control** (admins): None / Read / Edit / Full per user and device. Off by default.
- **Online & Community** (admins): online features, GitHub connection, store preferences.

---

## See also

- [[Settings-Visual-Guide]]: what each setting does
- [[Notifications-and-Events]]: notifications, events, automations
- [[Export-and-Import]]: backing up and moving a device
- [[Community-Store]]: adopting and sharing setups
