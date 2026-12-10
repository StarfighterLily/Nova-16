---
name: mcp-server
description: Nova-16 MCP server — start the server, use its ~30+ tools for assembly, debugging, graphics, memory, and sound control via LLM clients.
---

# MCP Server Skill

Use this skill when you want to control the Nova-16 emulator through the Model Context Protocol (MCP) server, enabling LLM-driven development and automation.

## 1. Start the MCP Server

```powershell
py -3.15 nova_mcp_server.py
```

Or via batch file:

```powershell
start_mcp_server.bat
```

## 2. Available Tools (~30+)

The MCP server provides tools across these categories:

| Category | Example Tools |
|----------|---------------|
| Assembly | assemble_program, disassemble_binary, list_symbols |
| Debugging | step_cpu, get_registers, get_flags, get_pc, set_breakpoint |
| Graphics | get_screen_pixels, get_sprite_state, export_png |
| Memory | read_memory, write_memory, dump_memory_region |
| Sound | play_sound, set_waveform, set_frequency, set_volume |
| CPU | get_instruction_info, list_opcodes |
| Bus/Events | publish_event, subscribe_event, list_subscriptions |

## 3. Python Usage Pattern

```python
from nova_mcp_server import NovaMCPServer

server = NovaMCPServer()
# Call tools via the server's tool registry
result = server.call_tool("assemble_program", {"source": "MOV R0, 42\nHLT"})
```

## 4. MCP Client Connection

Connect from VS Code Copilot, Claude Desktop, or any MCP-compatible client to the running server on its default port.

## 5. Optional Dependencies

- **MCP package**: `pip install mcp` — required for full MCP protocol support
- **Pillow/PIL**: Required for PNG export (`graphics_export_png` tool)

## Related Skills

- `assembly-dev.md` — Assembly development workflow
- `debugging.md` — Debugger and profiling workflows