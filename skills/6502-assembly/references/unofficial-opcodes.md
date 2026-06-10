# NES 2A03 Unofficial Opcodes

The 6502's 130-entry microcode decode ROM leaves gaps — when an opcode hits a combination the original design didn't intend, it triggers multiple microcode paths simultaneously. The resulting "unofficial" instructions are consistent across NMOS 6502 cores (including the 2A03) but behave differently or not at all on CMOS variants (65C02, HuC6280, 65C816).

**Key constraint:** unofficial opcodes tie your code to NMOS 6502 / 2A03. If sharing code with SNES (65C816), TG16 (HuC6280), or Lynx (65C02), isolate these to platform-specific sections.

---

## Quick Reference by Category

| Category | Mnemonics | Useful for |
|----------|-----------|------------|
| Combined ALU | ANC, ALR, ARR | Bit tricks, sign extension |
| Load+Transfer | LAX, LAS | Save 1 byte + 2 cycles vs LDA+TAX |
| Store combined | SAX | Store A&X directly |
| RMW+ALU | SLO, RLA, SRE, RRA, DCP, ISC | Memory ops + flag update in one pass |
| Subtract| AXS/SBX | Array indexing with stride |
| NOPs (implied) | NOP $1A/$3A/$5A/$7A/$DA/$FA | Clockslide delays, watermarking |
| NOPs (skip byte) | NOP $80/$82/$89/$C2/$E2 | Skip immediate byte (2-cycle NOP) |
| NOPs (read+ignore) | NOP $04/$0C/$14/$1C/$44/$54/$5C/$64/$74/$7C/$D4/$DC/$F4/$FC | Padding, PPU address side effects |
| Halt | STP (12 opcodes) | Debug traps (crashes on hardware) |
| Unstable | XAA $8B | **Avoid** — analog-dependent behavior |
| Buggy store | SHX $9E, SHY $9C, AHX $93/$9F, TAS $9B | **Avoid** unless you understand masking |

---

## Combined ALU Operations (Immediate)

These take an immediate operand, combine A with it via AND, then apply a shift/rotate. All are 2 bytes, 2 cycles, and set NZC flags.

### ANC — AND + copy bit 7 to C

| Opcode | Bytes | Cycles | Operation |
|--------|-------|--------|-----------|
| $0B | 2 | 2 | A = A & imm; C = bit 7 of result; NZ set |
| $2B | 2 | 2 | Same as $0B |

```
    lda #$83
    anc #$80       ; A = $80, C = 1 (bit 7 was set)
    ; Equivalent to: and #$80; bmi + sec / bpl + clc
```

`ANC #$FF` sign-extends A (sets C from bit 7). `ANC #$00` clears A and C.

### ALR — AND + LSR

| Opcode | Bytes | Cycles | Operation |
|--------|-------|--------|-----------|
| $4B | 2 | 2 | A = (A & imm) >> 1; C = old bit 0; NZ set |

```
    lda #$0F
    alr #$FE       ; A = ($0F & $FE) >> 1 = $0E >> 1 = $07, C = 0
    ; Equivalent to: and #$FE; lsr a
```

`ALR #$FE` acts like LSR followed by CLC. **Hardware warning:** unreliable on UM6561AF-2 famiclones.

### ARR — AND + ROR (special flags)

| Opcode | Bytes | Cycles | Operation |
|--------|-------|--------|-----------|
| $6B | 2 | 2 | A = (A & imm) >> 1; C = bit 6 of result; V = bit 6 XOR bit 5 |

Flags differ from a simple AND-then-ROR: N and Z are normal, but C gets bit 6 (not bit 0), and V gets bit 6 XOR bit 5.

```
    ; Fast signed divide-by-4 (with CMP #$80 for sign extension)
    cmp #$80
    arr #$FF
    ror a          ; now A = A / 4, correctly signed
```

---

## Load+Transfer Combinations

### LAX — LDA + TAX

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $A3 | (d,X) | 2 | 6 |
| $A7 | d | 2 | 3 |
| $AF | a | 3 | 4 |
| $B3 | (d),Y | 2 | 5+ |
| $B7 | d,Y | 2 | 4 |
| $BF | a,Y | 3 | 4+ |

Loads a value into both A and X. Saves 1 byte and 2 cycles vs `LDA val; TAX`. Enables X-register use with `(d),Y` addressing — normally only available with A.

```
    ; Load sprite Y position into A and X in one instruction
    lax (sprite_ptr),y   ; A = X = sprite data
```

`LAX #i ($AB)` exists in the opcode grid but is **unstable** — affected by bus noise. Avoid it; use `LDA #i; TAX` for immediates.

### LAS — LDA + TSX

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $BB | a,Y | 3 | 4+ |

Loads (memory AND S) into both A and X. Rarely useful but documented for completeness.

---

## Store Combinations

### SAX — Store A AND X

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $83 | (d,X) | 2 | 6 |
| $87 | d | 2 | 3 |
| $8F | a | 3 | 4 |
| $97 | d,Y | 2 | 4 |

Stores the bitwise AND of A and X to memory. No flags affected. Used by the MUSE music engine.

```
    ; Clear bits selected by X from a memory value
    lda #$FF
    ldx #$FE
    sax temp       ; temp = $FE (bit 0 cleared)
```

---

## RMW+ALU Operations

These perform a read-modify-write on memory, then combine the original value with A. They give you the full RMW addressing mode set — `(d,X)`, `(d),Y`, and `a,Y` — that official RMW instructions (ASL, ROL, LSR, ROR, INC, DEC) lack. All set NZC flags.

Note: indexed modes always take the page-crossing cycle penalty even without crossing.

### SLO — ASL + ORA

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $03 | (d,X) | 2 | 8 |
| $07 | d | 2 | 5 |
| $0F | a | 3 | 6 |
| $13 | (d),Y | 2 | 8 |
| $17 | d,X | 2 | 6 |
| $1B | a,Y | 3 | 7 |
| $1F | a,X | 3 | 7 |

Shifts memory left, then ORs the result with A.

```
    lda #0
    slo counter    ; A = counter << 1, counter doubled
```

### RLA — ROL + AND

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $23 | (d,X) | 2 | 8 |
| $27 | d | 2 | 5 |
| $2F | a | 3 | 6 |
| $33 | (d),Y | 2 | 8 |
| $37 | d,X | 2 | 6 |
| $3B | a,Y | 3 | 7 |
| $3F | a,X | 3 | 7 |

Rotates memory left through C, then ANDs with A.

```
    lda #$FF       ; AND mask: keep all bits
    rla value      ; rotates value left, A gets result
```

### SRE — LSR + EOR

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $43 | (d,X) | 2 | 8 |
| $47 | d | 2 | 5 |
| $4F | a | 3 | 6 |
| $53 | (d),Y | 2 | 8 |
| $57 | d,X | 2 | 6 |
| $5B | a,Y | 3 | 7 |
| $5F | a,X | 3 | 7 |

Shifts memory right, then XORs with A.

```
    lda #0
    sre counter    ; A = counter >> 1, counter halved
```

### RRA — ROR + ADC

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $63 | (d,X) | 2 | 8 |
| $67 | d | 2 | 5 |
| $6F | a | 3 | 6 |
| $73 | (d),Y | 2 | 8 |
| $77 | d,X | 2 | 6 |
| $7B | a,Y | 3 | 7 |
| $7F | a,X | 3 | 7 |

Rotates memory right through C, then adds to A with carry. Computes A + value/2 (where value is 9-bit with rounding).

### DCP — DEC + CMP

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $C3 | (d,X) | 2 | 8 |
| $C7 | d | 2 | 5 |
| $CF | a | 3 | 6 |
| $D3 | (d),Y | 2 | 8 |
| $D7 | d,X | 2 | 6 |
| $DB | a,Y | 3 | 7 |
| $DF | a,X | 3 | 7 |

Decrements memory, then compares A with the result.

```
    lda #$FF
    dcp counter    ; decrements counter, C clear if underflow
    bcc underflow  ; branch if counter wrapped from 0 to $FF
```

### ISC (ISB) — INC + SBC

| Opcode | Addressing | Bytes | Cycles |
|--------|-----------|-------|--------|
| $E3 | (d,X) | 2 | 8 |
| $E7 | d | 2 | 5 |
| $EF | a | 3 | 6 |
| $F3 | (d),Y | 2 | 8 |
| $F7 | d,X | 2 | 6 |
| $FB | a,Y | 3 | 7 |
| $FF | a,X | 3 | 7 |

Increments memory, then subtracts from A with borrow.

---

## Subtract Combination

### AXS / SBX — (A & X) − imm → X

| Opcode | Bytes | Cycles | Operation |
|--------|-------|--------|-----------|
| $CB | 2 | 2 | X = (A & X) − imm; NZC set |

```
    ; Step to next OAM entry (4 bytes per sprite)
    txa
    axs #-4        ; X = (A & X) - (-4) = X + 4
    ; Saves 1 byte, 4 cycles vs four INX instructions
```

Use negative immediates to add. `AXS #$FC` adds 4, `AXS #$F8` adds 8, etc.

---

## NOP Variants

The 2A03 has three families of unofficial NOPs beyond the official `$EA`.

### Implied NOPs (1 byte, 2 cycles)

| Opcodes |
|---------|
| $1A, $3A, $5A, $7A, $DA, $FA |

Identical to `$EA`. Good for **clockslide** delay chains (variable-cycle timing loops that don't touch flags), watermarking, or padding.

### Immediate NOPs / SKB (2 bytes, 2 cycles)

| Opcodes |
|---------|
| $80, $82, $89, $C2, $E2 |

Read and skip an immediate byte. `$89` is notable: it's `BIT #i` on CMOS 6502 variants, setting NVZ flags. If you need portable code across NES and TG16/SNES, `$89` is the safe choice for a 2-byte NOP.

```
    ; Skip next 1-byte instruction (control flow hack)
    .byte $80      ; NOP #i consumes the next byte
    inx            ; skipped — executed only if branch taken
```

### Read-and-Ignore NOPs (2-3 bytes, 3-5 cycles)

| Addressing | Opcodes | Bytes | Cycles |
|-----------|---------|-------|--------|
| d | $04, $44, $64 | 2 | 3 |
| d,X | $14, $34, $54, $74, $D4, $F4 | 2 | 4 |
| a | $0C | 3 | 4 |
| a,X | $1C, $3C, $5C, $7C, $DC, $FC | 3 | 4-5 |

Read from the specified address and discard the result. No register or flag changes.

**Important side effect on NES:** absolute-mode IGN (`$0C`) reads from the specified address, which will toggle the PPU address latch if the address is in $2000-$3FFF. Use zero-page variants when you need a side-effect-free delay.

```
    ; Waste 3 cycles safely (zp version — no PPU side effects)
    .byte $04, $00  ; NOP $00 (read ZP $00, ignore)
```

---

## STP — Halt CPU

| Opcodes |
|---------|
| $02, $12, $22, $32, $42, $52, $62, $72, $92, $B2, $D2, $F2 |

Halts the 6502 until reset. **Crashes the NES** — useful only as a debug trap or "this code path must never be reached" sentinel. Do not use in production code paths.

---

## Unstable / Avoid

### XAA / ANE ($8B) — Analog-dependent

Behavior varies with temperature, manufacturing batch, and bus capacitance. The result is effectively (A OR magic_constant) AND X AND imm, where `magic_constant` is determined by analog effects on the data bus. **Never use.** Not even consistent between two 2A03s from the same production run.

### LAX #i ($AB) — Bus noise

The immediate form of LAX is affected by line noise on the data bus. The result is unpredictable. Use `LDA #i; TAX` instead.

### AHX ($93, $9F) — Masked store

Stores A & X & (high-byte + 1) to memory. The AND with the high address byte makes behavior address-dependent. **Avoid** unless you specifically need this masking and have tested on hardware.

### SHX ($9E), SHY ($9C) — Buggy indexed stores

Buggy implementations of STX a,Y and STY a,X. The stored value is ANDed with (high byte of address + 1). On page crossing with DMC DMA active, behavior changes. **Avoid** — write to a buffer and use absolute addressing instead.

### TAS ($9B) — Transfer + AND + Store

Transfers S to A (like TSX but into A), then stores A & X & (high-byte + 1). Three combined operations with address-dependent masking. **Avoid.**

---

## Duplicate Encodings (Watermarking)

Some opcodes have multiple encodings that produce the same result:

| Official | Unofficial | Notes |
|----------|-----------|-------|
| ADC #i ($69) | $E9, $EB | $E9 is official SBC; $EB is unofficial ADC with different magic constant |
| SBC #i ($E9) | $69, $EB | $69 used as SBC gives complement-immediate behavior |

You can use these for **ROM watermarking** — embedding a unique byte pattern per test build or cartridge that doesn't change behavior. Use an assembler that lets you emit raw bytes (`.byte $EB` instead of `adc #$7F`).

---

## 2A03-Specific Notes

### No Decimal Mode

The 2A03 lacks the decimal mode circuitry. CLD ($D8) and SED ($F8) execute but have no effect on ADC/SBC — their effect is only visible if you PHP then PLA. This means you can treat CLD/SED as 1-byte, 2-cycle NOPs on the 2A03.

### DMC DMA Conflicts

DMC DMA can pause the CPU mid-instruction. With unofficial opcodes that have complex bus interactions (SHX, SHY, AHX), a DMA pause between internal microcode steps can change the result. If using DMC samples (common for DPCM music), **avoid SHX/SHY/AHX/TAS entirely** and stick to stable opcodes.

### Controller Reads

Standard controller reading ($4016/$4017) uses a tight sequence. Inserting unofficial-opcode NOPs between reads is fine (same bus behavior as official NOPs), but avoid RMW+ALU opcodes that touch joypad registers — the unintended write-back will corrupt input state.

---

## Assembler Support

| Assembler | Unofficial Mnemonics | Raw Bytes |
|-----------|---------------------|-----------|
| ca65 | `.setcpu "6502X"` enables most mnemonics | `.byte $XX` |
| asm6f | Built-in support | `.db $XX` |
| nesasm | No built-in support | `.db $XX` |
| retroasm | Unknown — check docs | `.byte $XX` |

When using ca65 with 6502X mode, the standard mnemonics above should be recognized. For assemblers without unofficial mnemonic support or for unstable opcodes, emit raw bytes:

```asm
    ; LAX (d),Y
    .byte $B3, <zp_address>

    ; DCP a (3-byte absolute)
    .byte $CF
    .word absolute_address
```

---

## Stability Tier List

| Tier | Opcodes | Notes |
|------|---------|-------|
| **Safe** | ANC, ALR, ARR, LAX (mem), SAX, SLO, RLA, SRE, RRA, DCP, ISC, AXS, all NOPs, duplicate ADC/SBC | Consistent across all NMOS 6502 / 2A03 |
| **Hardware caveat** | ALR | Unreliable on UM6561AF-2 famiclones |
| **NOP with side effect** | IGN $0C (absolute NOP) | Toggles PPU address latch if address in $2000-$3FFF |
| **Heavy caveat** | SHX, SHY, AHX, TAS | Result ANDed with address high byte + 1; DMC DMA can corrupt |
| **Avoid** | XAA $8B, LAX #i $AB | Analog-dependent or bus-noise-dependent — different per chip |
| **Crash** | STP (all 12 opcodes) | Halts CPU until reset |
