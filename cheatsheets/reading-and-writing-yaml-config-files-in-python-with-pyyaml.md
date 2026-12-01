# Reading and writing YAML config files in Python with pyyaml

_Grounded in JasonLo's repos as of 2026-12-01. Current practice is from PyYAML 6.0.4 documentation._

## Reference snippet

```python
import yaml
from pathlib import Path

CONFIG = Path("config.yaml")

# Read: safe_load returns None on an empty file, so default to {}.
raw = yaml.safe_load(CONFIG.read_text(encoding="utf-8")) if CONFIG.exists() else {}
config = raw or {}

# Write: write to a temp file first, then rename to prevent partial writes.
tmp = CONFIG.with_suffix(".yaml.tmp")
tmp.write_text(yaml.safe_dump(config, sort_keys=False), encoding="utf-8")
tmp.replace(CONFIG)
```

## Typical usage patterns

- **Config loading with defaults.** Use `yaml.safe_load()` to read a YAML file and return `{}` on a missing or empty file. Catch `yaml.YAMLError` and `OSError` at the load step. (seen in `JasonLo/undock:undock/compose.py` and `JasonLo/best-in-slot:bis/config.py`)
- **Pydantic settings model.** Parse the loaded dict into a Pydantic model with `Model.model_validate(raw)` to get type-checked fields with defaults. Convert back with `model.model_dump(mode="json")` before writing. (seen in `JasonLo/best-in-slot:bis/config.py` and `bis/slots.py`)
- **Atomic write.** Write new content to a `.yaml.tmp` file, then call `path.replace(target)` to swap it over the original file. This prevents a partial write when the process crashes. (seen in `JasonLo/best-in-slot:bis/slots.py`)

## Learnings

- **`yaml.safe_dump()` preserves insertion order** → **`yaml.safe_dump()` sorts keys alphabetically by default.** Pass `sort_keys=False` to preserve the original key order. (seen in `JasonLo/best-in-slot:bis/slots.py`)
- **YAML loading is file parsing** → **YAML loading is a security boundary.** `yaml.load()` can run arbitrary Python code from YAML input. Use `yaml.safe_load()` for all config files.
- **Pydantic models serialize to YAML directly** → **Convert with `.model_dump(mode="json")` first.** `yaml.safe_dump()` cannot handle Python types such as `Path` or `datetime`. Call `.model_dump(mode="json")` to convert the model to a JSON-compatible dict.  (seen in `JasonLo/best-in-slot:bis/slots.py`)

## Agent rules

- ALWAYS use `yaml.safe_load()` and `yaml.safe_dump()` for config files.
- NEVER use `yaml.load()` without a `Loader` argument.
- ALWAYS pass `sort_keys=False` to `yaml.safe_dump()` to keep insertion order.
- ALWAYS call `.model_dump(mode="json")` on a Pydantic model before passing it to `yaml.safe_dump()`.
- ALWAYS write to a `.yaml.tmp` file and call `.replace()` to do an atomic swap.
