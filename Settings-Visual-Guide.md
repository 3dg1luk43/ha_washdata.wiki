# Settings Visual Guide

What the settings do and which way to turn them. Names are as shown in **Settings**, with the option
key in `code`. Defaults depend on the Device Type; the panel shows your device's own. *Internal*
settings appear in Advanced after ticking **Show internal settings**. Every field also has an (i)
with a short explanation.

Plug choice and reporting intervals: [[Smart-Plugs]]. Notification settings:
[[Notifications-and-Events]].

## Suggested settings workflow

WashData compares your recorded cycles with your settings and suggests changes. It never applies
them on its own.

1. Run a few cycles. The Overview then shows "N tuning suggestions" (the **Suggested Settings
   Available** sensor counts them too). **Run suggestion analysis** in Settings checks right away.
2. In **Settings**, a suggested field has a pill with the new value and what it changes. **Show
   only** lists just those fields.
3. Press **Use** on the ones you want, then **Save Settings**. Or **Apply all**, which previews every
   change, old to new, before saving.
4. Unsure? Try the value in the **Playground** first (**Test on history**).
5. **Revert changes** undoes the last save. You can stop suggesting a setting from its pill;
   **Reset muted** brings it back.

---

## Basic

### Minimum Power (`min_power`)

Readings below this count as 0 W. Raise it if the plug's idle draw or standby LEDs cause ghost
starts; after 3 ghost cycles in 24 hours WashData suggests a higher value.

![Minimum Power](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_min_power.png)

### Off Delay (`off_delay`)

How long power must stay low before the cycle is finished; power coming back within it continues
the cycle.

- Raise it if cycles split at pauses (soaks; a dishwasher can sit quiet 20-60 min while drying).
- Lower it if "finished" arrives long after the machine stopped.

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
default 5 s), and the appliance must use **Start Energy** (`start_energy_threshold`, Wh) before the
cycle counts. Raise them if short spikes (a pump check, a button press) start cycles.

![Start Duration](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_start_duration.png)

![Start Energy](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_start_energy.png)

### Min Cycle Duration (`completion_min_seconds`)

A cycle shorter than this (default 600 s) is saved as Interrupted and sends no finish notification.
Lower it if a short real program shows as Interrupted.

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
| Sampling Interval (`sampling_interval`, internal) | Minimum time between processed readings. Set it to your plug's reporting interval or lower; higher only throws readings away. |

## Matching

Not shown for a Threshold Device.

### Match Threshold (`profile_match_threshold`)

The live match score (0-1, default 0.4) a cycle needs before Smart Termination or the anti-crease
finish may end it early. It does not decide which program is shown or labelled. Raise it if weak
matches end cycles too early; lower it if clearly recognised cycles still wait the full Off Delay.

### Min / Max Duration Ratio (internal)

A program is a candidate once the cycle has run **Min Duration Ratio**
(`profile_match_min_duration_ratio`) times its usual length, until **Max Duration Ratio**
(`profile_match_max_duration_ratio`) times it. Defaults **0.10** and **1.8**: a 60-minute program is
a candidate from minute 6 to minute 108. Keep Max at 1.8 or higher, or long runs can lose the right
program.

### Labels

WashData labels a finished cycle when the match is clear. It asks you only when the two best
programs were too close, or for a program's first 2 cycles.

| Setting | What it does, which way to turn it |
|---|---|
| Auto-Label Confidence (`auto_label_confidence`) | How sure WashData must be to name a cycle without asking, e.g. with **Auto-label cycles**. Default 0.9. Raise it for fewer wrong labels, lower it to label more. |
| Learning Confidence (`learning_confidence`, internal) | Lowest score at which a finished cycle is labelled (it also needs a clear lead over the runner-up). Below it the cycle stays unlabelled and is not queued for review. Default 0.6; keep it below Auto-Label Confidence. |
| Unmatch Threshold (`profile_unmatch_threshold`, internal) | Below this live score the program guess is cleared. Keep it a little under the Match Threshold (default 0.35). |
| Cycles that shape a program (`profile_evidence_sources`) | Which cycles shape program curves: your own, store downloads, imported history. Unticking deletes nothing. |

## Timing & Watchdog

### No-Update Timeout (`no_update_active_timeout`, internal)

If the plug sends nothing for this long during a cycle, WashData assumes it went offline and
force-stops the cycle. The default 600 s allows for cloud or mesh delays.

![No-Update Timeout](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_watchdog.png)

### Progress Reset Delay (`progress_reset_delay`)

After a cycle, progress stays at 100% this long (default 30 min) before it resets, so dashboards
show "finished" while you unload.

![Progress Reset Delay](https://raw.githubusercontent.com/3dg1luk43/ha_washdata/main/docs/images/suggest/param_progress_reset.png)

**Auto Maintenance** (`auto_maintenance`, on by default) runs a nightly cleanup: it labels old
cycles that now clearly match and rebuilds program curves. Cycles are always kept. The other timing
and debug settings rarely need changing.

## Dryers and dishwashers

| Setting | What it does, which way to turn it |
|---|---|
| Enable Anti-Wrinkle Detection (`anti_wrinkle_enabled`) | Keeps a dryer's tumble pulses after the heat phase with the finished cycle instead of starting new cycles. |
| Max Anti-Wrinkle Power / Max Duration | A pulse above this power (default 400 W) or longer than this (default 60 s) counts as a new cycle. Set the power just above your tumble pulses. |
| Max Pulse Gap (`anti_wrinkle_idle_timeout`) | Longest quiet between pulses (default 120 s). Set it above your dryer's longest gap. |
| Anti-Wrinkle Exit Power (`anti_wrinkle_exit_power`) | Power below this counts as quiet between pulses. The Stop Threshold is used when it is higher, so the default 0.8 W does nothing on most setups; raise it above the Stop Threshold only if your dryer's standby sits above it. |
| Anti-Crease Finalize Ratio (`anti_crease_finalize_ratio`) | Share of the program's usual length before low-power tumbling counts as the anti-crease tail (default 0.98). Lower it (e.g. 0.75) on load-sensing dryers; keep washers at 0.98, or a wash can end halfway. |
| Passive-Dry Quiet Release (`dishwasher_end_spike_quiet_release`) | After the expected length, how long a dishwasher must stay quiet (default 600 s) before WashData stops waiting for the final drain. Raise it if a late drain is missed. |
| Door Opens Automatically At End (`door_opens_at_end`) | For dishwashers that open the door to dry: a door open for the **Door-Open End Dwell** (default 60 s) ends the cycle instead of pausing it. Needs a door sensor. |
| Enable Delay-Start Detection (`delay_start_detect_enabled`) | Recognises an appliance waiting for a delayed start, so its standby draw is not taken for a cycle. |

Unload reminders are on [[Notifications-and-Events]]; ML Training settings on [[ML-Subsystem]].

Smoothing Window, End Repeat Count, Profile Duration Tolerance, Phase-aware time remaining and Power
Traces Kept no longer exist; stored values are ignored.
