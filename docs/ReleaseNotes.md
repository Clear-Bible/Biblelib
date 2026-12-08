# Release Notes

## Unreleased

### Features

- Added Gujarati (`guj`) localization via new `biblelib/book/books_guj.tsv` (draft). Protestant canon names and abbreviations follow the Indian Revised Version (Gujarati) 2019 (`\h` and `\toc3`); deuterocanonical/extended-canon rows are not in the IRV and are drafted by converting the Hindi rows into Gujarati script, so they are lower confidence. Chapter and verse use Western digits and a colon separator. Usable through `BCVID.to_nameref(lang="guj")` / `to_abbrevref(lang="guj")` with no code changes.

## 0.6.1

### Features

- Added Farsi (`fas`) localization via new `biblelib/book/books_fas.tsv` (draft). Protestant canon names follow the Biblica Open Persian Contemporary Bible 2022 (OPCB) with vowel diacritics removed; abbreviations are drafted (no published standard) and deuterocanonical/extended-canon rows are not drawn from OPCB, so they need native review. Chapter and verse use Western digits and a colon separator. Usable through `BCVID.to_nameref(lang="fas")` / `to_abbrevref(lang="fas")` with no code changes.

## 0.6.0

**Biblelib now works fully offline.** Versification data ships inside the package; the two large Macula word-mapping tables download on first use and cache locally, so importing `biblelib` no longer triggers network activity.

### Features

- New `biblelib.data` module (Jake Wegner) for on-demand download + local caching of the Macula word-mapping tables via `pooch`, verified against pinned SHA256 hashes:
  - GNT mappings from `Clear-Bible/macula-greek` (pinned commit)
  - WLCM→Marble mapping from `Clear-Bible/macula-hebrew` (pinned commit)
  - Cache lives in an OS-standard location (`pooch.os_cache("biblelib")`); override with the new `BIBLELIB_DATA_DIR` env var
  - Public API: `fetch(name)`, `download_all()`, `main()`
- New console script `biblelib-download-data` to pre-seed the cache for offline, air-gapped, or CI use. Errors point users at the script or at setting `BIBLELIB_DATA_DIR` to a pre-populated cache.
- Bundled Copenhagen Alliance versification JSON (`eng.json`, `org.json`, `rso.json`) pinned to a specific Copenhagen commit. `VrefReader`, `Mapper`, and `Enumerator` now read these locally instead of fetching over the network.
- New refresh tooling: `tools/refresh_versification.py` plus `make refresh-versification` re-downloads the pinned (or latest) Copenhagen scheme JSON, regenerates the derived vref `.txt`, and repins the commit hash.
- Rick Brannan added 9 new localization languages (PR #5) via new `books_*.tsv` files:
  - `apd` (Sudanese Arabic), `bis` (Bislama), `hau` (Hausa), `ibo` (Igbo),
    `nep` (Nepali), `nld` (Dutch), `tpi` (Tok Pisin), `vie` (Vietnamese),
    `zlm` (Malay)
  - Usable through the existing `BCVID.to_nameref(lang=...)` / `to_abbrevref(lang=...)` API — no code changes required.

### Bug fixes

- `VerseRange.__repr__` returned the literal string `<VerseRange: {self.ID}>` instead of the interpolated value; now a proper f-string.
- `fromubs()` word-part output: a UBS word ref now returns a `BCVWPID` with part (e.g. `BCVWPID('230600060041')`) instead of a spurious trailing `4` (`'23060006004'`).

### Behavior changes / refactoring

- Importing `biblelib` / `biblelib.word` no longer triggers network activity. `marble.Mapper` mapping tables load lazily on first real use.
- `has_connection()` import gates removed from `biblelib/word/__init__.py`, `ubs.py`, and `mappings/__init__.py`. `fromubs` and `Mapper` are now always available regardless of connectivity. `has_connection()` is retained as public API but no longer used internally.
- `ethiopian_custom` versification scheme dropped (upstream source no longer exists); only `eng`/`org`/`rso` remain.
- `VrefReader` gained a `sourcefile` kwarg; `vref_file` is now a local `Path` instead of a URL.
- `Mapper` and `Enumerator` read bundled `<scheme>.json` locally instead of fetching Copenhagen Alliance JSON over the network.
- Python version constraint narrowed: `>=3.10,<4.0` → `>=3.10,<3.14`.
- `biblelib/unit/chapter.py`: doctest modernization and type-hint cleanup (`Optional[...]`/`Union[...]` → `X | None` syntax). `Chapter` now exposes `_books` / `_chapters` class collections.

### Dependencies

- Runtime: added `pooch = "^1.8"`; `pydantic` bumped 2.11.7 → 2.13.4.
- Dev: added `filelock = "^3.12"`; `pytest` loosened to `>=7.1.2,<10.0.0`.
- Various lockfile-only bumps via dependabot.

### Testing / tooling

- New `tests/conftest.py` pre-seeds the data cache at pytest startup under a `filelock` (safe for pytest-xdist parallel runs; skips gracefully when offline).
- New `tests/versification/test_vref_derivation.py` drift-guards between bundled JSON and committed vref files (parametrized over eng/org/rso × nt/ot/protestant).
- `Makefile`: `make test` now pre-seeds the data cache first; new `make refresh-versification` target.
- `pyproject.toml`: the experimental `biblelib/corpus` module is now excluded from both pytest collection and mypy.

### Documentation

- `README.md` — new "Data" section documenting the download/caching behavior, `BIBLELIB_DATA_DIR`, and `biblelib-download-data`; language table extended.
- `biblelib/versification/ReadMe.md` — documents bundling, the dropped `ethiopian_custom`, and the "do not delete vref files" guarantee.
- `LICENSE.md` — attribution now also covers MACULA Hebrew (`macula_to_marble_map.tsv`).
- `SECURITY.md` — updated maintainer email.

### Notes for users upgrading from 0.5.4

- `Mapper` / `Enumerator` / `VrefReader` no longer hit the network. Their `vref_file` / `mappingfile` attributes changed from URLs to local paths (URLs retained for provenance).
- `ethiopian_custom` scheme removed.
- `fromubs()` part output corrected: BCVWPID values with a part suffix change (e.g. `…06004` → `…060041`).
- Python support tightened to `< 3.14`.

## 0.5.4

- Support Pythons < 4.0.
- Added security features.
- `BCVID` now validates identifiers on initialization:
  - All characters after the first must be digits.
  - The first character of the book number must be in the range `0`–`8`
    or `A`–`C` (Protestant canon and deuterocanon).
  - The chapter number must be less than 151.
  - Verse numbers are not yet range-checked.

## 0.5.3

(Changes here didn't get captured: 0.5.4 includes both versions.)

## 0.5.2

- Python 3.9 has reached end-of-life, so is no longer supported.

## 0.5.1

- Added `Pericope.enumerate()` to return an ordered list of `BCVID` instances
  for all verses in a pericope. Handles both same-chapter and cross-chapter
  ranges by delegating to `unit.unitrange.VerseRange.enumerate_ids()`.
  - This is approximate, and depends on the data in unit/chapters.tsv
    for the chapters and chapterverses.tsv for the last canonical
    verse in a chapter (based on `eng` versification). You should test
    for the actual existence of individual verse references within a
    text if you care, and you may need to convert to other
    versification schemes.
- Added tests for `Pericope.enumerate()`.
- Fixed a doctest bug in the `biblelib.pericope.pericope` module docstring
  (tuple display was missing parentheses).

## 0.5.0

- Added `biblelib.pericope` subpackage for working with pericope data.
  - `Pericope` dataclass represents an individual unit of a Bible text with
    `startid`/`endid` (`BCVID`), `title`, `index`, `book` (`BID`), and
    `extras` (for additional TSV columns). Supports full ordering
    (`<`, `<=`, `>`, `>=`, `==`) within a parent, plus `next()` and `previous()` navigation.
  - `PericopeDict` (a `UserDict`) loads pericope sets from TSV files named
    `pericopes_<lang>_<version>.tsv`. Provides `get_pericope(bcvid)`,
    `get_pericopes(bcvidrange)`, and `get_book_pericopes(bid)`.
  - Bundles `pericopes_eng_BSB.tsv` (Berean Standard Bible).
  - see docs/pericopes.md for the design spec. Code by Claude.

## 0.4.1

- Rick Brannan added book name localization data for 7 languages:
  - `arb`/Arabic, Van Dyck Bible (Smith-Van Dyck, 1865)
  - `hin`/Hindi, Bible Society of India Hindi Old Version (Re-edited)
  - `ind`/Indonesian, Terjemahan Baru (LAI, 1974/rev.)
  - `rus`/Russian, Synodal Translation (Синодальный перевод, 1876)
  - `swh`/Swahili, Swahili Union Version (Toleo la Umoja)
  - `zht`/Traditional Chinese, Chinese Union Version Traditional (和合本)
  - `zhs`/Simplified Chinese, Chinese Union Version Simplified (和合本简体)
- Note this caveat from Rick:

> These files were generated by Claude (claude-sonnet-4-6) using the named source translations as reference. Names and abbreviations should be reviewed by native-language speakers or translation specialists before production use, particularly for:
>
> - Deuterocanonical and extended-canon entries, where published standards are less uniform
> - Abbreviations, where no single published standard exists for several of these languages


## 0.4.0

- Incorporated PR from the awesome Rick Brannan to support producing
  localized strings for references.
  - Adds `LocalizedBooks` dataclass and `get_localized_books()` (cached) to biblelib.book, loading per-language TSV files (books_<lang>.tsv)
  - `BCVID.to_nameref(lang=)` and `to_abbrevref(lang=)` now accept an ISO 639-3 language code; `BCVIDRange` supports the same parameter
  - Chapter-verse separator (`cv_sep`) is stored as a metadata comment in each TSV and respected when rendering references (e.g. French uses ., Spanish/Portuguese use :)
  - Bundles three language files: French (fra, TOB/Bible de Jérusalem), Spanish (spa, Reina-Valera/NVI/UBS), Portuguese (por, SBB/ARA, Brazilian spelling)
  - Adding further languages requires only a new books_<lang>.tsv — no
    code changes
- There may be other conventions for abbreviating book names outside
  English: YMMV.

## 0.3.29

- Extended `word.bcvwpid.fromusfm()` to handle references with word
  parts ("MRK 4:1!4") and ranges ("MRK 4:1-4:9"). Note ranges requires
  the end reference to specify the chapter.

## 0.3.28

- Fixed typo in definition i should have tested first.

## 0.3.27

- Updated `has_connection()` based on Claude input.

## 0.3.26

- Added reference rendering methods `to_osisID()` and `to_biblia()`,
  both for `BCVID` and `BCVIDRange`.
- Added `get_bookname()` to book.py to support this in a general way.

## 0.3.25

- Work around some idiosyncratic TBD abbreviations.

## 0.3.24

- Added `word.fromtbd()` to convert Tyndale Bible Dictionary
  references like "bref^Isa_16_8-9" and "bref^Jer_48_32" to
  `BCVID(Range)` instances.
- Supporting code in `book.book.Books.findbook` to look up a name or
  abbreviation if you don't know which scheme is being used.

## 0.3.23

- Adjust python dependency to python = ">=3.9,<4.0"

## 0.3.22

- Added `with_word` parameter to BCVWPID.to_usfm. If True,
  "43001001005" is output as "JHN 1:1!5".

## 0.3.21

- added to_nameref for BCVID and BCVIDRange
- Attempting more graceful failure when no internet connection.

## 0.3.20

- Export `URLManager` from `biblelib.word`. Support Berean Standard
  Bible for `get_uri()`.

## 0.3.19

- add `word.bcvwpid.urlmanager` to generate URLs from BCV
  references. Current coverage is only for bible.com .
- add `cross_chapter` to `word.bcvwpid.BCVIDRange`.

## 0.3.18

- add `to_usfm()` to `word.bcvwpid.BCVIDRange` for display.

## 0.3.17

- Support cross-chapter ranges in `frombiblia()`. You can't enumerate
  these, but at least they're now represented.

## 0.3.16

- Add get_id() to BID and BCID for consistency.

## 0.3.15

- Add get_id() to BCVIDRange.

## 0.3.14

- Add range handling to frombiblia and tweak BCVIDRange to better
  match initialization.

## 0.3.13

- added `word.bcvwpid.frombiblia()`, along with some minor bug fixes

## 0.3.12

- add CANONIDS, VERSIFICATIONIDs to `__init__`. These define some valid
  values for other code.
- `book.book`: add _`abbreviationschemes` to indicate what schemes are
  available.
- other minor fixes


## 0.3.11

- Fix to `word.bcvwpid.is_bcvwpid()` to actually return a bool (now
  that i added a test and it initially failed).

## 0.3.10

- Added `word.bcvwpid.is_bcvwpid()` for lightweight check whether a
  string looks like a BCVWPID identifier.

## 0.3.9

- Moved `fromubs()` to its own module, only loaded on demand, since it
  requires a network connection and takes a few extra seconds to
  load. Use `from biblelib.word import ubs` to load it now.

## 0.3.8

- Added `make_id()` method to `word.bcvwpid` to return an instance of
  whatever class matches the length of the reference string (BID,
  BCID, BCVID, BCVWPIP).


## 0.3.7

- Added `get_id()` method to `word.bcvwpid.BCVID` for consistency with
  `BCVWPID`. This allows calling the same method on a list of
  references that mixes verse-level and word/part level.

## 0.3.6

- Refactored BCVWPID.get_id() with better logic, but a breaking change:
    - Default is now no canon prefix, the opposite of previous
      version. Writing Macula-matching data should set prefix=True.
    - Default is to output the part index (so Greek and targets should
      set part_index=False)
    - Canon prefix is no longer part of the `ID` value.
    - Tests updated to match.

## 0.3.5

- Better handlings of UBS MARBLE references. Now using the Macula
  mapping tables for Hebrew and Greek references at the word level,
  and otherwise converting to a BCVID.
    - This deprecates word/mappings in favor of a `word.mappings`
      module.

## 0.3.4

- Added word.bcvwpid.BCVIDRange to handle within-chapter ranges, just
  as references. Note this does not yet handle cross-chapter ranges:
  that requires knowledge of the Verse contents, which bcvwpid doesn't
  have. Future work.
- Added enumerate_ids() to unit.unitrange.VerseRange()
- Additional tests

## 0.3.3

- Added book.frombiblia() and tests. Added biblia identifiers to books.tsv.
- Moved to_bid/bcid/bcvid upward in the class hierarchy in bcvwpid,
  with updated tests.
- added `ID`, `book` and `chapter` attributes to `VerseRange`.
- Fixed some type hints in book/book.py. Added bibliaURI for
  generating links to online text.
- VrefReader now checks `scheme` and `canon` validity.

## 0.3.2

- Added constants for source languages and versions, and support for
  Bible editions.
- Added to_bcv to bcvwpid for the frequent use case of converting to a
  simple book-chapter-verse reference.
- Initial support for versification: work is ongoing.

## 0.3.1

- Handling of OSIS references was all wrong: now fixed.

## Minor version update: 0.3.0

Added "vref" versification data:
`[eng|org|rso]-[nt|ot|protestant]-vref.txt` files enumerate the verses
(with USFM references) for `eng` and `org` versification schemes,
respectively, with subsets for NT, OT, and Protestant canon (excluding
Deuterocanon).

Also added support for generating these files from [The Copenhagen
Alliance for Open Biblical
Resources](http://copenhagen-alliance.org/), with data from
https://github.com/Copenhagen-Alliance/versification-specification. While
a complete set of vref files isn't yet included,
`versification.Enumerator` can be used to generate them.

More details are in `versification/ReadMe.md`.

## 0.2.28

- Another bug fix for word.fromubs() and note links:
  "04400705400018({N:001})".
- use zfill.

## 0.2.27

- Fixed bugs in word.fromubs() to strip off note links (e.g.,
  "04400705400018{N:001}") and treat odd-numbered word indices.

## 0.2.26

- Fixed a subtle bug with unit.parent: was a class variable instead of
  local.
- bug fix for word.pad3 to correctly handle "0" as input
- refactored tests to reflect source code hierarchy

## 0.2.25

- Updated upper end of Python requirement to `<4` and updated
  packages.

## 0.2.24

- Fixes to unitrange.py. I had the logic wrong: now both *Range
  classes return a list of Units from their enumerate() methods
  (ChapterRange -> list[Chapter], same for VerseRange).
- Changed start/end to startid/endid for clarify.
- Updated tests to correspond. Added test_invalid_comparison to
  test_unit.py.

## 0.2.23

- realized it was dumb to name a module `range`: now `unitrange`.
- Fixed issues with imports in `biblelib.unit`; added `unitrange` to
  exported variables
- Other fixes to avoid circular imports


## 0.2.22

- Breaking changes for `bcvwpid.BCVWPID` output: now use `get_id()` to
  return an identifier string, which now has a corpus prefix ("o" for
  OT, "n" for NT). Also, NT tokens now have no part
  identifier. Parameters to `get_id()` can modify this behavior for
  backward compatibility.
- Can now initialize `bcvwpid.BCVWPID` with a corpus prefix. The
  corpus prefix is defined whether supplied on initialization or not.
- Two Greek instances compare as equal even if only one is initialized
  with a word part = "1".
- You can now product the reduced identifier for a `BCVWPID` instance
  with new properties `to_bid`, `to_bcid`, and `to_bcvid`.

## 0.2.21

- Added support for chapter and verse ranges.
- Added support for Macula canon prefix for BCVWPID identifiers ("o"
  for Old Testament, "n" for New Testament, otherwise "x").
- Messed up and missed 0.2.20.

## 0.2.19

- Refactored `unit.Unit` and subclasses (Book, Chapter, Verse) for
  clearer parameter names. Tests updated to match.
- Fixed a bunch of type hint complains and mismatches

## 0.2.18

- added `word.bcvwpid.fromubs()` to convert from 14-character
  references to `BCVWPID`
- generalized Python version for future-proofing
- a few other fixes

## 0.2.17

- Bug fix to `bcvwpid.simplify()`: need to handle class *types*, not names.

## 0.2.16

- Bug fix to `hash()` for unit types. They don't get inherited from
  `_Base` without `unsafe_hash=True`.

## 0.2.15

- Add base class `_Base` to simplify the code.

## 0.2.14

- Add `includes()` to `word.bcvwpid` for all unit types (BID, BCID,
  BCVID, BCVWPID). This allows testing whether one unit is included in
  another, larger one.

  ```
  # is Mark 4:8 in Mark?
  >>> BID("41").includes(BCVID("41004008"))
  True
  # is Matt 1 in Mark?
  >>> BID("41").includes(BCID("40001"))
  False
  ```

## 0.2.13

- Bug fix/extension: handle "Psalm" and "Song of Solomon" as book
  names. This takes a little hackery that isn't very extensible: it's
  not a general solution to the alternate names issue.

## 0.2.12

- Bug fix: book name for Esther in books.tsv was non-standard,
  causing an error with bcvwpid.fromname.

## 0.2.11

- Added `simplify()` method to bcvwpid. Expanded to_usfm to other
  classes. Added test cases.

## 0.2.10

- Added `to_usfm` to word.bcvwpid.BCVID so references can be
  round-tripped back to USFM style (e.g., "41004008" -> "MRK 4:8").

## 0.2.9

- Added bcvwpid.fromname() and nameregexp for full-name matching:
  hacks don't cut it here.

## 0.2.8

- Bug fix to "2Cor" capitalization in books.tsv.

## 0.2.7

- Bug fix in fromosis().

## 0.2.6

- Add fromosis and fromusfm to bcvwpid, along with tests.

## 0.2.5

- Added `unit` module for structures below the book.
- Pulled documentation on books.tsv into its own file.
- Added tests.
- Module renames: words -> word, books -> book.
- Added versification data.
- Delete words/mappings.

## 0.2.4

- Renamed "Clear ID" to "BCVWP ID" throughout.

## 0.2.3

- Bug fix: USFM numbers for single-digit OT books like Genesis are now
  correctly zero-padded (e.g., "01").
- Bug fix: missing altnames are now "" (per documentation) rather than `None`.
- Added tests.

## 0.2.2

- Bug fix: words.ClearID() now correctly reports an invalid ID. Added
  testing to ensure exceptions are raised for invalid ID length.

## 0.2.1

- Bug fixes for words.ClearID and tests/test_clearid.
- Bug fixes for tests/test_mappings.py
