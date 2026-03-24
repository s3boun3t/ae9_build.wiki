# DSP & ChipIO Architecture — AE-9 Technical Reference

Complete technical reference for the CA0132 DSP, 8051 microcontroller, ChipIO audio router, and stream management as it applies to the Sound Blaster AE-9 Linux driver.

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

### 2.2 The Quartet DSP

A 4-core 32-bit TIMD (Thread Interleaved Multiple Data) processor. Each core has two data paths, allowing 8 simultaneous math operations.

**Firmware:** `ctefx-desktop.bin` — identical for SBZ, AE-5, AE-7, AE-9. Loaded by `ca0132_download_dsp()`. Once loaded, all audio is routed through the DSP's DMA controllers.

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

**Stream 0x18 (DSP→I2S ACM) — 6 entries at 0x190080:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190080 | 0x000150C0 | 50→C0 |
| 0x190084 | 0x000151C1 | 51→C1 |
| 0x190088 | 0x000160C2 | 60→C2 |
| 0x19008C | 0x000161C3 | 61→C3 |
| 0x190090 | 0x000170C4 | 70→C4 |
| 0x190094 | 0x000171C5 | 71→C5 |

---

## 4. Stream Architecture

### 4.1 AE-9 Streams

| Stream ID | Function | Src | Dst | Channels | DMA Ch | Notes |
|-----------|----------|-----|-----|----------|--------|-------|
| 0x0c | DSP→DAC (rear) | — | — | 12 | 0 | Output to ES9038PRO |
| 0x03 | Analog Mic 1 | — | — | 2 | 1 | ADC input |
| 0x04 | Analog Mic 2 | — | — | 2 | 2 | ADC input |
| 0x05 | HDA→DSP | 0x43 | 0xd0 | 2 | **none** | Audio from HDA link to DSP. Does NOT get a DMA channel. |
| 0x18 | DSP→I2S (ACM) | 0x09 | 0xd1 | 6 | **none** | Output to ES9038Q2M via HDMI cable |
| 0x11 | HDA→DSP (alt) | 0x40 | 0x10 | 2 | **none** | Secondary HDA input (exram=0x34) |

### 4.2 Stream Descriptor Area (HCI 0x189000)

Each stream has an 8-byte descriptor at `0x189000 + stream_id × 8`.

| Offset | Content | AE-9 Boot Value |
|--------|---------|-----------------|
| +0x00 | Config word 1 | 0x0001F100 (streams 0-2) |
| +0x04 | Config word 2 (includes HDA StreamFmt) | varies |

**Critical finding:** After `ca0132_alt_start_dsp_audio_streams()` stop/start cycle, all descriptors at 0x189060 (stream 0x0c) revert to **0x00000000**. The 8051 clears them on stop and does not fully restore them on restart.

### 4.3 EXRAM Offset Table (XRAM 0x1570–0x159C)

Each byte is the starting router offset for a stream. `0xFF` = not allocated.

| XRAM Addr | Stream | Typical Value |
|-----------|--------|---------------|
| 0x1584 | 0x0c (DSP→DAC) | 0x0C or 0x14 |
| 0x157D | 0x05 (HDA→DSP) | 0x0C (when active) |
| 0x1590 | 0x18 (DSP→I2S) | 0x20 |
| 0x1589 | 0x11 (HDA→DSP alt) | 0x34 |

### 4.4 Control Parameters (ctrl commands in 8051 console)

| ID | Name | AE-9 Value | Description |
|----|------|-----------|-------------|
| 0x0D | dac2port | 0xA1 | Output routing: 0xA1=headphone, 0xA4=speakers |
| 0x0E | mpce0 | 0x00 | Play Enhancement: 0=off, 1=on |
| 0x0F | ASI | 0x0F | Audio Stream Input config (Direct Mode, 6ch) |
| 0x18 | sid | — | Last configured stream ID |
| 0x19 | scp | — | Last configured source connection |
| 0x1A | dcp | — | Last configured dest connection |
| 0x1B | sch | — | Last configured channel count |
| 0x1C | sctl | — | Last stream control state (0=stop, 1=start) |
| 0x1E | cpsr | — | Connection rate |

### 4.5 Control Flags (flag commands)

| Bit | Name | AE-9 Value | Description |
|-----|------|-----------|-------------|
| 0x00 | cmgr | ON | Connection manager |
| 0x01 | dma | ON | DMA transfer enable |
| 0x02 | idle | OFF | Idle mode |
| 0x03 | tracker | ON | Stream tracker |
| 0x04 | spdif2 | OFF* | SPDIF2/I2S output. **Reference had ON** |
| 0x08 | dac96k | ON | DAC 96kHz mode |
| 0x09 | dsp96k | ON | DSP 96kHz mode |
| 0x0A | src196m | ON | SRC clock 196MHz |
| 0x0B | src96k | ON | SRC rate 96kHz |
| 0x0C | decloop | ON | Decode loop |
| 0x16 | asi96k | ON | ASI 96kHz |
| 0x17 | dpctrl | ON | DAC port control |
| 0x18 | csok | ON | Control stop OK |

*Note: SPDIF2OUT flag difference between reference dump (ON) and current driver (OFF) — investigated but setting it ON did not restore audio.

---

## 5. DSP DMA System

### 5.1 Overview

The Quartet DSP has 12 DMA controllers (channels 0–11) mapped to HCI addresses `0x110000–0x110FFF`.

### 5.2 Per-Channel Registers (spacing 0x10)

| HCI Offset | DSP Reg | Name | Description |
|------------|---------|------|-------------|
| 0x110F00 + ch×0x10 | 0x3C0 + ch×4 | DMACFG | Config (address, direction, loop) |
| 0x110F04 + ch×0x10 | — | DSPADROFS | DSP address offset |
| 0x110F08 + ch×0x10 | — | XFRCNT | Transfer count (BCNT:CCNT) |
| 0x110F0C + ch×0x10 | — | IRQCNT | Interrupt count |

### 5.3 Global Registers

| HCI Offset | DSP Reg | Name | Description |
|------------|---------|------|-------------|
| 0x110FC0 + ch×4 | 0x3F0 + ch | AUDCHSEL | Audio channel selection bitmask |
| **0x110FF0** | 0x3FC | **CHNLSTART** | **Channel start bitmask** (bit N=1 → channel N running) |
| 0x110FF8 | 0x3FE | CHNLPROP | Channel properties |
| **0x110FFC** | 0x3FF | **ACTIVE** | **Active auto-reset** (must be non-zero for DMA to transfer) |

### 5.4 DMACFG Bit Fields

| Bits | Name | Description |
|------|------|-------------|
| 16:0 | DBADR | DMA base address in DSP XRAM |
| 17 | LP | Loop mode |
| 18 | AINCR | Address auto-increment |
| **19** | **DWR** | **Direction: 0=read from XRAM (output), 1=write to XRAM (input)** |
| 23:20 | AJUMP | Address jump value |
| 25:24 | AMODE | Address mode |
| 26 | LK | Lock |

### 5.5 AE-9 DMA State (confirmed during playback)

| Channel | DMACFG | Direction | XFRCNT | Stream |
|---------|--------|-----------|--------|--------|
| 0 | 0x029E6744 | Output (DWR=0) | 0x000F000F | 0x0c (DSP→DAC) |
| 1 | 0x0246BA4A | Output (DWR=0) | 0x00010001 | 0x03 (mic1) |
| 2 | 0x0005BE44 | Output (DWR=0) | 0x00010001 | 0x04 (mic2) |
| 3 | 0x00000000 | Not configured | 0x00000000 | — |

**CHNLSTART = 0x00000007** (channels 0,1,2 started)
**ACTIVE = 0x00000000** ← **ROOT CAUSE: DSP firmware never sets ACTIVE**

### 5.6 Critical Finding (session 23 mars)

- CHNLSTART=0x07 means channels 0-2 are "started" by the 8051
- ACTIVE=0x00 means the DSP firmware has not activated auto-reset
- Forcing ACTIVE=0x07 via `hci 0x110ffc 0x00000007` causes XFRCNT to advance (DMA transfers data)
- But audio still does not play — all 3 active channels are **outputs** (DWR=0), no input channel exists
- The HDA→DSP audio path does NOT use a DMA channel. Data enters the DSP via the HDA link directly.
- Windows never writes to 0x110xxx — the DSP firmware configures DMA channels internally
- The firmware activates ACTIVE automatically under Windows but not under Linux
- **Root cause hypothesis: the DSP firmware processing pipeline is not initialized correctly, preventing it from consuming HDA input data and producing output**

---

## 6. BAR2 MMIO Register Map

### 6.1 Registers Used by Windows (from VFIO trace)

| Offset | Size | Description | Windows Value |
|--------|------|-------------|--------------|
| 0x1C | 4 | HW Control (dual-codec) | 0x00880480 |
| 0x100 | 1 | Clock control | varies |
| 0x304 | 1 | Clock ramp | 0x3F→0x7F→0xFF |
| 0x320 | 2 | GPIO (bit 5 = DAC power) | 0x0105 |
| 0x400 | 4 | **Stream type 0 enable** | 0x01 |
| 0x408 | 4 | **Stream interrupt enable** | 0x01 |
| 0x40C | 4 | **Stream activate** | 0x01 |
| 0x410 | 4 | **Stream parameter** | 0x14 |
| 0x42C–0x4FC | 4 | Stream interrupt clear (×8) | 0x00 |
| 0x200–0x210 | 4 | CA0113 command interface | (handshake) |
| 0x800–0x860 | 4 | CA0113 status/group/data | (commands) |
| 0xC00–0xC0C | 4 | I2C controller (ACM packets) | (keepalive) |

### 6.2 Registers NOT Written by Windows

- **0x110000–0x110FFF** (DSP DMA) — configured by firmware internally
- **0x100000–0x100FFF** (DSP core status) — read-only
- **0x400000+** (DSP XRAM) — not accessible via BAR2

### 6.3 Stream Interrupt Zone (0x400–0x4FC) — Missing in Linux

This zone is written by Windows at the very start of init but **never** by our Linux driver. Per Fernando's analysis (section 5.2), this configures the Creative 5-stream architecture. Without it, the DSP may not know how to route audio between streams.

```
0x400 = 0x01    Stream type 0: enable
0x42C = 0x00    Stream 0 interrupt: clear
0x46C = 0x00    Stream 1 interrupt: clear
0x4AC = 0x00    Stream 2 interrupt: clear
0x4EC = 0x00    Stream 3 interrupt: clear
0x43C = 0x00    Stream 0 aux: clear
0x47C = 0x00    Stream 1 aux: clear
0x4BC = 0x00    Stream 2 aux: clear
0x4FC = 0x00    Stream 3 aux: clear
0x408 = 0x01    Stream interrupt enable
0x410 = 0x14    Stream parameter
0x40C = 0x01    Stream activate
```

Tested live (session 23 mars): writing these values did not immediately fix audio, but may be necessary as part of the complete init sequence.

---

## 7. SCP (Shared Command Protocol)

### 7.1 Overview

SCP is the communication protocol between the 8051 and the DSP Quartet. Commands are sent via NID 0x16 (DSP widget) using HDA verbs.

### 7.2 Command Format

```
Header:  NID 0x16 verb 0x020 (SCP_LO) = (module_id << 8) | flags
         NID 0x16 verb 0x061 (SCP_HI) = (req_id << 8) | flags
Data:    NID 0x16 verb 0x000 (SCP_LO) = data_low_16
         NID 0x16 verb 0x001 (SCP_HI) = data_high_16
Execute: NID 0x16 verb 0xF01 (SCP_STATUS)
```

### 7.3 Key DSP Modules

| Module | Name | Key Parameters |
|--------|------|----------------|
| 0x80 | Output Control | 0x04: signal enable (FLOAT_ONE=on), 0x08: channel config (FLOAT_EIGHT=2.0ch), 0x0D/0x0E: routing |
| 0x8F | Input Control | 0x00: mute (FLOAT_ZERO=unmute), 0x01: config, 0x02: mode |
| 0x96 | Speaker Tuning | 0x3C: headroom, 0x3E: mute, 0x62-0x6C: per-channel mute, 0x74/0x75: output enable |
| 0x31 | WUH Source | 0x00: source select (FLOAT_TWO=default) |
| 0x37 | Loopback | 0x08/0x10: internal loopback (FLOAT_ONE=off) |
| 0x32 | Volume | Per-channel volume via NID 0x02 SET_AMP |

### 7.4 Windows Direct Mode SCP Commands (from corb_dump_direct.txt)

```c
dspio_set_uint_param(codec, 0x96, 0x3E, FLOAT_ZERO);   // speaker mute OFF
dspio_set_uint_param(codec, 0x96, 0x2A, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x74, FLOAT_ZERO);   // output enable
dspio_set_uint_param(codec, 0x96, 0x75, FLOAT_ZERO);   // output enable
dspio_set_uint_param(codec, 0x96, 0x62, FLOAT_ZERO);   // per-ch mute off
dspio_set_uint_param(codec, 0x96, 0x64, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x66, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x68, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x6A, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x6C, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x80, 0x08, FLOAT_EIGHT);  // 2.0ch config
dspio_set_uint_param(codec, 0x96, 0x32, 0x3ECCCCCD);   // ~0.4f crossover
dspio_set_uint_param(codec, 0x96, 0x2E, 0x42A00000);   // 80.0f threshold
dspio_set_uint_param(codec, 0x96, 0x30, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x8F, 0x02, FLOAT_ZERO);   // input mode
```

---

## 8. Open Questions

1. **Why does the DSP set ACTIVE=0 under Linux but not under Windows?** Same firmware, different init sequence.
2. **What triggers the DSP firmware to start processing audio?** The 0x400 stream interrupt zone, SCP commands, or something else?
3. **Why are all 3 DMA channels outputs?** Where is the HDA→DSP input path? It may bypass DMA entirely (direct HDA link).
4. **What role does the stream 0x05 play?** It gets an exram allocation but no DMA channel and no HCI descriptor.

---

## References

- Connor McAdams: `quartet-dsp.md`, `ca0132-tools`, `chipio-simulator`
- Fernando: `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md`
- VFIO trace: `ae9_vfio_trace_windows_playback.log` (306K lines)
- CORB dumps: `corb_dump_direct.txt`, `corb_during_play.txt`, `corb_before_play.txt`
- Driver source: `ca0132.c` (out-of-tree module)
- Project: https://github.com/s3boun3t/ae9_build