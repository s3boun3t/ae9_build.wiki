# AE-9 CORB Verbs Analysis — Boot + Playback

**Last updated:** 26 mars 2026
**Sources:**
- 5 CORB boot dumps via QEMU monitor (22 mars 2026)
- CORB playback dumps via QEMU monitor during YouTube Direct Mode (26 mars 2026)
- VFIO playback trace: reads+writes, 158s, 1.6M lines (26 mars 2026)

---

## 1. Boot Sequence (from CORB boot dumps)

### 1.1 Dump Timeline

| Dump | Phase | Content |
|------|-------|---------|
| #1 | Pre-driver | Empty — CORB not yet used |
| #2 | HDA init (ctxhdb.sys) | Pin widget config, GET_PARAM, unknown params (0xD3, 0xE0, 0xED) |
| #3 | DSP download | CHIPIO_STATUS polling + firmware write loop |
| #4 | Post-DSP + playback | PLL, stream config, SCP volume, SET_STREAM_FORMAT, dac2port |
| #5 | Playback + volume | Same as #4 (confirmed), then SCP volume writes |

### 1.2 Windows Boot Init Sequence (dump #4)

```
Phase 1: Pin widget & PLL
  NID 0x0F  PIN_WIDGET_CTL = 0x00 (disable)
  NID 0x10  PIN_WIDGET_CTL = 0xC0 (HP out enable)
  NID 0x02  SET_STREAM_TAG  tag=1, ch=0
  CHIPIO_WRITE param[0x17] = 0x08
  PLL_PMU reg 0x40 = 0xC7, 0x42 = 0xCD, 0x41 = 0xCE

Phase 2: ChipIO memory writes (0x189xxx)
  MEM[0x189000] = 0x0001F100
  MEM[0x189004] = 0x0001F100
  MEM[0x189008] = 0x0001F100
  MEM[0x189024] = 0x00058000
  MEM[0x189028] = 0x0002000F

Phase 3: Stream routing
  PARAM_EX 0x7D = 0x15
  chipio_write(0x190060, 0x00014000)
  PARAM_EX 0x90 = 0x14
  chipio_write(0x190064, 0x00014101)
  PARAM_EX 0x91 = 0x14
  chipio_write(0x19042C, 0x00000001)
  PARAM_EX 0xFC = 0x07

Phase 4: DAC output
  NID 0x02 SET_AMP OUT L/R unmute gain=0x5A
  NID 0x03 SET_AMP OUT L/R unmute
  NID 0x04 SET_AMP OUT L/R unmute

Phase 5: SCP volume (NID 0x16)
  module 0x32 regs 0x06, 0x08, 0x04 (volume)
  module 0x37 regs 0x02, 0x04, 0x06

Phase 6: Final
  module 0x96 reg 0x74 (output enable)
  CHIPIO_WRITE param[0x0D] = 0xA1 (dac2port = headphone)
  NID 0x02 SET_STREAM_FORMAT = 0x0031
```

### 1.3 Unknown ChipIO Params (boot only)

| Param | Value | Phase | Notes |
|-------|-------|-------|-------|
| 0x55 | 0x19 | HDA init | Very early, unknown |
| 0xD3 | 0x18 | HDA init | Routing/stream? |
| 0xE0 | 0x18 | HDA init | Routing/stream? |
| 0xED | 0x18 | HDA init | Routing/stream? |
| 0x14 | 0x19 | HDA init | Connection rate? |
| 0x2E | 0x19 | HDA init | Connection rate? |
| 0x48 | 0x19 | HDA init | Connection rate? |

---

## 2. Playback Cycle (from CORB playback dumps, 26 mars)

Windows repeats this cycle at every audio period (~2-10ms).
The CORB circular buffer (256 entries) captures ~3 full cycles per dump.

### 2.1 Complete Cycle (annotated)

#### Part A: Start stream 0x14

```
PARAM_EX 0xFC = 0x07          (pipeline trigger)
CONN_RATE = 0x00
STATUS check

CHIPIO_WR sid  = 0x14          stream ID = 0x14 (control stream)
PARAM_SET sctl = 1             stream 0x14 START

CHIPIO_WR 0x17 = 0x0f         ASI = 0x0f (Direct Mode)
CHIPIO_WR 0x17 = 0x0b         overwrite — connection rate?

CHIPIO_WR sid  = 0x14
PARAM_SET sch  = 2             stream 0x14: 2 channels
```

#### Part B: NID 0x02 start + ChipIO memory writes

```
NID 0x02 SET_STREAM_FORMAT = 0x0031    48kHz/32bit/stereo
NID 0x02 SET_STREAM_TAG = 1, ch=0

PARAM_EX 0x7D = 0x15          stream/routing config
CONN_RATE = 0x00

chipio_write(0x190060, 0x00014000)    router entry
chipio_write(0x190064, 0x00014101)    router entry

PARAM_EX 0x90 = 0x14          I2S output path
PARAM_EX 0x91 = 0x14          I2S output path ch2

chipio_write(0x19042C, 0x00000001)    stream interrupt enable

PARAM_EX 0xFC = 0x07          pipeline trigger (again)
```

#### Part C: SCP unmute + NID 0x02 stop

```
CHIPIO_WR sid  = 0x14
PARAM_SET sctl = 1             stream 0x14 START (refresh)
CHIPIO_WR 0x17 = 0x0f         ASI = 0x0f

SCP module 0x96 param 0x74    output enable = FLOAT_ZERO (unmute)
SCP EXECUTE

NID 0x02 SET_STREAM_TAG = 0   STOP (tag=0)
```

#### Part D: Stream 0x14 stop + reconfigure

```
PARAM_EX 0xFC = 0x07
CHIPIO_WR sid  = 0x14
PARAM_SET sctl = 0             stream 0x14 STOP

SCP module 0x96 param 0x74    output enable = FLOAT_ZERO (again)

chipio_write(0x18b008, 0x000000f0)    DSP pipeline reconfigure trigger

PARAM_EX 0x24 = 0x08          speaker routing?
CONN_RATE = 0x00
```

#### Part E: Reconfigure stream 0x05

```
PARAM_SET sid  = 0x05          switch to stream 0x05 (HDA→DSP)
CHIPIO_WR scp  = 0x43         source connection = 0x43
CHIPIO_WR dcp  = 0xd0         dest connection = 0xd0
PARAM_SET sch  = 2            channels = 2

CHIPIO_WR 0x1d = 0xd0         unknown
CHIPIO_WR cpsr = 0x09         connection rate 96kHz

CHIPIO_WR sid  = 0x14         back to stream 0x14
CHIPIO_WR scp  = 0x43
PARAM_SET dcp  = 0            clear dest
PARAM_SET 0x1d = 0            clear

CHIPIO_WR cpsr = 0x0b         connection rate 48kHz
CHIPIO_WR sid  = 0x14
PARAM_SET sch  = 2

→ CYCLE RESTARTS (NID 0x02 SET_STREAM_FORMAT = 0x0031)
```

### 2.2 Key Findings

**Stream 0x14** — previously unknown control stream. Windows starts and stops it at every audio period. Our driver never configured this stream.

**The stop/reconfigure/restart pattern** — Windows does: start stream 0x14 → start NID 0x02 → SCP unmute → stop NID 0x02 → stop stream 0x14 → reconfigure stream 0x05 → restart. This is NOT a one-time init — it repeats at every period.

**chipio_write(0x18b008, 0xf0)** — appears in Part D of every cycle. Triggers DSP pipeline reconfigure. Was removed from our pcm_prepare but IS needed.

**Router writes 0x190060/0x190064** — appear in Part B of every cycle. Were removed from our pcm_prepare but ARE needed (not corruption — part of the cycle).

**SCP 0x96/0x74 unmute** — sent twice per cycle with FLOAT_ZERO. Our select_out only sends it once at boot.

---

## 3. Comparison: Windows vs Linux (current driver)

| Step | Windows | Linux (26 mars) | Status |
|------|---------|-----------------|--------|
| PARAM 0xFC = 0x07 | Every cycle | Boot only | ✅ Fixed in pcm_prepare |
| Stream 0x14 start/stop | Every cycle | Never | ✅ Fixed in pcm_prepare |
| NID 0x02 format + tag | Every cycle | Every pcm_prepare | ✅ |
| chipio_write 0x190060/64 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| chipio_write 0x18b008=0xf0 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| PARAM 0x7D = 0x15 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| PARAM 0x90 = 0x14 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| PARAM 0x91 = 0x14 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| PARAM 0x24 = 0x08 | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| Stream 0x05 reconfigure | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| SCP 0x96/0x74 unmute | Twice/cycle | ✅ Fixed in pcm_prepare | ✅ |
| NID 0x02 stop/restart | Every cycle | ✅ Fixed in pcm_prepare | ✅ |
| CA0113 DAC commands (0x48) | Every cycle (with sync) | Boot only (0x860=1) | ⚠️ Partial |
| CA0113 sync (0x210) | Works always | Broken after boot | ❌ |
| MEM 0x189024 | 0x00058000 | 0x00008005 | ⚠️ Differs |
| dac2port | 0xA1 (CHIPIO_WR) | 0xA1 (boot) | ✅ |
| PLL regs 40/42/41 | C7/CD/CE | C7/CD/CE | ✅ |
| NID 0x02 unmute gain=0x5A | Every cycle | Every pcm_prepare | ✅ |
| NID 0x10 PIN_CTL = 0xC0 | Every cycle | Every pcm_prepare | ✅ |

---

## 4. CA0113 MMIO Protocol (from VFIO trace, 26 mars)

### 4.1 Sync + Command Protocol

Windows performs a **sync before every CA0113 command** during playback:

```
1. SYNC:    write 0x210=0x7e, write 0x210=0x5a, read 0x210=0xaa
2. COMMAND: write 0x20c=0x800005, write 0x804=0x48,
            write 0x20c=0x800005, write 0x204=data
3. POLL:    read 0x860=1 (success)
4. END:     write 0x20c=0x800004
5. CLEAR:   write 0x210=0x00
```

All 20 commands (10×2) return 0x860=1. No bit 16 during playback.

### 4.2 Playback CA0113 Commands (group 0x48)

Sent twice at every playback start:

| # | Reg | Value | Description |
|---|-----|-------|-------------|
| 1 | 0x1d | 0x80 | ES9038Q2M output enable |
| 2 | 0x0d | 0x40 | dac2port |
| 3 | 0x16 | 0x00 | Clear |
| 4 | 0x17 | 0x00 | Clear |
| 5 | 0x18 | 0x00 | Clear |
| 6 | 0x19 | 0x00 | Clear |
| 7 | 0x11 | 0xff | HP gain ch1 max |
| 8 | 0x12 | 0xff | HP gain ch2 max |
| 9 | 0x13 | 0xff | HP gain ch3 max |
| 10 | 0x14 | 0x7f | HP gain ch4 |

### 4.3 CA0113 Sync Issue (Linux)

After boot, the sync (0x210=0x7e/0x5a) returns 0x00 instead of 0xaa.
Tested: engine reset, mode changes, delays — sync never recovers without power cycle.
CA0113 playback commands are sent in the post-handshake block at boot (0x860=1)
as a workaround.

---

## 5. Open Issues

1. **CA0113 sync broken after boot** — prevents dynamic DAC commands (gain, mute)
2. **MEM 0x189024** — Windows writes 0x00058000, we write 0x00008005 (from CORB boot analysis) or 0x00014004 (AE-5). Neither value alone fixes silence.
3. **DSP DMA ACTIVE=0** — firmware never sets ACTIVE register. Root cause unknown.

---

## 6. References

- CORB boot dumps: `~/ae9_build/docs/corb_boot_1.txt` to `corb_boot_5.txt`
- CORB playback dumps: `~/ae9_build/docs/corb_during_play_26mars.txt`, `corb_during_play2_26mars.txt`
- CORB before play: `~/ae9_build/docs/corb_before_play_26mars.txt`
- VFIO playback trace: `~/ae9_build/docs/ae9_vfio_playback_26mars.log`
- VFIO boot trace: `~/ae9_build/docs/ae9_vfio_boot_25mars.log`
- Driver source: `~/ae9_build/build/ca0132.c`