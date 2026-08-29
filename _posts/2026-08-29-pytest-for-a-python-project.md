---
title: Pytest for a Python project
date: 2026-08-29
tags: [python, testing, pytest]
excerpt: A working setup rather than a tour of the API — project layout, the first test, parametrize, fixtures, mocking the network, and a testing strategy that keeps unit tests fast when the real data is a database of sensor recordings.
draft: false
---

`pytest` is a test runner: you write small functions that check your code, it
runs them and reports which passed. This is the setup I use on a Python
project, from the first test to a suite that stays fast enough to run before
every commit.

The examples use a package called `my_project` — substitute your own.

## Install

Activate the project's virtual environment, then:

```bash
python -m pip install pytest
```

If the project keeps development dependencies in a requirements file, add:

```text
pytest>=8
```

and install with:

```bash
python -m pip install -r requirements-dev.txt
```

## Project structure

Keep production code and tests apart:

```text
my_project/
├── src/
│   └── my_project/
│       ├── __init__.py
│       └── math_utils.py
├── tests/
│   └── test_math_utils.py
├── pyproject.toml
└── requirements-dev.txt
```

Install the project in editable mode so the tests import the current source:

```bash
python -m pip install -e .
```

The `src/` layout is not required — if the package sits at the repository root
the same ideas apply — but it stops tests importing the source directory by
accident just because you happen to be standing in it.

## The first test

`src/my_project/math_utils.py`:

```python
def add(a: float, b: float) -> float:
    return a + b
```

`tests/test_math_utils.py`:

```python
from my_project.math_utils import add


def test_adds_two_numbers():
    # Arrange
    a = 2
    b = 3

    # Act
    result = add(a, b)

    # Assert
    assert result == 5
```

Run everything from the project root:

```bash
python -m pytest
```

```text
1 passed
```

Pytest collects files named `test_*.py` or `*_test.py`, then runs the functions
inside them named `test_*`.

## Reading a failure

Change the expectation on purpose:

```python
assert result == 6
```

Run it again and pytest prints the failing assertion, what it expected and what
it got. That is the whole loop:

1. Write a small test for the behaviour you want.
2. Run it and watch it fail.
3. Write or fix the code.
4. Run it until it passes.

## Commands worth knowing

```bash
# everything
python -m pytest

# name each test as it runs
python -m pytest -v

# stop at the first failure
python -m pytest -x

# one file
python -m pytest tests/test_math_utils.py

# one function
python -m pytest tests/test_math_utils.py::test_adds_two_numbers

# every test whose name contains a word
python -m pytest -k "add"

# let print() through
python -m pytest -s

# only what failed last time
python -m pytest --lf
```

`--lf` and `-x` together are the fastest way back to a red test while fixing it.

## Test the edges, not only the happy path

```python
import pytest

from my_project.math_utils import divide


def test_divide_returns_result():
    assert divide(10, 2) == 5


def test_divide_by_zero_raises_clear_error():
    with pytest.raises(ValueError, match="cannot divide by zero"):
        divide(10, 0)
```

with the production code:

```python
def divide(a: float, b: float) -> float:
    if b == 0:
        raise ValueError("cannot divide by zero")
    return a / b
```

`pytest.raises(...)` asserts that the expected error happened, and `match=`
checks the message. Both matter: a test that merely crashes tells you something
went wrong, not that the right thing went wrong.

## Many inputs with `parametrize`

When one behaviour should hold across a set of inputs:

```python
import pytest

from my_project.math_utils import add


@pytest.mark.parametrize(
    "a, b, expected",
    [
        (2, 3, 5),
        (-1, 1, 0),
        (0.5, 0.25, 0.75),
    ],
)
def test_add(a, b, expected):
    assert add(a, b) == expected
```

Each row is reported as its own test case, so a failure names the input that
broke rather than the function.

## Fixtures

A fixture builds something several tests need. A temporary JSON config, say:

```python
import json
import pytest


@pytest.fixture
def config_file(tmp_path):
    path = tmp_path / "config.json"
    path.write_text(json.dumps({"sample_rate": 16000}))
    return path


def test_loads_sample_rate(config_file):
    config = json.loads(config_file.read_text())
    assert config["sample_rate"] == 16000
```

`tmp_path` is built in: every test gets a clean temporary directory, so nothing
writes into a real data folder.

Fixtures shared across files go in `tests/conftest.py`:

```python
import pytest


@pytest.fixture
def sample_audio_config():
    return {
        "sample_rate": 16000,
        "channels": 1,
        "duration_s": 1.0,
    }
```

Any test under `tests/` can then take `sample_audio_config` as an argument
without importing anything.

## Mocking what you do not control

Unit tests should not need the network, a database, or hardware. Mock at the
boundary.

```python
# src/my_project/api.py
import requests


def get_model_version() -> str:
    response = requests.get("https://example.com/model/version", timeout=5)
    response.raise_for_status()
    return response.json()["version"]
```

```python
from unittest.mock import Mock, patch

from my_project.api import get_model_version


@patch("my_project.api.requests.get")
def test_get_model_version(mock_get):
    fake_response = Mock()
    fake_response.json.return_value = {"version": "1.2.0"}
    mock_get.return_value = fake_response

    assert get_model_version() == "1.2.0"
    mock_get.assert_called_once()
```

```{warning} Patch where it is used
`@patch("my_project.api.requests.get")`, not `@patch("requests.get")`. The name
you replace is the one the module under test looks up, not the one it was
originally defined in. Getting this backwards produces a test that passes while
still hitting the network.
```

## A strategy for ML and signal-processing code

The problem with testing this kind of code is that the real inputs are large.
Split the suite by cost:

| Kind | What it checks | Data | When |
| --- | --- | --- | --- |
| Unit | config parsing, scaling, feature shapes, validation | tiny synthetic arrays | every commit |
| Integration | modules together — config → preprocessing → features | a small fixture dataset | before a merge |
| End to end | the whole training or inference pipeline | representative but controlled | nightly, or at a release |

For a preprocessing function, assert the properties rather than a whole output
array:

```python
import numpy as np

from my_project.audio import normalize_audio


def test_normalize_audio_limits_peak_and_preserves_shape():
    audio = np.array([0.0, 2.0, -4.0], dtype=np.float32)

    output = normalize_audio(audio)

    assert output.shape == audio.shape
    assert output.dtype == np.float32
    assert np.max(np.abs(output)) == 1.0
```

Shape, dtype and peak are cheap to check, survive a refactor, and do not need a
stored reference array that goes stale. Generated inputs also keep the suite
independent of any environment variable pointing at a recordings database.

## Configuration

In `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
python_files = ["test_*.py"]
addopts = "-ra"
markers = [
  "slow: tests that take longer or need larger data",
  "integration: tests that combine multiple components",
]
```

Mark the expensive ones:

```python
import pytest


@pytest.mark.slow
def test_full_pipeline_on_small_dataset():
    ...
```

and choose:

```bash
python -m pytest -m "not slow"
python -m pytest -m slow
```

Declaring markers in `pyproject.toml` matters — an unregistered marker is a
warning today and a silent typo tomorrow.

## Coverage

```bash
python -m pip install pytest-cov
python -m pytest --cov=my_project --cov-report=term-missing
```

`term-missing` lists the lines that never ran. Read it as a list of behaviour
you have not checked yet, not as a number to drive to 100.

## The daily loop

```bash
# while working
python -m pytest tests/test_changed_module.py -v

# before pushing
python -m pytest -m "not slow"

# before a merge request
python -m pytest --cov=my_project --cov-report=term-missing
```

When you fix a bug, write the test that reproduces it first. That test is what
stops the bug coming back six months later.

## Checklist

- Tests live in `tests/`, named `test_*.py`.
- One test checks one behaviour.
- Plain `assert` — pytest rewrites it into a useful failure message.
- Fixtures for shared setup, `tmp_path` for anything that touches disk.
- Network, hardware and large datasets are mocked in unit tests.
- The default suite is fast enough that running it is not a decision.
- `python -m pytest` passes before you push.
