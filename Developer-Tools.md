# Developer Tools

Scripts in `devtools/` for building, checking and releasing WashData, and the harnesses that
measure its accuracy. Run them from the repo root. Tests, the real-HA test box and the mock MQTT
plug are on [[Testing]].

## Generated files

Never hand-edit these. Regenerate them and commit them in the same commit as their source.

| Command | Produces | Check only |
|---|---|---|
| `node devtools/build_panel.mjs` | `www/ha-washdata-panel.min.js`, `www/ha-washdata-card.min.js`, `www/build-manifest.json` | `--check` |
| `python3 devtools/generate_ws_types.py` | `www/ws-types.d.ts`, `docs/WS_API.md` (from `ws_schema.py`) | `--check` |

- Run `build_panel.mjs` after every edit to `www/*.js`. Its dependencies install once with
  `npm ci --prefix devtools`.
- The `.min.js` files are what users download. `frontend.py` serves one only while the source hash
  recorded in `build-manifest.json` matches the file on disk, so a forgotten rebuild serves the
  larger readable file instead of stale code.
- `./devtools/install_hooks.sh` installs a pre-commit hook that rejects a commit whose **staged**
  bundles do not match the staged source (the usual miss: rebuilt, but only the source committed).
  `git commit --no-verify` skips it.
- `devtools/` is an ES module package: a new CommonJS script there must end in `.cjs`.

## Other checks

| Command | What it does |
|---|---|
| `python3 devtools/docs_check.py` | Checks hand-written docs against the code: `file.py:symbol` anchors, quoted constant values, migration version ranges, em dash count. Only failures not in `devtools/docs_check_baseline.json` fail; `--update-baseline` rewrites it. Stdlib only, under a second |
| `python3 devtools/sync_translations.py` | Removes HA-layer translation keys that `strings.json` no longer has. Structure only, never translates, does not touch panel translations |
| `devtools/verify.sh` | The whole verification on one shared core budget. `quick` (default): generated files, docs check, fast suite, E2E. `full`: adds the slow suite, minified E2E, `release_check.sh`, the end-gate and matcher gates. `--box` adds the test box, `--dry-run` shows the plan |

## Release check (`release_check.sh`)

```bash
devtools/release_check.sh                    # verify only (what CI runs on a tag)
devtools/release_check.sh --fix              # regenerate the artifacts instead of failing
devtools/release_check.sh --full             # also the slow suite and both E2E runs
devtools/release_check.sh --tag v0.5.8       # also require the tag to match manifest.json
devtools/release_check.sh --skip-tests       # every check except the test suites
```

It exits with the number of failed checks, and each failure prints the command that fixes it.

| Area | Checks |
|---|---|
| Build artifacts | panel and card bundles current; WS types and `docs/WS_API.md` current; docs check passes; matcher baseline current (warning only) |
| Version | `manifest.json` version, top `CHANGELOG.md` heading and `--tag` agree |
| Translations | `strings.json` == `translations/en.json`; every shipped JSON parses; no leading/trailing whitespace; `{placeholders}` match English (HA; panel drift is a warning) |
| Code | Python compiles; panel and card JS parse; panel render smoke test |
| Tests | fast suite; `--full` adds slow, E2E and minified E2E |
| Hygiene | the bundles are tracked by git; uncommitted changes (warning only) |

**Release steps**

1. Bump `version` in `custom_components/ha_washdata/manifest.json` to the new top heading in
   `CHANGELOG.md`.
2. `devtools/release_check.sh --fix`
3. `devtools/release_check.sh --full --tag <version>` must exit 0.
4. Commit, including `www/*.min.js` and `www/build-manifest.json`.
5. Tag and push. The Release Preflight workflow re-runs the checks against the tag.

## CI workflows

| Workflow | Runs on | What it does |
|---|---|---|
| **Checks** (`tests.yml`) | every push and PR | Generated files current, docs check, panel JS parse + render smoke. The fast pytest suite runs on **pull requests only** |
| **Release Preflight** (`release_preflight.yml`) | a pushed tag (`v*`), or by hand | `release_check.sh --tag <tag>` |
| **Validate with hassfest** (`hassfest.yml`) | push, PR, daily | Home Assistant's manifest and translation validator |
| **Validate** (`validate.yml`) | push, PR, daily | HACS validation |
| **Validate Pull Request** (`validate_pr.yml`) | PR | PR description filled in, linked to an accepted issue |
| Issue and PR housekeeping | issues, schedules | issue validator, auto-assign, closing stale or incomplete issues and PRs, notifying issues named in a release |

CI does not run the slow suite (its corpus is not in git) or the E2E suites. Run those locally
with `./run_tests.sh --all` or `release_check.sh --full`.

## Suggestion analyser (`analyze_diag.py`)

Shows what the shipped suggestion engine would propose for one WashData export or diagnostics
dump, offline. It builds the device's real manager from the file's own settings, rebuilds the
program curves and lists what the Settings tab would show: per setting the current value, the new
suggestion, the suggestion stored in the file, and the reason. Then a per-program cycle summary.

```bash
python3 devtools/analyze_diag.py path/to/export.json
python3 devtools/analyze_diag.py path/to/export.json --json out.json   # also write a JSON report
python3 devtools/analyze_diag.py                                       # asks for the file
```

Get a diagnostics dump from **Settings > Devices & services > WashData**, three-dot menu on the
entry, **Download diagnostics**.

## Eval harnesses

The measurements behind tuning and accuracy claims. They replay the maintainer's `cycle_data/`
corpus (gitignored), so most cannot run on a fresh clone; many take `--corpus DIR` for your own exports.
`--help` lists every option.

| Command | Measures |
|---|---|
| `eval.py run --mode fast` | Matching accuracy on the shipped matcher, leave-one-cycle-out at 100/75/50/25% of each cycle (`--mode full`: every fold; `--out FILE`) |
| `eval.py compare BASE.json NEW.json` | Paired deltas between two runs, McNemar test; exits 1 on a regression |
| `eval.py baseline-status` | Whether `devtools/eval_baseline.json` is stale |
| `end_gate_eval.py --loo --all-formats` | Cycle ends: lag, early ends, splits per device type (`--check devtools/end_gate_baseline.json` exits 1 on a regression; `--shipped-watchdog` uses the device default watchdog) |
| `eta_eval.py --all-formats` | When the first ETA appears and how wrong it is by elapsed fraction |
| `energy_projection_eval.py` | Accuracy of the live projected energy, leave-one-out |
| `decisive_margin_eval.py --loo` | The mid-cycle program switch bypass and runner-up exposure (`--switching`: commit and switch accuracy) |
| `prefix_guard_eval.py` | The guards that stop Smart Termination ending a long program early (`--sweep` for thresholds) |
| `min_off_gap_eval.py` | Splits and merges for each candidate Min Off Gap rule (replays unmatched) |
| `start_gate_eval.py --manifest FILE` | Start gates on raw power histories: missed, late and phantom starts |
| `lead_in_eval.py` | How much of a cycle's start the stored chart misses |
| `playground_parity_eval.py --mode replay` | Whether a Playground replay decides what the live integration decides (`--mode match`: matcher calls on the same prefix) |
| `suggestion_loop_eval.py` | "Apply all" repeated per device: fixed point, oscillation, ladder, erased cycles |
| `suggestion_churn_eval.py` | How often each suggestion comes back over a device's history, replayed in order (`--arm legacy`: the 0.6.0 rules) |
| `door_end_eval.py` | The door-end bar in Paused: real ends reached vs mid-cycle quiet spells exposed |
| `suggestion_evidence_eval.py` | Which stored cycles the suggestion engine counts (program-length exemption, standby advisory), swept and against the 0.6.0 rules |
| `terminal_drop_plugpull_eval.py` | Synthetic plug-pull: how fast the terminal-drop finalize closes a cut cycle |
| `ml_energy_gate_eval.py` | The on-device projected-energy model's promotion gate and error |
| `advisory_usefulness_eval.py` | Whether the computed profile advisories are worth showing |
| `margin_display_fit.py RESULT.json` | Fits the Status card's "~N% sure" figure from an `eval.py --mode full` result |

`dtw_ab_eval.py` is a prototype table for DTW and grouping variants on complete cycles. It does
**not** run the shipped matcher; measure matcher changes with `eval.py`, and end, prefix-guard or
mid-cycle switch changes with their own harnesses above.
