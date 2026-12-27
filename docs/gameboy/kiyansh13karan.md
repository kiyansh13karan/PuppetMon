# Game Boy Hardware Architecture & SameBoy Internals

**Contributor:** [@kiyansh13karan](https://github.com/kiyansh13karan)  
**Discord ID:** `karannayal13`  
**Target Core:** SameBoy (`packages/sameboy` pinned at commit `ea667ad79aa28409f034b1fd6da7304e1844750d`)

---

## Overview (Layman Summary)

Think of a Game Boy like a tiny, tightly choreographed orchestra:
- The **SM83 CPU** is the conductor reading sheet music (game instructions) one beat at a time.
- The **System Bus & Memory Map** is the stage directory—every component (cartridge ROM, video memory, save RAM, sound chips, buttons) has its own reserved street address between `0x0000` and `0xFFFF`.
- **Memory Bank Controllers (MBCs)** inside the cartridge act like page turners: the Game Boy can only look at a small window of cartridge code at once, so the MBC swaps pages in and out on demand.
- The **PPU (Pixel Processing Unit)** paints the 160×144 LCD screen line by line, racing the CPU for access to video memory.
- The **APU (Audio Processing Unit)** blends 4 simple synthesizers into retro chiptune music, while the **Joypad** checks which buttons are pressed using a simple 2-row electrical grid.

Because real Game Boy games rely on exact hardware timing tricks (mid-scanline palette swaps, DMA memory lockouts, timer overflows), **SameBoy** does not just run instructions loosely—it advances every subsystem down to individual **T-cycles** (clock ticks) via `GB_advance_cycles()`.

---

## 1. System Bus & Memory Map (`0x0000–0xFFFF`)

The Sharp SM83 uses a **16-bit address bus** (`64 KiB` addressable space) and an **8-bit data bus**. Unlike general-purpose computers where almost everything is uniform RAM, the Game Boy maps cartridge chips, internal RAM, video hardware, and I/O registers onto specific address windows:

| Address Range | Size | Region | Description & SameBoy Handler |
| :--- | :--- | :--- | :--- |
| `0x0000–0x3FFF` | 16 KiB | **ROM Bank 0 (Fixed)** | Cartridge header (`0x0100–0x014F`) and fixed game code (`read_rom`). In MBC1 multicarts (`mode == 1`), `mbc_rom0_bank` can remap this window. |
| `0x4000–0x7FFF` | 16 KiB | **ROM Bank N (Switchable)** | Active cartridge ROM bank selected by the MBC (`read_mbc_rom`). |
| `0x8000–0x9FFF` | 8 KiB | **VRAM** | Tile patterns (`0x8000–0x97FF`) and BG/Window tile maps (`0x9800–0x9FFF`). On CGB, 2 banks of 8 KiB selected by `VBK` (`0xFF4F`) (`read_vram` / `write_vram`). |
| `0xA000–0xBFFF` | 8 KiB | **External SRAM** | Cartridge save RAM (battery-backed) or MBC3 RTC registers (`read_mbc_ram` / `write_mbc_ram`), gated by `mbc_ram_enable`. |
| `0xC000–0xCFFF` | 4 KiB | **WRAM Bank 0** | Fixed internal Work RAM (`read_ram` / `write_ram`). |
| `0xD000–0xDFFF` | 4 KiB | **WRAM Bank X** | Bank 1 on DMG; switchable Banks `1–7` on CGB via `SVBK` (`0xFF70`) (`read_banked_ram` / `write_banked_ram`). |
| `0xE000–0xFDFF` | ~7.5 KiB | **Echo RAM** | Hardware mirror of `0xC000–0xDDFF` routed back to WRAM (`read_ram` / `write_ram` for `0xEXXX`; `read_high_memory` handles `0xF000–0xFDFF`). |
| `0xFE00–0xFE9F` | 160 B | **OAM** | Object Attribute Memory storing 40 sprite descriptors (4 bytes each). |
| `0xFEA0–0xFEFF` | 96 B | **Unusable / Restricted** | Unmapped region with hardware-revision-specific read/corruption behavior. |
| `0xFF00–0xFF7F` | 128 B | **I/O Registers** | Memory-mapped control registers for Joypad, Serial, Timers, APU, PPU, DMA, and CGB features (`GB_IO_*` in `gb.h`). |
| `0xFF80–0xFFFE` | 127 B | **HRAM** | Fast High RAM inside the CPU die (`gb->hram[addr - 0xFF80]`), accessible even during OAM DMA. |
| `0xFFFF` | 1 B | **IE (Interrupt Enable)** | Bitmask controlling which interrupts can fire (`gb->interrupt_enable`). |

### How SameBoy Routes Reads & Writes (`GB_read_memory` / `GB_write_memory`)

In `packages/sameboy/Core/memory.c`, SameBoy avoids giant `if/else` chains on every bus cycle by splitting the 64 KiB space into **16 pages of 4 KiB** indexed by the top 4 bits (`addr >> 12`):

- **`read_map[16]`**: dispatches to `read_rom`, `read_mbc_rom`, `read_vram`, `read_mbc_ram`, `read_ram`, `read_banked_ram`, and `read_high_memory` (which separates `0xE000–0xFDFF` echo RAM, `0xFE00–0xFE9F` OAM, `0xFF00–0xFF7F` I/O, `0xFF80–0xFFFE` HRAM, and `0xFFFF` `IE`).
- **`write_map[16]`**: dispatches to `write_mbc` (for `0x0000–0x7FFF` ROM writes, which configure cartridge mappers instead of overwriting ROM), `write_vram`, `write_mbc_ram`, `write_ram`, `write_banked_ram`, and `write_high_memory`.

Inside `GB_read_memory(gb, addr)` and `GB_write_memory(gb, addr, value)`:
1. **Watchpoints & Callbacks:** Debugger watchpoints, cheats (`GB_apply_cheat`), and host callbacks (`read_memory_callback` / `write_memory_callback`) are checked.
2. **OAM DMA Bus Conflicts:** If `is_addr_in_dma_use(gb, addr)` is true while OAM DMA (`0xFF46`) is copying 160 bytes into OAM, CPU reads/writes on the conflicting bus are redirected or corrupted according to DMG/CGB hardware behavior, while **HRAM** remains unaffected.
3. **Open-Bus Data Decay:** Main-bus accesses (`bus_for_addr(gb, addr) == GB_BUS_MAIN && addr < 0xFF00`) update `gb->data_bus` and reset `gb->data_bus_decay_countdown` so unmapped reads decay realistically toward `0xFF`.

### Memory Bank Controllers (`MBC1`, `MBC3`, `MBC5`)

Cartridges larger than `32 KiB` cannot fit into `0x0000–0x7FFF` at once. Writes to ROM addresses (`0x0000–0x7FFF`) are intercepted by `write_mbc()` (`memory.c`) and resolved by `GB_update_mbc_mappings()` (`packages/sameboy/Core/mbc.c`):

- **MBC1 (up to 2 MiB ROM / 32 KiB RAM):**
  - `0x0000–0x1FFF`: RAM enable (`(value & 0xF) == 0xA`).
  - `0x2000–0x3FFF`: 5-bit lower ROM bank (`mbc1.bank_low`). If the lower 5 bits are `0`, hardware increments `mbc_rom_bank` by `1` (preventing selection of banks `0x00`, `0x20`, `0x40`, `0x60` in standard wiring).
  - `0x4000–0x5FFF`: 2-bit upper register (`mbc1.bank_high`), used either for ROM bits 5–6 or for RAM bank selection.
  - `0x6000–0x7FFF`: Banking mode (`mbc1.mode`). When `mode == 0`, `0x0000–0x3FFF` and `0xA000–0xBFFF` stay locked to bank `0`; when `mode == 1`, `bank_high` also shifts `mbc_rom0_bank` and `mbc_ram_bank` (with `GB_MBC1M_WIRING` supported for 4-bit multicarts).
- **MBC3 (up to 2 MiB ROM / 32 KiB RAM + Real-Time Clock, or 4 MiB/64 KiB on MBC30):**
  - `0x2000–0x3FFF`: 7-bit ROM bank (`& 0x7F`, or full 8-bit on `is_mbc30` used by Japanese Pokémon Crystal), mapping bank `0` to `1`.
  - `0x4000–0x5FFF`: Selects SRAM bank `0–3` (`0–7` on MBC30) or latches/maps RTC registers (`0x08–0x0C`: seconds, minutes, hours, day low/high) synced via `rtc_run()` in `timing.c`.
- **MBC5 (up to 8 MiB ROM / 128 KiB RAM + Rumble):**
  - Splits ROM bank selection into `0x2000–0x2FFF` (`rom_bank_low`) and `0x3000–0x3FFF` (bit 0 of `rom_bank_high`), producing a full **9-bit ROM bank** (`rom_bank_low | (rom_bank_high << 8)`) where bank `0` *is* directly selectable.
  - `0x4000–0x5FFF` selects up to 16 RAM banks (with bit 3 driving the rumble motor on rumble carts).

---

## 2. SM83 CPU & Cycle-Accurate Timing

**Layman description:** The CPU executes a simple "fetch, decode, execute" loop, like a worker reading one line of a recipe at a time. When an urgent event happens (a screen refresh or button press), the CPU pauses its recipe, bookmarks where it was on a stack, runs the emergency handler, and then resumes.

### Sharp SM83 Core & Registers

The Game Boy CPU is the **Sharp SM83** (an 8-bit core blending Intel 8080 and Zilog Z80 concepts, without Z80 shadow registers or `IX`/`IY`). In SameBoy (`gb.h` / `gb.c`), `GB_get_registers(gb)` exposes `GB_registers_t`:
- **16-bit / paired 8-bit registers:** `AF` (Accumulator + Flags `Z N H C` in bits `7..4`), `BC`, `DE`, `HL` (commonly used as a 16-bit memory pointer `[HL]`).
- **Control pointers:** `SP` (Stack Pointer) and `PC` (Program Counter).
- **Execution (`sm83_cpu.c`):** `GB_cpu_run()` fetches the opcode at `gb->pc++` via `cycle_read()` and dispatches through the 256-entry `opcodes[256]` table (with `0xCB` dispatching to `cb_prefix` for bit/shift/rotate instructions).

### Interrupt Vectoring (`IME`, `IE`, `IF`)

The Game Boy supports 5 prioritized hardware interrupts:

| Priority | Bit | Name | Vector Address | Trigger Source |
| :--- | :--- | :--- | :--- | :--- |
| 1 (Highest) | `0` (`0x01`) | **VBlank** | `0x0040` | PPU enters Scanline 144 (Mode 1) |
| 2 | `1` (`0x02`) | **LCD STAT** | `0x0048` | Mode 0/1/2 transitions or `LY == LYC` |
| 3 | `2` (`0x04`) | **Timer** | `0x0050` | `TIMA` (`0xFF05`) overflows and reloads `TMA` |
| 4 | `3` (`0x08`) | **Serial** | `0x0058` | Serial transfer (`SB`/`SC`) completes 8 bits |
| 5 (Lowest) | `4` (`0x10`) | **Joypad** | `0x0060` | Falling edge on `P1` (`0xFF00`) button lines |

In `GB_cpu_run(gb)` (`packages/sameboy/Core/sm83_cpu.c`):
- **`IE` (`0xFFFF`)** and **`IF` (`0xFF0F`)** are masked together: `interrupt_queue = gb->interrupt_enable & gb->io_registers[GB_IO_IF] & 0x1F`.
- **`IME` (Interrupt Master Enable):** Controlled by `EI`, `DI`, and `RETI`. Because `EI` takes effect *after* the instruction following it, SameBoy uses `gb->ime_toggle` and `effective_ime` to model the exact 1-instruction delay.
- **HALT & HALT Bug:** If `HALT` executes when `IME == 0` and `(IE & IF & 0x1F) != 0`, the CPU exits HALT without servicing an ISR, and `gb->halt_bug` replays the next `PC` byte twice (`gb->pc--`).
- **5 M-cycle ISR Dispatch:** When `effective_ime && interrupt_queue`, SameBoy executes the exact 5 M-cycle hardware sequence: 2 internal/PC cycles (including OAM bug interactions), pushes `PC` high byte to `--SP`, pushes `PC` low byte to `--SP` (re-reading `IE & IF` mid-dispatch so edge-case stack pushes onto `0xFFFF` can cancel or redirect the vector to `0x0000`), clears the serviced bit in `IF`, sets `IME = false`, and jumps to `interrupt_bit * 8 + 0x40`.

### T-Cycles vs. M-Cycles & `GB_advance_cycles()`

- **T-cycles (Clock ticks):** Base master clock (`4.194304 MHz` on DMG; `8.388608 MHz` in CGB double-speed mode).
- **M-cycles (Machine cycles):** `1 M-cycle = 4 T-cycles` (`1.048576 MHz` normal, `2.097152 MHz` CGB double-speed). Every memory read/write takes at least 1 M-cycle.
- **Sub-M-cycle Precision in SameBoy:**
  - Inside `sm83_cpu.c`, `cycle_read()` and `cycle_write()` flush `gb->pending_cycles` via `GB_advance_cycles(gb, ...)` before touching the bus, and use per-register `conflict_t` tables (`dmg_conflict_map`, `cgb_conflict_map`, `cgb_double_conflict_map`) to adjust timing by `±1` T-cycle when CPU writes race PPU/APU reads (for example, `GB_CONFLICT_STAT_DMG`).
  - Inside `packages/sameboy/Core/timing.c`, `GB_advance_cycles(gb, cycles)` steps CPU-speed-dependent components (`timers_run`, `camera_run`) at `cycles`, then scales `cycles <<= 1` when `!gb->cgb_double_speed` (converting into unified 8 MHz half-T-cycle units) to drive fixed-rate hardware: `GB_joypad_run()`, `GB_apu_run()`, `GB_display_run()`, `GB_dma_run()`, `ir_run()`, and `rtc_run()`.

---

## 3. PPU (Pixel Processing Unit) Pipeline

**Layman description:** Imagine an old CRT beam drawing one horizontal row of 160 pixels at a time, taking a short breather at the end of each row (HBlank), and taking a longer breather after row 144 (VBlank) so the game has time to update graphics safely without tearing.

### Scanlines (`LY` `0–153`) & PPU Modes

Each video frame consists of **154 scanlines** (`LY = 0..153`), each lasting **456 T-cycles** (`70,224` T-cycles per frame `LCDC_PERIOD` ≈ `59.7275 Hz` in `gb.h`):
- **Visible Scanlines (`LY = 0–143`):**
  1. **Mode 2 — OAM Scan (`STAT & 3 == 2`, ~80 T-cycles):** PPU scans all 40 OAM entries (`oam_search_index = 0..39`), latching up to **10 sprites** whose Y range intersects `current_line` (`n_visible_objs`). OAM is blocked from CPU access (`oam_read_blocked` / `oam_write_blocked`).
  2. **Mode 3 — Drawing (`STAT & 3 == 3`, ~172–289+ T-cycles):** Variable length depending on `SCX & 7` fine scroll, Window activation, and sprite stalls. Both OAM and VRAM are locked from CPU access while the pixel fetcher and FIFOs push 160 pixels (`lcd_x = 0..159`).
  3. **Mode 0 — HBlank (`STAT & 3 == 0`, remainder up to 456 T-cycles):** CPU regains full VRAM/OAM access, and CGB HBlank HDMA (`hdma_on_hblank`) can transfer 16 bytes per line.
- **Vertical Blank (`LY = 144–153`):**
  4. **Mode 1 — VBlank (`STAT & 3 == 1`, 10 lines = 4,560 T-cycles):** Triggers the VBlank interrupt (`IF |= 1`) at line 144 and opens a long window where games safely upload tiles/OAM.

SameBoy implements the PPU in `packages/sameboy/Core/display.c` inside `GB_display_run()` using a resumable macro-based state machine (`GB_BATCHABLE_STATE_MACHINE` / `GB_SLEEP`) that yields mid-scanline when cycles expire—and uses `mode3_batching_length()` to fast-path simple scanlines without sprites/window/STAT interrupts while dropping back to cycle-by-cycle simulation whenever mid-line register writes occur.

### Tile Data, Maps, Priority & Pixel FIFO Output

- **Tiles & Maps:** Each 8×8 tile uses **2 bits per pixel (2 bpp)** (`16 bytes` per tile across two bitplanes in `0x8000–0x97FF`). Tile maps (`0x9800–0x9BFF` or `0x9C00–0x9FFF`) select tile indices (plus CGB attribute bytes in VRAM Bank 1 for palette, VRAM bank, X/Y flip, and BG-to-OAM priority).
- **Layers & Priority:**
  - **Background (`BG`):** Scrolled by `SCX` / `SCY`.
  - **Window (`WIN`):** Non-scrolling overlay anchored at `(WX - 7, WY)` with an internal line counter (`window_y`).
  - **Objects / Sprites (`OAM`):** 8×8 or 8×16 (`LCDC` bit 2), color index `0` is transparent.
  - **Priority:** On DMG, lower X-coordinate (then lower OAM index) wins sprite-vs-sprite overlap; on CGB (`OPRI` `0xFF6C`), OAM index order normally wins, and BG attribute bit 7 / `LCDC` bit 0 govern BG-over-OBJ priority.
- **Pixel FIFO & Framebuffer Output:** In `display.c`, `bg_fifo` and `oam_fifo` shift pixels out via `render_pixel_if_possible()` as the fetcher (`GB_FETCHER_*`) reads tile IDs and low/high bitplane bytes. Final DMG/CGB colors are encoded through `GB_set_rgb_encode_callback` into the `gb->screen` framebuffer (`160 × 144` `uint32_t` pixels, which PuppetMon's `packages/sameboy-wasm/wrapper.c` maps into WebAssembly RGBA memory for HTML5 Canvas rendering).

---

## 4. APU (Audio Processing Unit) & Joypad I/O

### APU: 4 Channels & Frame Sequencer

**Layman description:** The APU is a 4-track mini synthesizer: two chiptune pulse leads, one custom sample channel (often used for basslines or voice clips), and one static-noise generator for drums and explosions.

Implemented in `packages/sameboy/Core/apu.c` and `apu.h` (`GB_apu_run()`, ticked at `2 MHz`, with channels 1, 2, and 4 clocked at `1 MHz` via `lf_div`):
1. **Channel 1 (`GB_SQUARE_1`, `NR10–NR14`):** Variable-duty square wave (`12.5%`, `25%`, `50%`, `75%`) with **frequency sweep**, length timer, and volume envelope.
2. **Channel 2 (`GB_SQUARE_2`, `NR21–NR24`):** Identical square wave without frequency sweep.
3. **Channel 3 (`GB_WAVE`, `NR30–NR34` + `0xFF30–0xFF3F`):** Plays 32 4-bit samples from Wave RAM with shift-based volume control (`NR32`).
4. **Channel 4 (`GB_NOISE`, `NR41–NR44`):** Pseudo-random Linear Feedback Shift Register (LFSR, 7-bit or 15-bit width) for percussion and SFX.
- **Frame Sequencer:** Driven by bit transitions of the `DIV` counter (`div_divider` at `512 Hz` in `apu.h`), generating:
  - **256 Hz:** Sound length counters (auto-mute when length expires).
  - **128 Hz:** Channel 1 frequency sweep (`square_sweep_countdown`).
  - **64 Hz:** Volume envelope ticks (fade-in/fade-out).
- **Stereo Mixer (`NR50–NR52`):** `NR52` (`0xFF26`) is master power/status, `NR51` routes each channel to Left/Right terminals, and `NR50` scales master L/R output into `GB_sample_t` pairs (`left`/`right` `int16_t`).

### Joypad Matrix Polling (`0xFF00` / `P1` / `GB_IO_JOYP`)

**Layman description:** Instead of giving each of the 8 buttons its own wire into the CPU, Nintendo wired them in a 2×4 matrix—like asking "Are any D-pad buttons down?" or "Are any action buttons down?"—where pressing a button pulls its signal line low (`0`).

In `packages/sameboy/Core/joypad.c`, `GB_update_joyp(gb)` handles `0xFF00` (`GB_IO_JOYP`):
- **Active-Low Logic:** Unpressed buttons read `1`; pressed buttons read `0`.
- **Select Lines (`bits 4–5`):**
  - Writing `0` to bit 4 (`key_selection == 2`) selects **Direction keys** (`Right, Left, Up, Down` in bits `0–3`).
  - Writing `0` to bit 5 (`key_selection == 1`) selects **Action/System keys** (`A, B, Select, Start` in bits `0–3`).
  - Writing `0` to both (`key_selection == 0`) ORs both rows together; writing `1` to both (`3`) yields `0x0F` (unless SGB multiplayer overrides it).
- **SameBoy Details:** Prevents impossible simultaneous opposing D-pad presses unless `illegal_inputs_allowed` is enabled, simulates physical switch contact bounce (`key_bounce_timing`), and triggers the **Joypad Interrupt (`gb->io_registers[GB_IO_IF] |= 0x10`)** whenever `previous_state & ~(new_low_nibble)` detects a `1 → 0` transition (also capable of waking the CPU from `STOP` mode in `sm83_cpu.c`).
