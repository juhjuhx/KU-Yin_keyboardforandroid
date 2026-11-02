# SESSION HANDOFF — 2026-09-22 compact point (KU-Yin Compose mainline)

## COMPACT GUARD
- Files to preserve: `app/src/main/java/com/example/ime/engine/KuYinEngine.kt`, `app/src/main/java/com/example/ime/ui/KuYinKeyboardUi.kt`, `app/src/main/java/com/example/ime/engine/ZhuyinDictionary.kt`, `app/src/main/java/com/example/ime/session/ComposeSession.kt`, `docs/COMPOSE-MAINLINE.md`
- Task state: P1 hotfix merged to main via PR #5; docs/i18n PR #6 open; next is either C4 decoder switch or visual-baseline track, both gated on user decisions below.
- Decisions: Compose is authoritative UI (PR#4 donor-only); zero-network/permissions enforced; libchewing built-in but unwired; `dispatch(): String?` may need Result upgrade at C4; release stays unsigned until key decision.
- Blockers: no adb/device (CASE 4/6 unverified); OCR LLM 401 (user must refresh key); English row-2 16dp stagger kept for visual-baseline approval.
- Next step: answer the grill questions in chat, then open C4 or visual track.

## DEBUG FLOW (auto)
1. 復現優先：Robolectric/JVM 可復現 → 寫 RED 測試；需實機 → 記 CASE＋錄影，不猜修。
2. 根因定位：systematic-debugging 四階段（錯誤訊息→穩定復現→近期變更→數據流追溯）。
3. 單變量假設驗證；≥3 次失敗轉架構質疑，停手問人。

## REVIEW FLOW (auto, two passes)
- Pass 1（新審查優先）: open-code-review（需先修好 LLM 401）＋ code-review-excellence＋official-code-review high-signal 原則；只收 BLOCKER/HIGH/MEDIUM。
- Pass 2（修正驗證）: 相關測試＋6 合約＋建置；問題回寫本檔與 COMPOSE-MAINLINE.md。

## SKILL MATRIX (per phase, 7–15, honest availability 2026-09-22)
- 審查相：using-superpowers✅ understand📋 code-review-excellence✅ official-code-review✅ open-code-review✅(LLM待修) systematic-debugging✅ verification-before-completion📋 grill-me✅ pr-review-toolkit✅ brooks-review📋 deep-understanding→understand/understand-explain📋 plan-interrogate❌ grill-with-docs❌ debugging-code❌ plantain-code-quality❌
- 實作相：test-driven-development✅ finishing-a-development-branch✅ pro-workflow✅ improve-codebase-architecture📋 addyosmani-code-review-and-quality📋 addyosmani-code-simplification📋 addyosmani-test-driven-development📋 ultrawork✅(僅真並行) orchestrate📋 dispatching-parallel-agents❌ pro-batch-orchestration❌
- 設計相：visual-atelier✅(Diagram 文字模式)其餘 html-ppt/ui-ux-pro-max/threejs 等📋未驗證；taiwan-*/baoyu-*/fb-marketplace/career-ops-search/agnes-vision❌本環境無；Three.js 系📋；token-efficiency/context-optimizer/mcp-audit/deslop/caveman📋；pro-* 前綴系列本環境無對應（用無前綴版）。
- ✅＝本 session 載入驗證；📋＝目錄疑似有，用時再載入驗證；❌＝已證無或載入失敗。絕不宣稱用過沒載入的 skill。

## Truth pins (do not re-derive)
- main `278bcc2` (PR#5 merged); docs branch `feat/mainline-docs-i18n` (+README/i18n/audit appendix); PR#6 OPEN docs-only; PR#4 DRAFT donor.
- appId `io.github.juhjuhx.kuyin`, v20001/`0.2.0-alpha.1`, ns `com.example`; JNI pkg `com.example.androidkeyboard…` (independent of ns).
- Toolchain: JDK21 / Gradle 9.3.1 / AGP 9.1.1 / Kotlin 2.2.10 / NDK 28.2 / CMake 3.22.1 / SDK36 / min24. CI `build` green on JDK21+wrapper; `assembleRelease` intentionally out (no keystore).
- Evidence baseline: 61 JVM tests green, 6 contracts green, debug APK 29M (`a662be5e…`), 16KB ELF PASS, v0.2.0-alpha.1 prerelease auto-published.
- Candidate contract: EXACT > CONTINUATION > FALLBACK; freq snapshot once; tone-aware gate; `query("ˇ")` → empty.
- Touch contract: clickable outside visual padding (48dp cell/44dp cap, emoji 44/40); parent spacedBy zeroed; English row-2 16dp stagger kept.
- Known holes: service-layer surrounding-delete swallowed in C2 adapter (C4 must fix); `freq_*` unbounded; no service-lifecycle tests; no PRIVACY.md.

## COMPACT GUARD (latest)
- Files to preserve: `ime/ui/KuYinKeyboardUi.kt`, `ime/session/ChewingEngineSession.kt`, `ime/session/ComposeSession.kt`, `ime/engine/KuYinEngine.kt`, `docs/COMPOSE-MAINLINE.md`
- Task state: C4 D0–D2 done and pushed (`c4-compose-libchewing-switch e72acb3`); UI decoder-agnostic behind Zhuyin; D3 switch awaits authorization + device.
- Decisions since last guard: dispatch upgraded to DispatchResult(commitText, consumed) — proven necessary by backspaceUpdate semantics; UI takes session+engine sharing one engine instance; stale-click now no-ops; release stays unsigned.
- Test count now 86 (was 61); contracts 7/7 incl. new production gate.
- Blockers: no adb/device (CASE 4/6); OCR LLM 401; D3 needs explicit go-ahead.
- Next step: D3 service switch to ChewingEngineSession, or device retest, or merge docs PR #6.
