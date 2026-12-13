# TouchResolver: Gboard-inspired study and implementation contract

Issue: [#48](https://github.com/juhjuhx/KU-Yin_keyboardforandroid/issues/48)
Base: a2e3bc727eb96f6b16c267dae61d2df17ddf282d
Status: RESEARCH_SCOPED; no product code, APK, or device tests in this commit.

## Study / Craft Anything

Reference: https://github.com/storytold/craft-anything/blob/main/crates/setup/src/skill.md (public documentation; CLI not executed in this session). Use the clean-room Study → Build → Check → Refine approach, using public research and observable behavior. Do not import proprietary Gboard code, models, assets, private data or APK contents. Do not transplant the separate GPLv3 CyIME R0 prototype into this LGPL-2.1 repository.

Public references:
- https://research.google/pubs/spatial-model-personalization-in-gboard/ — personalized Gaussian key-center offset/covariance, not evidence of the exact Zhuyin implementation.
- https://arxiv.org/abs/2209.11311
- https://android.googlesource.com/platform/packages/inputmethods/LatinIME/+/HEAD/java/src/com/android/inputmethod/keyboard/KeyDetector.java — geometry/proximity concept, reference only.
- https://github.com/Cyletix/CyIME/issues/344#issuecomment-7672230619 — separate public experiment, not a reusable patch.

### Study fixture (no private text)

Record device model, Android, Gboard version, orientation, density, keyboard dimensions and layout mode. Use a test editor with synthetic phrases; map actual rendered key bounds. Compare central touches, horizontal/vertical boundary sweeps and repeated same positions under different known composition prefixes. Include tones, punctuation, shorthand and continuous entry. Distinguish observed composition/result from inferred key choice (the decoder can mask a wrong key). Document unknowns instead of claiming access to internal Gboard state. No persistent raw input or production traces. Real device or emulator use requires the repository's applicable approval/runbook.

## Production seam

- `app/src/main/java/com/example/ime/ui/KuYinKeyboardUi.kt`: ZhuyinKeyboardLayout renders DachenKeyboardRows and callbacks for normal keys; preserve action-key handling and semantics.
- `app/src/main/java/com/example/ime/ui/DachenKeyboardRows.kt`: existing canonical layout source; do not duplicate the key map.
- `app/src/main/java/com/example/androidkeyboard/input/KeyboardView.kt`: legacy unregistered shell, not production.
- `ComposeDecoderSession → ChewingEngineSession → AndroidChewingEngine → JNI/libchewing`: unchanged decoder authority; input connection/editor acknowledgements remain service-owned.

## R1: spatial-only / bounded input experiment

Pure Kotlin scorer with immutable layout snapshot, stable key identity, local tap point, validity checks. Independently derive spatial distance from measured geometry. Preserve the raw key for center presses, unknown geometry, ambiguity, stale layout revision or ineligible actions. No context inference or user learning in R1. Add RED JVM tests before implementation; ensure only one dispatch for a software tap. Accessibility action and non-touch callbacks remain canonical. Add opt-in feature flag, default off; toggling off is exact baseline. Use existing Compose pointer pipeline and actual coordinate transforms; do not add a second competing tap recognizer.

## R2: phonetic-context scoring

Obtain confirmed composition/session revision from current owner, never infer current state from an outdated UI label. Include legal prefixes, completed syllable starts, tones, cursor edits and shorthand. When multiple segmentations are plausible, preserve the original input unless a robust margin supports another eligible neighbor. No native decoder/pin changes. Explicit command routing remains authoritative. Add negative tests for stale/missing context, rapid taps, edit, mode switch and session reset.

## R3: optional personalization (separate approval after R1/R2 device evidence)

Use only bounded on-device aggregate key-offset statistics with explicit correction evidence and opt-in, reset and minimum sample thresholds. No raw text, raw touch traces, cloud or INTERNET permission. Sensitive fields and no-personalized-learning disable learning. Evaluate false corrections and drift, not just corrected errors.

## Check / Refine gates

Baseline and experimental variant on identical synthetic labeled inputs; report denominators and error/false-retarget rates, backspaces, input time and P95 resolver latency. Gboard comparison is observed behavior, not internal accuracy. Preserve center, tone/function, accessibility, hardware, long press, gesture, multi-pointer, layout change, password and no-personalized-learning invariants. Run existing Python/contracts/JVM/build/lint; apply Android instrumentation and device gates separately. Record exact SHA, commands, exit status and untested items. Do not weaken existing tests. No merge, release, signer change, data reset, APK replacement or unapproved runner.

Next action: establish the reproducible behavior fixture and R1 RED tests, then implement a minimal vertical slice. Existing Alpha and main remain untouched.
