# Contributing

Thank you for helping improve UICU!

## Prerequisites

- **Python 3.10+**
- **ICU library** — UICU wraps PyICU, which requires the C ICU library.

=== "macOS"
    ```bash
    brew install icu4c
    export PKG_CONFIG_PATH="/opt/homebrew/opt/icu4c/lib/pkgconfig"
    ```

=== "Ubuntu/Debian"
    ```bash
    sudo apt-get install libicu-dev pkg-config
    ```

=== "Windows"
    Install ICU via [vcpkg](https://github.com/microsoft/vcpkg):
    ```powershell
    vcpkg install icu
    ```

- **uv** — fast Python package manager: `pip install uv`

## Setup

```bash
git clone https://github.com/twardoch/uicu
cd uicu
uv pip install -e ".[dev,test]"
```

## Running tests

```bash
.venv/bin/pytest tests/
```

## Code style

The project uses Ruff for linting and formatting:

```bash
ruff check src/ tests/
ruff format src/ tests/
```

Mypy for type checking:

```bash
mypy src/uicu
```

## Pull requests

1. Fork the repo and create a feature branch.
2. Write tests for new behaviour.
3. Run the full test suite — all tests must pass.
4. Update `CHANGELOG.md` under `Unreleased`.
5. Open a PR with a clear description of what changed and why.
