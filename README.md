# NES Skills

NES/Famicom reverse-engineering and development skill pack.

## Skills

| Skill | Description |
|-------|-------------|
| [fceux-lua](skills/fceux-lua/SKILL.md) | Write and run FCEUX Lua scripts for NES ROM automation — screenshots, PPU memory dumps (CHR/nametable/palette), automated joypad input, code execution tracing, and API discovery. Bundles FCEUX 2.6.6 for Windows. |
| [retrodisasm](skills/retrodisasm/SKILL.md) | Disassemble NES and CHIP-8 ROMs into bit-perfect reassemblable assembly using retrodisasm. Supports ca65/asm6/nesasm/retroasm output, CDL-assisted code/data separation, batch processing, and output verification. Bundles prebuilt binaries for Windows/macOS/Linux. |
| *nes-format* | *Planned* — NES ROM format reference (.nes / iNES 2.0 header, mapper docs). |
| *6502-assembly* | *Planned* — 6502 assembly language reference and patterns for NES reverse-engineering. |

> **TODO:** `nes-format` and `6502-assembly` are on another work machine — will be committed next sync.

## Typical Workflow

```
ROM → [fceux-lua: dump PPU, trace execution, capture CDL] → [retrodisasm: disassemble with CDL] → .asm
```

1. Use **fceux-lua** to explore the ROM: take screenshots, dump graphics, trace code execution, and capture CDL data.
2. Feed the CDL into **retrodisasm** for accurate code/data separation in the final assembly output.

---

# NES 技能包

NES/FC 逆向与开发技能包。

## 技能列表

| 技能 | 描述 |
|------|------|
| [fceux-lua](skills/fceux-lua/SKILL.md) | 编写和运行 FCEUX Lua 脚本，实现 NES ROM 自动化 — 截图、PPU 内存转储（CHR/命名表/调色板）、自动手柄输入、代码执行追踪以及 API 发现。附带 Windows 版 FCEUX 2.6.6。 |
| [retrodisasm](skills/retrodisasm/SKILL.md) | 使用 retrodisasm 将 NES 和 CHIP-8 ROM 反汇编为可精确还原的汇编代码。支持 ca65/asm6/nesasm/retroasm 输出、CDL 辅助代码/数据分离、批量处理和输出验证。附带 Windows/macOS/Linux 预编译二进制。 |
| *nes-format* | *计划中* — NES ROM 格式参考（.nes / iNES 2.0 头、Mapper 文档）。 |
| *6502-assembly* | *计划中* — 6502 汇编参考与 NES 逆向常用模式。 |

> **TODO:** `nes-format` 和 `6502-assembly` 在另一台工作电脑上，下次同步时提交。

## 典型工作流

```
ROM → [fceux-lua: 导出 PPU、追踪执行、捕获 CDL] → [retrodisasm: 结合 CDL 反汇编] → .asm
```

1. 使用 **fceux-lua** 探索 ROM：截图、导出图形数据、追踪代码执行、捕获 CDL 数据。
2. 将 CDL 提供给 **retrodisasm**，在最终汇编输出中实现精确的代码/数据分离。
