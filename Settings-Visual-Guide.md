# Settings Visual Guide

What the settings do and which way to turn them. Names are as shown in **Settings**, with the option
key in `code`. Defaults depend on the Device Type; the panel shows your device's own. *Internal*
settings appear in Advanced after ticking **Show internal settings**. Every field also has an (i)
with a short explanation.

Plug choice and reporting intervals: [[Smart-Plugs]]. Notification settings:
[[Notifications-and-Events]].

## Suggested settings workflow

WashData compares your recorded cycles with your settings and suggests changes to the timing and
matching settings. It never applies them on its own. It does not suggest the settings that decide
when a cycle ends (Off Delay, Min Off Gap, End Energy, Minimum Power, Stop and Start Threshold):
on the recordings such suggestions never prevented a false "done". Two exceptions repair a device
that is stuck: a **Required fix** raises a Stop Threshold that sits below the standby draw (no cycle
can end) or lowers a Start Threshold that sits on a steady load's running level (no cycle starts).
Pumps and Threshold Devices still get an Off Delay suggestion.

1. Run a few cycles. The Overview then shows "N tuning suggestions" (the **Suggested Settings
   Available** sensor counts them too). **Run suggestion analysis** in Settings checks right away.
2. In **Settings**, a suggested field has a pill with the new value and what it changes. **Show
   only** lists just those fields.
3. Press **Use** on the ones you want, then **Save Settings**. Or **Apply all**, which previews every
   change, old to new, before saving. A Required fix has **Apply fix** instead of Use.
4. Unsure? Try the value in the **Playground** first (**Test on history**).
5. **Revert changes** undoes the last save. You can stop suggesting a setting from its pill;
   **Reset muted** brings it back. A Required fix cannot be muted.

---

## Basic

### Minimum Power (`min_power`)

The idle floor. Unless you set them, the Start Threshold defaults just above it and the Stop
Threshold to 60% of it, so on those defaults readings below it do not start a cycle. Raise it if the plug's idle draw or standby LEDs cause ghost
starts.

![Minimum Power](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_min_power.png)

### Off Delay (`off_delay`)

How long power must stay low before the cycle is finished; power coming back within it continues
the cycle.

- Raise it if cycles split at pauses (soaks; a dishwasher can sit quiet 20-60 min while drying).
- Lower it if "finished" arrives long after the machine stopped.

The cycle waits the longer of Off Delay and Min Off Gap. On default settings Min Off Gap is the
longer one on washers, dryers, washer-dryers and dishwashers, so it usually decides the wait;
Settings shows a note when it does.

![Off Delay](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_off_delay.png)

### Device and energy

| Setting | What it does |
|---|---|
| Device Type (`device_type`) | Sets the detection defaults. Change it only if the device was set up as the wrong type. |
| Energy Meter Entity (`energy_sensor`) | Optional kWh/Wh counter; cycle energy is read from it when usable. |
| Energy Price Entity / Static Energy Price | Price per kWh for cycle cost. The entity must be a price, not the plug's power or energy sensor. |
| Time-Weighted Cost (`energy_price_dynamic`) | Charges each moment at the price at that time (needs a price entity). On by default. |

## Detection

### Start Threshold / Stop Threshold (`start_threshold_w`, `stop_threshold_w`)

A cycle starts when power rises above Start; the Off Delay countdown begins when it falls below Stop.
In between, nothing changes. Stop must be below Start.

- Start too low: standby causes false starts. Too high: slow starts (cold fill) are missed.
- Stop too high: low-power phases (rinse holds, anti-crease) start the countdown by mistake.

![Start and Stop Threshold](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_hysteresis.png)

### Min Off Gap (`min_off_gap`)

An off period shorter than this does not split a cycle. Raise it if soak pauses split a wash; keep it
shorter than the gap between back-to-back loads, or they merge.

![Min Off Gap](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_min_off_gap.png)

### Start Duration and Start Energy (internal)

Power must stay above the Start Threshold for **Start Duration** (`start_duration_threshold`,
default 5 s on washers, washer-dryers and dishwashers, 10 s on pumps, 30 s on others), and the
appliance must use **Start Energy** (`start_energy_threshold`, Wh) before the
cycle counts. Raise them if short spikes (a pump check, a button press) start cycles.

![Start Duration](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_start_duration.png)

![Start Energy](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_start_energy.png)

### Min Cycle Duration (`completion_min_seconds`)

A cycle shorter than this (default 300 s on washers and washer-dryers, 900 s on dishwashers, 5 s on pumps, 600 s otherwise) is saved as Interrupted and sends no finish notification.
A short program WashData has learned (a 7 min Rinse) still counts as finished when the cycle is labelled with it and ran at least half its usual length, so you rarely need to lower this.

![Min Cycle Duration](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_completion_min_seconds.png)

### End Energy (`end_energy_threshold`)

Energy allowed during the Off Delay wait (default 0.05 Wh). If more is used, the cycle keeps going.

- **Higher finishes sooner**: raise it if finished cycles keep waiting on a small trickle.
- **Lower holds on longer**: lower it if cycles end during a tumble or drying tail.

![End Energy](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_end_energy.png)

### More detection settings

| Setting | What it does, which way to turn it |
|---|---|
| Curve Pre-roll (`curve_preroll_seconds`) | Adds readings from failed start attempts to the front of a cycle, for machines that probe first (door lock, first fill). 300 s covers most; 0 = off. Learned durations drift for a while after you turn it on. |
| Smart Termination Ratio (`smart_termination_duration_ratio`) | A recognised program may finish without the full Off Delay once it has run this fraction of its usual length. Lower it (e.g. 0.85) if run times vary; raise it if cycles end early. Empty = 0.98 (0.99 dishwashers). |
| Power Off Threshold / Delay (`power_off_threshold_w`, `power_off_delay`) | After a cycle, power below the threshold for the delay sets the state to Off. Set it above the switched-off draw, below standby and the Stop Threshold. 0 = off. |

## Matching

Not shown for a Threshold Device.

### Match Threshold (`profile_match_threshold`)

The live match score (0-1, default 0.4) a cycle needs before Smart Termination or the anti-crease
finish may end it early. It does not decide which program is shown or labelled. Raise it if weak
matches end cycles too early; lower it if clearly recognised cycles still wait the full Off Delay.

### Min / Max Duration Ratio (internal)

A program is a candidate once the cycle has run **Min Duration Ratio**
(`profile_match_min_duration_ratio`) times its usual length, until **Max Duration Ratio**
(`profile_match_max_duration_ratio`) times it. Defaults **0.10** and **1.8**. The lower bound is not
applied in a running cycle's first 15 minutes, so a 60-minute program is a candidate from the start
until minute 108. Keep Max at 1.8 or higher, or long runs can lose the right
program.

### Labels

WashData labels a finished cycle when the match is clear. It asks you only when the two best
programs were too close, or for a program's first 2 cycles.

| Setting | What it does, which way to turn it |
|---|---|
| Auto-Label Similarity (`auto_label_confidence`) | How closely a finished cycle must resemble a program for WashData to name it without asking, e.g. with **Auto-label cycles**. Default 0.9. Raise it for fewer wrong labels, lower it to label more. |
| Learning Similarity (`learning_confidence`, internal) | Lowest similarity at which a finished cycle is labelled (it also needs a clear lead over the runner-up). Below it the cycle stays unlabelled and is not queued for review. Default 0.6; keep it below Auto-Label Similarity. |
| Cycles that shape a program (`profile_evidence_sources`) | Which cycles shape program curves: your own, store downloads, imported history. Unticking deletes nothing. |

### Anomaly marks

A cycle's chart and the Cycles list mark pauses, dips and spikes of at least 25 to 45 s. If normal
short pauses get marked, raise **Minimum Anomaly Length** (`artifact_min_duration`, Matching >
Anomaly Marks, default 0 = built-in), for example to 120 s; saving it re-marks stored cycles.

## Timing & Watchdog

### No-Update Timeout (`no_update_active_timeout`, internal)

How long the plug may stay silent during a cycle before WashData stops trusting its last reading.
A cycle silent at low power keeps getting keepalive readings, so it ends by its normal rules; only a
low-power wait silent for over an hour (longer for dishwashers, a matched cycle still inside its
length, or a verified pause) is force-stopped. One silent at high power is force-stopped only well
past its expected length (4 h past it, or 4 h with no program). The default 600 s allows for cloud
or mesh delays.

![No-Update Timeout](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_watchdog.png)

### Progress Reset Delay (`progress_reset_delay`)

After a cycle, progress stays at 100% this long (default 30 min) before it resets, so dashboards
show "finished" while you unload.

![Progress Reset Delay](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_progress_reset.png)

**Auto Maintenance** (`auto_maintenance`, internal, on by default) runs a nightly cleanup: it labels old
cycles that now clearly match and rebuilds program curves. Cycles are always kept. The other timing
and debug settings rarely need changing.

## Dryers, dishwashers and other extras

| Setting | What it does, which way to turn it |
|---|---|
| Enable Anti-Wrinkle Detection (`anti_wrinkle_enabled`) | Keeps a dryer's tumble pulses after the heat phase with the finished cycle instead of starting new cycles. |
| Max Anti-Wrinkle Power / Max Duration | A pulse above this power (default 400 W) or longer than this (default 60 s) counts as a new cycle. Set the power just above your tumble pulses. |
| Max Pulse Gap (`anti_wrinkle_idle_timeout`) | Longest quiet between pulses (default 120 s). Set it above your dryer's longest gap. |
| Anti-Crease Finalize Ratio (`anti_crease_finalize_ratio`) | Share of the program's usual length before low-power tumbling counts as the anti-crease tail (default 0.98). Lower it (e.g. 0.75) on load-sensing dryers; keep washers at 0.98, or a wash can end halfway. |
| Passive-Dry Quiet Release (`dishwasher_end_spike_quiet_release`) | Once the expected length is reached, how long a dishwasher must have stayed quiet since its last activity (default 600 s, never less than the program's longest recorded drying pause) before WashData stops waiting for the final drain. Raise it if a late drain is missed. |
| Opening the Door Ends the Cycle (`door_opens_at_end`) | For washers whose door stays locked while they run (most front loaders) and dishwashers that open the door to dry: a door open for the **Door-Open End Dwell** (default 60 s) ends the cycle instead of pausing it, also once the power has dropped at the end. Needs a door sensor. Shown for every device type. |
| Enable Delay-Start Detection (`delay_start_detect_enabled`) | Recognises an appliance waiting for a delayed start, so its standby draw is not taken for a cycle. Shown for every device type. |

Unload reminders are on [[Notifications-and-Events]]; ML Training settings on [[ML-Subsystem]].

Smoothing Window, End Repeat Count, Profile Duration Tolerance, Phase-aware time remaining and Power
Traces Kept no longer exist. Removed in 0.5.9: Sampling Interval (each device type's own: 2 s for
washers, washer-dryers and dishwashers, 10 s pumps, 30 s others), Unmatch Threshold (0.35), Estimate
Tolerance, Anti-Wrinkle Exit Power (0.8 W or the Stop Threshold, whichever is higher), Fire HA Events
(events always fire), and the ML training hour, minimum cycles and interval. The External End Trigger
is on whenever its sensor is set. Stored values are removed on upgrade.
