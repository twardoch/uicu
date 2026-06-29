# Building

## Build requirements

- ICU library headers (`libicu-dev` / `icu4c`)
- `hatchling` and `hatch-vcs` (installed automatically by `uv`)

## Building a wheel

```bash
uv pip install build hatchling hatch-vcs
python -m build --wheel
```

The wheel ends up in `dist/`. Because PyICU is a C extension, the wheel is platform-specific.

## Local editable install

```bash
uv pip install -e ".[dev,test]"
```

## Documentation

```bash
uv pip install -r docs-requirements.txt
mkdocs build          # output in site/
mkdocs serve          # live preview at http://localhost:8000
```

## Versioning

Versions are derived from git tags by `hatch-vcs`. To see the current version:

```bash
python -c "from uicu import __version__; print(__version__)"
```

A tag `v1.2.3` produces version `1.2.3`; commits after the tag add a `.devN+gSHA` suffix.
