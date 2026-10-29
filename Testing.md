# Testing

How to run and write WashData's tests, drive a real Home Assistant, and play cycles through a
mock smart plug. Release checks and the accuracy harnesses are on [[Developer-Tools]].

## Set up

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
```

`requirements-dev.txt` pins `pytest-homeassistant-custom-component`, which brings a matching Home
Assistant core and the pytest plugins; the file adds the rest the suite uses (hypothesis, filelock). The integration itself depends on NumPy only.

## Run the tests

| Command | What runs |
|---|---|
| `./run_tests.sh` | Fast suite (~30 s): panel JS syntax + render smoke, then every test not marked `slow` or `benchmark` |
| `./run_tests.sh --slow` | Only `slow` tests: real-data replays, stress simulations |
| `./run_tests.sh --e2e` | Playwright panel tests on chromium + mobile-chrome |
| `./run_tests.sh --e2e-min` | The same specs against the minified build |
| `./run_tests.sh --all` | Everything above (~13 min) |
| `./run_tests.sh --bench` | Nothing left to run: the work budgets in `tests/test_perf_budgets.py` are part of the fast suite |

- Extra arguments go to pytest: `./run_tests.sh -k cycle_detector`, `./run_tests.sh --slow -v -k verify_alignment`.
- The pytest modes run in parallel (pytest-xdist, one worker per core, at most 8). Add `--serial`
  for one process. A run that names test files stays serial.
- Plain `pytest tests/test_cycle_detector.py -v` works too. `pytest.ini` skips `slow` and
  `benchmark` by default; pass `-m ""` to include them.
- Each test may take 60 s; `slow` tests get 30 min.
- The slow replays read `cycle_data/`, which is gitignored and lives only on the maintainer's
  disk. Elsewhere those tests skip, and the run prints one line counting them.
- Syntax check only: `python3 -m compileall custom_components/ha_washdata tests/ -q`.

## Two tiers, and what each can prove

**The fast suite** is deterministic: frozen time, recorded traces, the detection, matching and
progress maths. But many modules build Home Assistant from `MagicMock()`, which accepts any service
call, so a payload Home Assistant rejects can pass every test. That shipped once: `title: None`
silently broke every "clear notification" while ten tests passed. Two guards close the gap:

- **The schema guard.** An autouse fixture in `tests/conftest.py` replays every service call a
  test recorded through Home Assistant's real schemas, so a bad payload fails the test. A call to a
  domain without a known schema fails too: add the real schema to `_schema_for` in conftest.
  Do not remove or weaken this guard. When you add a notification path, assert on the payload and
  let the guard check it.
- **No new MagicMock hass.** `tests/test_audit_testing_07_no_new_magicmock_hass.py` stops new
  `hass = MagicMock()` sites. In new tests use the real `hass` fixture (`setup_washdata_entry` in
  conftest, or `tests/real_manager.py`), or conftest's `mock_hass`.

**The test box** (`devtools/testbox/`) is a real Home Assistant in Docker (floating on `stable`)
with your working tree mounted in. Nothing is stubbed, and a notify platform records every
delivered payload. Use it when a mocked test cannot judge the change:

- setup, unload or migration ordering, or anything started from them
- a service call, notification payload or entity attribute that Home Assistant validates
- config-flow steps, storage migration, WebSocket handlers, entity wiring
- anything whose failure would be "it loads, but does nothing"

Skip it for pure maths or a panel string.

```bash
cd devtools/testbox
./up.sh --fresh                                   # ~40 s: container, owner user, token
./smoke.sh --export /path/to/washdata_export.json # ~12 min: one full cycle, then the checks
./check_notify_actions.sh                         # ~1 min: notification action buttons
./check_unload_confirm.sh                         # ~3 min: unload confirmation
./hactl.py ws ha_washdata/get_profiles entry_id=<id>
./down.sh                                         # stop; --wipe also deletes config/
```

`smoke.sh` needs an export with at least one stored cycle and its power trace (`--cycle N` picks
which); without `--export` it looks for the maintainer's private files. Time in the box is
compressed, so it proves behaviour, never minute accuracy, and some gates do not scale (the 30 min
dishwasher floor, `interrupted_min_seconds`, `profile_match_interval`). Read
`devtools/testbox/README.md` first. Say in the PR that the box ran and what it proved.

## Write a test

- **Bug fix:** add `tests/test_issue_<number>_<topic>.py` that reproduces the issue.
- **Mark it slow** if it replays `cycle_data/`, fans out over many cycles, boots a full Home
  Assistant and runs a whole cycle, or takes over ~1.5 s:

  ```python
  import pytest

  pytestmark = pytest.mark.slow  # whole file; or @pytest.mark.slow on one test
  ```

- **Panel change:** add or update the matching spec in `playwright-tests/tests/`.
- **Panel source change:** rebuild with `node devtools/build_panel.mjs` and commit the
  `.min.js` files and `build-manifest.json` with it (see [[Developer-Tools]]).

## Playwright E2E

```bash
./run_tests.sh --e2e                 # readable panel source (port 4567)
./run_tests.sh --e2e-min             # minified *.min.js, the files users download (port 4568)

cd playwright-tests
npx playwright test                  # all specs
npx playwright test tests/settings.spec.ts
npx playwright test --ui             # interactive
```

The test server and a mock WebSocket backend start on their own. `--e2e-min` refuses to run on a
stale minified build. Minifying is a real transform, so run both before a release.

## Mock MQTT plug

`devtools/mqtt_mock_socket.py` runs one or more fake smart plugs over MQTT. Each plays stored
cycles from a WashData export or diagnostics dump into your Home Assistant, so you can watch
detection, matching, notifications and the panel react. It does not measure accuracy; the eval
harnesses on [[Developer-Tools]] do.

### Start it

```bash
pip install paho-mqtt nicegui        # not in requirements-dev.txt
cp devtools/secrets.py.template devtools/priv_secrets.py   # set MQTT_HOST, MQTT_PORT, user, password

python3 devtools/mqtt_mock_socket.py --source path/to/washdata_export.json
```

Open `http://<host>:8081` (change with `--web-port` / `--web-host`) and press **Start**, or the
plug's Start button in Home Assistant. The web UI also picks or uploads the cycle file, adds plugs,
and plots what Home Assistant received against what the appliance drew. Settings are saved in
`devtools/mock_socket_config.json`.

To keep it running as a systemd service (needs root):

```bash
./run_mock.sh on        # install, enable at boot, start
./run_mock.sh off       # stop and disable
./run_mock.sh status
./run_mock.sh logs
```

`MOCK_WEB_HOST` and `MOCK_WEB_PORT` change the bind address and port.

### Time

The mock runs in real time and varies each run's length and power by up to 5%. `--speedup N`
exists, but WashData's timers count real seconds, so a compressed run means nothing unless the Home
Assistant side is compressed too; the tool prints which options to divide.

### Scenarios

Each scenario reproduces a failure WashData has had, sized from the device's own settings.

| Scenario | What happens | A correct WashData |
|---|---|---|
| `clean` | the cycle as recorded | one cycle, matched, stored once |
| `delay-start` | 30 min in the standby band first | starts with the program, not before |
| `soak` | a 0 W pause of Min Off Gap + 2 min mid-program | one cycle, not two |
| `dropout` | plug unavailable for 2 x Off Delay halfway through | the cycle survives the outage |
| `plug-pull` | power cut at 90% of the program | ends once; dishwashers with a confident match end fast |
| `standby-above-stop` | an hour of standby between the stop and start thresholds | ends via the standby finalize |
| `anti-crease` | 30 min of standby with a short tumble every ~5 min | one cycle; tumbles start nothing |
| `back-to-back` | two loads 1.5 x Min Off Gap apart | two cycles |
| `idle-blips` | 30 min idle with six spikes below the start gates | no cycle |

### Plug reporting modes

| Mode | When a reading reaches Home Assistant |
|---|---|
| `recorded` | at the trace's own report times; 0 W every 60 s while idle |
| `on-change` | on a change past 1 W or 5% (at most every 5 s), plus a resend after 5 min of silence |
| `silent` | on change only, no resend: at a steady draw only WashData's watchdog drives the detector |
| `poll-30s` | every 30 s, unchanged values included |

### Command line

```bash
python3 devtools/mqtt_mock_socket.py --list --source <export.json>     # scenarios, modes, programs
python3 devtools/mqtt_mock_socket.py --dry-run --source <export.json> --scenario soak --mode silent
python3 devtools/mqtt_mock_socket.py --headless --source <export.json> --play random \
    --scenario back-to-back --runs 3 --gap-min 20 --exit-after-min 30
```

`--dry-run` prints what a run would publish without MQTT. `--headless` skips the web UI and leaves
the saved settings alone. `--mqtt-host` / `--mqtt-port` override the broker.

### Entities

One MQTT device per plug (default **Mock Washer Socket**): Power, Energy, Relay (off cuts the
appliance's power and freezes its program, like WashData's pause-via-switch), Connected (off makes
the plug unavailable while the appliance runs), Program / Scenario / Reporting selects, Start and
Stop buttons.

### Check the result

Every finished run appends a line to `devtools/mock_socket_ledger.jsonl`: scenario, mode, the
cycles played, and the real start and end (UTC) of each. Compare it with the cycles WashData
stored: the same number, starting and ending near those times.

## Debug logging

In `configuration.yaml`, then restart Home Assistant:

```yaml
logger:
  default: info
  logs:
    custom_components.ha_washdata: debug
```

Or use **Enable debug logging** on the WashData integration page. Admins also get a **Logs**
button in the panel header that shows WashData's last 500 log records at the level you set.

To watch a cycle from the outside, listen in **Developer Tools > Events** for
`ha_washdata_cycle_started`, `ha_washdata_cycle_ended` and `ha_washdata_cycle_stalled`. Their
fields are on [[Notifications-and-Events]].
