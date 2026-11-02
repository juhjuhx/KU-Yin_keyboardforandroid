# AGENTS.md — KU-Yin Android Keyboard (Compose mainline)

## Product direction (decides most questions)

Compose (`com.example.ime.*`) is the product UI and architecture. The View shell
(`com.example.androidkeyboard.*` UI, PR #4 branch) is donor/reference only — never
port View rendering back, never merge PR #4 wholesale. libchewing is built into the
APK but NOT wired to the UI; the production decoder is still `ZhuyinDictionary`.

## Read first (in order)

`README.md`, `docs/COMPOSE-MAINLINE.md` (current mainline record), `SECURITY.md`,
`docs/UPSTREAM.md`. Treat as historical, not current behavior: `docs/ARCHITECTURE.md`
(describes the old View architecture), `docs/DEVELOPMENT.md` (old toolchain
JDK17/AGP7.4.2/SDK33), `docs/ROADMAP.md`, `docs/archive/`, old chat handoffs.

## Build, test, verify (exact)

```bash
cd /Users/huang/KU-Yin_keyboardforandroid   # always, before any git/gradle command
export JAVA_HOME=/opt/homebrew/opt/openjdk@21  # system gradle does NOT exist; use ./gradlew only
bash scripts/bootstrap_native_deps.sh       # once per fresh checkout (pinned prebuilt, ~24MB, git-ignored)
./gradlew :app:testDebugUnitTest --tests "com.example.FooTest"   # single class
./gradlew :app:testDebugUnitTest            # full suite (~1-3 min; 61 tests)
for f in scripts/check_*.py; do python3 "$f"; done   # 7 contracts, seconds
./gradlew :app:assembleDebug                # APK at app/build/outputs/apk/debug/
```

Do NOT run `./gradlew :app:lintDebug` (exceeds tool timeouts on normal hardware;
API-level questions: check Android reference docs instead). Do NOT expect
`assembleRelease`/`bundleRelease` to pass: no keystore exists (truthful unsigned
status — do not invent signing). Never run two Gradle invocations in parallel
(single-use daemons thrash this machine). `adb` is absent: no device runs.

## Identity locks (never change without explicit user approval)

- `applicationId = "io.github.juhjuhx.kuyin"` (changing it forks Android app identity)
- `namespace = "com.example"` (Gradle namespace; `BuildConfig`/`R` resolve here)
- JNI binds to the **Kotlin package** `com.example.androidkeyboard.engines.android`
  (independent of Gradle namespace — do not "fix" one to match the other)
- `versionCode 20001` / `versionName "0.2.0-alpha.1"`; toolchain AGP 9.1.1 /
  Gradle 9.3.1 / Kotlin 2.2.10 / NDK 28.2.13676358 / CMake 3.22.1 /
  compileSdk-targetSdk 36 / minSdk 24.

## Runtime architecture (as built, not as designed)

Production: `KuYinInputMethodService → KuYinEngine → ZhuyinDictionary → Compose UI
→ InputConnection`. `ChewingEngine → AndroidChewingEngine → JNI → libchewing`
compiles and ships (4 ABIs + dicts verified in APK, 16KB ELF PASS) but has NO UI
callers. `ime/session/` (`ComposeImeState`, `ImeCommand`, `dispatch(): String?`,
`ZhuyinDictionarySession`, `ChewingEngineSession`) is the staged migration harness
(C1–C3, tested, unwired). Do NOT switch the production decoder without physical
device validation (CASE 4 select-then-continue, CASE 6 rotation are hard blockers).

## Policy and security invariants (all verified in code, keep them green)

- Zero permissions: no `INTERNET`, no `VIBRATE`; `allowBackup=false`.
- No clipboard reads (writes only on explicit user gesture); no Firebase/OkHttp/
  Retrofit/Moshi imports; key/preedit/candidate plaintext never logged (only 3
  generic JNI `Log.e` sites); prefs files are `MODE_PRIVATE`
  (`kuyin_settings`, `kuyin_dict_prefs`, default prefs — three stores, do not merge
  casually).
- Candidate ranking contract: EXACT tier > CONTINUATION tier > FALLBACK tier;
  frequency reorders only within a tier (`ZhuyinDictionaryRankingTest` locks this).
- Touch contract: clickable sits OUTSIDE visual padding (full-cell hitboxes);
  `values-night/themes.xml` must keep the `Theme.AndroidKeyboard` style name
  (P2 contract string-matches it); English row-2 16dp stagger is intentional,
  pending visual-baseline decision — do not "fix" it.
- Native pins are immutable: fcitx5-android/prebuilt `3587ba33`, libchewing
  `a6a8fa4` (`scripts/bootstrap_native_deps.sh` + `PROVENANCE.txt`).

## Tests

JUnit4 + Robolectric (`@Config(sdk = [36])`); screenshot baseline
`app/src/test/screenshots/greeting.png` (Roborazzi verify mode — intentional
~1px visual changes require baseline re-record, say so explicitly). TDD with
RED-first for behavior changes; keep new tests in the same package layout as
`app/src/test`. Never claim device behavior from JVM green.

## Branches and workflow

`main` is the Compose mainline (PR #5 merged). Feature work goes on branches;
push branch + open PR for review (do not commit straight to `main`, do not
force-push). C3.5 hardening lives on `fix/pre-c4-production-hardening`
(isolated worktree pattern). CI authority = `build` job (contracts + unit +
Debug APK); `runtime-smoke` is experimental/non-blocking; Release/AAB unsigned
by known gap, not by breakage.

## Development rules (kept, all verified)

- Fix root causes, not CI symptoms; narrowest regression test per behavior change.
- Do not copy reference keyboards (fcitx5/FlorisBoard/HeliBoard) without
  file-level license/provenance review; research refs are not dependencies.
- No network typing paths, content logging, or telemetry without explicit privacy
  design and user consent.
