---
name: testing
description: Nova-16 test suite execution — pytest markers, headless validation, register/flag state checks, and high-coverage test creation.
---

# Testing Workflow

Use this skill when running the Nova-16 test suite, creating new tests, or validating behavior after changes.

## 1. Run the Full Test Suite

```powershell
pytest
```

## 2. Run Tests by Marker

```powershell
pytest -m unit              # Unit tests only
pytest -m integration       # Integration tests
pytest -m cpu               # CPU instruction tests
pytest -m assembler         # Assembler pipeline tests
pytest -m graphics          # Graphics rendering tests
pytest -m sound             # Audio system tests
pytest -m memory            # Memory access and caching tests
pytest -m slow              # Slow-running tests (> 5s)
```

## 3. Run Specific Test File

```powershell
pytest tests/unit/test_cpu.py
```

## 4. Headless Validation Pattern

When testing graphical programs, run headlessly and verify register data and visible pixel reports:

```python
proc, mem, gfx = run_headless(program_path, max_cycles=10000)
print(f"Final PC: 0x{proc.pc:04X}")
screen = gfx.screen
non_zero_pixels = (screen != 0).sum()
print(f"Graphics: {non_zero_pixels} non-black pixels")
```

## 5. Register State Validation

Always capture final register state after test execution:

```python
print(f"R0-R9: {[f'0x{r:02X}' for r in proc.Rregisters[:10]]}")
print(f"P0-P9: {[f'0x{r:04X}' for r in proc.Pregisters[:10]]}")
print(f"Flags: Z={proc.flags[7]}, C={proc.flags[6]}, S={proc.flags[1]}, O={proc.flags[2]}")
```

## 6. Test Markers Reference

| Marker | Description |
|--------|-------------|
| `unit` | Fast, isolated tests (< 1s) |
| `integration` | Component interaction tests |
| `cpu` | CPU instruction tests |
| `assembler` | Assembler pipeline tests |
| `graphics` | Graphics rendering tests |
| `sound` | Audio system tests |
| `memory` | Memory access and caching tests |
| `slow` | Slow-running tests (> 5s) |

## 7. Pytest Configuration

- Config file: `pytest.ini`
- Test paths: `tests`, `NoBASIC/tests`
- Strict markers enabled (`--strict-markers`)
- Verbose output with short tracebacks (`-v --tb=short`)

## 8. Conftest Fixtures

Shared fixtures available in `tests/conftest.py`:

- `memory` — Fresh memory instance
- `graphics` — Fresh graphics instance
- `sound_system` — Fresh sound system
- `keyboard_device` — Fresh keyboard device
- `cpu` — CPU with all components
- `bus` — Fresh event bus
- `cpu_with_timer` — CPU wired with event bus, timer, interrupt controller
- `memory_with_bus` — Memory connected to event bus and graphics
- `test_program` — Sample assembly test program
- `assembler` — Assembler instance
- `disassembler` — Disassembler instance

## Related Skills

- `assembly-dev.md` — Assembly development workflow
- `debugging.md` — Debugger and profiling workflows