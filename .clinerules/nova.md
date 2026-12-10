## Agent Skills

Agent skills are detailed workflow guides stored in `.clinerules/skills/`. Each skill covers a specific development task with step-by-step instructions, commands, and patterns.

| Skill | File | Description |
|-------|------|-------------|
| `assembly-dev` | `.clinerules/skills/assembly-dev.md` | Assemble `.asm` to `.bin`, run headlessly, debug, validate register/graphics state |
| `mcp-server` | `.clinerules/skills/mcp-server.md` | Start MCP server, use ~30+ tools for assembly, debugging, graphics, memory, sound |
| `nobasic` | `.clinerules/skills/nobasic.md` | Compile `.nb` to `.asm`, assemble to `.bin`, run headlessly |
| `debugging` | `.clinerules/skills/debugging.md` | Interactive debugger, memory/CPU/GPU profiling, graphics monitoring |
| `testing` | `.clinerules/skills/testing.md` | Pytest markers, headless validation, register/flag state checks |

Use these skills when performing the corresponding tasks — they contain the canonical commands, patterns, and validation steps.

## Development Workflows

### Assembly Development (Primary)