---
title: Python json, argparser, and scripts
date: 2026-08-29
tags: [python]
draft: false
---

An ML project often starts with:

```text
train.py
infer.py
config.json
```

That is good for exploration. For a reusable project, separate the terminal interface from the code that loads data, reads configuration, runs the model, and writes results.

```mermaid
flowchart LR
    User[Terminal command] --> CLI[argparse or Click]
    CLI --> App[Reusable ML workflow]
    App --> Data[JSON and config]
    App --> Model[Model or signal processing]
    App --> Output[Predictions and reports]
```

The central rule is:

> The CLI collects values. The application code does the work.

This article uses a small `json-inspector` example, but the structure also works for audio, IMU, TinyML conversion, training, and inference tools.

~~~{note} The essential workflow

1. Use `json.load`/`json.dump` for files and `json.loads`/`json.dumps` for strings.
2. Keep CLI parsing in `cli.py` and reusable logic in `core.py`.
3. Put package/runtime dependencies in `pyproject.toml`.
4. Put development tools in `requirements-dev.txt`.
5. Test with small synthetic data, not personal paths, large datasets, or hardware.
6. Build and test the wheel in a clean virtual environment.

~~~

## 1. Recommended project structure

```text
json-inspector/
├── pyproject.toml              # metadata, dependencies, CLI command
├── README.md
├── requirements-dev.txt        # development and CI tools
├── .gitignore
├── scripts/
│   └── build.py                 # test → build → validate
├── src/
│   └── json_inspector/
│       ├── __init__.py
│       ├── __main__.py
│       ├── cli.py               # Click or argparse boundary
│       └── core.py              # reusable application logic
└── tests/
    ├── test_core.py
    └── test_cli.py
```

The `src/` layout makes packaging mistakes visible. Tests do not accidentally import the source directory just because you are standing in the project root.

## 2. Environment setup

### macOS, Linux, or Git Bash

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

Check the interpreter:

```bash
python -c "import sys; print(sys.executable)"
python -m pip --version
```

Use `python -m pip` so the installer belongs to the active environment.

`.gitignore`:

```gitignore
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
dist/
build/
*.egg-info/
```

## 3. JSON essentials

| JSON | Python |
| --- | --- |
| object `{}` | `dict` |
| array `[]` | `list` |
| string | `str` |
| number | `int` or `float` |
| `true`, `false` | `True`, `False` |
| `null` | `None` |

```mermaid
flowchart LR
    Text[JSON text] --> Loads[json.loads]
    File[JSON file] --> Load[json.load]
    Loads --> Value[Python dict/list/value]
    Load --> Value
    Value --> Dumps[json.dumps]
    Value --> Dump[json.dump]
    Dumps --> TextOut[JSON text]
    Dump --> FileOut[JSON file]
```

### 3.1 Strings versus files

```python
import json

text = '{"sample_rate": 1600, "axes": ["x", "y", "z"]}'
config = json.loads(text)       # string → Python value
new_text = json.dumps(config)   # Python value → string
```

```python
import json
from pathlib import Path


def read_json(path: Path) -> object:
    with path.open("r", encoding="utf-8") as file:
        return json.load(file)


def write_json(path: Path, value: object) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8") as file:
        json.dump(value, file, indent=2, ensure_ascii=False, sort_keys=True)
        file.write("\n")
```

Remember:

```text
load  = file → Python
loads = string → Python
dump  = Python → file
dumps = Python → string
```

### 3.2 Required and optional keys

```python
sample_rate = config["sample_rate"]           # must exist
device = config.get("device", "default")     # optional
```

Valid JSON is not necessarily valid configuration. Validate important ML parameters early:

```python
def require_sample_rate(config: object) -> int:
    if not isinstance(config, dict):
        raise ValueError("config must be a JSON object")

    value = config.get("sample_rate")
    if not isinstance(value, int) or isinstance(value, bool) or value <= 0:
        raise ValueError("sample_rate must be a positive integer")

    return value
```

`json.load()` checks syntax. Your code checks the schema.

### 3.3 ML configuration example

`configs/local.json`:

```json
{
  "sample_rate": 1600,
  "window_seconds": 1.0,
  "model_path": "models/audio_classifier.tflite",
  "output_dir": "runs/local"
}
```

Use CLI options or environment variables for machine-specific paths and secrets. Do not commit passwords or tokens in JSON.

### 3.4 JSONL for prediction records

JSONL stores one independent JSON object per line:

```python
import json
from pathlib import Path


def append_record(path: Path, record: dict[str, object]) -> None:
    with path.open("a", encoding="utf-8") as file:
        json.dump(record, file)
        file.write("\n")
```

Use ordinary JSON for one config/report object. Use JSONL for a stream of windows, predictions, or experiment records.

## 4. CLI with `argparse`

The shell passes text. The parser converts it into typed Python values.

```mermaid
flowchart LR
    Args["--config config.json<br/>--threshold 0.8"] --> Parser["CLI parser"]
    Parser --> Values["Path and float values"]
    Values --> Run["run(config, threshold)"]
```

`argparse` is included in Python and is a good default when you want no extra runtime dependency.

```python
import argparse
from pathlib import Path


def build_parser() -> argparse.ArgumentParser:
    parser = argparse.ArgumentParser(description="Run ML inference")
    parser.add_argument("--config", type=Path, required=True)
    parser.add_argument("--threshold", type=float, default=0.5)
    parser.add_argument("--device", choices=["cpu", "cuda"], default="cpu")
    return parser


def run(config: Path, threshold: float, device: str) -> None:
    print(config, threshold, device)


def main(argv: list[str] | None = None) -> int:
    args = build_parser().parse_args(argv)
    run(args.config, args.threshold, args.device)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run it:

```bash
python infer.py --config configs/local.json --threshold 0.8 --device cpu
```

The `argv` parameter makes parsing testable:

```python
args = build_parser().parse_args(["--config", "config.json", "--threshold", "0.8"])
assert args.threshold == 0.8
```

### Subcommands

```python
parser = argparse.ArgumentParser(prog="sensor-tool")
commands = parser.add_subparsers(dest="command", required=True)

train = commands.add_parser("train")
train.add_argument("--config", required=True)

infer = commands.add_parser("infer")
infer.add_argument("--model", required=True)
infer.add_argument("--input", required=True)
```

```bash
sensor-tool train --config configs/train.json
sensor-tool infer --model model.tflite --input sample.wav
```

## 5. CLI with Click

Choose Click when you want a polished multi-command CLI, automatic help, reusable options, and clear user-facing errors.

```bash
python -m pip install click
```

Minimal command:

```python
import click


@click.command()
@click.option("--threshold", type=click.FloatRange(0.0, 1.0), default=0.5)
def infer(threshold: float) -> None:
    click.echo(f"threshold={threshold}")


if __name__ == "__main__":
    infer()
```

Click handles `--help`, type conversion, and invalid option messages. Use one framework at the CLI boundary; do not mix `argparse` and Click for the same command.

## 6. Package setup

`pyproject.toml` is the source of truth for an installable package:

```toml
[build-system]
requires = ["setuptools>=69"]
build-backend = "setuptools.build_meta"

[project]
name = "json-inspector"
version = "0.1.0"
description = "Inspect JSON documents from the command line"
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
  "click>=8.1,<9",
]

[project.optional-dependencies]
dev = [
  "build>=1.2,<2",
  "pytest>=8,<9",
  "twine>=5,<7",
]

[project.scripts]
json-inspector = "json_inspector.cli:cli"

[tool.setuptools.packages.find]
where = ["src"]
```

The console-script mapping means:

```text
json-inspector → json_inspector.cli:cli
```

`src/json_inspector/__init__.py`:

```python
__version__ = "0.1.0"
```

`src/json_inspector/__main__.py`:

```python
from .cli import cli


if __name__ == "__main__":
    cli()
```

## 7. Dependencies: `pyproject.toml` and `requirements-dev.txt`

For a package, runtime dependencies belong in `pyproject.toml` so `pip install json-inspector` installs them automatically.

`requirements-dev.txt` contains tools needed by developers and CI:

```text
build>=1.2,<2
click>=8.1,<9
pytest>=8,<9
twine>=5,<7
```

Install development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

Or install the package and its development extra:

```bash
python -m pip install -e ".[dev]"
```

For heavy ML projects, CPU and CUDA environments may need separate dependency files. Keep hardware-specific packages out of a small generic package unless they are truly required.

## 8. Complete reusable code

### `core.py`: application logic

```python
# src/json_inspector/core.py
from __future__ import annotations

import json
from pathlib import Path
from typing import Any


def inspect_file(path: Path) -> dict[str, Any]:
    """Read one JSON file and return a small summary."""
    with path.open("r", encoding="utf-8") as file:
        value = json.load(file)

    if isinstance(value, dict):
        return {"type": "object", "keys": len(value), "key_names": sorted(value)}
    if isinstance(value, list):
        return {"type": "array", "items": len(value)}
    return {"type": type(value).__name__, "value": value}
```

For ML, this module could contain `load_config`, `extract_features`, `run_inference`, and `evaluate_predictions`. It should not depend on `click.echo()` or `sys.argv`.

### `cli.py`: Click boundary

```python
# src/json_inspector/cli.py
from __future__ import annotations

import json
from pathlib import Path

import click

from .core import inspect_file


@click.group()
def cli() -> None:
    """Inspect JSON documents."""


@cli.command("inspect")
@click.argument("input_path", type=click.Path(exists=True, dir_okay=False, path_type=Path))
@click.option("--output", "output_path", type=click.Path(dir_okay=False, path_type=Path))
def inspect_command(input_path: Path, output_path: Path | None) -> None:
    """Print a summary of INPUT_PATH."""
    try:
        result = inspect_file(input_path)
    except json.JSONDecodeError as exc:
        raise click.ClickException(f"Invalid JSON: {exc.msg}") from exc

    text = json.dumps(result, indent=2, sort_keys=True)
    click.echo(text)

    if output_path is not None:
        output_path.parent.mkdir(parents=True, exist_ok=True)
        output_path.write_text(text + "\n", encoding="utf-8")
```

Run after editable installation:

```bash
json-inspector inspect examples/data.json
json-inspector inspect examples/data.json --output runs/summary.json
python -m json_inspector inspect examples/data.json
```

## 9. Tests for ML projects

Unit tests should be fast and deterministic. Use tiny JSON fixtures, synthetic arrays, and temporary folders. Normal tests should not need a personal path, network share, large recordings database, sensor, GPU, or model download.

```python
# tests/test_core.py
from pathlib import Path

from json_inspector.core import inspect_file


def test_inspect_object(tmp_path: Path) -> None:
    input_path = tmp_path / "input.json"
    input_path.write_text('{"b": 2, "a": 1}', encoding="utf-8")

    assert inspect_file(input_path) == {
        "type": "object",
        "keys": 2,
        "key_names": ["a", "b"],
    }
```

`tmp_path` gives every test an isolated temporary directory. For signal code, generate a short deterministic sine wave or fixed NumPy array instead of reading a real recording.

Click test:

```python
# tests/test_cli.py
import json

from click.testing import CliRunner

from json_inspector.cli import cli


def test_inspect_command() -> None:
    runner = CliRunner()

    with runner.isolated_filesystem():
        with open("input.json", "w", encoding="utf-8") as file:
            json.dump({"a": 1}, file)

        result = runner.invoke(cli, ["inspect", "input.json"])

    assert result.exit_code == 0
    assert '"keys": 1' in result.output
```

Run:

```bash
python -m pytest -q
```

## 10. Build script

Put the repeatable quality path in `scripts/build.py`:

```python
from pathlib import Path
import shutil
import subprocess
import sys


ROOT = Path(__file__).resolve().parents[1]


def run(*command: str) -> None:
    print("+", " ".join(command))
    subprocess.run(command, cwd=ROOT, check=True)


def main() -> int:
    dist = ROOT / "dist"
    if dist.exists():
        shutil.rmtree(dist)

    run(sys.executable, "-m", "pytest", "-q")
    run(sys.executable, "-m", "build")
    run(sys.executable, "-m", "twine", "check", *map(str, dist.glob("*")))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`sys.executable` ensures every command uses the active virtual environment.

```mermaid
flowchart TD
    Test[pytest] --> Build[python -m build]
    Build --> Check[twine check]
    Check --> Wheel[dist/*.whl]
    Check --> Sdist[dist/*.tar.gz]
```

Run it:

```bash
python scripts/build.py
```

## 11. Build and test the wheel

Development install:

```bash
python -m pip install -e ".[dev]"
json-inspector --help
```

Build:

```bash
python -m build
ls dist
```

Expected artifacts:

```text
json_inspector-0.1.0-py3-none-any.whl
json_inspector-0.1.0.tar.gz
```

Test the wheel in a clean environment:

```bash
python -m venv .venv-wheel-test
source .venv-wheel-test/bin/activate
python -m pip install dist/*.whl
json-inspector --help
```

This catches package files that are missing from the wheel. An editable install can hide that problem because it still sees your source tree.

## 12. ML run configuration

Keep experiment configuration in JSON and override important values explicitly:

```text
configs/train.json
        ↓
load_config()
        ↓
CLI overrides: --seed, --device, --output-dir
        ↓
train(config)
```

Example:

```bash
sensor-tool train \
  --config configs/train.json \
  --seed 42 \
  --output-dir runs/experiment-001
```

Record the configuration, seed, Git commit, model version, and metrics with each run:

```json
{
  "seed": 42,
  "git_commit": "abc1234",
  "model": "audio_classifier.tflite",
  "metrics": {"accuracy": 0.94, "f1": 0.92}
}
```

The priority should be explicit and documented:

```text
CLI option > environment variable > JSON config > default
```

## 13. Final checklist

```text
[ ] .venv is active and python -m pip points to it.
[ ] JSON files use json.load and json.dump.
[ ] Important JSON fields are validated.
[ ] CLI parsing is separate from ML/application logic.
[ ] One CLI framework is selected: argparse or Click.
[ ] Runtime dependencies are in pyproject.toml.
[ ] Developer tools are in requirements-dev.txt.
[ ] Tests use synthetic data and tmp_path.
[ ] Tests do not need hardware, network shares, or large datasets.
[ ] scripts/build.py runs tests, builds, and validates the package.
[ ] The wheel works in a clean virtual environment.
[ ] Paths, seeds, configuration, and model versions are recorded.
```

## 14. Command cheatsheet

```bash
# Environment
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"

# Run
python -m package_name --help
package-command --help

# Validate JSON syntax
python -m json.tool config.json

# Test
python -m pytest -q

# Build
python scripts/build.py
python -m build
python -m twine check dist/*

# Install wheel
python -m pip install --force-reinstall dist/*.whl
```

The whole workflow is:

```text
JSON/config → reusable Python functions → CLI → tests → build.py → wheel → clean pip install
```
