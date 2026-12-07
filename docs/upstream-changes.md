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
- Already cherry-picked into Hamp (commit `61c821225`):
  - `d9e96a33d` — Fix packageinfo crash
  - `1525717f2` — Allow setting specific voice input app
- **20 upstream commits** remain unmerged (including `e9f169b2b` swipe library update, `f2c079155` swipe LM update, `dee1a0c06` fast typing fix, `5a58ba001` swipe context apostrophe fix, `9b84f5811` autocorrecting `"i"`, `68ead9599` fuzzy pinyin fix, `b2397f467` phantom space after colon, `70a5d390c` emoji variation selector, `b345f519e` Russian `ie` long-press, and screenshot fixes `32db80974`/`eaf0389f9`/`afe5e8753`).
