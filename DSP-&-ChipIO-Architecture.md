# DSP & ChipIO Architecture — AE-9 Technical Reference

Technical reference for the CA0132 DSP, 8051 microcontroller, ChipIO audio router,
stream management, and dual-codec architecture for the Sound Blaster AE-9.

**Last updated:** 11 avril 2026

---

## 1. Hardware Block Diagram

```
┌──────────────────────────── PCIe Card ──────────────────────────────────┐
│                                                                          │
│  ┌─────────────┐   HDA Link (BAR0)    ┌─────────────────────────────┐  │
│  │ HDA         ├──────────────────────►│  CA0132 D1  (addr=1)        │  │
│  │ Controller  │   verbs + DMA         │  ┌────────┐  ┌───────────┐ │  │
│  │ (BAR0)      ├──────────────────┐    │  │ 8051   │  │ Quartet   │ │  │
│  └─────────────┘  verbs only      │    │  │ µCtrl  ├──► DSP  ─────┼─┼──── I2S bus ──┐
│                   (2 ICW at boot, │    │  └────────┘  └───────────┘ │  │              │
│  ┌─────────────┐  EQ/DTS active)  │    └────────────────────────────┘  │              │
│  │ Creative    │                  │                                     │              │
│  │ Extensions  ├──► MMIO (BAR2)  │    ┌──────────────────┐             │              │
│  │ (BAR2)      │                  │    │  CA0132 D2       │             │              │
│  └──────┬──────┘                  │    │  (addr=2)        │             │              │
│         │                         └───►│  SPDIF Out ──────┼─► [Opt]    │              │
│         │                              │  (idle unless    │             │              │
│  ┌──────▼──────┐                       │   EQ/DTS active) │             │              │
│  │   CA0113    │                       └──────────────────┘             │              │
│  │ (PCI-HDA   │                                                         │              │
│  │  bridge)   │  DAC control (MMIO 0x200-0x210)                        │              │
│  └──┬────┬────┘  volume, filter, mute, gain                            │              │
│     │    │       (NOT audio signal — control only)                      │              │
│     │    │                                                               │              │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │    I2S ch0-1 │
│     │    ├───────►│ ES9038Q2M (2ch) — Front + HP (group 0x48)   ◄────┼──┼─────────────┘
│     │    │        │ → Swappable OpAmps (NJM2114D)                     │  │       │
│     │    │        │ → rear 3.5mm jacks                                │  │       │
│     │    │        │ → HDMI cable (analog out to ACM)                  │  │       │
│     │    │        └───────────────────────────────────────────────────┘  │       │
│     │    │                                                               │       │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │  I2S ch2-7
│     │    └───────►│ ESS SABRE9006AS (8ch) — Surround (group 0x49)◄───┼──┼───────┘
│     │             │ → OpAmps → rear RCA outputs                       │  │
│     │             └───────────────────────────────────────────────────┘  │
│     │                                                                    │
│     │  I2C bus                                                           │
│     │  (0xC00-0xC7F)    [ADC] ◄── Aux In                               │
│     │                                                                    │
│     │  HDMI cable: Analog audio (from ES9038Q2M) + I2C + 5V + HPD      │
└─────┼────────────────────────────────────────────────────────────────────┘
      │
      │ I2C (0xC00)
      │
┌─────▼────────────────────────────────────────────────────────────────────┐
│                    ACM Breakout Box (ANALOG ONLY)                         │
│                                                                          │
│  [XLR+48V]   [Mic 3.5mm]      [HP 3.5mm]   [HP 6.3mm]   [Volume Knob] │
│      │             │                 │            │            │         │
│  (hypothesis:  D1 NID 0x12    ┌──────▼────────────▼──────┐    │         │
│   D2 NID 0x12, (confirmed     │ XAMP Discrete Bi-Amp     │  encoder    │
│   unconfirmed)  1er avril)    │ (receives analog from    │  → I2C      │
│                               │  ES9038Q2M via HDMI)     │  status     │
│                               └───────────────────────────┘             │
│                                                                          │
│  No DAC — audio arrives already analog from PCIe card ES9038Q2M         │
│                                                                          │
│  [OLED Display]   [RGB LEDs]   [SBX Button + LED]                       │
│   (I2C 0x11)      (I2C)        LED = DSP firmware internal state        │
│                                 (NOT controlled by I2C gpio3 packet)     │
│                                 (stays ON regardless of PLAY_ENHANCEMENT)│
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Dual-Codec Architecture

### 2.1 Overview

The AE-9 has two CA0132 codecs on the HDA link:

| Codec | Address | SSID | Role |
|-------|---------|------|------|
| D1 | 1 | 1102:0071 | Main audio (DSP, DAC, headphone, mic, streams) |
| D2 | 2 | 1102:0072 | SPDIF I/O only (idle unless EQ/DTS active) |

### 2.2 D2 Activation Conditions

| Windows Feature | D2 verbs | What D2 does |
|-----------------|----------|--------------|
| Boot / headphone / mic | 0 | idle |
| SBX profil | 0 | idle |
| EQ active | 44 | configure SPDIF stream on NID 0x05 |
| DTS Connect | 79 | route DTS-encoded stream to SPDIF optical |

### 2.3 D2 NID Map

```
Audio Outputs:
  NID 0x02 → NID 0x0f (HP Out Ext Rear)
  NID 0x03 → NID 0x10 (HP Out Ext Front)
  NID 0x04 → NID 0x11 (Line In RCA, bidirectional)
  NID 0x05 → NID 0x0c (SPDIF Out Optical — active for EQ/DTS)
  NID 0x06 → NID 0x0d (SPDIF Out 2)

Audio Inputs:
  NID 0x07 ← NID 0x12 (Mic XLR/Analog)
  NID 0x08 ← NID 0x11 (Line In RCA)
  NID 0x09 ← NID 0x0e (SPDIF In Optical)

Vendor Widgets:
  NID 0x15 = ChipIO (responds 0x0 to GET_PARAM)
  NID 0x16 = DSP Control (responds 0x1)
```

All D2 pin DefaultAssociation = 0xF (unused). No analog PCM exposed.

---

## 3. CA0132 D1 Internal Architecture

### 3.1 The 8051 Microcontroller

The CA0132 contains an Intel 8051-compatible microcontroller that:

- Manages the HDA verb interface (receives verbs from host, sends responses)
- Controls the ChipIO audio router (0x189000–0x190xxx regions)
- Manages stream descriptors and DMA channel allocation
- Handles SCP communication with the DSP
- Runs firmware from internal ROM (not the uploaded ctefx-desktop.bin)

NID 0x15 `SET_CHANNEL_STREAMID` is received by the 8051 but takes no action.
Stream setup is done entirely through ChipIO verbs (PARAM_EX: 0x717/0x718).

### 3.2 The Quartet DSP

A 4-core 32-bit TIMD (Thread Interleaved Multiple Data) processor.

**Firmware:** `ctefx-desktop.bin` — 655,856 bytes, 7 MXFL sections, DEADBEEF end marker.

**Memory map:**
- XRAM: 0x00000–0x37FFF (32-bit words, 0xE000 entries)
- AXRAM: 0x3C000–0x3FFFF (auxiliary XRAM, 0x1000 entries)
- YRAM: 0x40000–0x5FFFF (32-bit words, 0x8000 entries)
- AYRAM: 0x78000–0x7BFFF (auxiliary YRAM, 0x1000 entries)
- Program memory (UC): 0x80000–0xBFFFF (25-bit instruction words)
- DSP config/DMA: 0x100000+ (DSPDMAC registers)

### 3.3 Signal Flow

```
Host ──HDA verbs──► 8051 ──SCP──► DSP Quartet
              │                        │
              │ ChipIO router          │ DMA (ch0/1/2)
              ▼                        ▼
        Stream mgmt              Audio processing
        (0x189xxx)              (SBX, EQ, CrystalVoice)
                                       │
                                       ▼ I2S
                                  ES9038Q2M DAC
                                       │
                                  Analog → HDMI → ACM
```

---

## 4. ChipIO Audio Router

### 4.1 Overview

Memory-mapped region at **HCI 0x190000–0x1903FC**. Each 32-bit entry connects one audio
channel from a source port to a destination port.

### 4.2 Entry Format

```
Bits [31:18] = 0x0001 (active marker)
Bits [17:16] = Status: 0=inactive, 1=active, 3=SRC port
Bits [15:8]  = Source port ID
Bits [7:0]   = Destination port ID
```

### 4.3 AE-9 Router State (at boot)

**Stream 0x0c (DSP→DAC) — 12 entries at 0x190030:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190030 | 0x0001E0C0 | E0→C0 |
| 0x190034 | 0x0001E1C1 | E1→C1 |
| ... | ... | (12 channels total) |
| 0x19005C | 0x0001EDCB | ED→CB |

**Stream 0x18 (DSP→I2S) — 6 entries at 0x1900D0:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x1900D0 | 0x000140C0 | 40→C0 |
| 0x1900D4 | 0x000141C1 | 41→C1 |
| 0x1900D8 | 0x000150C2 | 50→C2 |
| 0x1900DC | 0x000151C3 | 51→C3 |
| 0x1900E0 | 0x000160C4 | 60→C4 |
| 0x1900E4 | 0x000161C5 | 61→C5 |

**Stream 0x05 (HDA→DSP) — 6 entries at 0x190090:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190090 | 0x0001B904 | B9→04 |
| 0x190094 | 0x0001A905 | A9→05 |
| 0x190098 | 0x0003B0B9 | B0→B9 (SRC) |
| 0x19009C | 0x0003A0A9 | A0→A9 (SRC) |
| 0x1900A0 | 0x000191C0 | 91→C0 |
| 0x1900A4 | 0x000181C1 | 81→C1 |

---

## 5. Stream Architecture

### 5.1 AE-9 Streams

| Stream ID | Function | Src | Dst | Channels |
|-----------|----------|-----|-----|----------|
| 0x05 | HDA → DSP | 0x43 | 0x00 | 6 |
| 0x0C | DSP → DAC (internal) | — | — | 12 |
| 0x14 | Aux stream | 0x48 | 0x70 | 2 |
| 0x18 | DSP → I2S (to ES9038Q2M) | 0x09 | 0xD0 | 6 |

### 5.2 HCI Stream Descriptors (0x189000)

| Address | Value | Description |
|---------|-------|-------------|
| 0x189000 | 0x0001F101 | Stream descriptor 0 (bit 0 = enable) |
| 0x189004 | 0x0001F101 | Stream descriptor 1 |
| 0x189008 | 0x0001F101 | Stream descriptor 2 |
| 0x189024 | 0x00014004 | Stream config |
| 0x189028 | 0x0002000F | Stream config |

### 5.3 EXRAM Offset Table

| XRAM Addr | Stream | Offset |
|-----------|--------|--------|
| 0x1584 | 0x0C (DSP→DAC) | 0x0C |
| 0x157D | 0x05 (HDA→DSP) | 0x24 |
| 0x1590 | 0x18 (DSP→I2S) | 0x34 |

### 5.4 Control Parameters

| ID | Name | AE-9 Value | Description |
|----|------|-----------|-------------|
| 0x0D | DAC2PORT | 0xA1 | Output routing (headphone) |
| 0x17 | ASI | 0x0F | Audio Stream Input (active) |
| 0x1B | NUM_CHANNELS_OUT | 6 | Normal Mode output channels |
| 0x1D | CONN_RATE_OUT | 0xD0 | Connection point for rate |
| 0x1E | CONN_RATE_TYPE | 0x0B | Rate type (96kHz) |

### 5.5 ASI Initialization Cycle

The ASI parameter requires a specific initialization sequence used by AE-5, AE-7, and ZxR:

```
1. chipio_set_control_flag(CONTROL_FLAG_ASI_96KHZ, 1)
2. SET_PROC_STATE 0x83 on NID 0x15
3. ASI = 0 (reset)
4. SET_COEF_INDEX 0x00 on NID 0x17
5. chipio_8051_write_exram(0xFA92, 0x22)  ← RET instruction prevents 8051 override
6. PLL setup
7. Stream setup (ASI transitions: 0 → 4/8 → 7/0xF)
```

The exram write at 0xFA92 patches a function entry point with a RET instruction,
preventing the 8051 from reconfiguring ASI autonomously.

---

## 6. DSP DMA System

### 6.1 Global Registers

| HCI Offset | Name | Description |
|------------|------|-------------|
| 0x110F00 | DMACFG ch0 | DMA config channel 0 (HDA→DSP) |
| 0x110F04 | DSPADROFS ch0 | DSP address offset ch0 |
| 0x110F08 | XFRCNT ch0 | Transfer count ch0 |
| 0x110F0C | IRQCNT ch0 | IRQ count ch0 |
| 0x110F10 | DMACFG ch1 | DMA config channel 1 (DSP→DAC) |
| 0x110F18 | XFRCNT ch1 | Transfer count ch1 |
| 0x110F20 | DMACFG ch2 | DMA config channel 2 (DSP→I2S) |
| 0x110F28 | XFRCNT ch2 | Transfer count ch2 |
| 0x110FC0–FC8 | AUDCHSEL ch0–2 | Audio channel selection bitmask |
| 0x110FF0 | CHNLSTART | Channel start bitmask (bits 0–11 = enable) |
| 0x110FF4 | CHNLSTATUS | Channel status + interrupt enables |
| 0x110FF8 | CHNLPROP | Channel properties |
| 0x110FFC | ACTIVE | Active channels bitmask (0x07 = ch0+ch1+ch2 running) |

### 6.2 DMACFG Register Format

```
Bits [16:0]   = DBADR — DMA base address
Bit  [17]     = LP — 0=single, 1=looping
Bit  [18]     = AINCR — address increment mode
Bit  [19]     = DWR — 0=DMA read, 1=DMA write
Bits [23:20]  = AJUMP — address jump
Bits [25:24]  = AMODE — 0=linear, 2=word interleave, 3=group interleave
Bit  [26]     = LK — link
Bits [31:27]  = AICS — audio input channel select
```

### 6.3 I2S RUN Bit (0xC0C bit 7)

The I2S controller RUN bit at BAR2+0xC0C bit 7 is set by the DSP firmware
when the audio pipeline is correctly established. CPU writes of 0x83 are accepted
at init but subsequently ignored. Under working conditions (Windows), 0xC0C reads
0x83; when the DSP pipeline is not active, it reads 0x03.

---

## 7. BAR2 MMIO Register Map

### 7.1 Register Zones

| Offset Range | Purpose |
|-------------|---------|
| 0x01C | HW control (I2S clock reset) |
| 0x100 | Clock/interrupt config |
| 0x200–0x210 | CA0113 command interface (DAC register access) |
| 0x304 | GPIO mask |
| 0x320 | GPIO data (0x0105=DAC power, 0x0104=HP amp) |
| 0x400–0x4FC | Stream/interrupt init (one-shot at boot) |
| 0x800–0x86C | DMA/clock config |
| 0xC00–0xC0C | I2C controller (ACM communication) |
| 0xC14 | I2C status |
| 0xC7C | ACM presence |

### 7.2 CA0113 Command Interface

See [AE9_ACM_PROTOCOL](AE9_ACM_PROTOCOL) §3 for full handshake and command protocol.

Key rules:
- Bit 16 of 0x20c is set by the 8051 on first HDA verb — permanently blocks group 0x48/0x49 commands
- All DAC init commands must be sent before any HDA verb
- Never use read-modify-write on 0x20c
- Token 0xffffff80 at 0x208 is normal (not an error)

### 7.3 Post-Handshake DAC Commands

**ES9038Q2M (group 0x48) — Front/HP DAC:**

| Target | Value | Function |
|--------|-------|----------|
| 0x07 | 0x01→0x81→0x80 | Filter select |
| 0x0a | 0x02, 0x06, 0x02 | Input / automute config |
| 0x0b | 0x20 | THD compensation |
| 0x0c | 0x5f | Soft ramp / DPLL |
| 0x0e | 0x8a (type2) | GPIO/status |
| 0x04 | 0x00 (×2) | SPDIF config |
| 0x06 | 0x40 | Deemphasis |
| 0x08 | 0xff | Volume ramp rate |
| 0x01 | 0xc0 | System config |
| 0x0f | 0x00→0x1e→0x31 | Volume L |
| 0x10 | 0x00→0x1e→0x31 | Volume R |
| 0x11–0x14 | 0xff/0x7f | Master trim |
| 0x0d | 0x40→0x00 | Automute config |
| 0x1d | 0x40→0x80 | Soft start → normal |

**SABRE9006AS (group 0x49) — Surround DAC:**

| Target | Value | Function |
|--------|-------|----------|
| 0x0a | 0x07, 0x06, 0x07 | System config |
| 0x0e | 0x01 (type2) | Clock/DSD |
| 0x00–0x01 | 0xff | Volume ch1–2 |
| 0x02–0x05 | 0x31/0x1e | Config/volume |
| 0x06–0x07 | 0xff | Volume ch7–8 |
| 0x10 | 0x7f | Master trim |
| 0x18–0x19 | 0xff | Mute config |
| 0x1a | 0x00 | GPIO |
| 0x1b | 0x70 | DPLL/jitter |

### 7.4 I2C Controller (0xC00–0xC7F)

See [AE9_ACM_PROTOCOL](AE9_ACM_PROTOCOL) §4 for full I2C protocol.

Key registers:

| Offset | Name | Description |
|--------|------|-------------|
| 0xC00 | I2C_DATA | Write/read data bytes |
| 0xC04 | I2C_TRIGGER | Data trigger |
| 0xC08 | I2C_FIFO | TX FIFO control |
| 0xC0C | I2C_STATUS | Controller status (bit 7 = RUN) |
| 0xC14 | I2C_STATE | Bus state (Windows = 0x40) |
| 0xC7C | ACM_PRESENCE | 0x06=idle, 0x0f=alive, 0x1f=alive+headphone |

> **WARNING:** `readl()` on 0xC00–0xC7F during I2C sends corrupts controller state.

### 7.5 GPIO (0x320)

| Value | Function |
|-------|----------|
| 0x0105 | GPIO5 = DAC board power ON (keepalive every 500ms) |
| 0x0104 | GPIO4 = HP amplifier relay ON |

---

## 8. SCP (Shared Command Protocol)

### 8.1 Overview

SCP is the communication protocol between the 8051 and the Quartet DSP.
Commands are sent via NID 0x16 using HDA verbs.

**Float encoding:** SCP data uses IEEE 754 float32, transmitted as two 16-bit words:
- DATA_LOW verb (0x000) + 16-bit param = low word
- DATA_HIGH verb (0x100) + 16-bit param = high word

> **Note:** These verbs use 16-bit parameters that overflow into the verb field of the
> CORB. A CORB entry like `0x11609000` is verb=0x000 param=0x9000, not verb=0x090 param=0x00.

### 8.2 Key DSP Modules

| Module | Function | Key Requests |
|--------|----------|--------------|
| 0x31 | Unknown | req 0x00 |
| 0x32 | Volume | req 0x02 (balance), 0x03 (vol L), 0x04 (vol R) |
| 0x37 | CrystalVoice mic | req 0x02 (mode), 0x04/0x06 (levels, real-time) |
| 0x47 | Unknown | req 0x00 = ZERO |
| 0x80 | MASTERCONTROL | req 0x00 (FLOAT_ONE=Normal Mode), 0x02, 0x0A, 0x1A, 0x1C, 0x7B |
| 0x8F | EQ bypass | req 0x01 |
| 0x95 | EQ/routing | req 0x00, 0x08, 0x14, 0x26, 0x58 |
| 0x96 | Output mutes | req 0x42–0x6E (channel pairs), 0x74/0x75 (L/R output) |

### 8.3 Module 0x96 Request Map

| Req | Function |
|-----|----------|
| 0x00, 0x04, 0x08, 0x0e | SBX enables (Crystalizer, Bass, Smart Vol) |
| 0x12–0x28 | EQ bands (10 bands × 2) |
| 0x2a | Mute control |
| 0x2e | Speaker size (80Hz crossover) |
| 0x30 | Bass redirection |
| 0x3a, 0x3c, 0x3e | Headroom, speaker mute |
| 0x42–0x4e | SBX channel mutes ch1–7 |
| 0x50 | Dialog+ level |
| 0x62–0x6e | Direct channel mutes ch1–7 |
| 0x70 | Smart Vol level |
| 0x74, 0x75 | Output L/R (mute/unmute) |

### 8.4 SCP GET Limitation

SCP GET commands (read DSP parameter values) require an unsolicited response from the
DSP via a polling loop. The DSP's unsolicited response IRQ is never delivered on CA0132
cards. This is a hardware/firmware limitation affecting all CA0132-based cards, not
AE-9 specific. SCP SET commands (fire-and-forget) work normally.

---

## 9. HDA Pin Configuration (Normal Mode)

| NID | Function | PIN_CTL | Notes |
|-----|----------|---------|-------|
| 0x02 | DAC converter | — | SET_STREAM_FORMAT 0x0035 (6ch 48kHz 32bit) |
| 0x07 | Input mixer | — | Amp gains set during init |
| 0x0B | Line out | 0x00 (OFF) | Disabled in headphone mode |
| 0x0F | Rear HP | 0x00 (OFF) | Disabled in headphone mode |
| 0x10 | Front HP | 0xC0 (OUT+HP) | Active headphone output |
| 0x12 | Mic in (3.5mm) | — | D1 codec |

---

## 10. AE-9 vs AE-7 Differences

| Feature | AE-7 | AE-9 |
|---------|------|------|
| SSID | 1102:0070 | 1102:0071 |
| UseSPDIFDAC (oem19.inf) | 0 | 1 |
| UseAltDACMapping | 0 | 0 |
| SPDIF2OUT control flag | 0 | 1 |
| Stream 0x18 dest | 0xD0 | 0xD0 |
| MASTERCONTROL 0x80/0x00 | FLOAT_THREE | FLOAT_ONE (Normal Mode) |
| Headphone NID | out_pins[1] = 0x0F | out_pins[2] = 0x10 |
| ACM | No | Yes (XAMP, OLED, XLR mic, volume knob) |
| I2C traffic at boot | Minimal | ~18,000 writes (DAC config + ACM heartbeat) |
| PLL PMU registers | 5 entries | 7 entries (includes 0x42, 0x44, 0x45) |