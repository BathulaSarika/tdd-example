# TDD Example

A small calculator project demonstrating test-driven development with Python
and pytest.

## Setup

Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

On Windows, activate it with:

```powershell
venv\Scripts\activate
```

Install pytest:

```bash
python -m pip install pytest
```

## Run the tests

```bash
pytest -v
```

The test suite covers addition, subtraction, multiplication, division, and
division by zero. Division by zero raises a `ValueError`.

## Calculator functions

`calculator.py` provides:

- `add(a, b)`
- `subtract(a, b)`
- `multiply(a, b)`
- `divide(a, b)`

The project follows the TDD cycle: write a failing test (RED), implement the
behavior to make it pass (GREEN), then refactor while keeping the tests green.
