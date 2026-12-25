# wallace-meadowsakt-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wallace_meadowsakt_kit.cli --help
```

```python
from wallace_meadowsakt_kit.core import WallaceMeadowsaktTool

tool = WallaceMeadowsaktTool()
print(tool)
```

## Layout

```
wallace_meadowsakt_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wallace-meadowsakt
