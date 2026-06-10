# NES Mapper Reference

Overview of the NES mapper system, numbering, classification, and detailed specifications for the most common mappers.

---

## What Is a Mapper?

A mapper is the hardware configuration inside an NES cartridge — the circuits and chips that define how the cartridge interacts with the console. "Mapper" comes from "memory mapping": translating the cartridge's ROM and RAM into the CPU's and PPU's address spaces. Mappers bypass the NES's native 40KB limit via bank switching and add features like save RAM, scanline interrupts, and expansion audio.

Mapper numbers come from the iNES emulator's numbering scheme. NES 2.0 extends this to 12 bits (0–4095) and adds submappers to disambiguate variants that share the same iNES number.

## Mapper Numbering System

| Range | NES 2.0 Plane | Notes |
|-------|---------------|-------|
| 0–255 | Plane 0 | iNES 1.0 range; does not require NES 2.0 header |
| 256–511 | Plane 1 | Requires NES 2.0 header |
| 512–767 | Plane 2 | Requires NES 2.0 header |

**Submappers** (NES 2.0 byte 8 bits 7–4, values 0–15): disambiguate hardware variants that share a mapper number. For example, MMC1 boards with 32KB unbanked PRG use mapper 1 submapper 5.

## Mapper Classification

### By Hardware Type

| Category | Description | Examples |
|----------|-------------|----------|
| **Discrete logic** | Simple 7400-series chips (74HC161, 74HC32, etc.). Prone to bus conflicts unless avoided in design. | NROM (0), UxROM (2), CNROM (3), AxROM (7), GxROM (66), Color Dreams (11) |
| **ASIC** | Custom chips (Nintendo MMC, Konami VRC, Namco, Sunsoft). More features, no bus conflicts on original boards. | MMC1 (1), MMC3 (4), MMC5 (5), VRC6 (24/26), FME-7 (69) |

### By Manufacturer / Category

| Category | Mapper range |
|----------|-------------|
| **Nintendo** | 0–10, 13, 34 (MMC1, MMC2, MMC3, MMC4, MMC5, MMC6) |
| **Konami VRC** | 21–26, 73, 75, 85 |
| **Namco** | 19, 76, 88, 206, 210 |
| **Sunsoft** | 67, 68, 69, 89, 93 |
| **Bandai** | 16, 17, 153, 157, 159 |
| **Jaleco** | 18, 72, 78, 86, 87, 140 |
| **Taito** | 33, 48, 76 |
| **Irem** | 32, 65, 77, 78 |
| **Camerica/Codemasters** | 71, 232 |
| **Color Dreams / Wisdom Tree** | 11 |
| **Homebrew** | Higher numbers (>256), assigned by request |
| **Bootleg / Pirate** | Many in 100–255 range |
| **Generic / Unclassified** | Various |

### By Feature

| Feature | Common mappers |
|---------|---------------|
| **No mapper (no bank switching)** | 0 (NROM) |
| **PRG switching only** | 2 (UxROM), 7 (AxROM), 180 (Crazy Climber) |
| **CHR switching only** | 3 (CNROM) |
| **PRG + CHR switching** | 1 (MMC1), 4 (MMC3), 19 (Namco 163), 69 (FME-7) |
| **Scanline IRQ** | 4 (MMC3), 5 (MMC5), 19 (Namco 163), 21–26 (VRC), 64 (RAMBO-1), 69 (FME-7) |
| **Expansion audio** | 5 (MMC5), 19 (Namco 163), 24/26 (VRC6), 69 (FME-7 5B variant), 85 (VRC7) |
| **Software-controlled mirroring** | 1 (MMC1), 4 (MMC3), 5 (MMC5), VRC series |
| **Battery-backed PRG-RAM** | Optional on many ASIC mappers |
| **CHR-RAM (no CHR-ROM)** | Common on discrete-logic boards |

---

## Bus Conflicts

On discrete-logic boards, when the CPU writes to a bank-switching register, the data bus sees both the CPU's value AND the ROM value at that address simultaneously. If they differ, the result is the bitwise AND of both values.

**Workaround:** Games write to a ROM address containing the same value they want to write (e.g., write `$04` to an address in ROM that also reads as `$04`). This requires a "bank table" of all possible values pre-stored in ROM.

ASIC mappers (MMC1, MMC3, etc.) and later discrete-logic boards avoid bus conflicts by gating the ROM /OE with R/W. NES 2.0 byte 10 bit 6 indicates whether bus conflicts should be emulated.

---

## Quick Reference Table

Common iNES mappers with key features:

| # | Name | Type | PRG | CHR | Mirror | IRQ | Audio | Notes |
|---|------|------|-----|-----|--------|-----|-------|-------|
| 0 | NROM | Discrete | ≤32KB fixed | 8KB fixed | Fixed | No | No | No mapper; simplest cartridge |
| 1 | MMC1 | ASIC | ≤256KB (512KB via CHR reuse) | ≤128KB | SW | No | No | Serial port config; submapper 5=32KB unbanked PRG |
| 2 | UxROM | Discrete | ≤256KB (one switchable 16KB bank) | CHR-RAM | Fixed | No | No | Fixed last bank at $C000; bus conflicts |
| 3 | CNROM | Discrete | 32KB fixed | ≤256KB switchable (8KB) | Fixed | No | No | Bus conflicts |
| 4 | MMC3 | ASIC | ≤512KB | ≤256KB | SW | Yes | No | 8+8+fixed PRG; 2×2KB+4×1KB CHR; scanline counter |
| 5 | MMC5 | ASIC | ≤1024KB | ≤1024KB | SW | Yes | Yes | Extended attributes, vertical split, multiplier |
| 7 | AxROM | Discrete | ≤256KB (one switchable 32KB bank) | CHR-RAM | SW (1-bit) | No | No | Bus conflicts |
| 9 | MMC2 | ASIC | 128KB fixed | 2×4KB switchable | Fixed | No | No | Latch-based CHR switching via PPU reads |
| 10 | MMC4 | ASIC | 128KB fixed | 2×4KB switchable | Fixed | No | No | Like MMC2, additional features |
| 11 | Color Dreams | Discrete | ≤128KB | CHR-RAM | Fixed | No | No | Two 32KB PRG banks; bus conflicts |
| 13 | CPROM | Discrete | 32KB fixed | 2×4KB CHR-RAM banks | Fixed | No | No | CHR-RAM bank switching |
| 19 | Namco 163 | ASIC | ≤512KB | ≤128KB | SW | Yes | Yes | Wavetable audio; internal RAM; NES 2.0 for battery flag |
| 21 | VRC4a/c | ASIC | ≤256KB | ≤512KB | SW | Yes | No | Konami; two PCB layouts |
| 22 | VRC2a | ASIC | ≤256KB | ≤256KB | Fixed | Yes | No | Konami |
| 23 | VRC2b/4e | ASIC | ≤256KB | ≤256KB | SW | Yes | No | Konami; two PCB layouts |
| 24 | VRC6a | ASIC | ≤256KB | ≤256KB | SW | Yes | Yes | Konami; 2 pulse + saw channels |
| 25 | VRC4b/d | ASIC | ≤256KB | ≤512KB | SW | Yes | No | Konami; two PCB layouts |
| 26 | VRC6b | ASIC | ≤256KB | ≤256KB | SW | Yes | Yes | Konami; 2 pulse + saw channels |
| 34 | BNROM / NINA-001 | Discrete | ≤128KB | CHR-RAM | Fixed | No | No | 32KB PRG switch like AxROM; bus conflicts |
| 64 | RAMBO-1 | ASIC | ≤512KB | ≤256KB | SW | Yes | No | MMC3 clone; extra PRG-RAM banking |
| 66 | GxROM | Discrete | ≤128KB | Same as PRG | Fixed | No | No | PRG+CHR switch together; bus conflicts |
| 68 | After Burner | Discrete | ≤512KB | CHR-ROM | Fixed | No | No | ROM-based nametables (attribute-only) |
| 69 | FME-7 / Sunsoft 5B | ASIC | ≤512KB | ≤256KB | SW | Yes | Optional | 5B variant adds YM2149-like audio |
| 71 | Camerica | Discrete | ≤256KB | CHR-RAM | Fixed | No | No | UxROM variant with CIC defeat |
| 73 | VRC3 | ASIC | ≤256KB | ≤256KB | Fixed | Yes | No | Simple IRQ; Salamander |
| 85 | VRC7 | ASIC | ≤256KB | ≤256KB | SW | Yes | Yes | FM synthesis audio (YM2413 derivative); Lagrange Point |
| 118 | MMC3 variant | ASIC | ≤512KB | ≤256KB | Independent | Yes | No | TxSROM; independent mirroring control |
| 119 | MMC3 variant | ASIC | ≤512KB | CHR-ROM+RAM | SW | Yes | No | TQROM; simultaneous CHR-ROM and CHR-RAM |
| 180 | Crazy Climber | Discrete | ≤256KB | CHR-RAM | Fixed | No | No | UxROM with AND gate; fixed first bank |
| 206 | DxROM / Namco 118 | ASIC | ≤128KB | ≤128KB | Fixed | No | No | MMC3 predecessor; no IRQ, simplified registers |
| 210 | Namco 175/340 | ASIC | ≤512KB | ≤128KB | SW | No | No | Namco 163 with reduced feature set |
| 232 | Camerica Quattro | Discrete | ≤256KB | CHR-RAM | Fixed | No | No | Multicart version of mapper 71 |
| 342 | COOLGIRL | ASIC | ≤2048KB | CHR-RAM | SW | No | No | Flash saves via mapper registers |

---

## Detailed Mapper Specifications

### Mapper 0 — NROM (No Mapper)

The simplest cartridge, no bank switching hardware.

| Feature | Specification |
|---------|---------------|
| PRG-ROM | 16KB or 32KB (mirrored if 16KB) |
| CHR | 8KB CHR-ROM or CHR-RAM |
| Mirroring | Fixed by solder pads (vertical or horizontal) |
| Bus conflicts | No |
| IRQ | No |
| Audio | No |

32KB PRG maps linearly to $8000–$FFFF. 16KB PRG is mirrored at $8000 and $C000.

### Mapper 1 — MMC1

Nintendo's first ASIC mapper (SxROM boards), released April 1987. Uses a serial interface: writes to $8000–$FFFF feed a 5-bit shift register LSB-first. A write with bit 7 set resets the shift register.

**Registers:**

| Address | Register | Bits |
|---------|----------|------|
| $8000–$9FFF | Control | Mirroring (2 bits), PRG mode (2 bits), CHR mode |
| $A000–$BFFF | CHR Bank 0 | 4KB/8KB CHR bank at PPU $0000 |
| $C000–$DFFF | CHR Bank 1 | 4KB CHR bank at PPU $1000 |
| $E000–$FFFF | PRG Bank | 16KB bank + PRG-RAM enable (MMC1B) |

**PRG Modes (Control bits 2–3):**
- 0/1: Switch 32KB at $8000 (low bit of bank ignored)
- 2: Fix first bank at $8000, switch 16KB at $C000
- 3: Fix last bank at $C000, switch 16KB at $8000 (default)

**CHR Modes (Control bit 4):**
- 0: Switch 8KB at a time
- 1: Switch two independent 4KB banks

**Board Variants:** SEROM/SHROM (32KB unbanked PRG, submapper 5), SNROM (CHR bit as PRG-RAM enable), SUROM (512KB via CHR line), SXROM (32KB PRG-RAM), SOROM (16KB PRG-RAM).

**MMC1A vs MMC1B:** MMC1A (mapper 155) uses PRG bank bit 4 to bypass fixed bank logic for A17. MMC1B uses bit 4 as PRG-RAM disable (1=disabled).

### Mapper 2 — UxROM

Discrete-logic board (74HC161 + 74HC32). 155 licensed games.

| Feature | Specification |
|---------|---------------|
| PRG-ROM | ≤256KB (UNROM: 3-bit, UOROM: 4-bit) |
| CHR | 8KB CHR-RAM (or fixed CHR-ROM) |
| Mirroring | Fixed (solder pads) |
| Bus conflicts | Yes (original boards) |
| IRQ | No |

**Bank Select ($8000–$FFFF):** Bits 3–0 select 16KB PRG bank at $8000–$BFFF. $C000–$FFFF fixed to last bank.

**Variants:** UNROM (3-bit, 128KB), UOROM (4-bit, 256KB), mapper 180 (Crazy Climber — AND gate instead of OR, swapped fixed/switchable regions), mapper 71 (Camerica — CIC defeat).

### Mapper 4 — MMC3

Nintendo's most used ASIC mapper (TxROM boards), released Q4 1988. Scanline IRQ counter enables raster effects and split-screen scrolling.

| Feature | Specification |
|---------|---------------|
| PRG-ROM | ≤512KB |
| PRG-RAM | 8KB (optional) |
| CHR | ≤256KB |
| Bus conflicts | No |
| IRQ | Yes (PPU A12-triggered scanline counter) |

**PRG Layout:** Two 8KB switchable banks + one 16KB fixed bank at $C000/$E000 (or swapped via mode bit).

**CHR Layout:** Two 2KB banks + four 1KB banks, with A12 inversion for sprite/BG side swapping.

**Register Map:** 4 register pairs at even/odd addresses in $8000–$FFFF:
- $8000/$8001: Bank Select / Bank Data
- $A000/$A001: Mirroring / PRG-RAM Protect
- $C000/$C001: IRQ Latch / IRQ Reload
- $E000/$E001: IRQ Disable / IRQ Enable

**IRQ Counter:** Decrements on filtered PPU A12 rising edges (once per scanline in standard configuration). N+1 scanlines per IRQ (N = latch value). Two known revisions: NEC (older, single IRQ at latch=$00) and Sharp (newer, IRQ every scanline at latch=$00).

**Variants:** Mapper 118 (TKSROM — independent mirroring), Mapper 119 (TQROM — CHR-ROM + CHR-RAM simultaneously), Mapper 206 (DxROM — simplified predecessor, no IRQ), submapper 004:1 (MMC6).

### Mapper 5 — MMC5

Nintendo's most advanced NES ASIC (ExROM boards).

| Feature | Specification |
|---------|---------------|
| PRG-ROM | ≤1024KB |
| PRG-RAM | ≤64KB |
| CHR | ≤1024KB |
| Mirroring | Software-controlled (4-screen capability) |
| IRQ | Yes (scanline + scanline-in-tile via PPU fetches) |
| Audio | Yes (two pulse-wave channels) |
| Extra | Hardware multiplier (8×8 → 16), extended attributes, vertical split screen |

### Mapper 7 — AxROM

Discrete logic (74HC161). Switches a single 32KB PRG window at $8000–$FFFF. Single-bit mirroring control. Bus conflicts on original boards.

### Mapper 19 — Namco 163

Namco's ASIC with wavetable audio. Up to 8 channels of 4-bit wavetable synthesis from mapper-internal RAM. PRG switching in 8KB or 16KB banks, CHR in 1KB banks. NES 2.0 required to express battery-backed internal RAM.

### Mapper 24/26 — VRC6

Konami's ASIC with expansion audio:
- 2 pulse-wave channels (8-level duty cycle, 12-bit frequency, 4-bit volume)
- 1 sawtooth channel (7-bit accumulator, 12-bit frequency, 6-bit volume)
- 1KB CHR banking
- Scanline IRQ
- Two pinouts: VRC6a (mapper 24) and VRC6b (mapper 26)

### Mapper 69 — FME-7 / Sunsoft 5B

Sunsoft ASIC used in *Batman: Return of the Joker* and others.

| Feature | Specification |
|---------|---------------|
| PRG-ROM | ≤512KB |
| CHR | ≤256KB |
| Mirroring | Software-controlled |
| IRQ | Yes (16-bit CPU-cycle counter) |

**Command register** at $8000 selects which internal register (0–F) the **parameter register** at $A000 accesses. 8KB PRG banks at $8000/$A000/$C000/$E000. 1KB CHR banks.

**Sunsoft 5B variant:** Adds YM2149-derived 3-channel audio (square waves + noise + envelope). Used in *Gimmick!*.

### Mapper 11 — Color Dreams

Unlicensed discrete-logic board. Two 32KB PRG banks selected via $8000–$FFFF write value bit 1. CHR-RAM only. Suffers from bus conflicts.

### Mapper 66 — GxROM

Discrete logic (74HC161). PRG and CHR switch together: one 32KB PRG + 8KB CHR bank pair selected by $8000–$FFFF write. Bus conflicts on original boards.

### Mapper 85 — VRC7

Konami's VRC with YM2413-derived FM synthesis (6 channels, 2-operator FM, built-in instrument ROM). Used only in *Lagrange Point*. Same banking as VRC4 but with fewer PRG address lines.

---

## Expansion Audio Summary

| Mapper | Chip | Audio Type |
|--------|------|-----------|
| 5 | MMC5 | 2 pulse channels |
| 19 | Namco 163 | Up to 8 wavetable channels |
| 24, 26 | VRC6 | 2 pulse + 1 sawtooth |
| 69 (5B) | Sunsoft 5B | 3 channels (YM2149-style) |
| 85 | VRC7 | 6-channel FM synthesis |
| 210 (Namco 175/340) | Namco 175/340 | Mono sample playback |

Expansion audio only works on Famicom (cartridge slot pins 45/46 route audio to the console). NES requires a modification to hear expansion audio.

---

## Mirroring Types

| Type | CIRAM A10 | PPU equivalent |
|------|-----------|----------------|
| Horizontal ("vertical mirroring") | PPU A10 | Vertical arrangement |
| Vertical ("horizontal mirroring") | PPU A11 | Horizontal arrangement |
| One-screen lower | Fixed 0 | Single nametable A |
| One-screen upper | Fixed 1 | Single nametable B |
| Four-screen | Dedicated VRAM | Extra 2KB RAM on cart |
| Mapper-controlled | Mapper output | Software-selectable |

Naming confusion: "horizontal mirroring" means the screen scrolls vertically (CIRAM A10 = PPU A11). "Vertical mirroring" means the screen scrolls horizontally (CIRAM A10 = PPU A10).

---

## Web Links

- [Mapper overview](https://www.nesdev.org/wiki/Mapper) — mapper concept, numbering, classification
- [List of mappers](https://www.nesdev.org/wiki/List_of_mappers) — complete list by mapper number
- [MMC1](https://www.nesdev.org/wiki/MMC1) — Nintendo SxROM, serial-port ASIC
- [UxROM](https://www.nesdev.org/wiki/UxROM) — Nintendo discrete-logic UNROM/UOROM
- [MMC3](https://www.nesdev.org/wiki/MMC3) — Nintendo TxROM, scanline IRQ counter
- [MMC5](https://www.nesdev.org/wiki/MMC5) — Nintendo ExROM, advanced ASIC
- [AxROM](https://www.nesdev.org/wiki/AxROM) — Nintendo single 32KB bank switch
- [CNROM](https://www.nesdev.org/wiki/CNROM) — Nintendo CHR-only bank switch
- [VRC6](https://www.nesdev.org/wiki/VRC6) — Konami ASIC with expansion audio
- [VRC7](https://www.nesdev.org/wiki/VRC7) — Konami ASIC with FM synthesis
- [Namco 163](https://www.nesdev.org/wiki/Namco_163) — Namco ASIC with wavetable audio
- [FME-7](https://www.nesdev.org/wiki/FME-7) — Sunsoft FME-7 / 5B
- [Discrete logic mappers](https://www.nesdev.org/wiki/Category:%22Discrete%22_mappers) — 7400-series simple mappers
- [ASIC mappers](https://www.nesdev.org/wiki/Category:ASIC_mappers) — custom chip mappers
- [Expansion audio](https://www.nesdev.org/wiki/Expansion_audio) — cartridge audio chips
- [Bus conflicts](https://www.nesdev.org/wiki/Bus_conflict) — discrete-logic bus contention
- [Mirroring](https://www.nesdev.org/wiki/Mirroring) — nametable arrangement details
- [NES 2.0 submappers](https://www.nesdev.org/wiki/NES_2.0_submappers) — submapper assignment list
- [iNES](https://www.nesdev.org/wiki/INES) — iNES file format header reference
- [NES 2.0](https://www.nesdev.org/wiki/NES_2.0) — NES 2.0 file format specification
