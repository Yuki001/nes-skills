# FCEUX Lua API Reference

Discovered via runtime enumeration on FCEUX 2.6.4 Windows x64. APIs may vary by version — use the API discovery script in SKILL.md to verify.

## emu

```
frameadvance()       — Advance one frame
framecount()         — Get current frame number (integer)
exit()               — Close emulator
pause() / unpause()  — Pause/unpause emulation
paused()             — Check if paused
emulating()          — Check if ROM is loaded
poweron()            — Power cycle
softreset()          — Soft reset
speedmode("normal"|"turbo"|"maximum")  — Set emulation speed
message("text")      — Show OSD message
print("text")        — Print to console (may not be visible)
setlagflag(bool)     — Set lag flag
lagged() / lagcount() — Lag frame info
registerbefore(fn) / registerafter(fn) — Frame callbacks
exec_time()          — Get execution time
```

## gui

```
savescreenshotas("file.png")  — Save screenshot to file
savescreenshot()              — Save with auto-name
text(x, y, "text")            — Draw text on screen
box(x, y, w, h, color)        — Draw box
pixel(x, y, color)            — Draw pixel
getpixel(x, y)                — Read pixel color
parsecolor("RRGGBB")          — Parse color string
gdoverlay("file.png")         — Overlay image
popup("message")              — Show popup
```

## joypad

```
set(port, {["U"]=true, ["D"]=false, ...})  — Set virtual controller
get(port)        — Get current state (table)
getdown(port)    — Get newly pressed buttons
getup(port)      — Get newly released buttons
read(port)       — Read current raw state
write(port, val) — Write raw value
```

Key names: `"A"`, `"B"`, `"Select"`, `"Start"`, `"U"` (Up), `"D"` (Down), `"L"` (Left), `"R"` (Right)

## memory

```
readbyte(addr)           — Read byte from CPU memory space
writebyte(addr, val)     — Write byte to CPU memory space
readbyterange(addr, len) — Read range
readbyteunsigned(addr)   — Read as unsigned
readbytesigned(addr)     — Read as signed
readword(addr)           — Read 16-bit word (little-endian)
readwordsigned(addr)     — Read signed word
registerexec(start, end, callback_fn)   — Callback on instruction fetch in range
registerwrite(start, end, callback_fn)  — Callback on memory write in range
registerread(start, end, callback_fn)   — Callback on memory read in range
registerexecute(start, end, callback_fn) — Another exec variant
getregister("pc"|"a"|"x"|"y"|"sp")  — Get CPU register value (requires testing)
setregister("pc", val)               — Set CPU register
```

**registerexec callback:** `function callback(addr)` where addr is the CPU address of the instruction being fetched. Called for EVERY instruction in the registered range — keep it fast.

## ppu

```
readbyte(addr)           — Read byte from PPU address space ($0000-$3FFF)
readbyterange(addr, len) — Read PPU bytes
```

## rom

```
readbyte(addr)           — Read byte from physical ROM
readbyterange(addr, len) — Read ROM bytes
writebyte(addr, val)     — Write to ROM (for flash carts)
gethash()                — Get ROM hash
getfilename()            — Get ROM filename
readbyteunsigned/signed  — Same variants as memory
```

## sound

```
get()  — Get sound state
```

## debugger

```
getcyclescount()         — Total CPU cycles executed
getinstructionscount()   — Total instructions executed
resetcyclescount()       — Reset cycle counter
resetinstructionscount() — Reset instruction counter
hitbreakpoint()          — Check if breakpoint was hit
getsymboloffset("name")  — Get symbol offset (if debug symbols loaded)
```

## movie

```
play("file.fm2")   — Play movie
record("file.fm2") — Record movie
stop()             — Stop playback/recording
active() / playing() / recording() — Status checks
framecount()       — Movie frame count
rerecordcount()    — Rerecord count (TAS)
```

## zapper / input

```
zapper.set(x, y, fire)        — Set zapper position
zapper.read()                 — Read zapper state
input.get()                   — Get input state
input.read()                  — Read input
input.popup("message")        — Show input popup
input.openfilepopup()         — Open file dialog
input.savefilepopup()         — Save file dialog
```
