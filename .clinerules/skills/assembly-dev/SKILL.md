---
name: assembly-dev
description: Nova-16 assembly development workflow — assemble .asm to .bin, run headless, debug, and validate register/graphics state.
---

# Assembly Development Workflow

Use this skill when writing, assembling, running, or debugging Nova-16 assembly programs (`.asm` files).

## 1. Assemble a Program

Assemble a `.asm` source file into a `.bin` binary (also produces `.org` and `.sym` files):

```powershell
py -3.15 nova_assembler.py asm/program.asm
```

The `.sym` symbol table is optional but useful for debugging symbol-to-address lookups.

## 2. Run Headlessly

Run the binary without a GUI for a fixed number of cycles:

```powershell
py -3.15 nova_main.py --headless asm/program.bin --cycles 10000
```

Use headless mode for CI/testing and for validating register state and pixel output without rendering overhead.

## 3. Run with GUI

```powershell
py -3.15 nova_main.py asm/program.bin
```

## 4. Disassemble a Binary

Inspect a compiled binary back into assembly for verification:

```powershell
py -3.15 nova_disassembler.py asm/program.bin
```

## 5. Validate Register State (Python pattern)

When testing or debugging in Python, capture final register and flag state:

```python
# Access via properties
print(f"R0: 0x{proc.r0:02X}")
print(f"P0: 0x{proc.p0:04X}")

# Bulk register state
print(f"R0-R9: {[f'0x{r:02X}' for r in proc.Rregisters[:10]]}")
print(f"P0-P9: {[f'0x{r:04X}' for r in proc.Pregisters[:10]]}")

# Flags
print(f"Z={proc.flags[7]}, C={proc.flags[6]}, S={proc.flags[1]}, O={proc.flags[2]}")
```

## 6. Error Handling Pattern

```python
try:
    proc.step()
except Exception as e:
    print(f"Error at PC: 0x{proc.pc:04X}: {e}")
```

## 7. Memory Layout Reference

| Range | Purpose |
|-------|---------|
| 0x0000-0x00FF | Zero page (fast access) |
| 0x0100-0x011F | Interrupt vectors (8 vectors × 4 bytes) |
| 0x0120-0xEFFF | General memory |
| 0xF000-0xF0FF | Sprite control blocks (16 sprites × 16 bytes) |

## Related Skills

- `debugging.md` — CPU debugger and profiling workflows
- `testing.md` — pytest test suite execution and validation
- `mcp-server.md` — MCP server for LLM-driven development