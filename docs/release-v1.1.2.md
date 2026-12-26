# v1.1.2 Release Notes

**Published:** 2026-12-26  
**APK:** `hamp-keyboard-v1.1.2.apk` (debug-signed)

## New Features
- **"Always show suggestions" preference toggle** — allows keeping the suggestion strip visible even when an app requests hiding suggestions, while still suppressing suggestions in passwords, `NoSuggestions=1` private fields, `CODE_FIELD_NO_COMPOSITION` fields (e.g., Termius), and non-text fields (`NUMBER`, `PHONE`, `DATETIME`).
- **Selectable voice input app** (ported from upstream `1525717f2`) — choose a specific system voice input engine via `VoiceInputSwitchActivity` and the Voice Input settings picker.
- **Settings UI polish** — added Build info (tap to copy), Open source licenses, Hamp Keyboard project link, and `HampInfoBanner` footer in Miscellaneous settings (`Misc.kt`), collapsed empty icon padding in `SettingItem` (`Components.kt`), and moved the Swipe "Show unsupported" toggle higher into the initial viewport (`Swipe.kt`).
- **Developer tools** (ported from upstream `939857ff0`) — added palette JSON and settings menu layout clipboard dump actions in Developer Settings.

## Bug Fixes
- **Resolved Settings UI frame-transition & back-navigation flicker** — replaced `Surface(shadowElevation)` with `Column + Modifier.shadow()` in `HampSection` (`4129781bf`) and switched `SettingsNavigator` `exitTransition`/`popExitTransition` to `ExitTransition.None` with `180ms` `fadeIn` (`e067cc640`) so the current screen never pops/overlaps on top of the previous screen during predictive phone Back.
- **Spacebar vertical cursor swipe refinement** — gated vertical cursor movement on cursor mode and `swipeIgnoreTime` debounce, and scaled `VERTICAL_SWIPE_THRESHOLD` by display density (`8dp`) to match `sPointerStep` (`PointerTracker.java`).
- **Build fallback fix** — updated `getVersionCode()` / `getBranch()` in `build.gradle` to use `HEAD` / `main` instead of `master`.
- **Spacebar chevron alignment & gating** — centered vertical chevrons on the spacebar, increased spacing from language text, and gated ▲ ▼ vertical chevron drawing on cursor mode (`MainKeyboardView.java`) so indicators are not shown in `OFF` or `LANGUAGE` mode.
- **Settings UI alignment, icons & links** — fixed `NavigationItem` passing a non-null icon lambda when `icon == null` (aligning iconless rows flush-left with toggles), aligned `HampInfoBanner`/`Tip`/`WarningTip` horizontal padding (`12.dp`) with `HampSection`, added missing `OTHER` section icons (`Miscellaneous`, `Credits`) and wired the `Developer Settings` row in `Home.kt`, centered `"Try typing here"`, tinted `NavigationItem` trailing icons (`onSurfaceVariant`), updated stale `HAMP_KEYBOARD` URLs in `Help.kt`, and used `ExternalLink` style for external web links in `Help.kt`, `Credits.kt`, and `ModelManage.kt`.

## Upstream Fixes Ported (`futo-org/android-keyboard`)
- `d9e96a33d`: Fix `getPackageInfo` crash in `VoiceInput.kt`
- `dee1a0c06`: Ignore negative `elapsedTimeSinceLastTyping` for fast-typing detection
- `5a58ba001`: Preserve apostrophes in swipe context regex
- `9b84f5811`: Allow autocorrecting `"i"` in English dictionaries missing the shortcut
- `68ead9599`: Append fuzzy pinyin rules instead of overwriting `speller/algebra`
- `b2397f467`: Avoid phantom automatic space after colon/semicolon when starting a swipe
- `70a5d390c`: Strip variation selector-16 (`U+FE0F`) when applying emoji skin-tone modifiers
- `b345f519e`: Treat Russian `ie` (`code_u0435`) as a language long-press key for `ё`
- `afe5e8753` / `eaf0389f9` / `32db80974`: Gate screenshot saving on API 26+, gate `IS_TRASHED`/`RELATIVE_PATH` MediaStore queries by API level, and ignore `"volume not found"` exceptions in `ScreenshotHelper`

## Known Issues
- Debug-signed APK (release signing pending; Android will warn about unknown source).
