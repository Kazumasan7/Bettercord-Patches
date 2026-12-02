---
name: bettercord-porting
description: >-
  Runbook and invariants for porting Bettercord patches to a new Discord Android
  APKM, editing bootstrap.js hooks/UI safely, syncing i18n, and running local
  Windows/Morphe verification. Activate when porting Discord versions, fixing
  Bettercord hooks/persistence, or preparing a Bettercord release.
---

# Bettercord Porting & Verification Runbook

Always read [AGENTS.md](../../../AGENTS.md) first for repository rules, UI design standards, i18n quality standards, and `CHANGELOG.md` formatting.

## 1. Porting to a New Discord APKM
1. Unpack the target APKM into `work/new/` (`base.apk`, `split_config.*.apk`, `assets/index.android.bundle`, `dex/classes*.dex`) and remove any stale `.index.pkl`.
2. Update `HbcPrelude.kt` (`FUNCTION_COUNT`, `GLOBAL_OFFSET`, `GLOBAL_SIZE`, `GLOBAL_SHA256`, `JOIN_ID`, `EVAL_ID`) and `HbcPrivacy.kt` (`ORIGINAL_SHA256`, `PROMISE_ID`, `RESOLVE_ID`, `EMPTY_STRING_ID`, all HBC targets).
3. Remap Metro modules in `bootstrap.js` (**including `INSTRUMENTED_MODULES`, `activateModule`, and `decorateDefine` IDs such as `NativeFileModule` and `FluxDispatcher`**), `scripts/hbc/port_check.py`, `scripts/hbc/module-map.md` (`python scripts/hbc/port_check.py --map`), and `scripts/hbc/signature_audit.py`.
4. Update DEX fingerprints in `DiscordPatches.kt`, `MediaPatches.kt`, `PrivacyPatches.kt` (check via `scripts/hbc/DexInspect.kt`), `tests/native/PrivacyTest.kt`, and `tests/native/VerifyApk.kt`:
   - In `VerifyApk.kt`, update `LOADER_TASK`, `USER_AGENT_INTERCEPTOR` + its response return type, the `Request.Builder` header class/method check, and `versionCode`/`versionName`.
   - In `tests/badge_engine.cjs`, update pinned `UserStore` / `AuthenticationStore` module IDs if they shifted.
5. Sync `AppTarget` in `DiscordPatches.kt`, `DISCORD_VERSION` in `bootstrap.js`, `scripts/build.py` target version string, `README.md` (target version, `.mpp` filenames, patch/Safe/signature counts, Highlights), `.github/ISSUE_TEMPLATE/bug_report.yml`, and `docs/morphe-patching-guide.md`.

## 2. `bootstrap.js` Safety Invariants
- **`selectModules` 16 KB window**: Place every `if (features.<key>) selectModules([...]);` within the first **16,000 bytes** of `bootstrap.js` (`port_check.py` only scans `bsrc[:16000]`).
- **Reanimated `SharedValue`**: Never overwrite a `SharedValue` property (such as `shouldShowUpsell`) with a primitive boolean; wrap it via `Object.create(sv, { value: { get: () => false, set: () => {}, enumerable: true, configurable: true } })` so `useDerivedValue` never crashes.
- **Rules of Hooks**: Route plain function components in `hookComponent` through `runGuardedHook(..., true)` (never `hookExport` fast paths) so `orig()` is never invoked twice in a single render.
- **Restart Persistence**:
  - Never call `files.writeFile(PREFS)` directly on restart/reload paths (`reopenDiscord`, `askRestart`, `native.reload`); always await `flushSave()` (which waits for `initFilesPromise` + any active `writePending` queue).
  - Mirror saves to `PREFS_BAK`, call `ensureFiles()` lazily in `save()`/`setSetting()`/`PatchHealthSettings`, wrap boot-time restores in per-feature `try/catch`, and clear `safe-mode.flag` when `loaded.lastRevision !== revision`.
  - Guard cold-boot icon resets (`appIcons` `validateAndResetIfNeeded` / `resetIcon`) while `status.storage === "waiting" || "loading"`.
  - Ensure `initFiles()` restores all active runtime features (`performanceBoost`, `persistentDrafts`, `keepScreenAwake`, `pinDMs`, `staffTag`, `messageHighlight`, `iconPacks`, `amoledPreset` in `SystemColors.kt`).
- **Reload Prompts**: Check `RELOAD_REQUIRED_KEYS.has(featureFor(key))` in `setSetting()` so sub-options trigger restart prompts, and mount `el(ReloadBanner, {key:"reload"})` on every reload-required settings page.
- **Theme Tokens**: Use `useThemed(name, c => styles, darkFallback)` with a unique `name` and explicit `darkFallback` so `runtime_audit.cjs` renders cleanly in both ON and OFF states.

## 3. i18n, Changelog & Release Gates
- **i18n**: Every new `tr()`, `pl()`, or `withOptions()` string must be added to all 29 files in `patches/src/main/resources/bettercord/i18n/*.json` (preserving `{placeholders}` and product names like `Bettercord`, `Discord`, `Nitro`, `ReviewDB`, `Revenge`, `Blurple`, `GitHub`, `@unknown-user`). Remove unused keys from both `i18n/` and `scripts/i18n_overrides/`.
- **Changelog**: Use only Morphe's 5 allowed headings (`### 🚀 Updated App Support` first when present, `### ✨ New Features`, `### 🐛 Bug Fixes`, `### 🔧 Improvements`, `### ⚡ Performance Improvements`), and start every `### 🐛 Bug Fixes` bullet with `Fixed `.
- **GitHub Issues**: Include `Closes #<n>` in the `main` commit body so GitHub closes resolved issues automatically on push.
- **CI Tool Downloads**: `scripts/build.py` uses `download_with_retry` with `User-Agent`, exponential backoff, and Maven Central mirror fallbacks, and `.github/workflows/build.yml` uses `restore-keys` to avoid `HTTP 429` failures.

## 4. Verification Sequence (Windows)
1. `python scripts/hbc/port_check.py`
2. `python scripts/hbc/signature_audit.py`
3. `node scripts/hbc/runtime_audit.cjs` (and `node scripts/hbc/runtime_audit.cjs --built` after `build.py`)
4. `node tests/badge_engine.cjs`
5. `$env:BETTERCORD_ORIGINAL_APK="work/new/base.apk"; python scripts/build.py`
6. `python scripts/build.py --check-metadata` and `python scripts/release_notes.py --check`
7. Run `scripts/verify_apk.py` with **Java 21** (Morphe CLI requires class file version 65.0, whereas default Windows PATH `java` may be Java 11):
   ```powershell
   $env:JAVA_HOME="C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot"
   $env:PATH="$env:JAVA_HOME\bin;$env:PATH"
   python scripts/verify_apk.py --apkm "<path-to-apkm>"
   ```
8. Clean up any temporary scripts/JARs under `work/` before committing.
