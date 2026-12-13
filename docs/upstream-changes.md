# Upstream FUTO Changes (Not Yet Merged)

## Repository: https://gitlab.futo.org/keyboard/latinime

### Pending Commits (7 ahead of our base)

| Commit | Summary | Relevance |
|--------|---------|-----------|
| `afe5e8753` | Hide screenshot option if unsupported on device | Low - UI edge case |
| `eaf0389f9` | Change screenshot trash and path check | Low - screenshot feature |
| `b345f519e` | Treat Russian ie as a language long-press key | Medium - Russian layout users |
| `7ebbf5c8b` | Update contributing section | Low - docs only |
| `1525717f2` | Allow setting specific voice input app | Medium - voice input flexibility |
| `d9e96a33d` | Fix packageinfo crash | **High** - stability fix |
| `a0b84ef9a` | Fix braces | Low - code style |

### Recommendations for Next Release

**Should merge:**
- `d9e96a33d` - Fix packageinfo crash (stability)
- `1525717f2` - Allow setting specific voice input app (user feature)
- `b345f519e` - Russian ie long-press (locale support)

**Optional:**
- `afe5e8753` + `eaf0389f9` - Screenshot handling improvements (if screenshot feature is kept)

**Skip:**
- `7ebbf5c8b` - Contributing section (already customized for Hamp)
- `a0b84ef9a` - Braces (cosmetic, already customized)

### Status vs Upstream (`upstream/master`)
- Fork base: `0246cbe2f` (2026-08-04, pre-namespace-migration)
- Upstream HEAD: `e9f169b2b` (2026-12-02) — **22 commits ahead of fork base**
- Cherry-picked / ported into Hamp:
  - `61c821225`: `d9e96a33d` (packageinfo crash fix), `1525717f2` (voice input app selector)
  - `a4cb4a028`: `dee1a0c06` (ignore negative `elapsedTimeSinceLastTyping` for fast typing)
  - `689ece1e6`: `5a58ba001` (preserve apostrophes in swipe context regex)
  - `21c158518`: `9b84f5811` (allow autocorrecting `"i"` in English locales)
  - `048a9678f`: `68ead9599` (append fuzzy pinyin rules instead of overwriting `speller/algebra`)
  - `eb1fc90e9`: `b2397f467` (avoid phantom space after colon/semicolon when starting swipe)
  - `1b58e3748`: `70a5d390c` (strip variation selector-16 for emoji skin tones)
  - `ceb2efd48`: `b345f519e` (treat Russian `ie` as a language long-press key)
  - `3a6302621`: `afe5e8753` (hide screenshot option if unsupported on device)
  - `038a6e3a6`: `eaf0389f9` (gate `IS_TRASHED` and `RELATIVE_PATH` queries by API level)
  - `b7fbfd299`: `32db80974` (ignore "volume not found" exception in `handleNewScreenshot`)
  - `939857ff0` (add palette JSON and settings layout dumping options in `DevSettings.kt`)
- **Remaining unmerged upstream commits (9):**
  - `e9f169b2b` / `f2c079155` (submodule updates for `libs` and `java/assets/futo-swipe` — require syncing vendored binaries)
  - `225c93a18` / `2a65bc871` / `31e720ddc` / `4f283c028` (ATLCompat / test harness), `a0b84ef9a` (braces), `7ebbf5c8b` / `7d61ab413` (upstream README)
