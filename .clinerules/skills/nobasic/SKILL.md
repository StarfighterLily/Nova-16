---
name: nobasic
description: NoBASIC high-level language compiler workflow — compile .nb to .asm, assemble to .bin, run headlessly.
---

# NoBASIC Compiler Workflow

Use this skill when developing programs in the NoBASIC high-level language, which compiles to Nova-16 assembly and then to binary.

## 1. Compile NoBASIC to Assembly

```powershell
cd NoBASIC
py -3.15 nobasic_compiler.py program.nb --output program.asm
```

## 2. Assemble to Binary

From the project root:

```powershell
py -3.15 nova_assembler.py NoBASIC/program.asm
```

## 3. Run Headlessly

```powershell
py -3.15 nova_main.py --headless NoBASIC/program.bin --cycles 10000
```

## 4. Full Pipeline Example

```powershell
cd NoBASIC
py -3.15 nobasic_compiler.py program.nb --output program.asm
cd ..
py -3.15 nova_assembler.py NoBASIC/program.asm
py -3.15 nova_main.py --headless NoBASIC/program.bin --cycles 10000
```

## 5. NoBASIC Directory Structure

- `NoBASIC/` — High-level BASIC-type language compiler (optional)
- `NoBASIC/nobasic_compiler.py` — The compiler entry point
- `NoBASIC/examples/` — Example `.nb` programs

## Related Skills

- `assembly-dev.md` — Assembly development workflow (step 2-3 of this pipeline)
- `testing.md` — Test suite execution and validation