# AE-9 ACM Protocol — Linux Driver Wiki

**Last updated:** 31 mars 2026
**Status:** DSP receives audio (ch0 DMA advances), ch1/ch2 DMA frozen — firmware does not activate output pipeline. Investigating via chipio-simulator.

---

## 1. Hardware Architecture

### 1.1 System Overview

The Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071, codename "Malcolm")
is a two-part audio system: a half-height PCIe card and an external breakout box
called the ACM (Audio Control Module). They communicate via a proprietary HDMI cable.

![cartepci](https://github.com/user-attachments/assets/f8d5531e-df28-4b41-982b-4bf7eacc418c) ![acm](https://github.com/user-attachments/assets/c4d41ca6-264d-41b8-9df7-57cf59f27e22)
![ae-9-acm-has-regular-hdmi-to-mini-hdmi-cable-v0-fj9m22e0f9j51](https://github.com/user-attachments/assets/44561a42-54e7-419b-aee5-f375ed40fdc0)



```
┌─────────────────────────────────────┐
│           PCIe Card                 │
│                                     │
│  ┌──────────┐    ┌──────────────┐   │
│  │ CA0132 D1│←──→│   CA0113     │   │
│  │ (DSP+HDA)│    │ (PCI bridge) │   │
│  └──────────┘    └──────┬───────┘   │
│  ┌──────────┐           │           │
│  │ CA0132 D2│     ┌─────┴─────┐     │
│  │(ACM ctrl)│     │ ES9038PRO │     │
│  └──────────┘     │ (8ch DAC) │     │
│                   └───────────┘     │
│                         │           │
│                    HDMI connector    │
└─────────────────────┬───────────────┘
                      │ HDMI cable
                      │ (5V + I2S + I2C + HPD)
┌─────────────────────┴───────────────┐
│           ACM Breakout Box          │
│                                     │
│  ┌───────────┐   ┌──────────────┐   │
│  │ ES9038Q2M │   │ HP Amplifier │   │
│  │ (2ch DAC) │──→│(relay-switch)│──→ 3.5mm HP jack
│  └───────────┘   └──────────────┘   │
│  ┌───────────┐   ┌──────────────┐   │
│  │ Volume    │   │ OLED Display │   │
│  │ Knob+LED  │   │ (dB readout) │   │
│  └───────────┘   └──────────────┘   │
│  ┌───────────┐   ┌──────────────┐   │
│  │ SBX Btn   │   │ Mic input    │   │
│  │ + LED     │   │ (XLR+TRS)   │   │
│  └───────────┘   └──────────────┘   │
└─────────────────────────────────────┘
```

### 1.2 PCIe Card Components

The PCIe card contains these key chips:

**CA0132 D1** (HDA address 1, SSID 1102:0071) — the main SoC. Contains:
- Custom "Quartet" DSP (runs `ctefx-desktop.bin` firmware, 655856 bytes)
- Intel 8051 microcontroller ("ChipIO") — handles verb processing, stream routing,
  parameter management. Has 128K program memory, 128K external RAM
- HDA codec interface (NIDs 0x01–0x23)

**CA0132 D2** (HDA address 2, SSID 1102:0072) — secondary codec, used only for
ACM board interface diagnostics. Claimed with `is_d2_acm_only=true` spec.
No CT extensions (verb 0x70A not supported on D2).

**CA0113** — PCI-to-HDA bridge chip. Provides BAR2 MMIO registers for:
- ES9038 DAC register access (via command interface at 0x200–0x210)
- I2C bus controller (0xC00–0xC7C) for ACM communication
- GPIO pins (0x320)
- PLL/clock configuration

**ESS ES9038PRO** — 8-channel high-performance DAC on the PCIe card itself.
Used for the rear-panel RCA/6.3mm outputs (speakers, surround).
Register map differs from the ES9038Q2M in the ACM — they are NOT the same chip.
Group address 0x49 via CA0113 MMIO commands.

### 1.3 ACM Breakout Box Components

**ESS ES9038Q2M** — 2-channel DAC in the ACM. Converts I2S digital audio to
analog for the headphone output. Group address 0x48 via CA0113 MMIO commands.
Key registers: 0x01 (system/format), 0x04 (automute), 0x07 (I2S config),
0x0a (master mode), 0x0f/0x10 (volume L/R), 0x1d (mute control).

**Headphone amplifier** — relay-switched, controlled by I2C packet `F0 85 01 02 F7`.
GPIO4 alone does NOT control the relay — the I2C packet is required.
Supports impedance ranges: Low (16-31Ω), Medium (32-149Ω), High (150-600Ω).

**OLED display** — shows volume level in dB (e.g. "-15.0"), mode ("-HP-"/"-SP-"),
or "AE-9" on boot. Controlled via I2C packet type 0x11.

**Volume knob** — hardware rotary encoder with illuminated LED ring.
Generates I2C status packets read by the driver during keepalive cycle.

**SBX button + LED** — toggles SBX audio enhancement. LED state controlled
by DSP firmware internal state (not directly via I2C).

**Microphone inputs** — XLR (phantom 48V) and 1/4" TRS combo jack.
Not covered in this document.

### 1.4 HDMI Cable

The ACM connects to the PCIe card via a standard HDMI Type-A to mini-HDMI cable carrying:

| Pin function | Signal | Direction |
|-------------|--------|-----------|
| +5V power   | 5V DC  | Card → ACM |
| I2S clock   | BCLK/LRCLK | Card → ACM |
| I2S data    | SDATA  | Card → ACM |
| I2C SDA     | I2C data | Bidirectional |
| I2C SCL     | I2C clock | Card → ACM |
| HPD         | Hot Plug Detect | ACM → Card |

This is NOT standard HDMI video/audio — Creative repurposed the connector for their
proprietary bus.

### 1.5 Two DACs — Critical Difference

| Property | ES9038PRO (PCIe card) | ES9038Q2M (ACM box) |
|----------|----------------------|---------------------|
| Channels | 8 | 2 |
| CA0113 group | 0x49 | 0x48 |
| Output | Rear panel RCA/6.3mm | ACM 3.5mm HP jack |
| Register map | ES9038PRO datasheet | ES9038Q2M datasheet |
| I2S interface | Direct on PCB | Via HDMI cable |

**The register maps are DIFFERENT.** When writing ES9038 configuration, always check
which DAC you're targeting (group 0x48 vs 0x49).

---

## 2. PCI / BAR Layout

| BAR | Physical Address | Size | Purpose |
|-----|-----------------|------|---------|
| BAR0 | 0xfc500000 | 16K | HDA controller (managed by `snd-hda-intel`) |
| BAR2 | 0xfc504000 | 4K | Creative extensions (`spec->mem_base`) |

All ACM/DAC/GPIO communication goes through BAR2.

---

## 3. CA0113 MMIO Command Interface

### 3.1 Register Map (BAR2)

| Offset | Name | Description |
|--------|------|-------------|
| 0x204 | CMD_DATA | Command data: `(value << 8) \| target_reg` |
| 0x208 | CMD_RESPONSE | Handshake/response register |
| 0x20c | CMD_STATE | State machine control (see below) |
| 0x210 | CMD_SYNC | Sync pattern (0x7e/0x5a) |
| 0x804 | CMD_GROUP | Group address (0x48=ES9038Q2M, 0x49=ES9038PRO) |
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

> ⚠️ **CRITICAL RULE:** NEVER use read-modify-write on 0x20c.
> Always write absolute values. Connor's original code propagated bit 16
> (8051 ACK) which permanently corrupts the state machine.

> ⚠️ **CRITICAL RULE:** CA0113 bit 16 of 0x20c is set by any HDA verb and is
> irreversible until power cycle. After bit 16 is set, group 0x48/0x49 commands
> are silently dropped (0x860=0). All CA0113 DAC init commands must be sent in
> the post-handshake block BEFORE any HDA verb — no exceptions.

### 3.3 Command Protocol — Type1 (RESOLVED ✅)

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

### 3.5 Boot Handshake (RESOLVED ✅ — 22 mars 2026)

The CA0113 handshake must be performed ONCE at boot, AFTER the DSP firmware
download completes but BEFORE any `ca0113_mmio_command_set` call.

```
Phase 1 — Sync
  GPIO 0x320 = 0x100 (pin 0 only)
  0x210 = 0x7e, read → 0x00
  0x210 = 0x5a, read → 0xaa          ← SYNC OK

Phase 2 — Initial command (group=0x48, target=0x07)
  0x20c = 0x800001 (absolute write), readback
  0x804 = 0x48 (group), readback
  0x20c = 0x800003 (mode 3), readback
  0x204 = 0x07 (target), readback
  Wait 16ms
  Read 0x860 = 1                      ← COMMAND EXECUTED

Phase 3 — Handshake token
  0x20c = 0x800003 (rewrite), readback
  0x208 = 0xffff (token write)
  Wait 16ms
  Read 0x208 → 0xffffff80             ← TOKEN ACKNOWLEDGED (NORMAL)

  Note: Windows also returns 0xffffff80 here — confirmed via VFIO trace.
  This is NOT a partial handshake. Both Linux and Windows get the same value.

Phase 4 — End handshake + re-sync
  0x20c = 0x800002 (end), readback
  0x210 = 0x00 (clear sync)
  Second re-sync required before first real command:
  0x210 = 0x7e, read → 0x00
  0x210 = 0x5a, read → 0xaa          ← RE-SYNC OK

Phase 5 — All 60+ DAC init commands sent HERE (before any HDA verb)
  All CA0113 type1/type2 commands for ES9038Q2M and ES9038PRO
  0x860=1 confirmed for all commands ✅
```

---

## 4. I2C Bus Protocol (ACM Communication)

### 4.1 Physical Interface

The I2C bus is accessed via BAR2+0xC00:

| Offset | Register | Description |
|--------|----------|-------------|
| 0xC00 | I2C_CMD | Write command/data bytes |
| 0xC04 | I2C_DATA | Data trigger |
| 0xC08 | I2C_FIFO | TX FIFO |
| 0xC0C | I2C_STATUS | FIFO controller (NOT I2S RUN control) |
| 0xC7C | ACM_PRESENCE | 0x06=idle, 0x07=busy, 0x0f=byte complete, 0x1f=alive+headphone |

> Note: 0xC0C readback of 0x03 after writing 0x83 is normal hardware behavior.
> The RUN bit (bit 7 = 0x80) is set by the DSP firmware, not the CPU.
> CPU writes to 0xC0C are ignored by the hardware for the RUN bit.

Each packet is SysEx-style framed: `0xF0 <payload bytes> 0xF7`

### 4.2 ACM Init (29 packets at boot — updated 28 mars)

Packets 0–17 match the original table. Packets 18–28 (TX#18–TX#28) were added
28 mars based on Windows VFIO trace. TX#27 byte 4 = 0x40 (SBX OFF on ACM).

All 29 packets implemented in `ae9_acm_init()` ✅

### 4.3 Keepalive Cycle (~500ms)

15 I2C packets + GPIO5 watchdog + GPIO4, implemented in `ae9_keepalive_timer_fn` ✅

Plus: `BAR2+0x320 = 0x0105` (GPIO5 DAC power watchdog) every 500ms.
`BAR2+0x320 = 0x0104` (GPIO4) also sent in keepalive.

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
| xram[0x1316] | 0x00 | Stream active flag — NOT set by Linux |
| xram[0x1318] | 0x00 | Stream active flag — NOT set by Linux |
| IRAM[0x79] | 0x00 | Verb buffer empty (idle) |

### 6.2 8051 Idle Loop Functions (confirmed via simulator)

| Address | Function | Called from |
|---------|----------|-------------|
| 0x6d87 | Check verb buffer (IRAM[0x79]) | Main loop |
| 0x77cf | Timer/keepalive | Main loop |
| 0xfbfa | I2C/peripheral poll | Main loop |
| 0x7c57 | Reads xram[0x1316] and xram[0x1318] | Main loop |
| 0x194f | Jump table dispatcher | Verb handler |
| 0x14b2 | NOP/store (SCP header handler) | Via 0x194f |
| 0x41bc | SCP handler entry (module 0x80, req 0x04) | Via dispatch |

### 6.3 Connor's tools

- `ca0132-tools` (`~/ca0132-tools/`): 8051 console, exram dump, stream data
- `chipio-simulator` (`~/chipio-simulator/`): full 8051 emulator with verb injection
- Save-states: `ae9-live` (Linux post-boot), `pll_pmu_test`, `test_chipio_write`

---

## 7. Boot Sequence (driver flow — updated 29-31 mars)

```
t=0s      ca0132_mmio_init_ae9()          0x20c=0x800000
          ae5_register_set()              PLL/clock init → 0x20c=0x800001
                                          *** Connor patch 0005: GPIO5/0/2/3 +
                                              VIP_SOURCE + PORTA_GAIN + CODEC_RESET x2 ***
          ca0132_ca0113_init_ae9()        GPIO5 power
          init_params/flags               HDA pin configs (match oem19.inf)
          ca0132_alt_init()               NID configs

t+0.6s    ca0132_download_dsp()           ctefx-desktop.bin loaded (655856 bytes)
                                          8051 exram confirms: stream slots allocated

t+1s      ae9_setup_defaults()
            ae9_post_dsp_mmio_commands()  I2S clock ramp
            *** CA0113 HANDSHAKE ***      sync → token(0xffffff80, normal) → re-sync
            HP gain registers             sent BEFORE any HDA verb (CA0113 bit 16 rule)
            chipio params:
              ASI = 8 (initial)           ← Windows value, NOT 7 (Connor was wrong)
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
              0x32 (volume): reqs 0x03/0x04/0x02  ← AE-9 values (not AE-5)
              0x37 (loopback): 0x08=ONE, 0x06/0x02/0x04=FLOAT_THREE
              0x80 (mastercontrol): 0x00=FLOAT_THREE, 0x7b=ZERO, 0x04=FLOAT_EIGHT
              0x8F (EQ bypass): req 0x01 (not 0x02)
              0x95 (unknown): reqs 0x00/0x08/0x14/0x26/0x58 = ZERO
              0x96 (mutes): all channel mutes set to ZERO
              0x47 (unknown): req 0x00 = ZERO
              0x96/0x3A: FLOAT_ONE → FLOAT_ZERO
            60+ CA0113 type1/type2 commands (0x860=1 for all) ✅
            ae9_acm_bus_init()            I2C controller init
            ae9_acm_init()               29 I2C packets to ACM
            GPIO4 set                    HP amp ON → relay clicks ✅
            ca0132_alt_select_out()       HP gain preset "High", dac2port=0xa1
            ae9_keepalive_start()         I2C + GPIO5 + GPIO4 every 500ms

t+3s      init_output/init_input
          alt_select_out/in
          jack_report_sync

pcm_prepare (each playback):
          Router writes (same values as boot)
          stream 0x05 reconfigure:
            STREAM_ID=5, SRC=0x43, DST=0xd0, CH=2
            PARAM_1D=0xd0, CPSR=0x09        ← added 29 mars
            restore: STREAM_ID=0x14, 1D=0, CPSR=0x0B
          DSP DMA ACTIVE forced = 0x07
          I2S 0xC0C write 0x83 (ignored by hardware — DSP sets RUN bit)
```

---

## 8. Current Problem: Silence

### Confirmed working ✅
- DSP downloaded and running (CHNLSTART=7, ACTIVE=7 forced)
- CA0113 handshake: sync=0xaa, token=0xffffff80 (**NORMAL** — same on Windows)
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
- **DSP DMA ch1 (DSP→DAC) frozen** at 0x00010001
- **DSP DMA ch2 (DSP→I2S) frozen** at 0x00010001
- **0xC0C = 0x03** — DSP firmware refuses to set RUN bit
- DSP DMA ACTIVE = 0x00 at boot (firmware never sets it, forced to 7)
- SBX LED stays ON

### Root cause (confirmed)
The DSP firmware (`ctefx-desktop.bin`) receives audio data (ch0 advances) and
executes code (DBGCTL changes), but does not connect its internal processing
pipeline to the output DMA channels. The 8051 idle loop function `0x7c57`
checks `xram[0x1316]` and `xram[0x1318]` (both 0x00 in our save-state) —
these may be stream-ready flags that the driver never sets.

### Eliminated hypotheses

| Hypothesis | When eliminated | How |
|-----------|----------------|-----|
| Read-modify-write on 0x20c | 21 mars | Absolute writes fix |
| CA0113 token = 0xffffff80 is partial | 31 mars | Confirmed normal — Windows identical |
| 0x18b030 wrong value | 30 mars | Factory default = 0x27, Connor correct |
| Stream tag=1 vs 5 | 29 mars | Tested live via hda-verb — no effect |
| Router write values wrong | 29 mars | Fixed, but didn't unlock DMA |
| Effects disable (B2/B3/B4) | 29 mars | Tested, no effect on ch1/ch2 |
| SCP req IDs wrong | 30 mars | Fixed, but didn't unlock DMA |
| ASI=7 (Connor AE-7 value) | 30 mars | Fixed to 8→0x0f, but didn't unlock DMA |
| Patch 0005 missing | 30 mars | Restored, no effect on silence |
| Module 0x80/0x00 missing | 31 mars | Added FLOAT_THREE, no effect |
| Module 0x95/0x47 missing | 31 mars | Added, no effect |
| ChipIO NID 0x15 verbs missing | 31 mars | Phase A complete — all match ✅ |

### Active investigation

| # | Hypothesis | Level | Status |
|---|-----------|-------|--------|
| 1 | xram[0x1316/0x1318] stream-ready flags never set by Linux | Possible | Under investigation via chipio-simulator |
| 2 | Windows 8051 save-state during audio differs from Linux | Probable | Need Windows VFIO dump during playback |
| 3 | Missing SCP commands only visible in Windows playback CORB | Possible | Need new VFIO capture with audio |

---

## 9. References

| Resource | Location |
|----------|----------|
| Driver source | `~/ae9_build/build/ca0132.c` |
| CORB boot dumps (28-29 mars) | `~/ae9_build/docs/corb_t3.txt` to `corb_t_final.txt` |
| corb_windows_boot | `~/ae9_build/docs/corb_windows_boot.txt` |
| VFIO boot trace | `~/ae9_build/docs/ae9_vfio_boot_25mars.log` |
| chipio-simulator save | `~/chipio-simulator/save-states/ae9-live` |
| Fernando RE document | Project: `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md` |
| ES9038Q2M datasheet | Project: `ES9038Q2M.PDF` |
| Connor's ca0132-tools | `~/ca0132-tools/` |
| Connor's 8051 simulator | `~/chipio-simulator/` |
| GitHub | https://github.com/s3boun3t/ae9_build |