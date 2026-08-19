# WashData — Feature Roadmap

Items are organized into logical groups so related work can be batched. Each item notes
what already exists (if anything) so development starts from the right baseline.

> **Status update (2026-07-18, branch `0.5.1`).** Groups **A–H below all shipped in 0.5.0**.
> **0.5.1** then added, on top of them: **phase-segmented matching + phase-resolved ETA**
> (opt-in `enable_phase_matching`; see https://github.com/3dg1luk43/ha_washdata/wiki/Implementation-Details "Phase-segmented matching & ETA"),
> the **Setup Card / adoption-guidance system** (`setup_advisor.py`, consolidating the old
> onboarding card + coverage-gap + Recommendations banners), **background cycle-management
> tasks** (trim / split / merge / rebuild-envelopes now run through the task registry with
> header pills, fixing #311), config-flow simplification (the "Create First Profile" step was
> removed), and threshold-mode quieting when a device has no profiles. Correction to **D5**
> below: the letter tab-shortcuts (`h`/`p`/`s`/…) were **not** shipped - only Escape remains,
> because the panel's shadow root only receives keydown while focus is inside it.

---

## A — Detection & Intelligence Accuracy ✓ DONE

**Status (2026-07-10):** shipped on `0.5.0`. Backend (Python + 22 fast tests in
`tests/test_group_a_features.py`) and panel (JS + all 34 language translations)
merged; full suite green (829 passed). Implementation notes vs. the spec below:
- **A1** stores `cycle_data["anomaly"] = "underrun"` + `underrun_ratio` on the
  existing `anomaly` field (mutually exclusive with `overrun`), not a new key.
- **A2** uses a **separate** `cycle_data["energy_anomaly"]` field (+ `energy_z_score`)
  rather than overloading `anomaly`, so a cycle can be flagged overrun *and*
  energy-spike simultaneously.
- **A4** gates auto-labeling below `PROFILE_MIN_WARMUP_CYCLES` (routes to a feedback
  request); the confidence-scaling multiplier was folded into that gate.

### A1 — Underrun anomaly detection
The only cycle anomaly type today is `"overrun"` (elapsed > expected × threshold).
A symmetric `"underrun"` flag is missing: cycle finished significantly faster than the
profile median (e.g., door opened and machine stopped early, or a detection false-positive
that captured only the tail of a cycle).

- Add `CYCLE_UNDERRUN_ANOMALY_RATIO` constant (e.g. 0.55 — finished in < 55% of expected).
- At cycle end in `manager._async_process_cycle_end`, if `duration < profile_median *
  CYCLE_UNDERRUN_ANOMALY_RATIO`: set `cycle_data["cycle_anomaly"] = "underrun"`.
- Surface in sensor attributes alongside the existing `overrun_ratio`.
- Add a cycle badge in the Cycles tab (symmetric to the existing overrun badge).
- No new notification type — underrun badge + sensor attribute is sufficient.

### A2 — Energy spike anomaly per profile
Profiles accumulate `avg_energy_wh` and `std_energy_wh` from labeled cycles.
There is no detection when a new cycle's energy is an outlier vs. the profile's
historical distribution.

- At cycle end, after the profile is matched and energy integrated: compute
  `z_score = (cycle_energy - profile_avg) / profile_std`.
- If `|z_score| > ENERGY_ANOMALY_Z_THRESHOLD` (e.g. 2.5): set
  `cycle_data["cycle_anomaly"] = "energy_spike"` or `"energy_low"`.
- Expose as sensor attribute `energy_z_score` on the main state sensor.
- Cycle badge in the Cycles tab.
- Useful early signal for heating element faults or partial loads.

### A3 — Automatic clustering of unlabeled cycles
Today, `detect_clusters` groups *labeled profiles* by shape similarity to suggest
profile-group merges. It does not cluster *unlabeled* cycles to suggest new profiles.

Coverage-gap detection already buckets unmatched cycles by duration and fires a banner
when ≥ 2 cluster members exist. That logic needs to be extended:

- Within `suggest_coverage_gaps`, after duration bucketing: for cycles in the same
  duration bucket, run pairwise DTW (lite) similarity. If ≥ 2 cycles in a bucket have
  pairwise similarity > threshold → mark the cluster as a `profile_suggestion` with an
  auto-generated candidate name (e.g. "~45 min program").
- Surface in the Profiles tab coverage-gap banner as a "Create profile from these N
  similar cycles" one-click action (pre-selects the cluster cycles as the recording
  reference set).
- Backend: `profile_store.suggest_new_profiles_from_unlabeled()` returns
  `[{cycles: [...ids], suggested_name, avg_duration_s}]`.

### A4 — Profile warm-up mode + confidence scaling for sparse profiles
Profiles with < 5 labeled cycles have thin envelopes. The matcher uses the same
confidence thresholds regardless of sample count, which can auto-label cycles onto
weak profiles and introduce noise into the envelope.

- Add `CONF_PROFILE_MIN_WARMUP_CYCLES` (default 5).
- If a profile has fewer cycles than the warmup threshold: apply a confidence penalty
  `effective_confidence = confidence * (n / CONF_PROFILE_MIN_WARMUP_CYCLES)`.
- During warm-up: require explicit user confirmation even at high confidence (skip
  auto-labeling, go straight to feedback request).
- Show a "Still learning" badge on sparse profile cards and in the cycle review modal.

### A5 — Shape drift detection (slow envelope change over time)
Duration trend and energy trend are already computed and shown as badges.
The actual *power curve shape* can also drift (motor working harder, heating taking
longer in the same phase). This is not tracked today.

- Sliding-window envelope correlation: compute the Pearson correlation between the
  envelope built from the first-third of labeled cycles vs. the last-third.
- If correlation drops below `SHAPE_DRIFT_THRESHOLD` (e.g. 0.85) and ≥ 10 cycles
  exist: add `shape_drift: true` to profile health, expose in `compute_profile_health`.
- Surface as a profile advisory with the same maintenance-hint language as the duration
  trend advisory (filter/descaling suggestion). No new advisory severity level needed.

---

## B — Energy, Cost & Sustainability ✓ DONE

### B1 — HA Energy dashboard integration (TOTAL_INCREASING entity)
WashData accumulates precise per-cycle energy data but does not expose a statistics
entity that HA's Energy dashboard can ingest. Users cannot see their appliance in
"Individual device consumption."

- Register `sensor.{device}_energy_total` with:
  - `device_class = SensorDeviceClass.ENERGY`
  - `state_class = SensorStateClass.TOTAL_INCREASING`
  - `native_unit_of_measurement = UnitOfEnergy.KILO_WATT_HOUR`
- At cycle end, bump the running total by `cycle_energy_wh / 1000`.
- The running total is persisted in the profile store (survives restarts).
- This is one entity; the HA recorder automatically feeds its history into the Energy
  dashboard with no further work.

### B2 — Per-profile average cost on profile cards
Profile cards show avg energy kWh and total energy. The per-cycle cost is stored
(`cycle_data["energy_price"]`) but never aggregated per profile.

- In `ProfileStore.get_profile_stats()`: add `avg_cost` = mean of `(energy_wh / 1000)
  × energy_price` across all cycles with a non-null price.
- On profile cards: render alongside avg energy as "Avg €0.12/cycle" (or whatever
  currency the user's price entity implies). Fall back gracefully when no price is
  configured.
- In the Profiles tab stats section: add a cost breakdown comparing programs by avg
  cost.

### B3 — New notification template variables
Current variables: `{device}`, `{duration}`, `{minutes}`, `{program}`, `{energy_kwh}`,
`{cost}`. Several high-value additions:

- `{time_finished}` — wall-clock time when cycle ended ("finished at 14:32").
- `{vs_typical}` — relative to profile median: "+12% longer than usual" or "−5% energy
  vs. typical". Only rendered when a profile is matched and enough history exists;
  empty string otherwise.
- `{cycle_count}` — lifetime cycle count on this device.

All three are already available in manager state at cycle-end notification time.
Changes are purely in `_build_notify_vars()` and the settings docs/translations.

### B4 — "Best time to run" awareness (time-of-use pricing)
The `energy_price_entity` is already read at cycle *end* to freeze the cost. The
same entity can be read *at cycle start* to inform the user whether they are running
during a peak-rate window.

- At `_async_notify_start()`, if `energy_price_entity` is configured and the current
  price is above `CONF_PEAK_RATE_THRESHOLD`: append a configurable one-line tip to the
  start notification (e.g. "Running at peak rate — off-peak starts at 22:00").
- `CONF_PEAK_RATE_THRESHOLD` (float, kWh price) and `CONF_PEAK_RATE_MESSAGE` (template
  string, optional) as new settings.
- No scheduler, no appliance control — purely informational at cycle start.

---

## C — Notification & Alerting Improvements ✓ DONE

### C1 — Quiet hours (do-not-disturb window)
No time-based suppression of notifications exists. Users who share a house may not want
4am cycle-end alerts waking everyone up.

- `CONF_NOTIFY_QUIET_START_HOUR` and `CONF_NOTIFY_QUIET_END_HOUR` (int, 0–23).
- When a notification would fire within the quiet window: queue it in
  `_pending_notifications` with a `fire_after_quiet` flag.
- A `call_later` callback fires the queued notification at `quiet_end_hour:00`.
- The existing presence-delay mechanism (`_pending_notifications`) is the right
  integration point — this is a second reason to queue, not a separate path.

### C2 — Milestone notifications (cycle count achievements)
Lightweight celebration moments for long-running users.

- `CONF_NOTIFY_MILESTONES: list[int]` (default `[50, 100, 500, 1000]`).
- At cycle end: if `total_cycles` crosses a threshold in the list, fire a one-off
  notification via finish service with a distinct message template
  `CONF_NOTIFY_MILESTONE_MESSAGE` (`{cycle_count}`, `{device}`).
- Fires alongside the normal finish notification (same service, different message
  string appended or a separate call).

### C3 — iOS Live Activity support (HA Companion beta)
Users are already testing WashData with the HA Companion iOS Live Activity beta.
The existing live-notification path sends `progress`/`progress_max`/`chronometer`/
`when`/`countdown` to `mobile_app_*` targets, which covers Android fully and may
partially work on iOS. The iOS Companion Live Activity expects a richer, structured
payload to drive the Dynamic Island and Lock Screen widget properly.

Audit what the HA Companion iOS beta actually reads (check companion-ios source or
beta release notes for the exact `data` key names), then add the missing fields to
the live notification payload in `_check_live_progress_notification` and the start/
finish paths. Likely additions:

- **`subtitle`** — short secondary line shown in Dynamic Island and on the Lock Screen
  (e.g. the matched program name). iOS ignores `subtitle` when not needed; other
  platforms ignore unknown keys. Add it to every live notification alongside `message`.
- **`content_state`** dict — the companion app's Live Activity widget likely reads
  typed fields rather than the flat `progress`/`when` keys Android uses. Candidate
  fields based on typical HA Companion Live Activity schemas:
  `{state, progress_pct, eta_timestamp, program, device}`. These should be computed
  from the same values already available in `_check_live_progress_notification`.
- **Lifecycle signals** — the companion app needs to know when to *start* the Live
  Activity (cycle start notification) and when to *end* it (cycle finish). The start
  notification should include an `"activity": "start"` marker; the finish clear should
  include `"activity": "end"`. The existing `clear_notification` path in
  `_clear_live_progress_notification` may need this additional field.
- **`alert_once` alignment** — iOS and Android interpret `alert_once` differently.
  Confirm that update notifications (after the first) suppress the sound correctly on
  iOS via the companion beta; adjust the flag logic if not.

All changes go inside `_is_mobile_notify_service` gating (already in place) so
non-mobile platforms are unaffected. No new settings needed — the feature is
automatically active for any `mobile_app_*` live service target.

---

## D — Panel & UI Polish ✓ DONE

### D1 — Phase timeline visualization on Status tab
The Status tab shows a progress bar and the current phase name in text only.
The phase editor (profile modal) already draws colorful phase bands on a timeline.
The same data should be surfaced live during a running cycle.

- Below the progress bar on the Status tab: render a compact horizontal timeline with
  color-coded segments for each phase in the matched profile's `profile.phases` array.
- A moving cursor shows current elapsed position.
- Phases not yet reached are rendered at reduced opacity.
- If no phases are defined for the matched profile: fall back to the existing plain
  progress bar with no visual change.
- JS only — no backend changes needed. Profile phases are already in the profile data
  returned by `get_profiles`.

### D2 — Mini sparkline on profile cards
Profile cards show a trend badge (↑↓→) but no actual data. A small inline chart would
convey the trend intuitively without opening the profile detail.

- Each profile card gets a 60×20 px canvas sparkline showing duration of the last 10
  cycles in order (recent on the right).
- Data is already available from `get_profile_cycles` (or the per-profile cycle list
  in `get_profiles` response if included).
- If fewer than 3 cycles: no sparkline (just the count text as today).
- Visual style: thin line, no axes, last-point dot, color-coded by trend direction.

### D3 — Cycles tab pagination
Cycles are fetched with `limit: 100` and there is no way to load older cycles.
For installations running for > 6 months, older cycle data is inaccessible in the panel.

- Add `offset` parameter to `get_device_cycles` WS command.
- Panel: add a "Load more" button below the cycle list (or infinite scroll).
- The existing sort/filter state is preserved — pagination is additive.
- Backend: `ProfileStore.get_cycles(limit, offset, filters)` already partially supports
  this; the WS handler needs the offset wired through.

### D4 — Undo toast for cycle and profile deletion
Currently: "This cannot be undone" confirmation dialog, then permanent delete.
A brief undo window would prevent accidental data loss.

- On cycle delete (single or bulk): hold the deleted records in a `_undo_buffer` dict
  keyed by a random token. Don't flush to storage yet.
- Show a toast: "N cycle(s) deleted · Undo" with a 10-second timer.
- If Undo is clicked: restore from `_undo_buffer` and re-render. If timer expires:
  call the actual delete WS command.
- Same pattern for profile delete.
- This is a JS-only change — the undo buffer lives in the panel, not in the backend.
  The existing WS delete commands are called only after the undo window closes.

### D5 — Keyboard shortcuts for panel navigation
No global keyboard shortcuts exist today beyond text input handlers.

- `h` → Cycles tab, `p` → Profiles tab, `s` → Settings tab, `t` → Tools tab,
  `m` → ML Training tab, `g` → Playground tab.
- `Escape` → close any open modal.
- `?` → show a keyboard-shortcuts help overlay.
- Registered as `keydown` on the panel component's shadow root; suppressed when focus
  is inside an input/textarea.

### D6 — Bulk relabeling in the Cycles tab
Multi-select currently supports Delete, Compare, and Merge. Relabeling multiple
mislabeled cycles at once is a common task after correcting a profile name.

- Add a "Relabel (N)" action to the multi-select toolbar.
- Opens a profile-picker dialog (the existing program selector dropdown) to choose the
  target profile.
- Calls `label_cycle` WS command for each selected cycle (batched or sequentially).
- After completion: refresh the cycle list and show a toast.

### D7 — "What changed" indicator on settings
Users who apply suggestions or manually tune settings lose track of what was changed
and when. No per-setting change history exists.

- When `set_options` is called, record a `settings_changelog: [{key, old, new,
  timestamp}]` entry in the profile store (capped at 50 entries per device).
- In the Settings tab: modified settings show a small dot and a tooltip "Changed from
  X to Y on [date]" on hover.
- New WS command `get_settings_changelog` to retrieve the list.
- A "Settings history" section in the Tools/Advanced tab showing the full log.

---

## E — Appliance Health & Predictive Maintenance ✓ DONE

This group needs its own dedicated submenu in the panel — either a new top-level tab
or a prominent section in Tools/Advanced with sub-pages for the log, reminders, and
advisories. The advisories already exist scattered across the Profiles tab; centralizing
them here would make maintenance a first-class concern rather than a buried detail.

### E1 — Maintenance log (user-recorded events)
No way for users to record physical maintenance (descaling, filter cleaning, drum
cleaning, belt replacement). Without this, the health trend advisories can't distinguish
"drift is expected post-maintenance" from "drift is worsening."

- New data structure `maintenance_log: [{date, event_type, notes}]` in the profile
  store per device.
- Predefined event types: `descale`, `filter_clean`, `drum_clean`, `bearing_service`,
  `other`.
- New WS commands: `add_maintenance_event`, `delete_maintenance_event`,
  `get_maintenance_log`.
- Panel: "Maintenance Log" section in the dedicated maintenance submenu. Add event
  button with date picker, type dropdown, optional note field. Timeline view showing
  past events alongside the device's cycle count history.
- In profile advisories: if a maintenance event was logged within the last 30 days,
  suppress the advisory for that event type ("maintenance recently recorded").

### E2 — Cycle count service reminders
Simple threshold-based reminders based on total cycle count since last maintenance event.

- `CONF_MAINTENANCE_REMINDER_CYCLES: dict[str, int]` — e.g.
  `{descale: 30, filter_clean: 50, drum_clean: 100}`.
- At cycle end: check if `cycles_since_last_{event_type}` exceeds the configured
  threshold.
- Surface as a sensor attribute `maintenance_due: ["descale", "filter_clean"]` on the
  main state sensor (automatable by users).
- Panel: show a reminder banner in the maintenance submenu (and optionally in the
  Status tab) when any maintenance item is overdue. No new notification type.

---

## F — Settings & Onboarding Experience ✓ DONE (F1/F2/F3)

### F1 — First-run guided wizard
New users open the panel to an empty, context-free interface. There is no guidance
about what to do first.

- When `total_cycles == 0` and `profiles == {}`: the Status tab shows an onboarding
  card instead of the power chart. States: "Run your appliance normally — WashData is
  watching. After 3 cycles, program matching will begin."
- Progress indicator: "0 / 3 cycles observed" (advances after each completed cycle).
- After 3 cycles: dismiss onboarding card, surface the "Name your first program"
  quick-create UI.
- A "Skip setup" link dismisses the wizard and stores `onboarding_dismissed: true` in
  user prefs.

### F2 — Progressive settings disclosure (Basic / Advanced)
Not all settings are surfaced in the current UI, but the ones that are can still
overwhelm new users. A simple two-level toggle — Basic and Advanced — would let users
opt in to the full detail when they need it.

- Add a `settings_level: "basic" | "advanced"` field to user prefs (per-user, stored
  server-side in HA storage, defaults to `"basic"`).
- **Basic**: shows only the highest-impact settings — start/stop threshold, off delay,
  notify service, finish message, energy price, unload delay, and a handful of
  device-type-specific defaults. The exact list needs one pass over the current
  settings sections to select the ~8–12 that matter most on first configuration.
- **Advanced**: full current settings UI, unchanged.
- A `Basic | Advanced` toggle at the top of the Settings tab. Settings hidden at Basic
  level are still active; they are just not surfaced.
- No settings are removed or restructured — this is purely a visibility filter layered
  on top of the existing sections.

### F3 — Playground tab (settings simulator + DTW inspector + A/B testing)
> **Delivered (0.5.0):** the three sections below were consolidated into a single
> **interactive power-trace canvas**: draggable start/stop threshold lines + scrub/playback
> with a live sensor strip, a **Test on history** replay (detected/matched/ambiguous +
> verdict), and a **Parameter sweep** (replaces the standalone A/B compare) that finds the
> best-matching value for one setting and applies it in one click. The envelope + DTW
> overlay and the Stage-2/DTW/Stage-4 breakdown are drawn on the same canvas.

`suggestion_engine.run_batch_simulation()` already replays stored cycles with candidate
threshold values, but it is invisible to users — it runs automatically behind the
suggestion system. `devtools/mqtt_mock_socket.py` does something similar at the CLI.
Both capabilities deserve a first-class panel surface for advanced users.

The Playground is a dedicated new panel tab aimed at power users who want to understand
and tune their setup interactively. It has three main sections:

**Section 1 — Cycle Simulator**

The core tool: pick any cycles from the device's history, set proposed detection
settings, run the detection engine against them, and see exactly what would happen.

- **Cycle picker**: multi-select from the full cycle library. Default: last 20 cycles.
  Filters: by profile, by date range, by anomaly type.
- **Settings overrides**: editable fields for the key detection parameters (start/stop
  threshold, off delay, min_off_gap, completion_min_seconds, end_repeat_count).
  Pre-populated with current settings. Only the fields that meaningfully affect
  detection are shown here (not the full 180+).
- **Concurrency slider**: 1–50 cycles run simultaneously through the headless engine.
  Useful for stress-testing edge cases or seeing aggregate statistics quickly.
- **Run button**: calls a new WS command `run_playground_simulation` with cycle IDs +
  proposed settings. The backend runs a headless version of the detector pipeline
  (cycle_detector + matching) and returns a structured event log per cycle.
- **Event timeline view**: each cycle renders as a horizontal lane. Colored blocks
  show state transitions (STARTING, RUNNING, ENDING, OFF), match events (matched /
  ambiguous / unmatched), notification trigger points, and detected artifacts. The
  timeline is interactive — hover a block to see the event details.
- **Outcome summary**: across all selected cycles, show counts: correctly detected /
  false start / missed cycle / false end / match correct / match wrong / unmatched.
  Expressed as percentages with the raw counts in a tooltip.

**Section 2 — A/B Settings Comparison**

Run the same cycle set through two different settings configurations side by side.

- **Settings set A**: current production settings (read-only display).
- **Settings set B**: proposed settings (same override fields as Section 1).
- Runs both simultaneously on the selected cycles.
- Result: a side-by-side outcome table showing how each metric changes from A to B
  (detections correct %, match rate %, false starts, etc.). Delta highlighted in
  green/red.
- "Apply set B" button saves the proposed settings via `set_options` if the user is
  satisfied.

**Section 3 — DTW Inspector**

Explains *why* a specific cycle matched (or didn't match) a specific profile.

- **Cycle selector**: pick one stored cycle.
- **Profile selector**: pick one profile to compare against. Defaults to the matched
  profile if one exists.
- Calls a new WS command `get_dtw_debug` that returns from `analysis.py`: the warping
  path matrix, the L1-DTW score, the derivative-DTW score, the blend-weighted final
  score, both resampled series, and the Stage-2 correlation + MAE score.
- **Render**:
  - Two overlaid power curves: original cycle trace (solid) and the profile envelope
    mean (dashed), after resampling to the same time grid.
  - The warping path shown as a color gradient on a small heatmap below (X = profile
    time, Y = cycle time; the diagonal is perfect alignment, curves show time warping).
  - Score breakdown panel: Stage-2 score (corr + MAE), DTW L1 component, DTW
    derivative component, blend weight, final Stage-3 score, duration agreement,
    energy agreement, final Stage-4 score.
- Read-only. No settings are changed. Helps users understand exactly why a borderline
  match scored the way it did and informs which DTW knobs are worth adjusting.

**Backend work required**:
- New WS command `run_playground_simulation(cycle_ids, settings_override, concurrency)`:
  wraps `suggestion_engine.run_simulation()` with the proposed settings overrides
  substituted in, returning a structured event log rather than just pass/fail outcomes.
  The headless detector needs to emit timestamped events (state transitions, match
  updates, notification triggers) into a log buffer instead of firing actual HA events.
- New WS command `get_dtw_debug(cycle_id, profile_name)`: calls `analysis.py` and
  returns the raw alignment data described above.
- The existing `run_batch_simulation` path is reused internally; the new command is a
  richer wrapper around it.

---

## G — Automation & Integration Helpers ✓ G1 DONE · G2 DEFERRED

### G1 — HA Conversation intents
WashData entities are already present in HA but give no meaningful answer to natural
language questions ("Is my washing done?", "How long until the dryer finishes?").

- Register a `WashDataStatusIntent` in `intents/` that matches patterns like
  "is my [washer|dryer|dishwasher] done", "how long until [my laundry|the washer]
  finishes".
- Response: plain-language from the current sensor state ("Your washer is still running.
  About 23 minutes left." / "Your dishwasher finished 14 minutes ago.").
- Wire via `homeassistant.components.conversation.async_register_intent()` in
  `async_setup_entry`.
- Dependency: add `conversation` to `manifest.json` integration dependencies.

### G2 — Community profile library (GitHub Pages) *(deferred — needs more design)*
Users on the same appliance model go through identical cold-start calibration.
A community-hosted envelope library would let users seed their device with a calibrated
starting profile rather than building one from scratch over 5–10 cycles.

Open questions to resolve before implementation:
- How are envelopes normalized across appliances with different peak powers? A 2400 W
  washer and a 1600 W washer running the same program have very different raw curves.
  Pure amplitude normalization (0–1) loses information the matcher needs.
- How is brand/model identity captured at setup time? Config flow currently stores no
  appliance metadata. A new optional field would be needed to make catalogue lookup
  useful.
- Contribution moderation: GitHub PR workflow is simple but requires the maintainer
  to review every submission. A threshold like "envelope must be an aggregate of ≥ 5
  independent contributors" may be needed before a profile is published.
- Privacy: even normalized envelopes may be fingerprint-able if the appliance model
  is rare. Needs a minimum contributor count before publishing.

**Rough shape** (subject to design revision):

- Hosted as a static JSON catalogue on GitHub Pages, backed by a public repo.
- Each entry: `{id, brand, model, device_type, program, typical_duration_min,
  typical_energy_kwh, envelope: {avg, min, max, length}, contributor_count}`.
- Panel: Browse (cached fetch), Import (marked `source: "community"`, health shows
  "community template" until ≥ 3 own cycles labeled), Contribute (exports anonymized
  envelope for a manual PR).
- WS commands: `get_community_profiles`, `import_community_profile`,
  `export_profile_for_contribution`.
- Integration only reads (HTTP GET) or produces a local export. No write access,
  no auth, no telemetry.

---

## H — Developer Tools ✓ DONE

### H1 — Type-safe WS API contract
WS command schemas today are defined implicitly: each handler has a `vol.Schema` dict
for its inputs, and responses are untyped `dict[str, Any]` assembled ad hoc. The panel
JS calls `_send()` with plain string command names and receives untyped objects. This
makes it hard to catch schema mismatches during development and impossible for
TypeScript tooling to help.

**Goal**: a machine-readable contract for every WS command — request parameters and
response shape — that serves as the single source of truth for both sides.

- Add `ws_schema.py` (or `ws_schema.json`) defining each command's input voluptuous
  schema (already exists in the `@websocket_command` decorators) and its response
  schema as a `TypedDict` (new). The response TypedDicts live alongside the handlers
  in `ws_api.py` and are imported by tests.
- **Python side**: the `connection.send_result()` call in each handler is wrapped by
  a thin `_send_result(connection, msg_id, data: ResponseType)` helper that runs
  `voluptuous` validation against the response TypedDict in debug mode only
  (zero overhead in production). This catches handler bugs where a field is renamed
  in Python but the panel still expects the old name.
- **JS side**: generate a `ws-types.d.ts` file from the Python TypedDicts (a small
  `devtools/generate_ws_types.py` script). Import in the panel's JS module (or the
  future TypeScript migration). The panel's `_send(type, payload)` becomes typed.
- **Documentation**: `devtools/generate_ws_types.py` also emits a Markdown table
  of all commands, their parameters, and their response fields — auto-generated, so
  it stays in sync with the code. Replaces hand-maintained API docs.
- **Request validation improvement**: currently a malformed WS request with a missing
  required field produces a generic voluptuous error. Add per-command error messages
  that name the missing field and expected type, making integration debugging easier.

This is entirely a developer-experience improvement with no user-visible changes.
Implementation order: TypedDicts first (pure Python, testable immediately), then the
JS type generation script, then the validation wrapper.

---

## Notes on Scope

- **Cross-device & ecosystem features** (washer → dryer handoff notifications,
  household energy aggregation, device linkage improvements) are explicitly out of scope
  for this roadmap.
- **Live Activities on iOS** are not supported by the HA Companion app; skip until
  the upstream app adds support.
- Items marked as **PARTIAL** in the original audit (setup health check, shape drift,
  settings simulator) have backend logic in place — the development effort is primarily
  the panel UI and wiring.
- **F3 Playground** absorbs the former DTW visualization item; H1 (type-safe WS API
  contract) is now the only item in the H section.
- **G2 community library** reads from GitHub Pages only — no write access, no auth,
  no telemetry. Contributions go through a human-reviewed GitHub PR.
- **C3 iOS Live Activity** changes are gated inside the existing
  `_is_mobile_notify_service` guard; no effect on non-mobile platforms.
- All proposed features follow existing patterns: pure-statistics (no new ML
  dependencies), `_t()` for all panel strings, no new notification types (surface via
  sensor attrs / cycle metadata / banners / the new maintenance submenu).

---

## Delivery Status (2026-07-10)

Groups **A-H implemented, tested, and merged on `0.5.0`** in one autonomous pass.
**G2 (community profile library) intentionally deferred.** Fast suite: **1007 passed,
1 skipped**. Backend + panel built in isolated worktrees (disjoint files) and merged
group-by-group; per-group tests added (`tests/test_group_[a-e]_*.py`,
`tests/test_group_f3_playground.py`, `tests/test_group_g_intents.py`,
`tests/test_ws_contract.py`). All 154 new panel strings translated into 34 languages
by per-language subagents (no machine translator); docs updated
(CHANGELOG/README/IMPLEMENTATION/NOTIFICATIONS + generated `docs/WS_API.md`).

### Concerns & follow-ups (post-review resolution, 2026-07-11)

Most items from the first pass have been addressed; status noted per item.

1. **Full HA restart for new WS commands — BY DESIGN (unchanged).** New WebSocket
   commands register once per boot, so Settings history, Maintenance, and Playground
   need a full Home Assistant restart (not just a reload). The panels degrade gracefully
   until then. This is a Home Assistant constraint, not a bug.

2. **`test_end_to_end_integration` — FIXED.** The `mock_entry` fixture set
   `notify_fire_events=False` while the test asserted the cycle bus events fire (they are
   gated on that flag). Enabled the flag (matches the `True` default; fixture is used only
   by this test). All three `test_integration_flow.py` tests now pass; the whole slow
   suite is green.

3. **HA-layer translations for new entity/intent strings — DONE.** The
   `sensor.*_energy_total` entity name and all nine `HaWashdataStatus` intent responses
   were translated into all 34 languages by per-language subagents (not the machine
   translator). `{device}`/`{minutes}` placeholders preserved exactly (verified against
   HA's startup placeholder validation), no edge whitespace, `strings.json` ==
   `translations/en.json`.

4. **Conversation-intent sentence wiring — IMPROVED.** A ready-to-use English sentence
   pack now ships at `docs/custom_sentences/en/ha_washdata.yaml`; users copy it to
   `<config>/custom_sentences/en/ha_washdata.yaml` and restart. README, NOTIFICATIONS, and
   the `intents.py` docstring point at it. (HA still has no runtime sentence-injection API
   for custom integrations, so a user copy step is unavoidable.)

5. **Playground concurrency — RESOLVED (functional).** The panel passes
   `concurrency >= selection` so every selected cycle always runs; the slider only raises
   the parallelism floor. A dedicated "run the same set N times" stress mode remains a
   possible future enhancement, not a defect.

6. **`show_raw_active` persistence — FIXED.** Added to the server-side user-prefs allowlist
   (alongside `onboarding_dismissed`/`settings_level`) so the raw-socket toggle survives a
   reload.

7. **Panel `{plural}`/`{s}` placeholder "desync" — NOT A DEFECT (confirmed).** These are
   English-only pluralization helpers the JS always supplies; translations correctly omit
   them. A full-corpus scan found zero cases of a translation referencing a token the code
   does not provide (the only render-literal risk), so nothing renders as a raw `{token}`.
   All 154 newly added keys are placeholder-clean in every language. Proper non-English
   pluralization would need an ICU-style message system - a separate, larger refactor.

8. **Additive store keys (no migration bump) — BY DESIGN (unchanged).**
   `lifetime_energy_wh`, `settings_changelog`, `maintenance_log` default safely when
   absent. An explicit storage-version bump (v9) that initializes them is a possible
   tidiness follow-up, not required for correctness.

9. **`maintenance_reminder_cycles` dict option — BY DESIGN (unchanged).** Edited only via
   the panel and persisted through `ws_set_options`; it never enters the HA OptionsFlow
   schema, so it stays within the intended panel-driven config model.
