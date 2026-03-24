# ES9038Q2M Register Map — AE-9 Driver Reference

Quick reference for the ESS ES9038Q2M DAC registers relevant to AE-9 Linux driver development. The ES9038Q2M is a 2-channel 32-bit HyperStream II DAC located in the ACM breakout box.

**Access method:** CA0113 bridge commands (BAR2+0x200–0x210), group **0x48**.
Not to be confused with the ES9038PRO (8-channel, group **0x49**) on the PCIe card.

---

## Critical Warning: Q2M vs PRO

The AE-9 has **two different ESS DACs** with **different register maps**:

| DAC | Location | Channels | CA0113 Group | I2C Addr |
|-----|----------|----------|-------------|----------|
| ES9038Q2M | ACM (external box) | 2 | **0x48** | — |
| ES9038PRO | PCIe card (rear) | 8 | **0x49** | — |

Registers with the same number can have completely different layouts between the two chips. Always check the target group before writing.

---

## Register Map (ES9038Q2M)

### Core Configuration

| Reg | Name | Default | AE-9 Boot Value | Description |
|-----|------|---------|-----------------|-------------|
| 0x00 | System | 0x00 | — | System settings, reset |
| 0x01 | Input Config | 0x8C | 0xC0 | Input selection, I2S/DSD mode, auto-detect. AE-9: 0xC0 = I2S 32-bit |
| 0x02 | Mixing/Trim | 0x34 | — | Serial data mixing, trim |
| 0x03 | — | — | — | Reserved |
| 0x04 | Automute Time | 0x00 | 0x00 | Automute timer. 0x00 = disabled (confirmed by CA0113 type1) |
| 0x05 | Automute Level | 0x42 | — | Signal level threshold for automute |
| 0x06 | Deemphasis | 0x42 | — | Deemphasis filter config |

### I2S/Filter Configuration (CRITICAL)

| Reg | Name | Default | AE-9 Boot Value | Description |
|-----|------|---------|-----------------|-------------|
| **0x07** | **Filter/Mode** | 0x80 | **0x80** | **Bit 7-5:** filter select, **Bit 0: MUTE** (1=muted). AE-9 value 0x80 = apodizing fast rolloff, **unmuted**. Value 0x81 = **MUTED** (bit 0=1). Our boot sequence initially writes 0x81 then overwrites with 0x80. |
| 0x08 | GPIO Config | 0xFF | 0xFF | GPIO1-4 configuration. 0xFF = all inputs |
| 0x09 | — | — | — | Reserved |
| 0x0A | Master Mode | 0x02 | 0x02 | Master/slave, DPLL bandwidth. Bit 1 = master mode |
| 0x0B | DPLL | 0x20 | 0x20 | DPLL configuration |
| 0x0C | THD Comp | 0x5F | 0x5F | THD compensation |

### Volume Control

| Reg | Name | Default | AE-9 Boot Value | Description |
|-----|------|---------|-----------------|-------------|
| 0x0E | Soft Ramp Rate | 0x8A | 0x8A | Volume ramp rate (type2 reset + type1 set) |
| **0x0F** | **Volume L** | 0x00 | **0x31** | Left channel volume. 0x00 = max (0dB), 0xFF = min (-127.5dB). AE-9: 0x31 = -24.5dB. Windows keepalive writes 0x00 (0dB). |
| **0x10** | **Volume R** | 0x00 | **0x31** | Right channel volume (same scale as 0x0F) |

### Master Trim (32-bit, registers 17-20)

| Reg | Name | Default | Windows Playback | Description |
|-----|------|---------|-----------------|-------------|
| 0x11 | Trim byte 2 | 0xFF | 0xFF | MSB-2 of master trim |
| 0x12 | Trim byte 3 | 0xFF | 0xFF | MSB-3 |
| 0x13 | Trim byte 4 | 0xFF | 0xFF | MSB-4 |
| 0x14 | Trim MSB | 0x7F | 0x7F | MSB of master trim |

Combined 32-bit value: `0x7FFFFFFF` = full scale (0dB). Written by Windows during playback keepalive via CA0113 type1 commands (group 0x48).

### Extended Registers

| Reg | Name | Default | AE-9 Boot Value | Description |
|-----|------|---------|-----------------|-------------|
| 0x17 | — | 0x00 | 0x00 | Written during Windows keepalive (always 0x00) |
| 0x18 | — | 0x00 | 0x00 | Written during Windows keepalive (always 0x00) |
| 0x19 | — | 0x00 | 0x00 | Written during Windows keepalive (always 0x00) |
| 0x1D | GPIO/Power | 0x40? | 0x40 | Connor's code writes 0x40 as "unmute via reg 29". On Q2M this may be GPIO control, **NOT a mute register** (Q2M datasheet only documents up to reg 27). |

---

## CA0113 Command Reference for ES9038Q2M

### Type1 (register write)

```
Protocol:
  0x210 = 0x7e, 0x5a              (sync)
  0x20c = 0x800005                 (mode 5 = type1 write)
  0x804 = 0x48                     (group = ES9038Q2M)
  0x20c = 0x800005                 (confirm)
  0x204 = (val << 8) | reg         (data: value in high byte, register in low byte)
  wait 16ms
  read 0x860                       (expect 1 = command executed)
  0x20c = 0x800004                 (back to idle)
```

### Type2 (register reset-then-write)

```
Same as type1, but uses mode 3 first (0x800003) to reset the register to default,
then mode 5 (0x800005) to write the new value.
```

### Boot Sequence (condensed)

```
type2(0x48, 0x07, 0x00)    → Reset filter/mode to default
type1(0x48, 0x07, 0x01)    → I2S config = 0x01 (serial data)
type1(0x48, 0x1d, 0x40)    → GPIO config (NOT unmute on Q2M)
type1(0x48, 0x01, 0xc0)    → Input = I2S 32-bit
type1(0x48, 0x0a, 0x02)    → Master mode
type1(0x48, 0x0b, 0x20)    → DPLL bandwidth
type1(0x48, 0x04, 0x00)    → Automute disabled (×2)
type1(0x48, 0x08, 0xff)    → GPIO all inputs
type1(0x48, 0x1d, 0x40)    → GPIO config (repeat)
type1(0x48, 0x0a, 0x06)    → Master mode variant
type1(0x48, 0x0c, 0x5f)    → THD compensation
type2(0x48, 0x0e, 0x00)    → Soft ramp reset
type1(0x48, 0x0e, 0x8a)    → Soft ramp rate
type2(0x48, 0x10, 0x00)    → Volume R reset
type1(0x48, 0x07, 0x81)    → MUTE (bit 0=1)
type1(0x48, 0x0f, 0x00)    → Volume L = 0dB
...
type2(0x48, 0x07, 0x00)    → Reset filter
type1(0x48, 0x07, 0x80)    → Apodizing, UNMUTED (final state)
type1(0x48, 0x0f, 0x31)    → Volume L = -24.5dB
type1(0x48, 0x10, 0x31)    → Volume R = -24.5dB
```

---

## ES9038PRO Registers (PCIe card, group 0x49)

Only the registers actually used in our driver are listed. The PRO has a completely different register map from the Q2M.

| Reg | AE-9 Value | Description |
|-----|-----------|-------------|
| 0x02 | 0x31 | Ch1 volume |
| 0x03 | 0x31 | Ch2 volume |
| 0x04 | 0x31 | Ch3 volume (per CA0113 boot trace) |
| 0x05 | 0x31 | Ch4 volume |
| 0x0A | 0x07 | DPLL bandwidth (different from Q2M!) |
| 0x18 | 0xFF | Config |
| 0x19 | 0xFF | Config |
| 0x1A | 0x00 | Config |
| 0x1B | 0x70 | Config |

---

## Key Findings from Debug Sessions

1. **Reg 0x07 bit 0 is MUTE**: Writing 0x81 explicitly mutes the DAC. Our pcm_prepare was doing this — fixed by removing the type1(0x48, 0x07, 0x81) call.
2. **Reg 0x1D is NOT a mute register on Q2M**: Connor's code assumed it was soft-unmute. On Q2M it's GPIO/power control. The datasheet only documents registers up to 27 (0x1B).
3. **Volume scale**: 0x00 = 0dB (max), 0xFF = -127.5dB (min). Each step = 0.5dB.
4. **Automute (reg 0x04)**: Set to 0x00 (disabled). If the DAC detects all-zero I2S input for a configurable time, it auto-mutes. Since DSP init sends silence on I2S, we keep automute off.
5. **Windows keepalive**: Writes master trim (regs 0x11-0x14 = 0x7FFFFFFF) and volume (regs 0x17-0x19 = 0x00) via CA0113 type1 every ~500ms during playback.

---

## References

- ES9038Q2M Datasheet Rev 1.3 (July 2019) — scanned images, no extractable text
- ES9038PRO Datasheet v3.6 (March 2019) — scanned images
- `AE9_ACM_PROTOCOL_wiki.md` — CA0113 command protocol
- `ae9_vfio_trace_windows_playback.log` — Windows MMIO trace with CA0113 keepalive
- `ca0132.c` lines 9890–9960 — CA0113 boot command sequence