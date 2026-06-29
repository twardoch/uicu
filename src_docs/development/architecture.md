# Architecture

## Package layout

```
src/uicu/
├── __init__.py      # Public API — re-exports from submodules
├── __version__.py   # Version managed by hatch-vcs from git tags
├── _utils.py        # Internal helpers shared across modules
├── char.py          # Unicode character properties (wraps icu.Char)
├── cli.py           # Command-line entry point (uicu CLI)
├── collate.py       # Text collation and sorting (wraps icu.Collator)
├── exceptions.py    # Package-specific exception classes
├── format.py        # Date/time/number formatting (wraps icu.DateFormat etc.)
├── locale.py        # Locale management (wraps icu.Locale)
├── segment.py       # Text segmentation — graphemes, words, sentences
└── translit.py      # Transliteration and script conversion
```

## Design principles

### Thin wrappers, rich defaults

Each module wraps the corresponding ICU C++ class exposed by PyICU. The wrappers:

- Accept locale identifiers as plain strings (`"en-US"`) rather than `icu.Locale` objects.
- Raise `uicu.UICUError` instead of propagating raw `icu.ICUError`.
- Provide convenience functions (e.g. `sort()`, `transliterate()`) so callers need not instantiate classes for simple use-cases.

### No global state

Collators, segmenters, and transliterators are stateless objects. The module-level convenience functions create instances on each call; callers who care about performance should create and reuse class instances.

### fontTools integration

`char.py` supplements PyICU's character data with `fontTools.unicodedata`, which provides writing-system-level information (script, block, OpenType Unicode ranges) not available in ICU itself.

## Dependency graph

```
uicu (public API)
├── PyICU          — ICU C extension (collation, segmentation, transliteration, locale)
└── fontTools      — supplementary Unicode metadata (script detection, block names)
```

## Versioning

Versions come from git tags via `hatch-vcs`. The version file `src/uicu/__version__.py` is auto-generated at build time and must not be edited manually.
