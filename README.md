# eddie-starkkkz-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m eddie_starkkkz_kit.cli --help
```

```python
from eddie_starkkkz_kit.core import EddieStarkkkzTool

tool = EddieStarkkkzTool()
print(tool)
```

## Layout

```
eddie_starkkkz_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 eddie-starkkkz
