# ML Subsystem (experimental, gated)

Optional NumPy-only models that sit next to the normal detection and matching code and never
replace it. Everything is off by default; with it off, WashData behaves as if `ml/` did not exist.
No dependency beyond NumPy, `ml/` included.

## Flags

| Flag | Kind | Default | Effect |
|---|---|---|---|
| `SHOW_ML_LAB` | build flag in `const.py` | on | Panel ML insights and the ML Training tab. |
| `ENABLE_ML_TRAINING` | build flag | on | Allows on-device training and the `trigger_ml_training` service. |
| `ml_training_enabled` | device option ("Learn from this machine") | off | Training checks once a day at 02:00, at most weekly, from 30 cycles (fixed since 0.5.9). |
| `enable_ml_models` | device option ("Apply smart models during a cycle"), read via `ml_models_enabled(options)` | off | Lets ML reach live decisions. |
| `ENABLE_ML_END_GUARD`, `ENABLE_ML_REMAINING_TIME` | build flags | off | Keep two consumers off whatever the device option says. |

## Live consumers

| Consumer | Model | Status |
|---|---|---|
| Projected energy | `total_energy` regressor | Live when `enable_ml_models` is on and a model is promoted; otherwise the envelope estimate in `progress.py`. |
| Terminal-drop fast finish | none, pure statistics | Shorten-only: closes an anomalously early drop to 0 W on a familiar cycle. Dishwashers get it without the option once a program is committed. |
| End guard | `end` classifier (shipped baseline) | Frozen off: in replays it prevented no early end and made washer ends about 5 min later. Defer-only, at most 30 min. |
| Remaining-time blend | `remaining_time` regressor | Frozen off: worse than the standard estimate on 7 of 8 installs. |

The panel's `ml_health` score uses the shipped `quality` baseline through `resolve_scorer` and is
not gated on `enable_ml_models`. It is display only.

Removed in 0.5.8, with their stored state (storage v17): the early match commit and its
`live_match` model (31% of early picks wrong), the quality gate (never fired where it could act),
the matcher weight tuner (never improved a real install), on-device training of `end`, `quality`
and `remaining_time`, and the ML-calibrated suggestions. Do not re-add one without a replay that
beats what it replaced.

## Training and promotion

- `training_task.py` cuts the device's own clean cycles at 15-90% elapsed and fits only
  `total_energy` (ridge regression on standardized features, `trainer.fit_ridge`).
- A model is promoted only when its held-out MAE beats the naive elapsed/expected estimate by
  `ML_TRAINING_REGRESSION_MARGIN` (5%) **and** beats the model in use, on at least 5 held-out
  cycles (30+ training rows).
- Promoted specs live in the profile store (`ml_model_versions`). Training never touches the shipped
  baseline files. `revert_ml_models` drops the promoted specs. A finished run fires
  `ha_washdata_ml_training_complete`.

## Inference

All ML inference goes through `ml/engine.py`, so a trained model is actually used:

- `resolve_scorer(capability, store)`: a classifier callable, the on-device spec if there is one,
  else the embedded baseline (`end`, `quality`).
- `resolve_regressor(capability, store)`: a regressor callable, `(None, None)` until one is promoted
  (no regression baseline ships).

Features come from `feature_extraction.py`. `trainer.py` holds the logistic scoring and the ridge
fit.

## Files and the lab contract

- `promoted_manifest.json` + `cycle_end_detector_model.py`, `hybrid_curve_quality_model.py`: the
  embedded baselines, trained offline in the `ml_washdata` lab and stored as base64 blobs. Each
  exposes `score()`, `predict()`, `FEATURE_COLUMNS`, `THRESHOLD`, `MODEL_METRICS`.
- `<name>_feature_contract.json`: the live data each feature comes from. `<name>_parity.json`:
  golden feature-to-score cases.
- Each model's `FEATURE_COLUMNS` and the standardized-logistic math are duplicated in the lab's
  `wash_ml/*` and must stay byte-identical. `tests/test_ml_models.py` and
  `tests/test_ml_feature_extraction.py` are the gate and must pass after any promotion.

Regenerating a baseline (lab only):

```bash
cd ml_washdata
./ml.sh experiment                    # retrain + determinism check
python promote_to_integration.py --target <path to custom_components/ha_washdata/ml>
```

`promote_to_integration.py` refuses a model whose encode/decode round trip is not deterministic.
