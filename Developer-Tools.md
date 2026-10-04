# Development Tools

Note: Some examples use "washer" in topic/entity names, but the same tooling applies to other predictable-cycle appliances (e.g., dryers and dishwashers).

**See [Testing](https://github.com/3dg1luk43/ha_washdata/wiki/Testing) for comprehensive documentation.**

All testing and mock socket documentation has been consolidated into [Testing](https://github.com/3dg1luk43/ha_washdata/wiki/Testing):

- Mock socket reference & parameters
- Testing procedures
- Debugging guide

## Quick Start

```bash
cd /root/ha_washdata
pip install paho-mqtt nicegui
python3 devtools/mqtt_mock_socket.py --mqtt-host <broker> --cycle-source path/to/washdata_export.json
```

Open the web UI on `http://localhost:8080` (`--web-port` to change) and press **START**,
or from another terminal:
```bash
mosquitto_pub -h <broker> -t homeassistant/switch/mock_washer_power/set -m ON
```

The only flags are `--web-port`, `--mqtt-host`, `--mqtt-port` and `--cycle-source`;
speedup, variability and the other simulation parameters are set in the web UI.
See [https://github.com/3dg1luk43/ha_washdata/wiki/Testing#mock-socket-reference](https://github.com/3dg1luk43/ha_washdata/wiki/Testing#mock-socket-reference) for full documentation.

---

## Releasing (`release_check.sh`)

The panel is a **generated** artifact. `custom_components/ha_washdata/www/ha-washdata-panel.js`
is the source of truth; `devtools/build_panel.mjs` minifies it into
`ha-washdata-panel.min.js` and records the source hashes in `build-manifest.json`.
`frontend.py` serves the minified file **only** while the recorded hash still matches the
source on disk, so a forgotten rebuild degrades to the larger readable file rather than
serving stale code.

That fails safe, but it does not fail *loudly*: a release built from a stale bundle
silently loses the ~32% size win for every user. `devtools/release_check.sh` is the gate.

```bash
# Verify everything a release needs (this is also what CI runs)
devtools/release_check.sh

# Regenerate the artifacts instead of just failing on them
devtools/release_check.sh --fix

# Add the slow suite, the E2E suite, and E2E against the minified bundle
devtools/release_check.sh --full

# Also require the tag to agree with manifest.json
devtools/release_check.sh --tag v0.5.5
```

It exits with the number of failed checks, and every failure prints the command that
fixes it. What it checks:

| Check | Why it matters |
|---|---|
| `*.min.js` + `build-manifest.json` match their sources | Also enforced by `tests/test_panel_build.py` and the CI `generated-artifacts` job; this is the local pre-tag copy of that gate. The runtime only ever falls back to the bigger file, so nothing *breaks* to tell you |
| `ws-types.d.ts` + `docs/WS_API.md` match `ws_schema.py` | Generated from the schema; drift means the published contract is wrong |
| `manifest.json` version == top `CHANGELOG.md` heading (== `--tag`) | The version HACS reports, the version humans read, and the version GitHub publishes are three separate strings |
| `strings.json` == `translations/en.json` | Project invariant for the HA key namespace |
| Every shipped `.json` parses | One malformed translation file breaks startup for that locale |
| No leading/trailing whitespace in translation values | Home Assistant's own validator rejects it |
| Python compiles, panel + card JS parse, panel render smoke | A backtick in panel CSS blanks the panel at runtime and only the smoke test sees it |
| Fast pytest suite (`--full` adds slow + E2E) | |
| The build artifacts are **tracked by git** | They are served to users, so an untracked artifact never ships at all |

### Release procedure

1. Bump `custom_components/ha_washdata/manifest.json` `version` to match the new
   `## <version>` heading in `CHANGELOG.md`. Do this first: every run of the script
   checks the two against each other, so doing it later means step 2 reports a version
   failure you already know about.
2. `devtools/release_check.sh --fix` - rebuilds the bundles and regenerates the WS artifacts.
3. `devtools/release_check.sh --full --tag <version>` - must exit 0.
4. Commit **including** `www/*.min.js` and `www/build-manifest.json`. They are build
   outputs but they are the files users download, so they are committed deliberately.
5. Tag and push. The **Release Preflight** workflow re-runs the same checks against the
   tag, so a mismatch is caught even if step 3 was skipped.

### CI

- **Tests** (`.github/workflows/tests.yml`) runs on every push and PR: the fast pytest
  suite, the generated-artifact checks, the panel smoke test, and the E2E suite both
  against the readable source *and* against the minified bundle. The second E2E run is
  not redundant - a minifier that renamed something the panel reaches by name would pass
  every other check.
- **Release Preflight** (`.github/workflows/release_preflight.yml`) runs on a pushed tag
  and enforces the version agreement that only exists at release time.

Slow tests are deliberately **not** in CI: they replay real traces from `cycle_data/`,
which is gitignored and therefore absent on a runner. Run them locally
(`./run_tests.sh --slow`) or via `release_check.sh --full`.

---

## Diagnostic Analyser (`analyze_diag.py`)

Shows what the **shipped suggestion engine** would propose for one WashData export or
diagnostics dump, offline. It builds the device's real manager from the file's own settings,
rebuilds the program envelopes with the current code, runs every suggestion pass and shows
what the Settings tab would list. It has no heuristics of its own (until 0.5.8 it carried a
drifted copy of the suggestion formulas).

### Usage

```bash
# From the repository root with the venv activated:
source .venv/bin/activate

python3 devtools/analyze_diag.py path/to/diagnostics_export.json
python3 devtools/analyze_diag.py                      # prompts for the file
python3 devtools/analyze_diag.py --no-color export.json
python3 devtools/analyze_diag.py export.json --json out.json
```

### What it produces

Per suggestible setting: the value the device runs with (its option, else the device
default), what the engine proposes now, the suggestion stored in the file, and the engine's
reason. Then a per-program cycle summary. Suggestions the Settings tab would hide (muted, or
equal to what the device already runs) are left out, as in the panel.

The cadence model is rebuilt from the stored traces, which is the one approximation.

### How to get a diagnostic export

1. In Home Assistant go to **Settings → Devices & Services → WashData**.
2. Click the three-dot menu on the device card and choose **Download Diagnostics**.
3. Pass the downloaded `.json` file to `analyze_diag.py`.

---

## Evaluation harnesses

Committed harnesses that tuning and accuracy claims rest on. Run from the repo root.
Except `docs_check.py`, they replay the maintainer-local `cycle_data/` corpus
(gitignored), so they cannot run on a fresh clone. `--help` (or the module docstring
where a script takes no arguments) has the detail.

| Command | What it measures |
|---------|------------------|
| `python3 devtools/eval.py run --mode fast` | Leave-one-cycle-out evaluation of the shipped matcher (`--mode full` for every scorable fold) |
| `python3 devtools/eval.py compare BASE.json NEW.json` | Paired comparison of two `run` results |
| `python3 devtools/end_gate_eval.py --loo --all-formats` | What the fallback end gate costs and saves on real traces: end lag, early ends, splits (`--loo`: leave-one-out; `--all-formats`: diagnostics dumps too) |
| `python3 devtools/eta_eval.py` | The live ETA on real traces: when it first appears and how wrong it is |
| `python3 devtools/energy_projection_eval.py` | Accuracy of the live projected-energy figure, leave-one-out |
| `python3 devtools/decisive_margin_eval.py` | How often the mid-cycle decisive-margin bypass fires with no runner-up |
| `python3 devtools/min_off_gap_eval.py` | Splits and merges for each candidate `min_off_gap` statistic (replays unmatched) |
| `python3 devtools/playground_parity_eval.py` | Whether a Playground replay decides what the live integration decides (`--mode replay` or `--mode match`) |
| `python3 devtools/suggestion_loop_eval.py` | Iterates "Apply all" on every corpus device: fixed point, oscillation or ladder |
| `python3 devtools/terminal_drop_plugpull_eval.py` | Synthetic plug-pull: how fast the terminal-drop finalize closes a cut cycle |
| `python3 devtools/margin_display_fit.py RESULT.json` | Fits the Status card's "~N% sure" figure from the live match margin (input: an `eval.py` result) |
| `python3 devtools/docs_check.py` | Docs consistency check: symbol anchors, constant values, register ids, em dash ratchet, deep-dive identifiers |
