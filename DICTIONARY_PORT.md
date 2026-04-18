# Dictionary Port — Maintenance Guide

This branch (`feature/dictionary-port`) adds StarDict dictionary lookup to CrossPet's EPUB reader. The feature was ported from [amaanshaik-codes/crosspoint-reader@335ab1a](https://github.com/amaanshaik-codes/crosspoint-reader/commit/335ab1a), which itself was derived from [kurtisgrant/crosspoint-reader](https://github.com/kurtisgrant/crosspoint-reader).

## What this document is for

When the upstream CrossPet repo (`trilwu/crosspet`) publishes new commits, this branch needs to be rebased onto the new base. The "Syncing with upstream CrossPet" section below is the survival guide for that.

---

## Using the feature

1. Obtain StarDict-format dictionary files (three files: `.ifo`, `.idx`, `.dict`).
   - A sample English-English dict is included in `eng-dictionary/`.
   - Third-party dictionaries: any StarDict file works as long as `sametypesequence=m` (pure text definitions).
2. Copy `dictionary.idx` and `dictionary.dict` to the **SD card root** (the `.ifo` file is not read at runtime).
3. Boot the reader and open any EPUB.
4. Tap menu → **Lookup** (first item in NAVIGATION when a dictionary is present).
5. First lookup on a new dictionary builds a sparse-offset cache (`/dictionary.cache` on SD). Subsequent lookups are near-instant.

Lookup History browses words previously looked up — stored per-book under the EPUB's cache path.

---

## Files added (drop-in)

All ported verbatim from `crosspoint-reader@335ab1a`:

| File | Purpose |
|---|---|
| `src/util/Dictionary.{h,cpp}` | StarDict `.idx`/`.dict` parser. Static class with `exists()`, `lookup()`, `cleanWord()`, `getStemVariants()`, `findSimilar()`. |
| `src/util/LookupHistory.{h,cpp}` | Per-book word history (max 500 entries) stored alongside EPUB cache. |
| `src/activities/reader/DictionaryWordSelectActivity.{h,cpp}` | On-page word picker — user navigates between words on the current reader page. |
| `src/activities/reader/DictionaryDefinitionActivity.{h,cpp}` | Paginated definition viewer. |
| `src/activities/reader/DictionarySuggestionsActivity.{h,cpp}` | Edit-distance suggestions when exact word not found. |
| `src/activities/reader/LookedUpWordsActivity.{h,cpp}` | History browser with per-entry delete. |
| `eng-dictionary/` | Sample 102K-word English dict. Ships in repo; users copy `.idx`/`.dict` to SD manually. |

---

## Files modified (surgical edits)

### `lib/Epub/Epub/blocks/TextBlock.h`
Added one public getter:
```cpp
const std::vector<int16_t>& getWordXpos() const { return wordXpos; }
```
Required by `DictionaryWordSelectActivity::extractWords()` to position the word-highlight rectangles. This is a purely additive change — exposes an existing private field.

### `src/activities/reader/EpubReaderMenuActivity.h`
- Added `LOOKUP` and `LOOKED_UP_WORDS` to the `MenuAction` enum (after `STAR_PAGE`).
- Constructor gained two parameters: `bool hasDictionary, bool hasLookupHistory` (before `currentPageTurnOption`).
- `buildMenuItems()` and `buildSections()` signatures updated to take the same two flags.

### `src/activities/reader/EpubReaderMenuActivity.cpp`
- `buildMenuItems()`: dictionary items inserted **at the top** of the NAVIGATION section when `hasDictionary`. `LOOKED_UP_WORDS` only added when `hasLookupHistory` is also true.
- `buildSections()`: `navCount` computation gained the dictionary term.

### `src/activities/reader/EpubReaderActivity.cpp`
- Added includes: `util/Dictionary.h`, `util/LookupHistory.h`, `DictionaryWordSelectActivity.h`, `LookedUpWordsActivity.h`.
- Where the menu is constructed (in `loop()`), compute `hasDictionary = Dictionary::exists()` and `hasLookupHistory = hasDictionary && LookupHistory::hasHistory(epub->getCachePath())`, pass both into the menu constructor.
- `onReaderMenuConfirm()`: two new `case` arms handle `MenuAction::LOOKUP` (loads current + next-page first word under `RenderLock`, then launches `DictionaryWordSelectActivity`) and `MenuAction::LOOKED_UP_WORDS` (launches `LookedUpWordsActivity`).

### `lib/I18n/translations/english.yaml`
Added two keys:
```yaml
STR_LOOKUP: "Lookup"
STR_LOOKUP_HISTORY: "Lookup History"
```
No other language YAMLs were touched — they fall back to English automatically.

---

## What was NOT ported from `335ab1a`

The source commit bundled three unrelated changes. Only the dictionary subset was taken.

| Bundled but skipped | Reason |
|---|---|
| `src/activities/reader/ReaderActivity.cpp` changes | Path-resolution helper + cache eviction logic. Unrelated to dictionary. |
| `lib/Epub/Epub/converters/*` changes | Image-quality AA engine rewrite (JpegToFramebuffer, PngToFramebuffer, DitherUtils, PixelCache). |
| `src/activities/reader/EpubReaderActivity.cpp::renderContents()` rework | Part of the image-quality AA engine (tied above). |
| `TxtReaderActivity` / `XtcReaderActivity` `skipNextButtonCheck` | Button-press glitch fix unrelated to dictionary. |
| `src/activities/home/FileBrowserActivity.cpp` changes | Also unrelated (commit message mentioned dictionary but the code diff didn't touch it). |
| `src/components/themes/BaseTheme.cpp` changes | "Classic UI cleanup" — unrelated. |
| `GOVERNANCE.md` / `SCOPE.md` removals | Meta-repo changes, not code. |

If any of these are desired in the future, they can be cherry-picked from `335ab1a` independently.

---

## Syncing with upstream CrossPet

Upstream refers to `trilwu/crosspet` on GitHub. This section is the procedure to apply new upstream commits to this dictionary-port branch.

### Before you start

```bash
cd crosspet-orig
git fetch origin
git log --oneline origin/master ^feature/dictionary-port    # what's new upstream
git log --oneline feature/dictionary-port ^origin/master    # our dict-port commits
```

If nothing is new on upstream, no work needed.

### Procedure — rebase approach (recommended)

The dict port is small and touches few files. Rebase is cleanest:

```bash
# On feature/dictionary-port
git fetch origin
git rebase origin/master
```

**Expected conflicts** (in priority order):
1. `src/activities/reader/EpubReaderMenuActivity.h` — if upstream adds new `MenuAction` enum values or changes the constructor signature.
2. `src/activities/reader/EpubReaderMenuActivity.cpp` — if upstream changes `buildMenuItems` / `buildSections` or the menu rendering logic.
3. `src/activities/reader/EpubReaderActivity.cpp` — if upstream changes the menu-invocation line or the `onReaderMenuConfirm` switch.
4. `lib/Epub/Epub/blocks/TextBlock.h` — unlikely to conflict but possible if upstream adds its own getters.
5. `lib/I18n/translations/english.yaml` — yaml merge should be straightforward.

### Resolving conflicts

For each conflicted file:
1. Check if the upstream change is compatible with dictionary additions.
2. Keep both sets of changes when they're orthogonal (e.g., upstream adds `BOOKMARK_NEW` action → keep it AND our `LOOKUP`/`LOOKED_UP_WORDS`).
3. Rebuild `hasDictionary`/`hasLookupHistory` plumbing if upstream refactored the constructor.

### Verification after rebase

```bash
pio run -e gh_release -t clean
pio run -e gh_release
```

Then test the user flow: open EPUB → menu → Lookup should appear as the first item in NAVIGATION (only when `/dictionary.idx` exists on SD).

### Alternative — squash-and-replay approach

If the rebase produces too many conflicts, an alternative is to squash all dict-port commits to one, reset to upstream, and re-apply as a single commit:

```bash
git checkout feature/dictionary-port
git diff origin/master -- src/util/Dictionary.{h,cpp} src/util/LookupHistory.{h,cpp} src/activities/reader/Dictionary*.{h,cpp} src/activities/reader/LookedUpWords*.{h,cpp} > /tmp/dict-add.patch
git diff origin/master -- src/activities/reader/EpubReaderMenuActivity.{h,cpp} src/activities/reader/EpubReaderActivity.cpp lib/Epub/Epub/blocks/TextBlock.h lib/I18n/translations/english.yaml > /tmp/dict-hooks.patch

git reset --hard origin/master
git apply /tmp/dict-add.patch
git apply --3way /tmp/dict-hooks.patch   # 3-way to handle any upstream drift
# manually resolve if apply complains
```

---

## Build & flash

```bash
# Development (serial log, LOG_LEVEL=debug)
pio run -e default

# Release (LOG_LEVEL=info)
pio run -e gh_release

# Flash to device
pio run -e gh_release -t upload

# Serial monitor
pio device monitor
```

Binaries land in `.pio/build/<env>/firmware.bin`.

---

## Memory/flash footprint

Measured on `gh_release` env, comparing against baseline CrossPet `master`:

| | Baseline | With dict | Delta |
|---|---|---|---|
| RAM (static) | 102,820 B (31.4%) | 102,828 B (31.4%) | **+8 B** |
| Flash | 5,297,441 B (80.8%) | 5,297,441 B (80.8%) | ~0 (dead code until dict on SD) |

At runtime, when the dictionary is used:
- `Dictionary::sparseOffsets` vector grows to ~(wordcount / 512) × 4 bytes. For the 102K-word sample: ~800 bytes.
- Definitions are read on demand from SD; not cached in RAM.
- `LookupHistory` holds ~50 bytes per entry, up to 500 entries = ~25 KB max (but persisted to SD, only loaded when history viewer opens).

---

## Known limitations

1. **Hardcoded English popup strings** inside `DictionaryWordSelectActivity`, `DictionarySuggestionsActivity`, `LookedUpWordsActivity` (`"Looking up..."`, `"Not found"`, `"Did you mean?"`, `"No words looked up yet"`, etc). The source fork violated CrossPet's `tr()` i18n rule. Menu entries *are* properly i18n'd; internal popups are not. Fixing this is an additive change: add `STR_*` keys to `english.yaml` and swap the string literals.
2. **Single dictionary at fixed path** (`/dictionary.idx`, `/dictionary.dict` at SD root). No multi-dict support.
3. **EPUB reader only** — not wired into TXT or XTC readers.
4. **First-lookup scan blocks the UI** for seconds while the 1.8MB+ `.idx` is scanned once to build sparse offsets. Progress bar is shown; Back cancels. Subsequent lookups use the saved `.cache` and are fast.

---

## Source-of-truth pointers

- Original dictionary feature: [kurtisgrant/crosspoint-reader](https://github.com/kurtisgrant/crosspoint-reader)
- Direct source commit: [amaanshaik-codes/crosspoint-reader@335ab1a](https://github.com/amaanshaik-codes/crosspoint-reader/commit/335ab1a35daf18803e65e9257c031006088facd2)
- CrossPet upstream: [trilwu/crosspet](https://github.com/trilwu/crosspet)
- StarDict file format: https://github.com/huzheng001/stardict-3/blob/master/dict/doc/StarDictFileFormat
