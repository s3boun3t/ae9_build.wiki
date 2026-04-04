# AE-9 ACM Protocol — Linux Driver Wiki

**Last updated:** 1er avril 2026 (session soir Opus)
**Status:** BLOCKED — DSP receives audio (ch0 advances), ch1/ch2 DMA frozen.
All known SCP/ChipIO hypotheses exhausted. SCP GET confirmed broken on ALL CA0132 cards
(not AE-9 specific). Rear PCIe jack also silent. Awaiting Connor McAdams response.

---

## 1. Hardware Architecture

### 1.1 System Overview

The Creative Sound Blaster AE-9 (PCI 1102:

is a two-part audio system: a half-height PCIe card and an external breakout box
called the ACM (Audio Control Module). They communicate via a proprietary HDMI cable.

![cartepci](https://github.com/user-attachments/assets/f8d5531e-df28-4b41-982b-4bf7eacc418c) 
![be2592ddac329bb8bf7ed7313f5af7971e8c0c68_xlarge](https://github.com/user-attachments/assets/ac6045d0-c6c9-4934-80d6-58c79ee4d8dd)
0010, SSID 1102:0071, codename "Malcolm")
![ae-9-acm-has-regular-hdmi-to-mini-hdmi-cable-v0-fj9m22e0f9j51](https://github.com/user-attachments/assets/44561a42-54e7-419b-aee5-f375ed40fdc0)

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
### 1.2 PCIe Card Components

**CA0132 D1** (HDA address 1, SSID 1102:0071) — main SoC. Contains:
- Custom "Quartet" DSP (runs `ctefx-desktop.bin`, 655856 bytes)
- Intel 8051 microcontroller — handles verb processing, stream routing, parameter management
- HDA codec interface (NIDs 0x01–0x23)

**CA0132 D2** (HDA address 2, SSID 1102:0072) — secondary codec. Under Windows,
driven by MSHDAudio (Microsoft generic HDA driver). **D2 is exclusively a SPDIF I/O
interface:** it receives no verbs at boot unless EQ or DTS Connect is active, in which
case it routes the encoded stream to the optical SPDIF output (NID 0x05). D2 also has
an XLR mic input pin (NID 0x12) but its activation without XLR hardware has not been
captured in CORB. Under Linux, our driver returns `-ENODEV` for D2 so that
`snd-hda-codec-generic` handles it. See `DSP_ChipIO_Architecture.md` §2 for full details.

**D2 activation conditions (confirmed by CORB captures, 1er avril 2026):**

| Windows Feature | D2 verbs | What D2 does |
|-----------------|----------|--------------|
| Boot / headphone / mic | 0 | idle |
| SBX profil seul | 0 | idle |
| EQ active | 44 | configure SPDIF stream on NID 0x05 |
| DTS Connect | 79 | route DTS-encoded stream to SPDIF optical |

**CA0113** — PCI-to-HDA bridge chip. Provides BAR2 MMIO registers for:
- ES9038 DAC register access (command interface 0x200–0x210)
- I2C bus controller (0xC00–0xC7C) for ACM communication
- GPIO pins (0x320)
- PLL/clock configuration

**ESS ES9038Q2M** (PCIe card) — 2-channel DAC for Front + Headphone outputs.
Group address 0x48 via CA0113 MMIO. Located on the PCIe card next to the swappable
OpAmps. Output goes to rear jacks AND via HDMI cable as analog signal to ACM XAMP.

**ESS SABRE9006A** (PCIe card) — 8-channel DAC for Surround channels (Center/LFE/Rear).
Group address 0x49 via CA0113 MMIO. Confirmed by datasheet register map comparison
(1er avril 2026). Previously misidentified as ES9038PRO.

### 1.3 ACM Breakout Box Components

**XAMP Discrete Headphone Bi-Amp** — relay-switched amplifier. Receives **analog audio**
from the ES9038Q2M DAC on the PCIe card via the HDMI cable. The ACM contains **no DAC** —
the digital-to-analog conversion happens on the PCIe card. Controlled by I2C packet
`F0 85 01 02 F7`. GPIO4 alone does NOT control the relay. Impedance ranges: Low (16–31Ω),
Medium (32–149Ω), High (150–600Ω).

**OLED display** — shows volume level in dB (e.g. "-15.0"), mode ("-HP-"/"-SP-"),
or "AE-9" on boot. Controlled via I2C packet type 0x11.

**Volume knob** — hardware rotary encoder with illuminated LED ring.
Generates I2C status packets read during keepalive cycle.

**SBX button + LED** — toggles SBX audio enhancement. LED controlled by DSP firmware
internal state — NOT directly via I2C or SCP effects commands.

**Microphone inputs:**
- **XLR combo jack (+48V phantom)** — physically on the ACM front panel. Connected to
  D2 NID 0x12 via the HDMI cable. Hypothesis only — no CORB capture with XLR hardware.
- **3.5mm TRS mic jack** — connected to **D1 NID 0x12**. Confirmed by CORB capture
  during active mic use (1er avril 2026): D1 NID 0x12 receives `SET_AMP_GAIN` verbs,
  and module 0x37 SCP carries real-time mic signal levels.

**SPDIF optical output** — on the PCIe card rear panel. Routed via **D2 NID 0x05**.
Active only when EQ or DTS Connect is enabled in Sound Blaster Command.

### 1.4 HDMI Cable

Standard HDMI Type-A to mini-HDMI cable carrying a proprietary bus (NOT standard HDMI A/V):

| Pin function | Signal | Direction |
|-------------|--------|-----------|
| +5V power | 5V DC | Card → ACM |
| Analog audio L | From ES9038Q2M | Card → ACM |
| Analog audio R | From ES9038Q2M | Card → ACM |
| I2C SDA | I2C data | Bidirectional |
| I2C SCL | I2C clock | Card → ACM |
| HPD | Hot Plug Detect | ACM → Card |

**CORRECTION (1er avril):** Previously documented as carrying I2S digital audio.
PCB analysis confirms no DAC in ACM — the ES9038Q2M on the PCIe card converts to
analog, and the HDMI cable carries **analog audio** to the ACM XAMP amplifier.

### 1.5 Two DACs on PCIe Card — ACM Has No DAC

| Property | ES9038Q2M (PCIe card) | SABRE9006A (PCIe card) |
|----------|----------------------|----------------------|
| Channels | 2 | 8 |
| CA0113 group | 0x48 | 0x49 |
| Output | Front + HP rear jack + HDMI analog to ACM | Center/LFE/Rear RCA |
| Register map | ES9038Q2M datasheet | SABRE9006A datasheet (confirmed) |
| OpAmps | Swappable (NJM2114D) | Fixed |

**ACM breakout box:** NO DAC. Receives **analog audio** from the ES9038Q2M on the
PCIe card via the HDMI cable. Contains only: XAMP headphone amplifier, differential
microphone preamp, dedicated PSU, OLED display controller, volume knob encoder.

**CORRECTION (1er avril soir):** PCB photo of ACM interior shows no ESS DAC chip.
ChatGPT analysis confirms: "no DSP, no DAC visible" with ~95% confidence.
The HDMI cable carries analog audio + I2C control + 5V power.

---

## 2. PCI / BAR Layout

| BAR | Purpose |
|-----|---------|
| BAR0 | HDA controller (managed by `snd-hda-intel`) |
| BAR2 | Creative extensions (`spec->mem_base`) |

All ACM/DAC/GPIO communication goes through BAR2.

---

## 3. CA0113 MMIO Command Interface

### 3.1 Register Map (BAR2)

| Offset | Name | Description |
|--------|------|-------------|
| 0x204 | CMD_DATA | Command data: `(value << 8) \| target_reg` |
| 0x208 | CMD_RESPONSE | Handshake/response register |
| 0x20c | CMD_STATE | State machine control |
| 0x210 | CMD_SYNC | Sync pattern (0x7e/0x5a) |
| 0x804 | CMD_GROUP | Group address (0x48=ES9038Q2M PCIe, 0x49=SABRE9006A PCIe) |
| 0x320 | GPIO_CTL | GPIO pin control |
| 0x854 | STATUS_1 | Command execution status (1=done) |
| 0x860 | STATUS_2 | Command completion flag (1=complete) |
| 0x840 | STATUS_3 | Bridge ready status |

### 3.2 State Machine (0x20c)

| Value | Mode | Description |
|-------|------|-------------|
| 0x800000 | Reset | Initial state after PCI reset |
| 0x800001 | Enable | After PLL/clock init. Handshake possible |
| 0x800002 | End handshake | Written after handshake token exchange |
| 0x800003 | Mode 3 | Type2 trigger / intermediate mode |
| 0x800004 | End command | Written to end each command |
| 0x800005 | Mode 5 | Type1 write trigger |

> ⚠️ **CRITICAL:** NEVER use read-modify-write on 0x20c. Always write absolute values.
> Connor's original code propagated bit 16 (8051 ACK) which permanently corrupts the state.

> ⚠️ **CRITICAL:** CA0113 bit 16 of 0x20c is set by the 8051 on the first HDA verb,
> irreversible until power cycle. After bit 16 is set, group 0x48/0x49 commands are
> silently dropped (0x860=0). All CA0113 DAC init commands MUST be sent in the
> post-handshake block BEFORE any HDA verb — no exceptions.

### 3.3 Command Protocol — Type1 ✅

Type1 commands write a register value to the ES9038 DAC.

```
Sync:    writel(0x7e, 0x210); readl(0x210)
         writel(0x5a, 0x210); readl(0x210); readl(0x210)

Mode 3:  writel(0x800003, 0x20c); readl(0x20c)
Group:   writel(group, 0x804);    readl(0x804)
Mode 5:  writel(0x800005, 0x20c); readl(0x20c)
Data:    writel((val << 8) | reg, 0x204); readl(0x204)

Wait:    poll bit 23 of 0x20c = 1 (response ready)

End:     writel(0x800004, 0x20c); readl(0x20c)
         writel(0x00, 0x210);     readl(0x210)
```

Key points:
- Every `writel` is followed by a `readl` (PCI posting barrier)
- Ordering: mode3 → group → mode5 → data (NOT Connor's original mode4 → group → data → mode5)
- The sync (0x7e/0x5a) after boot returns 0x00 instead of 0xaa — this is normal

### 3.4 Command Protocol — Type2

Type2 commands use mode 1 → mode 3 sequence:

```
Sync:    (same as type1)
Mode 1:  writel(0x800001, 0x20c); readl(0x20c)
Group:   writel(group, 0x804);    readl(0x804)
Mode 3:  writel(0x800003, 0x20c); readl(0x20c)
Data:    writel((val << 8) | reg, 0x204); readl(0x204)
Wait:    poll bit 23
End:     (same as type1)
```

### 3.5 Boot Handshake ✅ (resolved 22 mars 2026)

```
Phase 1 — Sync
  GPIO 0x320 = 0x100 (pin 0 only)
  0x210 = 0x7e, read → 0x00
  0x210 = 0x5a, read → 0xaa          ← SYNC OK

Phase 2 — Initial command (group=0x48, target=0x07)
  0x20c = 0x800001 (absolute), readback
  0x804 = 0x48 (group), readback
  0x20c = 0x800003 (mode 3), readback
  0x204 = 0x07 (target), readback
  Wait 16ms — read 0x860 = 1         ← COMMAND EXECUTED

Phase 3 — Handshake token
  0x20c = 0x800003 (rewrite), readback
  0x208 = 0xffff (token write)
  Wait 16ms
  Read 0x208 → 0xffffff80            ← TOKEN (NORMAL — Windows identical)

Phase 4 — End handshake + re-sync
  0x20c = 0x800002 (end), readback
  0x210 = 0x00 (clear sync)
  Second re-sync: 0x210 = 0x7e → 0x5a → 0xaa

Phase 5 — ALL 60+ DAC init commands sent HERE (before any HDA verb)
  All CA0113 type1/type2 for ES9038Q2M (group 0x48) and SABRE9006A (group 0x49)
  0x860=1 confirmed for all commands ✅
```

---

## 4. I2C Bus Protocol (ACM Communication)

### 4.1 Physical Interface (BAR2+0xC00)

| Offset | Register | Description |
|--------|----------|-------------|
| 0xC00 | I2C_CMD | Write command/data bytes |
| 0xC04 | I2C_DATA | Data trigger |
| 0xC08 | I2C_FIFO | TX FIFO |
| 0xC0C | I2C_STATUS | FIFO controller (bit 7 = I2S RUN, set by DSP only) |
| 0xC7C | ACM_PRESENCE | 0x06=idle, 0x0f=alive, 0x1f=alive+headphone |

> Note: CPU writes to 0xC0C bit 7 (0x83) are ignored. The DSP firmware sets the
> RUN bit automatically when its pipeline is correctly established. Under Linux,
> 0xC0C stays 0x03 — this is a symptom of the silence problem, not a cause.

Each packet is SysEx-style framed: `0xF0 <payload bytes> 0xF7`

### 4.2 ACM Init (29 packets at boot)

Packets 0–17 match the original table. Packets 18–28 (TX#18–TX#28) added
28 mars from VFIO trace. TX#27 byte 4 = **0x40** (SBX OFF on ACM — was 0x00).
All 29 packets implemented in `ae9_acm_init()` ✅

### 4.3 Keepalive Cycle (~500ms)

15 I2C packets + GPIO5 watchdog + GPIO4, implemented in `ae9_keepalive_timer_fn` ✅

`BAR2+0x320 = 0x0105` (GPIO5 DAC power watchdog) — MUST be sent every 500ms.
`BAR2+0x320 = 0x0104` (GPIO4 HP amp) — also sent in keepalive.

### 4.4 Packet Type Reference

| Type | Format | Examples |
|------|--------|---------|
| 0x03 | `03 03 <mode> <p1> <p2>` | SBX OFF: `03 03 02 00 40` |
| 0x05 | `05 03 02 <out> 00` | HP: `05 03 02 01 00` |
| 0x11 | `11 09 <9 bytes text>` | Display "AE-9" |
| 0x21 | `21 03 02 00 00` | ACK / status |
| 0x22 | `22 02 <ch> <en>` | Ch1 enable: `22 02 01 01` |
| 0x32 | `32 03 <p> <hi> <lo>` | 48kHz: `32 03 02 b8 0b` |
| 0x43 | `43 04 <4 bytes>` | Buffer config |
| 0x54 | `54 04 <4 bytes>` | Handshake: `54 04 41 63 6d 31` ("Acm1") |
| 0x55 | `55 07 <7 bytes>` | Auth: `55 07 00 20 04 de c0 ad de` |
| 0x81 | `81 00` | Watchdog query |
| 0x83 | `83 01 <target>` | DSP routing |
| 0x85 | `85 01 02` | HP amp enable (relay click) |
| 0xB1 | `b1 01 <ch>` | DAC channel enable |
| 0xC2 | `c2 00` | Clock sync |
| 0xD5 | `d5 03 00 20 04` | Config refresh |

---

## 5. GPIO Pins (BAR2+0x320)

| Value | Pin | Effect |
|-------|-----|--------|
| 0x0100 | 0 | Used during CA0113 handshake only |
| 0x0103 | 3 | Init sequence |
| 0x0104 | 4 | Headphone amplifier power ON (also in keepalive) |
| 0x0105 | 5 | DAC board power ON (keepalive every 500ms — CRITICAL) |

> ⚠️ GPIO5 (0x0105) must be written every ~500ms or the ACM powers off,
> resetting the ES9038Q2M to power-on defaults.

---

## 6. 8051 Firmware / ChipIO

### 6.1 Confirmed state via chipio-simulator (ae9-live save-state)

| Location | Value | Meaning |
|----------|-------|---------|
| chipio param 0x0d (dac2port) | 0xa1 | Headphone output ✅ |
| chipio param 0x17 (ASI) | 0x0f | Direct Mode ✅ |
| xram[0x1316] | 0x00 | Stream flag — not set by Linux (setting to 0x01 has no effect) |
| xram[0x1318] | 0x00 | Stream flag — not set by Linux (setting to 0x01 has no effect) |
| IRAM[0x79] | 0x00 | Verb buffer empty (idle) |

> Note: `ctrl 0x0d` via 8051 console shows 0x07 — confirmed readback bug.
> Real value 0xa1 verified in 8051 XRAM at addresses 0x08f8, 0x0912, 0x1518.

### 6.2 Connor's Tools

- `ca0132-tools` (`~/ca0132-tools/`): 8051 console, exram dump, stream data
- `chipio-simulator` (`~/chipio-simulator/`): full 8051 emulator with verb injection
- Save-states: `ae9-live` (Linux post-boot), `pll_pmu_test`, `test_chipio_write`

---

## 7. Boot Sequence (driver flow — updated 1er avril 2026)

```
t=0s    ca0132_mmio_init_ae9()          0x20c=0x800000
        ae5_register_set()              PLL/clock init → 0x20c=0x800001
                                        Connor patch 0005: GPIO5/0/2/3 +
                                          VIP_SOURCE + PORTA_GAIN + CODEC_RESET x2
        ca0132_ca0113_init_ae9()        GPIO5 power
        init_params/flags               HDA pin configs (match oem19.inf)
        ca0132_alt_init()               NID configs

t+0.6s  ca0132_download_dsp()           ctefx-desktop.bin loaded (655856 bytes)
                                        8051 exram confirms: stream slots allocated

t+1s    ae9_setup_defaults()
          ae9_post_dsp_mmio_commands()  I2S clock ramp
          *** CA0113 HANDSHAKE ***      sync → token(0xffffff80) → re-sync
          HP gain registers             sent BEFORE any HDA verb (CA0113 bit 16 rule)
          chipio params:
            ASI = 8 (initial)           ← Windows value (NOT 7 — Connor was AE-7)
            STREAM_ID = 0x14
            STREAM_CTRL = 1 → 0
            ASI = 0x0f (Direct Mode)
            DAC2PORT = 0xa1
          HCI memory:
            0x189000/04/08 = 0x0001f100
            0x189024 = 0x00008005
            0x189028 = 0x0002000f
          Router writes:
            0x190060 = 0x40000001       ← corrected 29 mars
            0x190064 = 0x41010001       ← corrected 29 mars
            0x19042c = 0x00010000       ← corrected 29 mars
            0x18b008 = 0x00f00000       ← corrected 29 mars
          SCP DSP modules:
            0x32 (volume): reqs 0x03/0x04/0x02  ← AE-9 values
            0x37 (CrystalVoice mic): 0x08=ONE, 0x06/0x02/0x04=FLOAT_THREE
            0x47 (unknown): req 0x00 = ZERO
            0x80 (mastercontrol): 0x00=FLOAT_THREE, 0x7b=ZERO, 0x04=FLOAT_EIGHT
            0x8F (EQ bypass): req 0x01 = ZERO
            0x95 (EQ/routing): reqs 0x00/0x08/0x14/0x26/0x58 = ZERO
            0x96 (mutes): all channel mutes 0x42-0x4e + 0x62-0x6e = ZERO
            0x96/0x3A: FLOAT_ONE → FLOAT_ZERO
          60+ CA0113 type1/type2 commands (0x860=1 for all) ✅
          ae9_acm_bus_init()            I2C controller init
          ae9_acm_init()                29 I2C packets to ACM
          GPIO4 set                     HP amp ON → relay clicks ✅
          ca0132_alt_select_out()       HP gain preset "High", dac2port=0xa1
          ae9_keepalive_start()         I2C + GPIO5 + GPIO4 every 500ms

t+3s    init_output/input, alt_select_out/in, jack_report_sync

pcm_prepare (each playback):
        Router writes (same values as boot)
        stream 0x05 reconfigure:
          STREAM_ID=5, SRC=0x43, DST=0xd0, CH=2
          PARAM_1D=0xd0, CPSR=0x09
          restore: STREAM_ID=0x14, 1D=0, CPSR=0x0B
        DSP DMA ACTIVE forced = 0x07
        I2S 0xC0C write 0x83 (ignored by hardware)
```

---

## 8. Current Problem: Silence

### Confirmed working ✅
- DSP downloaded and running (CHNLSTART=7, ACTIVE=7 forced)
- CA0113 handshake: sync=0xaa, token=0xffffff80 (NORMAL — same on Windows)
- All 60+ CA0113 commands: 0x860=1 ✅
- ACM alive: display -15.0 dB, relay clicks ✅
- HDA DMA: SD4 tag=5, LPIB advances, ch0 counter advances ✅
- All 4 DSP streams active (0x05, 0x0c, 0x11, 0x18)
- Router writes corrected ✅
- SCP module values corrected ✅
- ASI=0x0f during playback ✅
- Keepalive running ✅

### Not working ❌
- **Silence** — no audio from ACM headphone jack
- **Silence** — no audio from rear PCIe 3.5mm jack either (tested)
- **DSP DMA ch1 (DSP→DAC) frozen** at 0x00010001
- **DSP DMA ch2 (DSP→I2S) frozen** at 0x00010001
- **0xC0C = 0x03** — DSP firmware refuses to set RUN bit
- DSP DMA ACTIVE = 0x00 at boot (firmware never sets it)
- SBX LED stays ON regardless of PLAY_ENHANCEMENT value
- **SCP GET returns -EIO on ALL CA0132 cards** (unsolicited response IRQ never fires)

### Root cause (confirmed)
The DSP firmware (`ctefx-desktop.bin`) receives audio data (ch0 advances) and
executes code (DBGCTL changes), but does not connect its internal processing
pipeline to the output DMA channels. All known SCP and ChipIO hypotheses have
been tested without effect. SCP SET commands are fire-and-forget and likely
processed; SCP GET is broken on ALL CA0132 cards (not AE-9 specific).

### Eliminated hypotheses

| Hypothesis | Eliminated | How |
|-----------|-----------|-----|
| Read-modify-write on 0x20c | 21 mars | Absolute writes fix |
| CA0113 token 0xffffff80 = partial | 31 mars | Windows identical — confirmed normal |
| Stream tag=1 vs 5 | 29 mars | Tested live via hda-verb — no effect |
| Router write values wrong | 29 mars | Fixed — ch1/ch2 still frozen |
| SCP req IDs wrong (0x32/0x8F/0x80) | 30 mars | Fixed — still silent |
| ASI=7 (Connor AE-7 value) | 30 mars | Fixed to 8→0x0f — still silent |
| Modules 0x80/0x00, 0x95, 0x47 missing | 31 mars | Added — no effect |
| ChipIO NID 0x15 verbs missing | 31 mars | Phase A complete — all match Windows ✅ |
| xram[0x1316/0x1318] stream flags | 1er avril | Setting to 0x01 has no effect |
| D2 role for headphone | 1er avril | Confirmed: D2 = SPDIF only, 0 verbs for casque |
| mmio_init_ae9 breaks SCP | 1er avril | Tested with mmio_init_ae5 — SCP still -EIO |
| CODEC_RESET in ae5_register_set | 1er avril | Removed — SCP still -EIO |
| SFR 0x93=0x10 for AE-9 | 1er avril | Added — no effect |
| SFR 0x90 toggle for AE-9 | 1er avril | Added — no effect |
| Firmware ctefx.bin vs ctefx-desktop.bin | 1er avril | Swapped — SCP still -EIO |
| SCP commands not processed by DSP | 1er avril | SCP GET broken on ALL cards (QUIRK_AE5 too) |
| pe_switch_set / select_out not called | 1er avril | Now called — still silent |

### Active investigation (1er avril 2026)

| # | Hypothesis | Level |
|---|-----------|-------|
| 1 | AUDCHSEL/CH_STAT values incorrect | Possible — Windows values unknown |
| 2 | DSP internal XRAM state differs Windows vs Linux | Probable — cannot read DSP XRAM |
| 3 | Missing init commands not visible in existing CORB dumps | Possible |

---

## 9. References

| Resource | Location |
|----------|----------|
| Driver source | `~/ae9_build/build/ca0132.c` |
| CORB boot dumps (28-29 mars) | `~/ae9_build/docs/corb_t3.txt` → `corb_t_final.txt` |
| corb_windows_boot | `~/ae9_build/docs/corb_windows_boot.txt` |
| corb_mic_active | `~/ae9_build/docs/corb_mic_active.txt` — mic 3.5mm, module 0x37 |
| corb_mic_sbx_active | `~/ae9_build/docs/corb_mic_sbx_active.txt` — mic + SBX CrystalVoice |
| corb_eq_voix | `~/ae9_build/docs/corb_eq_voix.txt` — EQ active, D2 NID 0x05 44 verbs |
| corb_dts_connect | `~/ae9_build/docs/corb_dts_connect.txt` — DTS, D2 NID 0x05 79 verbs |
| corb_sbx_profil | `~/ae9_build/docs/corb_sbx_profil.txt` — SBX Concert, D2 = 0 verbs |
| VFIO boot trace | `~/ae9_build/docs/ae9_vfio_boot_25mars.log` |
| chipio-simulator save | `~/chipio-simulator/save-states/ae9-live` |
| Fernando RE document | `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md` |
| Connor's tools | `~/ca0132-tools/`, `~/chipio-simulator/` |
| GitHub | https://github.com/s3boun3t/ae9_build |