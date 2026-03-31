# DSP & ChipIO Architecture — AE-9 Technical Reference

Complete technical reference for the CA0132 DSP, 8051 microcontroller, ChipIO audio router, and stream management as it applies to the Sound Blaster AE-9 Linux driver.

**Last updated:** 31 mars 2026

---

## 1. Hardware Block Diagram

```
┌─────────────────────── PCIe Card ───────────────────────┐
│                                                          │
│  ┌──────────┐    HDA Link     ┌──────────────────────┐  │
│  │ HDA      │◄──────────────►│ CA0132 Codec          │  │
│  │ Controller│   (verbs+DMA)  │                       │  │
│  │ (BAR0)   │                 │  ┌─────────────────┐  │  │
│  └──────────┘                 │  │ 8051 µController│  │  │
│                               │  │ (ChipIO/streams)│  │  │
│  ┌──────────┐                 │  └────────┬────────┘  │  │
│  │ Creative │    MMIO         │           │            │  │
│  │ Extensions├───────────────►│  ┌────────▼────────┐  │  │
│  │ (BAR2)   │                 │  │ Quartet DSP     │  │  │
│  └──────────┘                 │  │ (4-core, DMA)   │  │  │
│                               │  └────────┬────────┘  │  │
│                               └───────────┼───────────┘  │
│                                           │ I2S          │
│  ┌──────────┐      I2C/I2S    ┌──────────▼──────────┐   │
│  │ CA0113   │◄───────────────►│ ES9038PRO (8ch)     │   │
│  │ Bridge   │                 │ (rear outputs)      │   │
│  │ (BAR2)   │                 └─────────────────────┘   │
│  └─────┬────┘                                           │
│        │ I2C + I2S + 5V + HPD                           │
└────────┼────────────────────────────────────────────────┘
         │ HDMI cable (mini-HDMI to Type-A)
┌────────▼────────────────────────────────────────────────┐
│                     ACM Breakout Box                     │
│                                                          │
│  ┌──────────────┐  ┌───────┐  ┌──────┐  ┌───────────┐  │
│  │ ES9038Q2M    │  │ XAMP  │  │ LEDs │  │ Display   │  │
│  │ DAC (2ch)    │──│ HP Amp│──│ RGB  │  │ + Knob    │  │
│  └──────────────┘  └───┬───┘  └──────┘  └───────────┘  │
│                        │                                 │
│                    3.5mm Jack ─── Headphones             │
└──────────────────────────────────────────────────────────┘
```

---

## 2. CA0132 Internal Architecture

### 2.1 The 8051 Microcontroller

The CA0132 contains an Intel 8051-compatible microcontroller that:

- Manages the HDA verb interface (receives verbs from host, sends responses)
- Controls the ChipIO audio router (0x189000–0x190xxx regions)
- Manages stream descriptors and DMA channel allocation
- Handles SCP (Shared Command Protocol) communication with the DSP
- Runs firmware from internal ROM (not the uploaded ctefx-desktop.bin)

**Key finding (session 23 mars):** NID 0x15 `SET_CHANNEL_STREAMID` is received by the 8051 but takes **no action**. The 8051 reads the verb, checks the type, and returns without configuring any stream. Stream setup is done entirely through ChipIO verbs (PARAM_EX).

**8051 idle loop functions (confirmed via chipio-simulator, 31 mars):**

| Address | Function |
|---------|----------|
| 0x6d87 | Check verb buffer count (IRAM[0x79]) |
| 0x77cf | Timer/keepalive handler |
| 0xfbfa | I2C/peripheral poll |
| 0x7c57 | Reads xram[0x1316] and xram[0x1318] — stream-ready flags? |
| 0x194f | Jump table dispatcher (verb handler entry) |
| 0x14b2 | NOP/store (SCP header first word) |
| 0x41bc | SCP handler entry for module 0x80 req 0x04 |

**xram[0x1316] and xram[0x1318]** are read every idle loop iteration by function 0x7c57.
Both are 0x00 in the Linux save-state. Setting them to 0x01 manually does not change
the function's behavior (RET immediately in both cases). Their purpose is unknown.

### 2.2 The Quartet DSP

A 4-core 32-bit TIMD (Thread Interleaved Multiple Data) processor. Each core has two data paths, allowing 8 simultaneous math operations.

**Firmware:** `ctefx-desktop.bin` — 655856 bytes, 7 MXFL sections, DEADBEEF end marker.
AE-9-specific file installed at `/lib/firmware/ctefx-desktop.bin`.
Loaded by `ca0132_download_dsp()`. Once loaded, all audio is routed through the DSP's DMA controllers.

**Memory map:**
- XRAM: 0x0000–0xDFFF (32-bit words)
- AXRAM: 0xE000–0xEFFF
- Config regs: 0xF000–0xFFFF
- Program memory: separate address space, 25-bit instructions

### 2.3 Relationship

```
Host (Linux) ──verbs──► 8051 ──SCP──► DSP Quartet
                  │                        │
                  │ ChipIO router          │ DMA channels
                  ▼                        ▼
            Stream mgmt              Audio processing
            (0x189xxx)              (SBX, EQ, volume)
```

---

## 3. ChipIO Audio Router

### 3.1 Overview

The ChipIO audio router is a memory-mapped region at **HCI 0x190000–0x1903FC**. Each 32-bit entry represents one 48kHz audio channel, connecting a source to a destination.

### 3.2 Entry Format

```
Bits [31:18] = 0x0001 (active marker)
Bits [17:16] = Status: 0=inactive, 1=active, 3=SRC port
Bits [15:8]  = Source port ID
Bits [7:0]   = Destination port ID
```

Example: `0x0001E0C0` = active, source 0xE0, destination 0xC0.

### 3.3 Stream-to-Router Mapping

Each ChipIO stream has a contiguous range of router entries. The 8051 XRAM tracks these:
- `0x1478–0x1575`: per-entry allocation table (which stream owns each router slot)
- `0x1578–0x159C`: start offset for each stream ID (0x00–0x24)
- `0x159D–0x15C1`: end offset for each stream ID

### 3.4 AE-9 Router State (confirmed at boot)

**Stream 0x0c (DSP→DAC) — 12 entries at 0x190030:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190030 | 0x0001E0C0 | E0→C0 |
| 0x190034 | 0x0001E1C1 | E1→C1 |
| 0x190038 | 0x0001E2C2 | E2→C2 |
| ... | ... | (12 channels total) |
| 0x19005C | 0x0001EDCB | ED→CB |

**Stream 0x18 (DSP→I2S ACM) — 6 entries at 0x1900A0:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x1900A0 | 0x000150C0 | 50→C0 |
| 0x1900A4 | 0x000151C1 | 51→C1 |
| 0x1900A8 | 0x000160C2 | 60→C2 |
| 0x1900AC | 0x000161C3 | 61→C3 |
| 0x1900B0 | 0x000170C4 | 70→C4 |
| 0x1900B4 | 0x000171C5 | 71→C5 |

**Stream 0x05 (HDA→DSP) — 6 entries at 0x190080:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190080 | 0x0001B000 | B0→00 |
| 0x190084 | 0x0001A001 | A0→01 |
| 0x190088 | 0x0001B8B0 | B8→B0 |
| 0x19008C | 0x0001A8A0 | A8→A0 |
| 0x190090 | 0x000140B8 | 40→B8 |
| 0x190094 | 0x000141A8 | 41→A8 |

### 3.5 Playback Router Writes (pcm_prepare — corrected 29 mars)

These writes are sent at every pcm_prepare AND were corrected from wrong values:

| Address | Correct Value | Old (wrong) Value |
|---------|--------------|-------------------|
| 0x190060 | **0x40000001** | 0x00014000 |
| 0x190064 | **0x41010001** | 0x00014101 |
| 0x19042C | **0x00010000** | 0x00000001 |
| 0x18b008 | **0x00f00000** | 0x000000f0 |

---

## 4. Stream Architecture

### 4.1 AE-9 Streams

| Stream ID | Function | Src | Dst | Channels | DMA Ch | Notes |
|-----------|----------|-----|-----|----------|--------|-------|
| 0x0c | DSP→DAC (rear) | — | — | 12 | 0 | Output to ES9038PRO |
| 0x03 | Analog Mic 1 | — | — | 2 | 1 | ADC input |
| 0x04 | Analog Mic 2 | — | — | 2 | 2 | ADC input |
| 0x05 | HDA→DSP | 0x43 | 0xd0 | 2 | **none** | Audio from HDA link to DSP |
| 0x18 | DSP→I2S (ACM) | 0x09 | 0xd1 | 6 | **none** | Output to ES9038Q2M via HDMI |
| 0x11 | HDA→DSP (alt) | 0x40 | 0x10 | 2 | **none** | Secondary HDA input (exram=0x34) |

### 4.2 Stream Descriptor Area (HCI 0x189000)

| Address | Content | Value |
|---------|---------|-------|
| 0x189000/04/08 | Config word 1 | 0x0001F100 |
| 0x189024 | Stream config | 0x00008005 |
| 0x189028 | Stream config 2 | 0x0002000F |

### 4.3 EXRAM Offset Table (XRAM 0x1570–0x159C)

Each byte is the starting router offset for a stream. `0xFF` = not allocated.

| XRAM Addr | Stream | Typical Value |
|-----------|--------|---------------|
| 0x1584 | 0x0c (DSP→DAC) | 0x0C |
| 0x157D | 0x05 (HDA→DSP) | 0x20 (when active) |
| 0x1590 | 0x18 (DSP→I2S) | 0x28 |
| 0x1589 | 0x11 (HDA→DSP alt) | 0x34 |

### 4.4 Control Parameters

| ID | Name | AE-9 Value | Description |
|----|------|-----------|-------------|
| 0x0D | dac2port | 0xA1 | Output routing: 0xA1=headphone |
| 0x0E | mpce0 | 0x00 | Play Enhancement off |
| 0x17 | ASI | 0x0F | Audio Stream Input — Direct Mode |
| 0x18 | PARAM_18 | 0x14 | Sent before ASI switch |
| 0x1C | PARAM_1C | 1→0 | Routing commit toggle |
| 0x1D | PARAM_1D | 0xD0→0 | Stream reconfigure param (added 29 mars) |
| 0x1E | CPSR | 0x09→0x0B | Connection rate (added 29 mars) |

---

## 5. DSP DMA System

### 5.1 Overview

The Quartet DSP has 12 DMA controllers (channels 0–11) mapped to HCI addresses `0x110000–0x110FFF`.

### 5.2 Per-Channel Registers (spacing 0x10)

| HCI Offset | Name | Description |
|------------|------|-------------|
| 0x110F08 + ch×0x10 | XFRCNT | Transfer count (BCNT:CCNT) — use to verify DMA activity |

### 5.3 Global Registers

| HCI Offset | Name | Description |
|------------|------|-------------|
| **0x110FF0** | **CHNLSTART** | Channel start bitmask |
| **0x110FFC** | **ACTIVE** | Active auto-reset (must be non-zero for DMA to transfer) |

### 5.4 AE-9 DMA State (confirmed 29-31 mars — DEFINITIVE)

| Channel | Register | Linux | Windows | Status |
|---------|----------|-------|---------|--------|
| ch0 HDA→DSP | XFRCNT 0x110F08 | **ADVANCES** | advances | ✅ audio enters DSP |
| ch1 DSP→DAC | XFRCNT 0x110F18 | **FROZEN 0x00010001** | advances | ❌ DSP produces nothing |
| ch2 DSP→I2S | XFRCNT 0x110F28 | **FROZEN 0x00010001** | advances | ❌ DSP produces nothing |
| CHNLSTART | 0x110FF0 | 0x00000007 | 0x00000007 | ✅ |
| ACTIVE | 0x110FFC | 0x00000000 (forced to 7) | 0x00000007 | ❌ firmware never sets it |
| DBGCTL | 0x100E30 | **CHANGES between reads** | changes | ✅ DSP cores executing |

**Root cause (definitive):** The DSP receives audio data (ch0 advances) and its cores
execute firmware code (DBGCTL changes), but the firmware's internal processing pipeline
does not produce output. ch1 and ch2 DMA remain frozen regardless of SCP commands sent.

**Eliminated causes:**
- Stream tag=1 vs 5 — tested live, no effect
- Effects disable / FLOAT_ONE / 2-phase MASTERCONTROL — no effect
- Router write values — corrected, still frozen
- SCP module values — corrected (0x32 reqs, 0x8F req, 0x80/0x04 value) — still frozen
- Missing modules 0x80/0x00, 0x95, 0x47, 0x80/0x7b — added, still frozen
- Phase A ChipIO NID 0x15 comparison — all match Windows exactly

### 5.5 0xC0C (I2S RUN bit)

- Linux: 0x03 (no RUN bit)
- Windows: 0x83 (RUN bit set by DSP firmware)
- CPU writes of 0x83 are silently ignored by hardware
- The DSP firmware sets bit 7 only when its internal pipeline is correctly established
- This is a **symptom**, not a cause

---

## 6. BAR2 MMIO Register Map

### 6.1 Registers Used by Windows (from VFIO trace)

| Offset | Size | Description | Windows Value |
|--------|------|-------------|--------------|
| 0x1C | 4 | HW Control (dual-codec) | 0x00880480 |
| 0x100 | 1 | Clock control | varies |
| 0x304 | 1 | Clock ramp | 0x3F→0x7F→0xFF |
| 0x320 | 2 | GPIO (bit 5 = DAC power) | 0x0105 |
| 0x400–0x4FC | 4 | Stream interrupt zone | (init table) |
| 0x200–0x210 | 4 | CA0113 command interface | (handshake) |
| 0x800–0x860 | 4 | CA0113 status/group/data | (commands) |
| 0xC00–0xC0C | 4 | I2C controller (ACM packets) | (keepalive) |

### 6.2 BAR2 Windows vs Linux (confirmed 29 mars)

| Register | Windows | Linux | Analysis |
|----------|---------|-------|----------|
| 0x01C | 0x00880480 | 0x00880480 | ✅ |
| 0x208 | 0xffffff80 | 0xffffff80 | ✅ BOTH identical — token is normal |
| 0x20C | 0x00800005 | 0x00800005 | ✅ |
| 0xC0C | **0x83 (RUN bit)** | **0x03 (no RUN)** | ❌ DSP sets RUN only under Windows |

---

## 7. SCP (Shared Command Protocol)

### 7.1 Overview

SCP is the communication protocol between the 8051 and the DSP Quartet. Commands are sent via NID 0x16 (DSP widget) using HDA verbs.

### 7.2 Key DSP Modules (AE-9 values — corrected 29-31 mars)

| Module | Name | Key Parameters | Status |
|--------|------|----------------|--------|
| 0x32 | Volume | **0x03**: vol L, **0x04**: vol R, **0x02**: balance | ✅ reqs corrected 30 mars |
| 0x37 | Loopback | 0x08=ONE (off), **0x06/0x02/0x04=FLOAT_THREE** | ✅ added 29 mars |
| 0x47 | Unknown | 0x00=ZERO | ✅ added 31 mars |
| 0x80 | MASTERCONTROL | **0x00=FLOAT_THREE**, 0x7b=ZERO, 0x04=FLOAT_EIGHT, 0x08=FLOAT_EIGHT | ✅ 0x00 added 31 mars |
| 0x8F | Input/EQ | **req 0x01**=ZERO (not 0x02) | ✅ corrected 30 mars |
| 0x95 | Unknown EQ/routing | 0x00/0x08/0x14/0x26/0x58=ZERO | ✅ added 31 mars |
| 0x96 | Speaker/Output | 0x3C: headroom, 0x3E/0x42-0x4C/0x62-0x6C: mutes, 0x74/0x75: output enable, 0x3A: ZERO | ✅ |

### 7.3 SBX→Direct Mode Switch Sequence

```
Phase 1: Unmute all output channels (module 0x96: 0x74, 0x42-0x4C, 0x62-0x6C = ZERO)
Phase 2: Config (0x80/0x08=EIGHT, 0x96/0x32=0.4, 0x96/0x2E=80.0)
Phase 3: Volume (0x32/0x03+0x04 = user level, 0x32/0x02 = ZERO)
Phase 4: Output unmute (0x96/0x74+0x75=ZERO) + SCP_TRIGGER
Phase 5: NID 0x02-0x04 unmute + gain=0x5A
```

---

## 8. Open Questions (updated 31 mars)

1. **Why does the DSP firmware not set ACTIVE and not produce output under Linux?** Same firmware binary. All ChipIO NID 0x15 verbs confirmed to match Windows (Phase A complete). All SCP modules corrected. Root cause unknown.

2. **What are xram[0x1316] and xram[0x1318]?** The idle-loop function 0x7c57 reads both every iteration. Both are 0x00 in the Linux save-state. Setting them to 0x01 manually doesn't change function behavior. Under Windows during playback, unknown.

3. **What is different in the Windows 8051 XRAM state during active playback?** A dump via `ca0132-8051-dump-state` during Windows VM audio playback would show whether there are XRAM values that Linux never sets.

4. **0xC0C (I2S RUN bit) never activates under Linux.** Symptom — the DSP sets this bit only when its pipeline is working. Cannot be forced from CPU.

---

## References

- Connor McAdams: `ca0132-tools`, `chipio-simulator` (save-states/ae9-live)
- Fernando: `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md`
- CORB dumps: corb_t3 through corb_t_final, corb_windows_boot
- Driver source: `ca0132.c` (out-of-tree module, ~/ae9_build/build/)
- Project: https://github.com/s3boun3t/ae9_build