---
name: debugging
description: Nova-16 CPU debugger and profiling workflows — interactive debugging, memory profiling, CPU profiling, and GPU profiling.
---

# Debugging and Profiling Workflow

Use this skill when debugging Nova-16 CPU behavior, profiling performance, or inspecting memory and graphics state.

## 1. Interactive Debugger

Run the interactive debugger on a binary:

```powershell
py -3.15 nova_debugger.py program.bin
```

## 2. CPU Profiling

Profile CPU instruction execution:

```powershell
py -3.15 nova_profiler.py program.bin
```

## 3. Memory Profiling

Profile memory access patterns and export a profile:

```powershell
py -3.15 nova_memory_profiler.py program.bin --export profile_output
```

## 4. GPU Profiling

Profile graphics rendering performance:

```powershell
py -3.15 nova_gpu_profiler.py program.bin
```

## 5. Graphics Monitoring

Monitor graphics state and pixel output:

```powershell
py -3.15 nova_graphics_monitor.py program.bin
```

## 6. Linker

Link object files or resolve symbols:

```powershell
py -3.15 nova_linker.py program.bin
```

## 7. Python Debugging Pattern

When debugging in Python, always capture PC and error details on exceptions:

```python
try:
    proc.step()
except Exception as e:
    print(f"Error at PC: 0x{proc.pc:04X}: {e}")
```

Inspect register and flag state after execution:

```python
print(f"R0-R9: {[f'0x{r:02X}' for r in proc.Rregisters[:10]]}")
print(f"P0-P9: {[f'0x{r:04X}' for r in proc.Pregisters[:10]]}")
print(f"Z={proc.flags[7]}, C={proc.flags[6]}, S={proc.flags[1]}, O={proc.flags[2]}")
```

## Related Skills

- `assembly-dev.md` — Assembly development workflow
- `testing.md` — Test suite execution and validation