# Notifications and Events

WashData can push to your phone itself, and it fires events and exposes entities for your own
automations. Settings are in the panel under **Settings > Notifications**, the unload reminder's
too; how the unload is confirmed is under **Settings > Triggers & Doors**.

![Notification settings](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/panel/settings_notifications.png)

---

## Two ways to get notified

### 1. Notification targets (quick)

Add notify targets to three lists:

| List | Receives |
| --- | --- |
| **Start Services** | the start notification |
| **Finish Services** | finished, the Pre-End Alert, the unload reminder, milestones |
| **Live Progress Services** | live progress updates (mobile app targets only) |

- An empty list means that notification is not sent (no sidebar fallback). For "only when
  finished", fill in Finish Services only.
- Notify services (`notify.mobile_app_pixel`) and notify entities (for example from `telegram_bot`) both
  work. Notify entities get title and message only.

### 2. Automations (full control)

For custom sounds, TTS, lights or conditions, build a Home Assistant automation. The panel's
**Automations** tab lists this device's automations, creates a new one with a WashData trigger
already filled in, and installs ready-made [[Automation-Templates]].

**WashData triggers:** 19 of them: cycle started, program recognised, running program differs from the selected one, phase started, finishing soon,
cycle running long, cycle paused, cycle resumed, cycle stalled, cycle finished, cycle ended (any
reason, false starts included), anti-wrinkle started, still tumbling, unload pending, unloaded, state
changed, maintenance due, cycle milestone reached, pump stuck. Cycle stalled fires only on washers,
washer-dryers and dryers. Running program differs from the selected one fires once per picked program (picking again starts a new check) when you picked the program by hand and another program clearly fits the cycle better (`trigger.looks_like`, `trigger.margin`; 0.6.1). Pick them under **Device** in Home Assistant's automation editor, or as `trigger: ha_washdata.<type>` with a device target. Every
trigger carries `trigger.program` (empty until a program is recognised), `trigger.device_name`,
`trigger.power_entity` and `trigger.switch_entity` (the plug's switch); cycle finished and cycle
ended add `trigger.status`, `trigger.duration` (seconds), `trigger.energy_kwh` and
`trigger.cycle_id` (the stored cycle; empty when nothing was stored). `ha_washdata.delete_cycle`
(`device_id`, `cycle_id`) deletes one stored cycle, e.g. a short interrupted run (0.6.0).

```yaml
alias: Washer done (device trigger)
triggers:
  - trigger: device
    domain: ha_washdata
    device_id: 0123456789abcdef0123456789abcdef   # picked in the editor
    type: cycle_finished
actions:
  - action: notify.mobile_app_pixel
    data:
      message: "{{ trigger.program or 'Cycle' }} done after {{ (trigger.duration / 60) | round(0) }} min."
```

**Simple "is it done":** use `binary_sensor.<device>_running`. It stays on through soaks, pauses
and the end wait, and turns off once at the end (a short false start can flip it too; the next
example skips those).

```yaml
alias: Washer done
triggers:
  - trigger: state
    entity_id: binary_sensor.washing_machine_running
    from: "on"
    to: "off"
actions:
  - action: notify.mobile_app_pixel
    data:
      message: "The washing machine is done."
```

**With cycle details:** trigger on `ha_washdata_cycle_ended` and read `trigger.event.data`
([fields](#events-reference)). The condition skips false starts.

```yaml
alias: Washer done (details)
triggers:
  - trigger: event
    event_type: ha_washdata_cycle_ended
    event_data:
      entry_id: 01KR1WGJYHJBTT5MEGS0VRXC4D   # optional: only this device
conditions:
  - "{{ trigger.event.data.cycle_data.status != 'interrupted' }}"
actions:
  - action: notify.mobile_app_pixel
    data:
      title: "{{ trigger.event.data.device_name }} finished"
      message: >-
        {{ trigger.event.data.program }}:
        {{ (trigger.event.data.duration / 60) | round(0) }} min,
        {{ (trigger.event.data.cycle_data.energy_wh / 1000) | round(2) }} kWh
```

> **Old custom actions** from the removed actions editor still fire. The Automations tab offers
> **Convert to automation** or **Remove**; after converting, replace `{device}`-style placeholders
> with templates such as `{{ trigger.device_name }}`.

---

## What WashData sends, and when

| Notification | When | Sent to | Held in quiet hours |
| --- | --- | --- | --- |
| Start | A cycle is confirmed running (plus the peak-rate tip). | Start | no |
| Live progress | Every Live Update Interval during the cycle. Until a program is recognised: one "No profile matched yet" (only once the device has a program). | Live | no |
| Pre-End Alert | Once, when time remaining drops below the set minutes and the match is clear. | Finish | yes |
| Finished | The cycle ends completed or force-stopped. | Finish | yes |
| Unload reminder | Reminder Delay after the end, while the load is still inside (`clean`), with an Unloaded button. | Finish | yes |
| Milestone | The lifetime cycle count reaches a milestone. | Finish | yes |
| Cycle timer | Set minutes into the cycle. | Start + Finish (HA sidebar if both empty) | no |
| Recording | While a manual recording runs, with a Stop recording button (Recording Notification on). | Live | no |
| Recording warning | A manual recording has run Warn After hours (8), and again after each further period; also in the HA sidebar. | Live with the recording notification, else Finish | no (silent) |

**No finish notification for a false start.** An interrupted cycle (too short, cancelled, or a
dishwasher unplugged mid-cycle) gets no finished notification and no unload reminder, and its start
card is cleared. `ha_washdata_cycle_ended` still fires with `status: interrupted`. A force-stopped
cycle does notify; `{status}` tells them apart.

**One card per appliance.** Start, Pre-End Alert and finished replace each other. Live progress
(the iOS Live Activity) replaces the start card and ends just after the finished notification
arrives. With **Live Progress Replaces Start/Finish Cards** on, phones in Live Progress Services
get no separate start or finished notification: the first live update alerts, and at the end it
alerts again with the finished message and stays. Until the appliance has a program, the start
notification still goes out.

### Phone details

- **Silent Live Updates** (iOS, on by default): refreshes update the Lock Screen without a sound.
  The first update, start and finish still alert.
- **Tap:** opens the WashData panel on that appliance. **Notification Tap Target** takes a dashboard
  path or URL instead, or `none`.
- **Deep link:** `/ha-washdata?device=Dryer` opens the panel on one appliance, also from a
  dashboard button or bookmark. Case, spaces and accents are ignored (`trockner-kuche` finds
  "Trockner Küche"); the config entry id also works and survives a rename.
- **Notification Icon:** for example `mdi:washing-machine`. Android shows it in the status bar, iOS
  in place of the app icon (companion app 2026.8 or newer). Sent only to `mobile_app` targets, not
  to notify groups.
- **Notification Colour:** a hex colour per appliance, for example `#03A9F4`. iOS fills the circle
  behind the icon and colours the Live Activity bar; many Android phones (Samsung especially)
  ignore it.
- **Android channels:** the app fixes a channel's sound when it is first used; send one
  notification, then adjust the channel in the app. The finish channel also carries the Pre-End
  Alert, unload reminder and milestones.

---

## Settings

Messages: see [placeholders](#message-placeholders). Icon, colour, tap target and channels: see
[Phone details](#phone-details).

| Setting | Default | What it does |
| --- | --- | --- |
| Notify Only When One of These People Is Home | empty | Hold notifications until one of these people is home; only the newest live update is kept. Empty: always notify. (Until 0.6.3 a separate Notify Only When Home switch.) |
| Pre-End Alert | 0 (off) | Minutes before the estimated end for the one-time alert. |
| Live Update Interval | 300 s | How often live progress refreshes (minimum 30 s). |
| Live Overrun % Before Alert | 20 % | Extra live updates allowed when a cycle runs long; then they stop until the finish. |
| Live Progress Replaces Start/Finish Cards | off | Phones in Live Progress Services get the live notification instead of separate start and finished ones (see [One card per appliance](#what-washdata-sends-and-when)). |
| Use Live Chronometer | off | Android: ticking countdown to the estimated finish, shown next to the text. Use `{finish_time}` in the Live Update Message so the text names the finish time instead of a second countdown. |
| Keep Live Notification On Tap | off | Android: a tap does not dismiss it. |
| Auto-Dismiss After | 0 | Seconds until a notification disappears; 0 keeps it. |
| Cycle Timers | none | Notifications at set minutes into a cycle ("add softener"). With Auto-pause the cycle pauses and the notification gets a Resume button. |
| Quiet Hours, Milestones, Peak-Rate | off / 50, 100, 500, 1000 / off | See [below](#quiet-hours-presence-milestones-peak-rate-tip). |
| Unload Reminder | off | Remind you to take the load out after a finished cycle (group Unload Reminder). |
| Reminder Delay | 60 min | Minutes after the end before the reminder (minimum 1). |
| Repeat Until Unloaded | off | Resend it every Reminder Delay until unloaded, with a "Stop reminding" button on phones ("Remind me at home" when the phone's owner is away). |
| Maximum Reminders | 48 | The most reminders for one load. 0: no limit, it waits until the unload is confirmed. |
| Reminder Message | see [below](#message-placeholders) | Text of the reminder. |
| Warn After | 8 h | Manual Recording group: when a recording runs this long, and again after each further period, a reminder in the HA sidebar and on the phones. 0: off. |
| Recording Notification | off | While a manual recording runs, the Live Progress phones keep one notification with the time recorded, running or idle with its power, and a Stop recording button. |
| Recording Message | see [below](#message-placeholders) | Text of the recording notification. |

### Confirming the unload

The unload reminder and the `clean` state end when the load is out. Any of these confirms it:

- **Unloaded** on the reminder (mobile app): needs nothing else. A tap on an older reminder does not
  clear a newer load.
- **Door Sensor Entity** (Triggers & Doors > Door & Pause): opening the door.
- **Unload Confirmation Entity** (Triggers & Doors > Unload Confirmation): any state change counts
  (a Zigbee or NFC button, `input_button`, motion sensor, scene), except to off or unavailable. A
  value re-sent on reconnect is ignored.
- **Mark unloaded** on the panel's status card, or the optional button on the WashData card.
- **`button.<device>_mark_unloaded`** or the service below. The button is available only in
  `clean`, so pressing it at other times does nothing.

Once a reminder went out, the load counts as inside (`clean`) until you confirm it, for at most one
Reminder Delay more than Maximum Reminders (49 by default; no limit when it is 0); the next cycle
removes a reminder still on the phone. "Stop reminding" ends the repeats, not the `clean` state.
**Remind me at home** (Repeat Until Unloaded, phone owner away): that person's phones go quiet and
get one reminder when they arrive; the others keep theirs. It lasts at most a day and survives a
restart. The `unloaded` trigger says how it was confirmed (`how: notification` for the
button). Until 0.6.3 this needed a door sensor, an entity or Confirm Unload Manually, which the
switch replaces.

```yaml
actions:
  - action: ha_washdata.mark_unloaded
    data:
      device_id: <your WashData device id>
```

---

## Message placeholders

For the message fields only; automations use `{{ trigger.* }}` (WashData triggers) or
`{{ trigger.event.data.* }}` (events). A placeholder the message does not support makes WashData
send its default text instead (a cycle timer sends `device: program`).

| Message | Default | Placeholders |
| --- | --- | --- |
| Notification Title | `WashData: {device}` | `{device}` |
| Start Message | `{device} started.` | `{device}`, `{program}` (usually `detecting...` this early), `{finish_time}` (estimated finish, e.g. 14:30: the picked program's length, or `~14:30`, the device's typical run, while no program is known) |
| Live Update Message (each live update) | `{device}: Less than {minutes} minutes remaining.` | `{device}`, `{program}`, `{minutes}` (minutes left), `{finish_time}` (estimated finish, e.g. 14:30) |
| Pre-End Alert Message (the one-time alert) | `{device}: about {minutes} minutes left.` | `{device}`, `{program}`, `{minutes}` (the Pre-End Alert setting) |
| Finish Message | `{device} finished. Duration: {duration} min.` | `{device}`, `{program}` (or `unknown`), `{duration}` (minutes), `{duration_hm}` (1 h 05 min), `{energy_kwh}`, `{cost}`, `{time_finished}` (HH:MM), `{vs_typical}`, `{cycle_count}` (lifetime), `{status}` |
| Reminder Message (the unload reminder) | `{device} finished {duration} min ago - laundry is still inside.` | `{device}`, `{duration}` (minutes since the end), `{duration_hm}`, `{delay}` |
| Milestone Message | `{device} has completed {cycle_count} cycles!` | `{device}`, `{cycle_count}` |
| Recording Message | `{device} is recording: {activity}, {power} W.` | `{device}`, `{activity}` (running or idle), `{power}` (watts), `{elapsed}` (1 h 05 min) |
| Peak-Rate Message | `Running at peak rate ({price}/kWh).` | `{device}`, `{price}` |
| Cycle timer message | `{device}: {minutes} min timer` | `{device}`, `{program}`, `{minutes}` |

In the finish message, `{cost}` has two decimals and no currency sign (empty without an energy
price; time-weighted with a price entity, see [[Settings-Visual-Guide]]). `{vs_typical}` reads like
`12% longer than usual`. `{status}` is `completed` or `force_stopped`.

**Language:** default texts are English (fixed phrases follow the server language). Write the
messages in your language, or build per-person text in an automation.

---

## Quiet hours, presence, milestones, peak-rate tip

- **Quiet hours** (hours 0-23, may cross midnight, for example 22 to 7): the finished notification,
  Pre-End Alert, unload reminder and milestones wait until the window ends. Start, live updates and
  cycle timers are never held. Blank or equal hours turn it off.
- **Held notifications survive a restart** for up to 24 hours (not live updates, timers or the
  unload reminder).
- **Milestones:** one notification when the lifetime cycle count reaches each listed number.
- **Peak-rate tip:** if the energy price is at or above **Peak-Rate Threshold** when a cycle starts,
  the start notification gets the tip. Information only; WashData never delays the appliance.

---

## Events reference

All events always fire (the Fire HA Events setting was removed in 0.5.9). Training fires `ha_washdata_ml_training_complete` (see [[ML-Subsystem]]). Times are ISO
strings in UTC.

### `ha_washdata_cycle_started`

Fired when a cycle is confirmed running.

| Field | Value |
| --- | --- |
| `entry_id` | Config entry id, stable across restarts and renames |
| `device_name` | Device name |
| `device_type` | For example `washing_machine`, `dishwasher`, `generic`, `other` |
| `program` | Usually `detecting...`; the program if you picked one in advance |
| `start_time` | Cycle start |

### `ha_washdata_cycle_ended`

Fired once for every cycle whose start was announced: interrupted and force-stopped ones included,
and short blips that are not saved (status `interrupted`, no `id`).

| Field | Value |
| --- | --- |
| `entry_id`, `device_name` | As above |
| `program` | The stored program, else the best guess, else `unknown` |
| `label_applied` | `true`: stored under `program` (clear match, or your pick). `false`: `program` is only a guess |
| `match_margin` | Winner's lead over the runner-up, 0-1 (`1.0` with one candidate, `null` with none). Below about 0.08 the cycle is not labelled. |
| `duration` | Seconds (float) |
| `start_time`, `end_time` | Cycle start and end |
| `cycle_data` | The stored cycle without its power trace (see below) |

Useful `cycle_data` fields:

| Field | Value |
| --- | --- |
| `id`, `max_power` | 12-character cycle id, peak watts |
| `status` | `completed`, `interrupted` or `force_stopped` |
| `termination_reason` | `timeout`, `smart`, `user`, `force_stopped` or `terminal_drop`. `user` covers the Finish and Cancel buttons (`status` tells them apart: `completed` or `interrupted`) and also a cycle ended by the door ("Opening the Door Ends the Cycle") or the External End Trigger, which WashData itself counts as normal ends |
| `end_gate` | Which rule ended the cycle, for diagnosis: `quiet_wait`, `smart`, `anticrease_finalise`, `standby_band`, `terminal_drop`, `door`, `external`, `user_finish`, `user_cancel`, a `watchdog_...` value and others (0.6.3 and later) |
| `profile_name` | Stored program, `null` when unlabelled |
| `match_confidence` | Match score, 0-1 (not a probability) |
| `energy_wh` | Energy from the power readings (`energy_meter_wh` too with an external meter) |
| `cost`, `energy_price`, `energy_price_mode` | Cost, price per kWh, `dynamic` (time-weighted) or `fixed`; absent without a price |

### `ha_washdata_cycle_stalled`

Washers, washer-dryers and dryers only. Fired once per stall: a flat standby-level draw longer than the program normally has (30 minutes
with no program), for example a washer halted by an unbalanced load. The cycle stays open and
continues when the machine resumes.

| Field | Value |
| --- | --- |
| `entry_id`, `device_name`, `device_type`, `program` | As above |
| `stalled_since` | When the flat stretch began |
| `stalled_for_s` | Seconds stalled so far |
| `elapsed_at_stall_s` | Seconds into the cycle when it began |
| `plateau_w` | The standby draw, watts |
| `matched_profile` | The program it was matched to, or `null` |

### `ha_washdata_pump_stuck`

Pump devices only. Fired once when a pump runs longer than **Pump Stuck Duration** (default 1800 s).

| Field | Value |
| --- | --- |
| `entry_id` | Config entry id |
| `device` | Device name (note: not `device_name`) |
| `elapsed_seconds` | How long it has run |
| `threshold_seconds` | The configured limit |

---

## Entity attributes for automations

Entity states are listed in the [README](https://github.com/3dg1luk43/ha_washdata#entities).
Useful attributes:

| Entity | Attributes |
| --- | --- |
| `sensor.<device>_state` | `sub_state` (for example `Stalled`), `current_program_guess`, `cycle_anomaly` (`overrun` past 1.5x the usual length, or `stalled`) with `overrun_ratio`, `envelope_position` (0-1 along the program's curve), `program_mismatch` and `program_mismatch_looks_like` (a hand-picked program the cycle does not look like, 0.6.1), `maintenance_due`, `pump_stuck` (pumps) |
| `sensor.<device>_program` | Once a program is recognised: `active_phase`, `phase_ranges`, `phase_catalog`, `reference_profile` |
| `sensor.<device>_progress` | `projected_energy_kwh`, `projected_cost` once a projection exists |
| `sensor.<device>_cycle_count` | `stored_cycles` (the state is the lifetime count) |
| `sensor.<device>_last_cycle_duration`, `_last_cycle_energy`, `_last_cycle_cost` (diagnostic) | The last finished cycle in min, kWh and your currency (cost unknown without a price): `cycle_id`, `program`, `status`, `started_at`, `ended_at`. An interrupted false start does not replace it; they follow a delete, trim or relabel |
| `binary_sensor.<device>_maintenance_due` | `due_task_ids`, `due_tasks` |
| Per-program count sensors (diagnostic) | `average_consumption_kwh`, `average_length_min`, `last_run`, `power_profile` (watts per 15 min, for price planners) |

`reference_profile` is the program's expected power curve, for energy managers that want to see a
heating spike still to come: `points` (up to about 50 `[seconds from start, watts]`), `duration_s`
and `cycle_count`. It is not in the recorder; read it from the current state.

---

## Ask Assist

Assist can answer "Is my washer done?" or "How long until the dryer finishes?" (intent
`HaWashdataStatus`). Integrations cannot add sentences, so copy
[`docs/custom_sentences/en/ha_washdata.yaml`](https://github.com/3dg1luk43/ha_washdata/blob/main/docs/custom_sentences/en/ha_washdata.yaml)
to `<config>/custom_sentences/en/ha_washdata.yaml` and restart. Other languages: same file under
your language code, with translated sentences.

`{name}` picks an appliance; without it, WashData describes the running ones. `intent_script` can
handle the intent too.
