# DSP & ChipIO Architecture — AE-9 Technical Reference

Complete technical reference for the CA0132 DSP, 8051 microcontroller, ChipIO audio router,
stream management, and dual-codec architecture as it applies to the Sound Blaster AE-9 Linux driver.

**Last updated:** 1er avril 2026 (session soir Opus)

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

## 2. Audio Signal Flow

```
  HDA DMA (tag=5) ──► CA0132 D1 ──► Quartet DSP ──I2S──► ES9038Q2M ──analog──► OpAmps
       ch0 advances ✅    │              │                    │                    │
                          │         ch1/ch2 FROZEN ❌        │                    │
                          │         (0x00010001)              │                    ├──► rear 3.5mm
                          │                                   │                    │
                          │                              Quartet DSP ──I2S──► SABRE9006AS ──► RCA
                          │                                                        │
                          │                                                   ES9038Q2M analog
                          │                                                        │
                          │                                                   HDMI cable
                          │                                                        │
                          │                                                   ACM XAMP ──► HP out
                          │
                     CA0113 (BAR2 MMIO)
                       │
                       ├── DAC register control (group 0x48/0x49)
                       ├── I2C to ACM (0xC00-0xC7F)
                       ├── GPIO (0x320): bit4=HP amp, bit5=DAC power
                       └── NOT audio routing — control plane only
```

## 3. Software Control Flow

```
  Linux driver (ca0132.c)
       │
       ├── HDA verbs ──► 8051 µCtrl ──► Quartet DSP (SCP messages)
       │                      │
       │                      └──► ChipIO params (stream config, dac2port, ASI)
       │
       └── BAR2 MMIO ──► CA0113
                           │
                           ├── 0x200-0x210: DAC register commands (group 0x48/0x49)
                           │   (volume, filter, mute, master trim, gain)
                           │   ⚠ Requires handshake, bit 16 of 0x20c kills commands
                           │
                           ├── 0xC00-0xC0C: I2C controller → ACM
                           │   (keepalive, status, heartbeat "Acm1")
                           │   ⚠ 0xC14=0x61 under Linux vs 0x40 under Windows
                           │
                           └── 0x320: GPIO writew
                               (0x0105=DAC power, 0x0104=HP amp)
```
**PCB photo analysis (1er avril 2026):**
- PCIe card: "ESS 9038 DAC" (2ch ES9038Q2M, group 0x48) near swappable OpAmps
- PCIe card: "ESS 9006 DAC for Surround" (SABRE9006A, group 0x49)
- ACM breakout box: **NO DAC visible** — only XAMP amp, mic preamp, PSU, Nichicon caps
- HDMI cable carries **analog audio** (not I2S digital) from ES9038Q2M to ACM XAMP
- Group 0x49 = SABRE9006A confirmed by datasheet register map comparison


---

## 2. Dual-Codec Architecture (AE-9 Specific)

### 2.1 Overview

The AE-9 contains **two CA0132 codecs** on the same PCIe card:

| Codec | HDA Address | SSID | Role |
|-------|-------------|------|------|
| D1 | addr=1 | 0x11020071 | Main DSP + headphone + mic 3.5mm + rear outputs |
| D2 | addr=2 | 0x11020072 | SPDIF I/O + XLR mic (confirmed by pin config) |

**Under Windows:** D1 is driven by the Creative SoundCore3D driver. D2 is driven by
MSHDAudio (Microsoft generic HDA driver). Windows sends only 2 identification verbs
(ICW) to D2 at boot, then leaves it idle — unless specific features are active.

**Under Linux:** Our driver releases D2 to `snd-hda-codec-generic` via `-ENODEV`.

### 2.2 D2 Activation Conditions (confirmed by CORB captures, 1er avril 2026)

| Windows Feature | D2 verbs | D2 NID active | What D2 does |
|-----------------|----------|---------------|--------------|
| Boot / headphone playback | 0 | none | idle |
| Mic active (3.5mm, Direct) | 0 | none | idle |
| Mic active + SBX | 0 | none | idle |
| SBX Profil seul | 0 | none | idle |
| **EQ active** | **44** | **NID 0x05** | configure SPDIF stream |
| **DTS Connect active** | **79** | **NID 0x05** | route DTS-encoded stream to SPDIF |

**Conclusion:** D2 is exclusively a SPDIF I/O interface. It activates when
audio needs to be sent to or received from the optical SPDIF port. For headphone
and microphone operation, D2 is completely unused.

### 2.3 D2 NID Map (confirmed from /proc/asound/card0/codec#2)

```
D2 Audio Outputs:
  NID 0x02 → NID 0x0f (HP Out Ext Rear, Conn=Unknown)  ← headphone pin
  NID 0x03 → NID 0x10 (HP Out Ext Front, 1/8" Orange)  ← second HP pin
  NID 0x04 → NID 0x11 (Line In RCA, bidirectional)
  NID 0x05 → NID 0x0c (SPDIF Out Optical, active by Windows EQ/DTS)
  NID 0x06 → NID 0x0d (SPDIF Out 2)

D2 Audio Inputs:
  NID 0x07 ← NID 0x12 (Mic XLR/Analog, Ext Rear)       ← XLR mic
  NID 0x08 ← NID 0x11 (Line In RCA)
  NID 0x09 ← NID 0x0e (SPDIF In Optical)

D2 Vendor Widgets:
  NID 0x15 = ChipIO (responds 0x0 to GET_PARAM)
  NID 0x16 = DSP Control (responds 0x1 — DSP widget present)
```

**Note:** All D2 pin DefaultAssociation = 0xf (unused). `snd-hda-codec-generic`
exposes no analog PCM for D2 because of this — confirmed by autoconfig log:
`hp_outs=0, line_outs=0`.

### 2.4 ACM Jack Routing (confirmed)

| Physical Jack | Codec | NID | Direction |
|---------------|-------|-----|-----------|
| XLR combo mic (+48V) | **D2** | 0x12 (Mic In XLR) | Input (hypothèse, no XLR hardware to verify) |
| 3.5mm TRS mic | **D1** | 0x12 (Mic In) | Input ✅ confirmed by CORB captures |
| 3.5mm headphone | **D1** | DSP→I2S→ES9038Q2M→analog→HDMI→XAMP | Output (ch2 frozen) |
| 6.3mm headphone | **D1** | DSP→I2S→ES9038Q2M→analog→HDMI→XAMP | Output (same path) |

---

## 3. CA0132 D1 Internal Architecture

### 3.1 The 8051 Microcontroller

The CA0132 contains an Intel 8051-compatible microcontroller that:

- Manages the HDA verb interface (receives verbs from host, sends responses)
- Controls the ChipIO audio router (0x189000–0x190xxx regions)
- Manages stream descriptors and DMA channel allocation
- Handles SCP (Shared Command Protocol) communication with the DSP
- Runs firmware from internal ROM (not the uploaded ctefx-desktop.bin)

**Key finding (session 23 mars):** NID 0x15 `SET_CHANNEL_STREAMID` is received by
the 8051 but takes **no action**. Stream setup is done entirely through ChipIO verbs (PARAM_EX).

**8051 idle loop functions (confirmed via chipio-simulator, 31 mars):**

| Address | Function |
|---------|----------|
| 0x6d87 | Check verb buffer count (IRAM[0x79]) |
| 0x77cf | Timer/keepalive handler |
| 0xfbfa | I2C/peripheral poll |
| 0x7c57 | Reads xram[0x1316] and xram[0x1318] — purpose unknown |
| 0x194f | Jump table dispatcher (verb handler entry) |
| 0x14b2 | NOP/store (SCP header first word) |
| 0x41bc | SCP handler entry for module 0x80 req 0x04 |

**xram[0x1316] and xram[0x1318]:** read every idle loop iteration by function 0x7c57.
Both are 0x00 in Linux save-state. Setting to 0x01 manually has no effect. Purpose unknown.

### 3.2 The Quartet DSP

A 4-core 32-bit TIMD (Thread Interleaved Multiple Data) processor.

**Firmware:** `ctefx-desktop.bin` — 655856 bytes, 7 MXFL sections, DEADBEEF end marker.
Installed at `/lib/firmware/ctefx-desktop.bin`. Loaded by `ca0132_download_dsp()`.

**Memory map:**
- XRAM: 0x0000–0xDFFF (32-bit words)
- AXRAM: 0xE000–0xEFFF
- Config regs: 0xF000–0xFFFF
- Program memory: separate 25-bit instruction address space

### 3.3 Signal Flow

```
Host (Linux) ──verbs──► 8051 ──SCP──► DSP Quartet
                  │                        │
                  │ ChipIO router          │ DMA (ch0/1/2)
                  ▼                        ▼
            Stream mgmt              Audio processing
            (0x189xxx)              (SBX, EQ, CrystalVoice)
```

---

## 4. ChipIO Audio Router

### 4.1 Overview

Memory-mapped region at **HCI 0x190000–0x1903FC**. Each 32-bit entry connects one audio channel
from a source port to a destination port.

### 4.2 Entry Format

```
Bits [31:18] = 0x0001 (active marker)
Bits [17:16] = Status: 0=inactive, 1=active, 3=SRC port
Bits [15:8]  = Source port ID
Bits [7:0]   = Destination port ID
```

### 4.3 AE-9 Router State (confirmed at boot)

**Stream 0x0c (DSP→DAC) — 12 entries at 0x190030:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190030 | 0x0001E0C0 | E0→C0 |
| 0x190034 | 0x0001E1C1 | E1→C1 |
| ... | ... | (12 channels total) |
| 0x19005C | 0x0001EDCB | ED→CB |

**Stream 0x18 (DSP→I2S→ES9038Q2M Front/HP) — 6 entries at 0x1900A0:**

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

### 4.4 Playback Router Writes (pcm_prepare — corrected 29 mars)

| Address | Correct Value | Old (wrong) Value |
|---------|--------------|-------------------|
| 0x190060 | **0x40000001** | 0x00014000 |
| 0x190064 | **0x41010001** | 0x00014101 |
| 0x19042C | **0x00010000** | 0x00000001 |
| 0x18b008 | **0x00f00000** | 0x000000f0 |

---

## 5. Stream Architecture

### 5.1 AE-9 Streams

| Stream ID | Function | Src | Dst | Channels | Notes |
|-----------|----------|-----|-----|----------|-------|
| 0x0c | DSP→DAC (rear) | — | — | 12 | Output to ES9038Q2M PCIe + ESS 9006 |
| 0x05 | HDA→DSP | 0x43 | 0xd0 | 2 | Audio from HDA link to DSP |
| 0x18 | DSP→I2S (HP) | 0x09 | 0xd1 | 6 | Output to ES9038Q2M (PCIe) → analog → HDMI → ACM |
| 0x11 | HDA→DSP (alt) | 0x40 | 0x10 | 2 | Secondary HDA input (exram=0x34) |

### 5.2 Stream Descriptor Area (HCI 0x189000)

| Address | Value |
|---------|-------|
| 0x189000/04/08 | 0x0001F100 |
| 0x189024 | 0x00008005 |
| 0x189028 | 0x0002000F |

### 5.3 EXRAM Offset Table

| XRAM Addr | Stream | Value |
|-----------|--------|-------|
| 0x1584 | 0x0c (DSP→DAC) | 0x0C |
| 0x157D | 0x05 (HDA→DSP) | 0x20 |
| 0x1590 | 0x18 (DSP→I2S) | 0x28 |
| 0x1589 | 0x11 (HDA→DSP alt) | 0x34 |

### 5.4 Control Parameters

| ID | Name | AE-9 Value | Description |
|----|------|-----------|-------------|
| 0x0D | dac2port | 0xA1 | Output routing (headphone). Readback via `ctrl` console shows 0x07 — known readback bug. Real value 0xa1 confirmed in 8051 XRAM at 0x08f8, 0x0912, 0x1518. |
| 0x0E | mpce0 | 0x00 | Play Enhancement off |
| 0x17 | ASI | 0x0F | Audio Stream Input — Direct Mode |
| 0x18 | PARAM_18 | 0x14 | Sent before ASI switch |
| 0x1C | PARAM_1C | 1→0 | Routing commit toggle |
| 0x1D | PARAM_1D | 0xD0→0 | Stream reconfigure param |
| 0x1E | CPSR | 0x09→0x0B | Connection rate |

---

## 6. DSP DMA System

### 6.1 Global Registers

| HCI Offset | Name (Connor quartet-dsp.md) | Description |
|------------|-------------------------------|-------------|
| 0x110FC0 | DMACFG_CH_SEL_0 (AUDCHSEL ch0) | Audio channel selection bitmask ch0 |
| 0x110FC4 | DMACFG_CH_SEL_1 (AUDCHSEL ch1) | Audio channel selection bitmask ch1 |
| 0x110FC8 | DMACFG_CH_SEL_2 (AUDCHSEL ch2) | Audio channel selection bitmask ch2 |
| 0x110FF0 | DMACFG_CH_START_REG (CHNLSTART) | Channel start bitmask |
| 0x110FF4 | DMACFG_CH_STAT_REG (CH_STAT) | Channel status |
| 0x110FF8 | DMACFG_CH_PROP_REG (CHNLPROP) | Channel properties |
| 0x110FFC | DMACFG_ACTIVE_REG (ACTIVE) | Active auto-reset |

### 6.2 AE-9 DMA State (confirmed 31 mars — definitive)

| Register | Linux | Windows | Status |
|----------|-------|---------|--------|
| CHNLSTART 0x110FF0 | 0x00000007 | 0x00000007 | ✅ |
| ACTIVE 0x110FFC | 0x00000000 (forced to 7) | 0x00000007 | ❌ firmware never sets it |
| CH_STAT 0x110FF4 | **0x00074003** (constant) | unknown | ? |
| AUDCHSEL ch0 0x110FC0 | **0x00000FFF** | unknown | ? |
| AUDCHSEL ch1 0x110FC4 | **0x0000000F** | unknown | ? |
| AUDCHSEL ch2 0x110FC8 | **0x000000F0** | unknown | ? |
| XFRCNT ch0 0x110F08 | **ADVANCES** | advances | ✅ audio enters DSP |
| XFRCNT ch1 0x110F18 | **FROZEN 0x00010001** | advances | ❌ |
| XFRCNT ch2 0x110F28 | **FROZEN 0x00010001** | advances | ❌ |
| DBGCTL 0x100E30 | CHANGES between reads | changes | ✅ DSP cores executing |

**Root cause (definitive):** DSP receives audio (ch0 advances) and cores execute
(DBGCTL changes), but internal pipeline produces no output. ch1 and ch2 frozen
regardless of all SCP commands sent.

### 6.3 0xC0C I2S RUN Bit

- Linux: 0x03 (no RUN bit)
- Windows: 0x83 (set by DSP firmware automatically)
- CPU writes of 0x83 are silently ignored
- This bit is a symptom, not a cause

---

## 7. BAR2 MMIO Register Map

### 7.1 Key Registers

| Offset | Description | Windows Value |
|--------|-------------|--------------|
| 0x1C | HW Control | 0x00880480 |
| 0x320 | GPIO (bit 5 = DAC power) | 0x0105 |
| 0x400–0x4FC | Stream interrupt zone | (init table) |
| 0x200–0x210 | CA0113 command interface | (handshake) |
| 0xC00–0xC0C | I2C controller (ACM keepalive) | keepalive |

### 7.2 BAR2 Windows vs Linux

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| 0x01C | 0x00880480 | 0x00880480 | ✅ |
| 0x208 | 0xffffff80 | 0xffffff80 | ✅ both identical |
| 0x20C | 0x00800005 | 0x00800005 | ✅ |
| 0xC0C | 0x83 (RUN) | 0x03 (no RUN) | ❌ symptom |

---

## 8. SCP (Shared Command Protocol)

### 8.1 Overview

SCP is the communication protocol between the 8051 and the Quartet DSP.
Commands are sent via NID 0x16 using HDA verbs.

**Float encoding:** `float32 = (DATA_HIGH_word << 16) | DATA_LOW_word`
- DATA_LOW: verb=0x000|(val_lo16>>8), pay=val_lo16&0xFF
- DATA_HIGH: verb=0x100|(val_hi16>>8), pay=val_hi16&0xFF

### 8.2 Key DSP Modules (AE-9 values — corrected 30-31 mars)

| Module | Function | Key Parameters |
|--------|----------|----------------|
| 0x32 | Volume | req 0x02: balance, 0x03: vol L, 0x04: vol R |
| 0x37 | CrystalVoice mic processing | req 0x02: mic mode (constant), 0x04: L level (real-time), 0x06: R level (real-time) |
| 0x47 | Unknown | req 0x00 = ZERO |
| 0x80 | MASTERCONTROL | req 0x00=FLOAT_THREE, 0x04=FLOAT_EIGHT (Direct 2ch), 0x08=FLOAT_EIGHT, 0x0a=ZERO (EQ context), 0x7b=ZERO |
| 0x8F | Input/EQ bypass | req 0x01 = ZERO (boot), req 0x02 = ZERO (select_out) |
| 0x95 | EQ/routing | req 0x00/0x08/0x14/0x26/0x58=ZERO, req 0x4e-0x56=crossover freqs |
| 0x96 | Speaker/Output/SBX | See table below |

**Module 0x96 req map (complete — confirmed from all CORB captures):**

| Req | Function | Context |
|-----|----------|---------|
| 0x00 | SBX enable | SBX mode |
| 0x04 | Crystalizer enable | SBX mode |
| 0x08 | Bass/Dialog enable | SBX mode |
| 0x0e | Smart Vol enable | SBX mode |
| 0x12–0x28 | EQ bands (10 bands × 2) | EQ active |
| 0x2a | Unknown mute | select_out |
| 0x2e | Speaker size (80Hz crossover) | speaker tuning |
| 0x30 | Bass redirection | speaker tuning |
| 0x32 | Speaker tuning 0.4 | speaker tuning |
| 0x3a | Unknown | boot |
| 0x3c | Headroom | boot |
| 0x3e | Speaker mute | unmute sequence |
| 0x42–0x4c | SBX channel mutes ch1–6 | SBX mute |
| 0x4e | SBX ch7 mute | SBX mode |
| 0x50 | Dialog+ level | SBX mode |
| 0x62–0x6c | Direct channel mutes ch1–6 | Direct mute |
| 0x6e | ch7 level | SBX mode |
| 0x70 | Smart Vol level | SBX mode |
| 0x74 | Output L (mute/unmute) | all contexts |
| 0x75 | Output R (mute/unmute) | all contexts |

**Module 0x37 — CrystalVoice mic processing (confirmed 1er avril):**

During microphone capture, Windows sends module 0x37 req 0x04/0x06 with
**varying float values in real-time**:
- Direct Mode: values are negative (dBFS mic signal level, e.g. -0.46 to -3.73)
- SBX Mode: values are positive (~2 to 8) = CrystalVoice filter coefficients
  (noise reduction, echo cancellation active)

This module is sent continuously (~37 calls per CORB buffer period) during active
microphone capture. It is NOT related to headphone output.

### 8.3 SCP GET — Broken on ALL CA0132 Cards (confirmed 1er avril 2026)

**SCP SET** commands are fire-and-forget: `dspio_set_uint_param()` sends the SCP data
via NID 0x16 verbs and checks only for QUEUE_FULL. No response is expected or waited for.
These are likely processed by the DSP.

**SCP GET** commands wait for an unsolicited response from the DSP via a polling loop:
`spec->wait_scp = 1` → `msleep(20)` loop for 1000ms → timeout = `-EIO`.
The callback `ca0132_process_dsp_response` is never triggered because the DSP's unsolicited
response IRQ is never delivered. This was confirmed on AE-9 (QUIRK_AE9) AND on the same
hardware forced to QUIRK_AE5. It is a kernel-wide CA0132 issue, not AE-9 specific.

**Impact:** SCP GET cannot be used as a diagnostic for checking DSP parameter values.
All SCP SET commands in the driver are presumably processed. The silence issue is NOT
caused by SCP commands being ignored.

### 8.4 SBX→Direct Mode Switch Sequence

```
Phase 1: Unmute all output channels
  mod 0x96: req 0x74, 0x42-0x4e, 0x62-0x6e = ZERO

Phase 2: Config
  mod 0x80 req 0x08 = FLOAT_ONE (SBX pipeline establish)
  mod 0x80 req 0x08 = FLOAT_EIGHT (switch to Direct 2ch)
  mod 0x96 req 0x32 = 0.4, req 0x2e = 80.0

Phase 3: Volume
  mod 0x32 req 0x03+0x04 = user level, req 0x02 = ZERO

Phase 4: Output unmute + execute
  mod 0x96 req 0x74 = ZERO, req 0x75 = ZERO
  SCP_TRIGGER 0x0200, 0x0402, 0x0200

Phase 5: NID amp unmutes
  NID 0x02-0x04 SET_AMP OUT unmute gain=0x5A
```

---

## 9. Open Questions (updated 1er avril soir)

1. **Why does the DSP firmware not produce output under Linux?** All ChipIO NID 0x15 verbs
   confirmed to match Windows (Phase A complete). All SCP modules corrected and added.
   `pe_switch_set()` now called normally for AE-9 (was B2+B4 block before).
   SCP SET commands are fire-and-forget and likely processed (SCP GET broken on ALL cards).
   Root cause still unknown. ch1/ch2 DMA frozen.

2. **CH_STAT=0x74003 and AUDCHSEL=0xfff/0xf/0xf0** — values under Windows unknown.

3. **Rear PCIe jack also silent.** Tested before session — no audio from the card's rear
   3.5mm jack either. This means D1's pipeline is broken for ALL outputs, not just ACM.

4. **SBX LED stays ON** regardless of PLAY_ENHANCEMENT value. The firmware sets this
   internally and our commands don't change it. This may indicate the DSP firmware is in an
   incorrect state despite all SCP commands matching Windows.

5. **D2 DSP NID 0x16** responds 0x1 — a DSP widget is present on D2, but no firmware
   is ever loaded to it under Windows (confirmed by VFIO + CORB analysis).

6. **Eliminated hypotheses (do not revisit):**
   - mmio_init_ae9 vs ae5 → not the cause (SCP GET fails with both)
   - CODEC_RESET in ae5_register_set → no effect
   - SFR 0x93, SFR 0x90 → no effect
   - Firmware ctefx.bin vs ctefx-desktop.bin → both fail identically
   - D2 for headphone audio → proved false (0 CORB verbs)
   - SCP GET as diagnostic → broken on all CA0132 cards

---

## References

- Connor McAdams: `quartet-dsp.md`, `ca0132-tools`, `chipio-simulator`
- Fernando: `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md`
- CORB captures: corb_t10, corb_windows_boot, corb_before_play_26mars,
  corb_mic_active, corb_mic_sbx_active, corb_eq_voix, corb_dts_connect, corb_sbx_profil
- Driver source: `ca0132.c` (out-of-tree, ~/ae9_build/build/)
- Project: https://github.com/s3boun3t/ae9_build