# Testing

## Running the test suite

```bash
# After installing with: uv pip install -e ".[test]"
.venv/bin/pytest tests/
```

## Test files

| File               | Coverage area                                                |
| ------------------ | ------------------------------------------------------------ |
| `test_char.py`     | `uicu.char` — character properties, script detection         |
| `test_collate.py`  | `uicu.collate` — locale-aware sorting and comparison         |
| `test_format.py`   | `uicu.format` — date/time formatting                         |
| `test_locale.py`   | `uicu.locale` — locale creation and introspection            |
| `test_package.py`  | Package-level sanity checks (version, imports)               |
| `test_segment.py`  | `uicu.segment` — grapheme, word, sentence, line segmentation |
| `test_translit.py` | `uicu.translit` — script conversion, normalization           |

## Writing tests

Follow the existing `TestXxx` class pattern with `test_*` methods.

```python
# tests/test_example.py
import uicu

class TestFeature:
    def test_basic(self):
        result = uicu.some_function("input")
        assert result == "expected"
```

## Coverage

Run with coverage reporting:

```bash
.venv/bin/pytest --cov=src/uicu --cov-report=term-missing tests/
```

## ICU requirement

All tests require ICU to be installed on the host. See [Contributing](contributing.md) for platform-specific install instructions. Tests that depend on ICU data (locale lists, transliterators) may produce slightly different results across ICU versions; the suite is written to tolerate this.
