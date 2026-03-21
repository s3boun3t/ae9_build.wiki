# AE-9 ACM Protocol — Linux Driver Implementation

**Last updated:** 2026-03-21 (session — bit 16 fix, VM VFIO comparison)
**Status:** 🔧 Pipeline HDA DMA OK. CA0113 commandes passent. Silence — rootcause en investigation.

---

## Hardware overview

The Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071) contains two
CA0132 HDA codecs on a single PCI device:

| Codec | HDA addr | SSID       | Role |
|-------|----------|------------|------|
| D1    | 1        | 1102:0071  | Main CA0132 DSP + audio I/O |
| D2    | 2        | 1102:0072  | ACM board interface (diagnostic only) |

The **ACM** (Audio Control Module) is the external breakout box providing:
- **ESS ES9038Q2M DAC** (NOT CS43198 — confirmed from hardware)
- Headphone amplifier (relay-switched)
- Front-panel volume knob with illuminated ring
- Front-panel display (shows volume level, e.g. "-15.0")

> ⚠️ **DAC correction:** Earlier documentation listed CS43198. The actual DAC
> chip is the **ESS ES9038Q2M**. This affects automute behavior and register map.

---

## MMIO register map

All ACM communication uses **BAR2** (`pci_iomap(..., 2, ...)` =
`spec->mem_base`), mapped at physical address `0xfc504000`.
**BAR0** = `0xfc500000` (HDA controller registers).

### I2C controller registers (BAR2)

| Offset | Name           | Role |
|--------|----------------|------|
| 0xc00  | I2C_CMD        | Command bytes, packet data |
| 0xc04  | I2C_DATA       | Data trigger register |
| 0xc08  | I2C_FIFO       | TX FIFO |
| 0xc0c  | I2C_STATUS     | **Command register** — driver writes each state manually |
| 0xc7c  | ACM_PRESENCE   | 0x06=idle, 0x07=busy, 0x0f=byte complete |
| 0x320  | GPIO_CTL       | GPIO pin control (format: bit8=enable, bits3:0=pin) |
| 0x100  | MMIO_CONFIG    | Init config register (0x0e→0x0c→0x08→0x00 during DSP init) |
| 0x304  | PLL_CONFIG     | PLL ramp register (0x3f→0x7f→0xff during DSP init) |

### CA0113 command interface (BAR2)

| Offset | Role |
|--------|------|
| 0x804  | Group address (0x48=ES9038A, 0x49=ES9038B) |
| 0x204  | Command data : `(value << 8) \| target_reg` |
| 0x208  | Response register (0xffffffff=no response, 0xffff0001=Windows live) |
| 0x20c  | State machine : 0x800000=reset, 0x800001=enable, 0x800004=end, 0x800005=trigger |
| 0x210  | Sync bytes : 0x7e, 0x5a (required before each command) |

#### ⚠️ CRITICAL: Absolute writes only on 0x20c (fix 21 mars 2026)

Connor's original code used read-modify-write on 0x20c which propagated
bit 16 (8051 ACK) back into the register, permanently corrupting the
CA0113 state machine. **Windows NEVER uses read-modify-write on 0x20c.**

```c
/* WRONG (Connor) — propagates bit 16: */
ctrl = readl(mem + 0x20c);   // reads 0x810004 (bit 16 from 8051)
ctrl &= ~0x07;                // keeps bit 16 → 0x810000
ctrl |= 0x05;                 // → 0x810005
writel(ctrl, mem + 0x20c);    // WRITES BACK BIT 16

/* CORRECT (Windows, verified via MMIO capture + VM VFIO live): */
writel(0x00800004, mem + 0x20c);  // absolute end command
writel(0x00800005, mem + 0x20c);  // absolute trigger
```

**Confirmed via VM VFIO (21 mars):** Windows live shows `0x20c=0x800004`
(no bit 16). Our driver now matches after the fix.

#### Registers compared: Windows (VM VFIO live) vs Linux

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| 0x20c | 0x800004 | 0x800004 | ✅ Fixed (was 0x810004) |
| 0x208 | 0xffff0001 | 0xffffffff | ❌ Handshake not working |
| 0x1c  | 0x880480 | 0x880480 | ✅ Dual codec |
| 0x320 | 0x0105 | 0x0105 | ✅ GPIO5 |
| 0x804 | 0x48 | 0x48 | ✅ Group addr |
| 0x854 | 1 | 0 | ❌ Status inactive |
| 0x860 | 1 | 0 | ❌ Status inactive |

#### CA0113 command protocol (type1)

```c
writel(0x0000007e, mem + 0x210);   /* sync */
writel(0x0000005a, mem + 0x210);   /* sync */
/* wait bit 23 of 0x20c = 0 (not busy) */
writel(0x00800004, mem + 0x20c);   /* type1 mode */
writel(group,      mem + 0x804);   /* group addr */
writel((value << 8) | target, mem + 0x204);  /* data */
writel(0x00800005, mem + 0x20c);   /* trigger */
/* wait bit 23 of 0x20c = 1 (response ready) */
writel(0x00800004, mem + 0x20c);   /* end command */
```

**Status (21 mars):** Commands pass without timeout. `ca0113_mmio_wait_response`
succeeds (bit 23 set). The CA0113 accepts commands but 0x208 handshake fails.

#### Windows handshake sequence (MMIO capture, lines 4910-4940)

```
1. 0x210=0x7e, read, 0x210=0x5a, read, read     (sync 210)
2. read 0x20c → 0x800001
3. write 0x20c = 0x800001                         (rewrite same value)
4. write 0x804 = 0x48                             (group BEFORE mode 3)
5. write 0x20c = 0x800003                         (mode 3)
6. write 0x204 = 0x07                             (data = target 0x07)
7. ~16ms wait
8. read 0x860=1, 0x854=1, 0x840=1                (status polling)
9. write 0x20c = 0x800003                         (rewrite mode 3)
10. write 0x208 = 0xffff                          (HANDSHAKE)
11. ~16ms later → read 0x208 = 0xffffff00         (CA0113 RESPONDS)
12. write 0x20c = 0x800002                        (end handshake)
```

The handshake is a **full CA0113 command** (group=0x48, target=0x07) with
the 0x208 write integrated. NOT just "write 0x800003 + 0xffff" in isolation.

### GPIO pins (BAR2+0x320)

| Value  | Pin | Effect |
|--------|-----|--------|
| 0x0105 | 5   | DAC board power ON |
| 0x0104 | 4   | Headphone amp ON |
| 0x0103 | 3   | GPIO 3 (init sequence) |

---

## Boot sequence (driver flow)

```
t=0s    ca0132_mmio_init_ae9()       → 0x20c=0x800000, 0x1c=0x880480
        ae5_register_set()           → 0x20c=0x800001
        ca0132_ca0113_init_ae9()     → GPIO5 power
        init_params/flags            → ~85 HDA verbs
        base_init_verbs
        ca0132_alt_init()
        [0x20c stays at 0x800001 through all of the above — confirmed DIAG]

t=+0.6s ca0132_download_dsp()       → DSP running, 0x20c still 0x800001

t=+1s   ae9_setup_defaults()
          1. ae9_post_dsp_mmio_commands()    → I2S clock ramp only
          2. ca0113_mmio_command_set calls   → pass without timeout
          3. streams, effects, SCP
          4. ae9_acm_bus_init() + ae9_acm_init()  → STATUS=0x03, PRESENCE=0x0f
          5. ca0132_alt_select_out()         → dac2port, unmute
          6. keepalive start (GPIO5 + I2C 15 packets/500ms)

t=+5s   init_output/init_input, alt_select_out/in, jack_report_sync

Final state:
  0x20c = 0x800004 (no bit 16 ✅)
  0x208 = 0xffffffff (handshake not done ❌)
  DAC powered, ACM init OK, streams active, HDA DMA running
```

---

## DSP pipeline

### ChipIO streams

| Stream | src  | dst  | Ch | Boot state | Description |
|--------|------|------|----|-----------|-------------|
| 0x0c   | —    | —    | 12 | active    | DSP internal |
| 0x05   | 0x43 | 0x00 | 2  | active    | HDA→DSP (NID 0x15, tag=5) |
| 0x11   | —    | —    | 8  | active    | HDA DMA→DSP (firmware managed) |
| 0x18   | 0x09 | 0xd1 | 6  | active    | DSP→I2S→ES9038 |

> **Note:** Stream 0x05 exram=0xff (not allocated in exram). Stream 0x11 has
> exram offset 0x34, 8 ports. The 8051 manages the mapping HDA StreamID → DSP.

### HDA DMA

- SD4 (OUT): tag=5, run=1, LPIB advances, FMT=0x0011 (16bit/48kHz/stereo)
- Windows uses: tag=1, FMT=0x0031 (32bit/48kHz/stereo)

---

## pcm_prepare flow

```
1. snd_hda_codec_setup_stream(NID 0x02, tag=5, format)
2. AE-9 block:
   a. NID 0x15 SET_CHANNEL_STREAMID + VENDOR_CHIPIO_STREAM_FORMAT
   b. Clear IOCE (bit 2 of SD_CTL) — prevents DSP DMA stall
   c. Check+restart stream 0x05 if inactive
   d. ae9_period_timer_start() + ae9_keepalive_start()
```

---

## ACM I2C Protocol

### Init Phase (21 packets)

Sent once at boot by `ae9_acm_init()`:

| TX  | Payload | Description |
|-----|---------|-------------|
| #2  | `81 00` | Status query |
| #3  | `54 04 41 63 6d 31` | Handshake "Acm1" |
| #4  | `54 04 31 6d 63 41` | Reverse "1mcA" |
| #5  | `d5 03 00 20 04` | Config |
| #6  | `54 04 11 11 11 11` | Sync |
| #7  | `55 07 00 20 04 de c0 ad de` | Auth key 0xDEADC0DE |
| #8  | `03 03 05 03 03` | DSP mode init |
| #9  | `32 03 02 b8 0b` | Sample rate 48kHz |
| #10 | `43 04 64 00 f4 01` | Buffer config |
| #11 | `32 03 01 88 13` | Bit rate |
| #12 | `05 03 02 01 00` | Output: headphone |
| #13 | `22 02 01 01` | DAC ch L enable |
| #14 | `22 02 02 01` | DAC ch R enable |
| #15 | `03 03 02 00 40` | SBX OFF |
| #16 | `11 09 41 45 2d 39 00 00 00 00 00` | Display "AE-9" |
| #17 | `21 03 02 00 00` | ACK |
| #18 | `83 01 02` | DSP routing |
| #19 | `83 01 07` | DSP routing |

**Status:** Packets #2-#7 implemented. **Packets #8-#19 MISSING** — these
configure audio format, output mode, DAC channels, SBX state, and display.
This is a likely contributor to the silence.

### Keepalive Cycle (~500ms)

Implemented in `ae9_keepalive_timer_fn` — 15 I2C packets + GPIO5 watchdog. ✅

### SBX Toggle
- **OFF:** `03 03 02 00 40`
- **ON:** `03 03 02 40 40`

---

## Current problem: silence

### Confirmed working (21 mars 2026)
- ✅ DSP downloaded and running
- ✅ ACM init: STATUS=0x03, PRESENCE=0x0f
- ✅ GPIO 4+5 active
- ✅ HDA DMA: SD4 CTL=0x1a (run, no IOCE), LPIB advances
- ✅ Streams 0x0c=1, 0x18=1 active
- ✅ CA0113 commands pass (wait_response bit 23 succeeds)
- ✅ 0x20c=0x800004 (no bit 16 — matches Windows)
- ✅ Keepalive running (I2C + GPIO5)
- ✅ Mixer: Front unmute 100%, Master 100%, Output=Headphone

### Not working
- ❌ Silence total
- ❌ 0x208=0xffffffff (handshake response register)
- ❌ 0x854=0, 0x860=0 (status registers — Windows has both =1)
- ❌ SBX LED still on
- ❌ Stream 0x05 exram=0xff (not allocated)

### Active hypotheses

| # | Hypothesis | Priority | Notes |
|---|-----------|----------|-------|
| 1 | **Missing ACM init packets #8-#19** | 🔴 HIGH | Audio config, DAC channels, SBX, display not sent |
| 2 | **0x208 handshake needed for audio path** | 🔴 HIGH | Windows does it from controller driver layer |
| 3 | **0x854/0x860 status = 0** | 🟡 MED | Read-only, set by hardware when something is active |
| 4 | **Stream 0x05 not in exram** | 🟡 MED | May mean DSP not receiving HDA data |
| 5 | **Stream tag/format mismatch** | 🟡 MED | Linux: tag=5/fmt=0x0011, Windows: tag=1/fmt=0x0031 |

### Eliminated hypotheses

| Hypothesis | Why eliminated |
|-----------|----------------|
| Bit 16 on 0x20c blocks CA0113 | Fixed — absolute writes. 0x20c now matches Windows |
| CA0113 commands silently lost | Fixed — wait_response succeeds, commands pass |
| IOCE stalls DSP DMA | Fixed — bit 2 cleared in pcm_prepare |
| I2C keepalive missing | Implemented — 15 packets/500ms |
| DAC chip = CS43198 | Hardware = ES9038Q2M |
| DSP muted (SPEAKER_TUNING_MUTE) | Corrected — unmute OK |
| Guards on ca0113_mmio prevent wake | Removed — commands needed for init |
| GCTL reset in codec driver | Kills 8051 — don't do this |
| Read-modify-write on 0x20c | Root cause of bit 16 — FIXED |

---

## Sources of truth (reliability order)

1. **Windows MMIO capture** (2.2M lines) — what hardware actually does
2. **VM VFIO live registers** — ground truth in real time
3. **Our measurements** (readl, dmesg DIAG)
4. **Fernando RE** — reliable for controller layer (ctxhdb.sys)
5. **Connor McAdams** — functional for AE-5/AE-7, **speculative for AE-9**

---

## References

- `~/Téléchargements/ae9_mmio_capture.txt` — VFIO MMIO trace (2.2M lines)
- `~/ae9_build/build/ca0132.c` — current driver source
- ES9038Q2M datasheet — regs: 0x01=system, 0x04=automute, 0x07=format, 0x1d=mute
- Fernando RE: `Creative_Sound_Blaster_-_Reverse_Engineering_Fernando.md`
- Connor McAdams patches (mainlined Linux 5.10)
- GitHub: https://github.com/s3boun3t/ae9_build