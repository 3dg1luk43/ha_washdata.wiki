# WashData Testing Guide

**Updated:** October 2026

> The primary automated suite is the pytest **fast / slow / benchmark** split below
> (`./run_tests.sh`), which also runs a headless **panel render smoke test**
> (`devtools/panel_smoke.js`) before pytest. The MQTT mock-socket walkthroughs further
> down are for manual end-to-end verification against a running Home Assistant.

Note: Despite the name, WashData also works well for other appliances (e.g., dryers and dishwashers) as long as the power-draw cycle is reasonably predictable.

## Table of Contents

- [Quick Start](#quick-start)
- [Test Categories (fast / slow / benchmark)](#test-categories-fast--slow--benchmark)
- [Test 1: Cycle Duration Variance](#test-1-cycle-duration-variance)
- [Test 2: Progress Management](#test-2-progress-management-100--0)
- [Test 3: Learning Feedback System](#test-3-learning-feedback-system)
- [Test 4: Cycle Status Classification](#test-4-cycle-status-classification)
- [Test 5: Publish-on-Change Sockets](#test-5-publish-on-change-sockets)
- [Test 6: Profile Switching Verification](#test-6-profile-switching-verification)
- [Test 7: Data-Driven Verification (Real Data)](#test-7-data-driven-verification-real-data)
- [Test 8: Comprehensive Logic Verification](#test-8-comprehensive-logic-verification)
- [Test 9: Empty Profile Safety (Edge Case)](#test-9-empty-profile-safety-edge-case)
- [Mock Socket Reference](#mock-socket-reference)
- [Debugging](#debugging)

---

## Quick Start

### Prerequisites

```bash
# Install Home Assistant (if not already)
# ha_washdata integration installed in Home Assistant
# MQTT broker configured
# Optional: paho-mqtt + nicegui for the mock socket (not in requirements-dev.txt)
pip install paho-mqtt nicegui
```

### Running Tests

```bash
# Fast suite (default), skips slow tests (real-data replays)
./run_tests.sh

# Playwright E2E browser tests (panel UI across chromium + mobile-chrome)
./run_tests.sh --e2e

# Same E2E suite against the minified build (the bytes users download)
./run_tests.sh --e2e-min

# Everything (fast + slow + both E2E runs)
./run_tests.sh --all

# Run a single test file
./.venv/bin/pytest tests/test_cycle_detector.py -v

# Syntax check
python3 -m compileall custom_components/ha_washdata tests/ --quiet

# Start the mock MQTT plug (manual end-to-end; web UI on :8080)
python3 devtools/mqtt_mock_socket.py --source path/to/washdata_export.json
```

See [Test Categories](#test-categories-fast--slow--benchmark) for the full
suite and how to opt in to slow / benchmark / E2E runs.

---

## Test Categories (fast / slow / benchmark)

Tests are split into tiers so the dev loop stays fast. The Python tests use
pytest markers; the browser tests are a separate Playwright suite; the test box is
a real Home Assistant container. The default `./run_tests.sh` (and raw
`pytest tests/`) runs only the **fast** subset, well under a minute. The other
tiers are opt-in for releases and CI.

| Tier        | Marker / runner        | What it covers                                                              | Default? |
|-------------|------------------------|------------------------------------------------------------------------------|----------|
| **fast**    | (none)                 | Unit and integration tests with frozen time and mocked Home Assistant, issue reproducers, work budgets (`tests/test_perf_budgets.py`). An autouse guard in `tests/conftest.py` replays every recorded service call through Home Assistant's real schemas. Also runs the headless panel render smoke test. | ✅ runs  |
| **slow**    | `@pytest.mark.slow`    | Real-data replays from `cycle_data/` (maintainer-local, gitignored), stress simulations, full HA flow | ❌ `--slow` |
| **benchmark** | `@pytest.mark.benchmark` | Empty: no test carries this marker any more; `--bench` only prints a note. Performance is guarded by the work budgets in the fast tier. | ❌ `--bench` |
| **e2e**     | Playwright (`playwright-tests/`) | Full panel UI across chromium + mobile-chrome, against the readable panel source. Required for any panel change. | ❌ `--e2e` |
| **e2e-min** | Playwright, `PANEL_BUILD=min` | The same specs against the minified `*.min.js` (what users download). Fails if the build is stale. | ❌ `--e2e-min` |
| **test box** | `devtools/testbox/` (Docker) | A real Home Assistant with the working tree mounted: config flow, storage migration, WS API, entity wiring, notification delivery. Timing is compressed, so it proves behaviour, not minute accuracy. See `devtools/testbox/README.md`. | ❌ manual |

Run the browser suite with `./run_tests.sh --e2e`, or directly:
`cd playwright-tests && npx playwright test` (single spec:
`npx playwright test tests/settings.spec.ts`; interactive: `npx playwright test --ui`).
The test server (`serve.mjs`) and the WS mock start automatically. When you add
or change a panel feature, add or update the matching spec in `playwright-tests/tests/`.

### Running each category

```bash
./run_tests.sh              # Fast suite only (default)
./run_tests.sh --slow       # Only slow tests (real-data replays, stress sims)
./run_tests.sh --e2e        # Playwright E2E against the readable panel source
./run_tests.sh --e2e-min    # Playwright E2E against the minified build
./run_tests.sh --all        # Everything (fast + slow + both E2E runs)

# Pass extra pytest args after the mode keyword:
./run_tests.sh --slow -v -k verify_alignment
./run_tests.sh -k cycle_detector            # fast subset, filtered

# Real Home Assistant (see devtools/testbox/README.md first)
cd devtools/testbox && ./up.sh --fresh && ./smoke.sh
```

The default-skip filter lives in `pytest.ini` (`addopts = -m "not slow and not benchmark"`).
Raw `pytest tests/` honors it too; pass `-m ""` to override.

### What goes where

A test should be marked `slow` if it:
- loads files from `cycle_data/` (replays real appliance traces, ~hundreds of MB)
- runs a parametrized fan-out over many cycles
- boots the full Home Assistant fixture and synthesizes a complete cycle
- takes more than ~1.5 seconds in isolation

Add the marker at module level for whole files:

```python
import pytest

pytestmark = pytest.mark.slow
```

...or per test for mixed files:

```python
@pytest.mark.slow
def test_replays_every_cycle():
    ...
```

### Currently-marked files

The list changes often, so query it instead of keeping a copy here:

```bash
grep -rl "mark.slow" tests/
```

---

## Test 1: Cycle Duration Variance

### Goal

Verify that the system correctly handles realistic cycle time variance.

### Test Setup

1. **Start the mock socket with a cycle source** (a WashData export or diagnostics
   dump; its completed cycles with a power trace become the templates):

```bash
cd /root/ha_washdata
python3 devtools/mqtt_mock_socket.py --mqtt-host <broker> --cycle-source path/to/washdata_export.json
```

2. **Set the variance in the web UI** (`http://localhost:8080`, **Simulation
   Parameters**): set **Variability** to `0.05`, then press **START**. Variability
   stretches or compresses each of 5 cycle segments by a random factor in
   `1 +/- variability` (stored default 0.2). There is no `--variability` flag.

3. **Expected output** (console and the web UI log):

```
Synthesizing cycle from: <profile name>
Playing <N> samples (~<S>s wall time, profile: <profile name>)
Cycle Completed: <profile name> (took <S>s)
```

### Verification

1. **Compare durations:** the sample count in the `Playing ...` line and the
   session history vary from run to run with Variability.

2. **Check cycle durations in Home Assistant logs:**

```bash
grep -i "cycle_duration" /path/to/ha/logs/home-assistant.log
```

3. **Create profiles and verify matching:** run the same program several times
   and check it keeps matching the same profile (panel Cycles tab, or the
   matched-program sensor).

### Expected Results

| Scenario | Expected Behavior |
|----------|-------------------|
| Same program, +10% variance | Matches profile (confidence ~0.7+) |
| Same program, -10% variance | Matches profile (confidence ~0.7+) |
| Different program | Rejected or low confidence |
| Duration outside 0.10x-1.8x of the profile | Rejected by the Stage-1 duration gate |

### Troubleshooting

**Problem:** No readings arrive in Home Assistant

```bash
# Check the mock socket is publishing (discovery prefix "homeassistant" by default):
mosquitto_sub -h <broker> -t "homeassistant/sensor/mock_washer_power_power/state"
# Should see power values changing
```

**Problem:** Cycles not matching despite variance

```bash
# Variance is handled in several places:
# 1. Mock socket: Variability (web UI)
# 2. Profile matching: Stage-1 duration gate (profile_match_min/max_duration_ratio, 0.10-1.8)
# 3. Shape matching: composite similarity score (must reach profile_match_threshold)
grep -n "MATCH_\|DURATION_RATIO" custom_components/ha_washdata/const.py
```

---

## Test 2: Progress Management (100% → 0%)

### Goal

Verify progress correctly shows 100% at completion and resets to 0% after idle.

### Test 2A: Progress to 100% on Completion

1. **Start a cycle:**

```yaml
service: mqtt.publish
data:
  topic: home/laundry/power
  payload: "100"  # High power = cycle running
```

Or use mock socket:

```bash
python3 devtools/mqtt_mock_socket.py --mqtt-host <broker> --cycle-source path/to/washdata_export.json
# Web UI (:8080): pick a short program under "Imported Cycle Registry" (Play Next), then START
```

2. **Monitor progress entity:**

```yaml
# In Home Assistant Developer Tools → States

sensor.washer_progress: "0"   # Initial
sensor.washer_progress: "25"  # Mid-cycle
sensor.washer_progress: "50"  # Mid-cycle
sensor.washer_progress: "75"  # Near completion
sensor.washer_progress: "100" # CYCLE COMPLETE
```

3. **Check logs:**

```bash
grep "Updated estimates: progress" home-assistant.log
# Should see: progress increasing from 0-100%
```

### Test 2B: Progress Reset After the Reset Delay (default 30 min)

1. **Let cycle complete (progress → 100%)**

2. **Note the time when progress reaches 100%**

3. **Wait for the Progress Reset Delay (default 30 min) with no new cycle**

4. **Check progress entity:**

```yaml
# Immediately after cycle complete
sensor.washer_progress: "100"

# After the reset delay (default 30 min / 1800s) idle
sensor.washer_progress: "0"
```

5. **Check logs for reset confirmation:**

```bash
grep "Progress reset\|Starting progress reset" home-assistant.log

# Expected output:
# [DEBUG] Starting progress reset timer (will reset after 1800s (the configurable Progress Reset Delay; default 30 min))
# [DEBUG] Progress reset: cycle idle for 1800.0s (threshold: 1800s)
```

### Test 2C: Quick Restart Cancels Reset

1. **Run cycle to completion (progress → 100%)**

2. **Wait a short time (before the reset delay elapses)**

3. **Start a new cycle within the reset window**

4. **Verify progress resets to 0% immediately:**

```yaml
# Before new cycle
sensor.washer_progress: "100"

# Immediately after new cycle starts
sensor.washer_progress: "0"

# New cycle progress begins (0-100%)
sensor.washer_progress: "15"
sensor.washer_progress: "30"
```

5. **Check logs for reset cancellation:**

```bash
grep "Washer state changed.*running\|Stopping progress reset" home-assistant.log

# Expected:
# [DEBUG] Stopping progress reset timer (new cycle started)
```

### Progress State Flow Reference

```
State Transitions:
─────────────────

Initial State:
  sensor.washer_progress: "0"

During Cycle:
  sensor.washer_progress: 0 → 100 (as cycle runs)

Cycle Complete:
  sensor.washer_progress: 100 (held for the reset delay, default 30 min)

After Idle (no new cycle):
  sensor.washer_progress: 0 (auto-reset)

Or: New Cycle (within the reset window):
  sensor.washer_progress: 0 (immediate reset)
  → Cycle resumes from 0
```

---

## Test 3: Learning Feedback System

### Goal

Verify feedback requests are emitted and accepted correctly; learning updates profiles.

### Test 3A: Verify Feedback Request Event

1. **Create a test profile:**

```yaml
# Via Home Assistant Services:

# First, run a cycle and let it complete
# Then create a profile:

service: ha_washdata.label_cycle
data:
  device_id: washer_device_id
  cycle_id: recent_cycle_id
  profile_name: "Test Profile 60C"
```

2. **Run another cycle to create data:**

```bash
python3 devtools/mqtt_mock_socket.py --mqtt-host <broker> --cycle-source path/to/washdata_export.json
# Web UI (:8080): press START (or send ON to the Mock Washer Start switch)
```

3. **Monitor Home Assistant events:**

```yaml
# Developer Tools → Events

# Listen for: ha_washdata_feedback_requested

# You should receive event with:
{
  "event_type": "ha_washdata_feedback_requested",
  "data": {
    "cycle_id": "abc123xyz",
    "detected_profile": "Test Profile 60C",
    "confidence": 0.75,
    "estimated_duration": 60,
    "actual_duration": 62,
    "is_close_match": true,
    "created_at": "2025-12-17T15:30:00+00:00"
  }
}
```

4. **Check logs for feedback request:**

```bash
grep "Feedback requested\|request_cycle_verification" home-assistant.log

# Expected:
# [INFO] Feedback requested for cycle abc123: profile='60°C Cotton' 
#        (conf=0.75), est=60min, actual=62min (103.3%) - is_close=True
```

### Test 3B: Submit Confirmation Feedback

1. **Get cycle_id from previous test (or logs)**

2. **Call submit feedback service:**

```yaml
service: ha_washdata.submit_cycle_feedback
data:
  entry_id: "integration_entry_id"
  cycle_id: "abc123xyz"
  user_confirmed: true
  notes: "Detected correctly!"
```

3. **Verify service response:**

```yaml
# Service call should succeed (no errors)
# Check Home Assistant notifications for confirmation
```

4. **Check logs:**

```bash
grep "Cycle feedback submitted\|user_confirmed.*true" home-assistant.log

# Expected:
# [INFO] Cycle feedback submitted for cycle_id abc123xyz
#        user_confirmed=True, original_profile='60°C Cotton'
```

5. **Verify cycle marked:**

```yaml
# In diagnostics/storage:
# Cycle should have flag: feedback_corrected: true
```

### Test 3C: Submit Correction Feedback

1. **Get cycle_id (from feedback event or logs)**

2. **Call service with correction:**

```yaml
service: ha_washdata.submit_cycle_feedback
data:
  entry_id: "integration_entry_id"
  cycle_id: "abc123xyz"
  user_confirmed: false
  corrected_profile: "40°C Delicate"
  corrected_duration: 3300  # seconds (55 minutes)
  notes: "Wrong program - actually a delicate cycle"
```

3. **Verify correction:**

```bash
grep "Applying correction learning\|avg_duration" home-assistant.log

# Expected:
# [INFO] Applying correction learning for profile '40°C Delicate'
#        Old duration: 2700s, Correction: 3300s
#        Profile stats recomputed from labelled cycles (no EWMA): re-labels the cycle, then rebuilds the envelope and avg/min/max from the profile's cycles
```

4. **Verify profile was updated:**

```yaml
# Future cycles use the recomputed avg_duration (robust median over labelled cycles)
# Matching then uses the recomputed avg within the Stage-1 duration gate (0.10x-1.8x by default)
```

### Test 3D: Verify Learning Stats

1. **After several feedback submissions:**

```yaml
# Check learning statistics programmatically:

# Via HA integration (if exposed):
sensor.washdata_learning_stats: 
  total_feedback: 5
  confirmations: 3
  corrections: 2
  pending: 0
```

2. **Get pending feedback:**

```yaml
# Via Developer Tools / Python script:
# manager.learning_manager.get_pending_feedback()
# Should return cycles awaiting user input
```

3. **Get feedback history:**

```yaml
# Via Developer Tools / Python script:
# manager.learning_manager.get_feedback_history(limit=10)
# Should return recent feedback records
```

### Test 3E: Learning Impact Verification

1. **Create profile from cycle with unknown duration**

2. **Submit corrected feedback (different duration)**

3. **Run another cycle with original detected program**

4. **Verify:**
   - Profile avg_duration updated
   - Time remaining shows corrected duration
   - Confidence remains high (learned profile)

---

## Test 4: Cycle Status Classification

### Goal

Verify that natural finishes show ✓ (completed or force_stopped) and abnormal endings show ✗ (interrupted).

### Steps

1. Normal completion (✓ completed):
  - Run a normal cycle with the mock socket and let it finish.
  - Verify status in logs/diagnostics shows `status: completed`.

2. Watchdog finish while low-power waiting (✓ force_stopped):
  - Stop mock publishing right after entering low-power wait phase.
  - Ensure no updates for ≥ `off_delay`; the manager will call `force_end()`.
  - Verify status shows `status: force_stopped` (treated as ✓ in UI).

3. Interrupted (✗ interrupted):
  - Start a cycle, then abruptly cut power to 0W early (e.g., after ~60s).
  - With the mock socket: press STOP mid-cycle (it publishes 0 W).
  - Verify status shows `status: interrupted`.

### Verify

```bash
grep -i "status:\|force_end\|interrupted" /config/home-assistant.log
```

Expected lines:
- `status: completed` or `status: force_stopped` for ✓ cases
- `status: interrupted` for abnormal endings

---

## Test 5: Publish-on-Change Sockets

### Goal

Validate watchdog behavior with devices that publish every ~60s and pause when values are steady.

### Steps

1. Configure `no_update_active_timeout` (e.g., 600s) in Options.
2. Run a cycle and simulate 60s publishing intervals (`--sample 60`).
3. During an active phase, pause updates for < `no_update_active_timeout` (e.g., 5 minutes when timeout is 10 minutes).
4. Confirm the cycle is NOT force-ended while power is still high.
5. Enter low-power wait and pause updates for ≥ `off_delay`; confirm the cycle is completed (✓) even without new publishes.

### Verify

```bash
grep -i "watchdog\|no_update_active_timeout\|low-power wait" /config/home-assistant.log
```

Expected behavior:
- Active but no updates < timeout → no force-end.
- Low-power wait ≥ off_delay without updates → natural completion (✓).

---

## Test 6: Profile Switching Verification

### Goal
Verify the system correctly switches profiles when a better match is found mid-cycle (e.g. initial match was weak, then strong match appears).

### Steps
1.  **Start Cycle**: Begin a cycle that looks like Profile A initially.
2.  **Verify A**: Check `sensor.<name>_program` is "Profile A".
3.  **Change Pattern**: Emit data that strongly matches Profile B (e.g., specific spin pattern).
4.  **Verify Switch**: 
    - Check logs for "Switching to profile 'Profile B' (reason: high_confidence_override)".
    - Verify `sensor.<name>_program` changes to "Profile B".

---

## Test 7: Data-Driven Verification (Real Data)

### Goal
Verify the integration robustness against real-world data anomalies (sampling gaps, noise) using recorded traces from actual appliances.

### How to Run
The repository includes a dedicated test suite `tests/test_real_data.py` that replays CSV/JSON data files through the `CycleDetector` state machine.

```bash
# Run the data-driven test suite
pytest tests/test_real_data.py -v
```

### Data Sources
- `cycle_data/dishwasher-power.csv` (Dishwasher drying phase logic)
- `cycle_data/real-washing-machine.json` (Real washing machine trace)
- `cycle_data/test-mock-socket.json` (High-frequency mock data)

### What it Verifies
1. **Phase Detection**: Correctly identifies "Drying" phases even with 0W power gaps.
2. **Cycle Consistency**: Ensures varying sampling rates don't cause fragmented cycles.
3. **High-Frequency Stability**: Verifies 2s sampling rate doesn't overwhelm the detector.

To add your own data, export a cycle JSON and add a new test case in `tests/test_real_data.py`.

---

## Test 8: Comprehensive Logic Verification

### Goal
Verify the internal logic of the `WashDataManager` regarding profile switching, unmatching, and time prediction without needing a full-blown simulation. This runs a granular suite of scenario-based unit tests.

### How to Run
```bash
pytest tests/test_logic_comprehensive.py -v
```

### Scenarios Covered
1. **Initial Match**: "detecting..." -> Matched Profile.
2. **Strong Override**: Switching to a significantly better match mid-cycle.
3. **Weak Improvement**: Ignoring marginal confidence gains to prevent thrashing.
4. **Unmatching**: Reverting to "detecting..." when confidence collapses (drastic change).
5. **Variance Locking**: FREEZING the time estimate during high-variance phases (e.g., heating).
6. **Normal Prediction**: Updating estimates smoothly during low-variance phases.

---

## Test 9: Empty Profile Safety (Edge Case)

### Goal
Verify that the maintenance cleanup logic does NOT delete "Empty Profiles" (created by the user but not yet trained with a cycle), which was a previously fixed bug.

### How to Run
```bash
pytest tests/test_empty_profile_deletion.py -v
```

### Expected Result
- **Passed**: The test confirms empty profiles are preserved while broken references are deleted.

---

## Mock Socket Reference

`devtools/mqtt_mock_socket.py` runs one or more mock smart plugs over MQTT. Each plug plays
stored cycles from a WashData export or diagnostics dump into your Home Assistant, so you
can watch detection, matching, notifications and the panel react to a real cycle. It does
not measure accuracy: the `devtools/*_eval.py` harnesses do that.

It keeps three things apart:

- **The appliance**: a stored cycle, played as recorded. Each run is re-timed and re-scaled
  as a whole (±5% by default), so it is not a byte-identical copy of a cycle WashData has
  already seen.
- **The scenario**: what happens around the cycle. Each one reproduces a failure the
  integration has had, sized from that device's own settings.
- **The plug's reporting**: when a reading actually reaches Home Assistant.

### Quick Start

```bash
cd /root/ha_washdata
pip install paho-mqtt nicegui   # not in requirements-dev.txt

python3 devtools/mqtt_mock_socket.py --source path/to/washdata_export.json
# Open http://localhost:8080 and press Start (or press the plug's Start button in HA)
```

The broker comes from `devtools/priv_secrets.py` (`MQTT_HOST`, `MQTT_PORT`,
`MQTT_USERNAME`, `MQTT_PASSWORD`, optionally `MQTT_DISCOVERY_PREFIX`, `MQTT_USE_TLS`),
overridable with `--mqtt-host` / `--mqtt-port`. Plug settings are saved in
`devtools/mock_socket_config.json`.

### Scenarios

| Scenario | What happens | A correct WashData |
|----------|--------------|--------------------|
| `clean` | the cycle as recorded | one cycle, matched, stored once |
| `delay-start` | 30 min in the standby band first | starts with the programme, not before |
| `soak` | a 0 W pause of min_off_gap + 2 min inside the programme | one cycle (two is the soak split) |
| `dropout` | the plug is unavailable for 2 x off_delay halfway through | the cycle survives the outage |
| `plug-pull` | power cut at 90% of the programme | ends once; dishwashers with a confident match end fast |
| `standby-above-stop` | an hour of standby between the stop and start thresholds | ends via the standby-band finalize |
| `anti-crease` | 30 min of standby with a short tumble every ~5 min | one cycle; the tumbles start nothing |
| `back-to-back` | two loads 1.5 x min_off_gap apart | two cycles |
| `idle-blips` | 30 min idle with six spikes below the start gates | no cycle |

### Plug reporting modes

| Mode | Behaviour |
|------|-----------|
| `recorded` | at the trace's own report times, which is what HA saw from the real plug; 0 W every 60 s while idle |
| `on-change` | a change past 1 W or 5% (at most every 5 s), plus a heartbeat after 5 min of silence |
| `silent` | on change only, no heartbeat: at a steady draw nothing reaches HA, so only WashData's watchdog drives the detector |
| `poll-30s` | every 30 s, unchanged values included |

### Time

The default is real time. `--speedup N` exists, but every WashData timer counts real
seconds, so a compressed run means nothing until the Home Assistant side is compressed
too. The tool prints the exact options to divide and what never scales (the dishwasher
30 min floor, the 10 min standby window, short gaps between loads).

### Command line

```bash
python3 devtools/mqtt_mock_socket.py --list --source <export.json>      # scenarios, modes, programmes
python3 devtools/mqtt_mock_socket.py --dry-run --source <export.json> --scenario soak --mode silent
python3 devtools/mqtt_mock_socket.py --headless --source <export.json> --play random \
    --scenario back-to-back --runs 3 --gap-min 20 --exit-after-min 30
```

`--dry-run` prints what a run would publish without touching MQTT. `--headless` runs
without the web UI and does not change the saved settings.

### MQTT entities

One device per plug (the default is **Mock Washer Socket**):

| Entity | Purpose |
|--------|---------|
| Power (W), Energy (kWh) | what WashData reads; energy is integrated from the true draw |
| Relay | off cuts the appliance's power and freezes its programme, which is what WashData's pause-via-switch option does |
| Connected | off takes the plug off the network: HA sees it unavailable while the appliance runs |
| Program, Scenario, Reporting | selects for the next run |
| Start, Stop | buttons |

State lives under `washdata_mock/<plug id>/`. Killing the mock marks every plug
unavailable (MQTT last will). The power sensor and relay keep their pre-0.5.8 unique ids,
so a WashData device already pointed at the mock's power sensor keeps working.

### The ledger

Every finished run appends a line to `devtools/mock_socket_ledger.jsonl`: the scenario,
the plug mode, the cycles played, and the real start and end (UTC) of each cycle the
appliance ran. Compare it with the cycles WashData stored to see whether it got the run
right.

### What to Verify

1. **Cycle Detection**
   - Binary sensor `running` matches the active cycle
   - The stored cycles match the ledger: as many as it lists, starting and ending near
     its times (not early, not hanging)

2. **Integration State**
   - The matched-program sensor shows the detected program
   - Time remaining updates while running
   - Progress shows 0-100%
   - No "unknown" state thrashing

---

## Debugging

### Enable Debug Logging

In Home Assistant `configuration.yaml`:

```yaml
logger:
  default: info
  logs:
    custom_components.ha_washdata: debug
```

Then restart Home Assistant:

```yaml
service: homeassistant.restart
```

### Check Logs

```bash
# Watch live logs
tail -f /config/home-assistant.log | grep ha_washdata

# Search for specific events
grep "Matched profile\|Feedback requested\|Progress reset" /config/home-assistant.log

# Count occurrences
grep -c "Cycle complete" /config/home-assistant.log
```

### Common Issues

**Issue:** Progress not updating

```bash
# Check if power readings are coming in
grep "Power.*changed\|_async_power_changed" home-assistant.log

# Check cycle detector state
grep "STATE_RUNNING\|STATE_OFF" home-assistant.log

# Verify min_power setting
grep "min_power\|Configuration" home-assistant.log
```

**Issue:** Feedback event not emitted

```bash
# Check confidence threshold
grep "confidence\|Feedback requested\|High" home-assistant.log

# Verify match was found
grep "Matched profile" home-assistant.log

# Check event system
service: ha_washdata.label_cycle  # Manually trigger
```

**Issue:** Learning not applied

```bash
# Verify feedback was received
grep "Cycle feedback submitted" home-assistant.log

# Check correction learning
grep "Applying correction learning" home-assistant.log

# Verify storage was updated
grep "async_save\|Store updated" home-assistant.log
```

### Performance Monitoring

```bash
# Check cycle detection performance
grep "process_reading\|state change" home-assistant.log | wc -l
# Should be ~1 per 2.5 seconds

# Check profile matching load
grep "_update_estimates" home-assistant.log | wc -l
# Should be ~1 every 5 minutes per cycle

# Check event emission rate
grep "ha_washdata_cycle_started\|ha_washdata_cycle_ended" home-assistant.log | wc -l
# Should be 1 per cycle
```

### Unit Tests

```bash
# Run fast suite (default, ~30s)
cd /root/ha_washdata
./run_tests.sh

# Run everything (fast + slow + both E2E runs)
./run_tests.sh --all

# Run specific test
./.venv/bin/pytest tests/test_cycle_detector.py::TestCycleDetector::test_state_machine -v

# Run with coverage (fast suite)
./.venv/bin/pytest tests/ --cov=custom_components/ha_washdata
```

See [Test Categories](#test-categories-fast--slow--benchmark) for the
fast/slow/benchmark split.

---

## Test Checklist

### Before Deployment

- [ ] Syntax: `python3 -m py_compile custom_components/ha_washdata/*.py`
- [ ] Mock socket: `python3 devtools/mqtt_mock_socket.py --mqtt-host <broker> --cycle-source <export.json>`, one cycle run from the web UI
- [ ] Progress reaches 100% on cycle completion
- [ ] Progress resets to 0% after the reset delay (default 30 min) idle
- [ ] Quick restart cancels reset timer
- [ ] Feedback request event emitted
- [ ] Submit feedback service works
- [ ] Learning updates profiles

### After Deployment

- [ ] Integration loads without errors
- [ ] Entities appear in Home Assistant
- [ ] Power sensor readings updating
- [ ] Cycles detected correctly
- [ ] Progress tracking works
- [ ] Events visible in event log
- [ ] Learning system responding

### Real-World Testing

- [ ] Run multiple cycles of different programs
- [ ] Verify profiles created and matched
- [ ] Collect user feedback on detection accuracy
- [ ] Monitor logs for errors or warnings
- [ ] Check storage file (profiles) for updates
- [ ] Test with real power measurements (not mock)

---

## Support

For issues or questions:

1. Check debug logs: `configuration.yaml` with debug level
2. Review IMPLEMENTATION.md for architecture
3. Search for error messages in logs
4. Test with mock socket to isolate issue

