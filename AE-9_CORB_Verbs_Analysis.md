# AE-9 CORB Verbs Analysis — Boot + Playback + SBX Switch

**Last updated:** 29 mars 2026 (session après-midi)
**Sources:**
- 5 CORB boot dumps via QEMU monitor (22 mars 2026)
- CORB playback dumps via QEMU monitor during YouTube Direct Mode (26 mars 2026)
- VFIO playback trace: reads+writes, 158s, 1.6M lines (26 mars 2026)
- **7 timed CORB dumps during Windows VM boot Direct Mode via QEMU monitor (28 mars 2026)**
- **11 timed CORB dumps during Windows VM boot SBX Mode (28 mars 2026)**
- **3 CORB dumps during live SBX↔Direct Mode switch (28 mars 2026)**
- **BAR2 register dump from running Windows VM (28 mars 2026)**
- **8 timed CORB dumps during Windows VM boot Direct Mode (29 mars 2026)** — corb_t3 through corb_t_final
- **corb_windows_boot.txt — Windows boot steady state (29 mars 2026)** — reveals modules 0x95, 0x80/0x00, 0x47

---

## 1. Boot Sequence — Direct Mode CORB Capture (28-29 mars 2026)

### 1.1 Capture Method

CORB ring buffer (256 entries) dumped at 7 intervals during VM boot via
`virsh qemu-monitor-command --hmp "xp /256xw <CORB_BASE>"`.
BAR0 = `0x89c00000`, BAR2 = `0x89c04000`, CORB base = `0x7ecc9000`.

| File | Time | Phase | Content |
|------|------|-------|---------|
| corb_t3 | t=3s | Early HDA init (CtxHdb.sys) | Pin configs, GPIO, 8051 exram, PLL |
| corb_t6 | t=6s | Post-DSP + stream routing | HCI writes, router, stream setup, **first playback cycle** |
| corb_t10 | t=10s | Same as t6 (buffer wrapped) | Boot init + first playback (most complete) |
| corb_t15 | t=15s | Playback cycling | Continuous playback cycle repeating |
| corb_t20 | t=20s | Playback + volumes | Same cycle + SCP volume writes |
| corb_t25 | t=25s | Playback cycling | Same |
| corb_t30 | t=30s | Playback + volume changes | Volume ramp visible |
| corb_t_final | t=stable | Steady state playback | Repeating playback cycle |
| corb_windows_boot | boot state | Windows boot — DSP modules | **modules 0x95, 0x80/0x00, 0x47 — never seen before** |

### 1.2 Windows Boot Init Sequence (decoded from t=10)

This is the post-DSP-download init, equivalent to our `ae9_setup_defaults()`.
Decoded using verb IDs: `0x710` = CHIPIO_PARAM_SET, `0x717/718` = PARAM_EX,
`0x70D/70E/70C` = 8051_ADDRESS + PLL_PMU_WRITE, `0x50/51/53/54` = chipio_write.

```
Phase 1: Pin widget + NID 0x02 init
  NID 0x10  SET_PIN_CTL = 0xC0 (HP out enable)
  NID 0x02  SET_CONV tag=1, ch=0              ← DIFF: our driver uses tag=5
                                                 (tested 29 mars: NOT the cause of silence)

Phase 2: ASI initial value
  CHIPIO_PARAM_EX ASI (0x17) = 0x08           ← ASI=8 first (not 0x0F!)

Phase 3: PLL_PMU registers
  PLL_PMU[0x40] = 0xC7
  PLL_PMU[0x42] = 0xCD
  PLL_PMU[0x41] = 0xCE                        ← matches ae9_post_dsp_pll_setup ✅

Phase 4: HCI stream descriptors
  MEM[0x189000] = 0x0001F100                   ← matches our driver ✅
  MEM[0x189004] = 0x0001F100                   ← matches ✅
  MEM[0x189008] = 0x0001F100                   ← matches ✅
  MEM[0x189024] = 0x00008005                   ← matches ✅
  MEM[0x189028] = 0x0002000F                   ← matches ✅

Phase 5: DAC unmute (pre-routing)
  NID 0x04  SET_AMP OUT L mute→unmute gain=0x5A
  NID 0x04  SET_AMP OUT R mute→unmute gain=0x5A

Phase 6: Stream routing (CRITICAL — values CORRECTED 29 mars)
  (chipio_send status checks between each write)
  chipio_write(0x190060, 0x40000001)           ← CORRECTED (was 0x00014000) ✅
  chipio_write(0x190064, 0x41010001)           ← CORRECTED (was 0x00014101) ✅
  chipio_write(0x19042C, 0x00010000)           ← CORRECTED (was 0x00000001) ✅

Phase 7: Params 0x18 + 0x1C
  CHIPIO_PARAM_EX 0x18 = 0x14                 ← added 28 mars ✅
  CHIPIO_PARAM_SET 0x1C = 1                   ← added 28 mars ✅

Phase 8: ASI switch to Direct Mode
  CHIPIO_PARAM_EX ASI (0x17) = 0x0F           ← ASI=0x0F (Direct Mode)

Phase 9: DAC unmute (post-routing)
  NID 0x02  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅

Phase 10: SCP DSP commands (via NID 0x16)
  dspio_set_uint_param(0x32, 0x03, FLOAT_-42.5)   ← volume L (req corrected 29 mars) ✅
  dspio_set_uint_param(0x32, 0x04, FLOAT_-42.5)   ← volume R (req corrected 29 mars) ✅
  dspio_set_uint_param(0x32, 0x02, FLOAT_ZERO)     ← balance ✅
  dspio_set_uint_param(0x96, 0x74, FLOAT_ONE)      ← output MUTE (during setup)

Phase 11: DAC2PORT + more unmutes
  CHIPIO_PARAM_EX DAC2PORT (0x0D) = 0xA1     ← matches ✅
  NID 0x03  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅
  NID 0x04  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅

Phase 12: SCP output config
  dspio_set_uint_param(0x80, 0x08, FLOAT_EIGHT)    ← 2.0ch config, matches ✅
  dspio_set_uint_param(0x96, 0x32, FLOAT_0.4)      ← speaker tuning ✅
  dspio_set_uint_param(0x96, 0x2E, FLOAT_80.0)     ← speaker tuning ✅
  dspio_set_uint_param(0x96, 0x30, FLOAT_ZERO)     ← ✅
  dspio_set_uint_param(0x8F, 0x01, FLOAT_ZERO)     ← EQ bypass (req 0x01, not 0x02) ✅
  dspio_set_uint_param(0x96, 0x3E, FLOAT_ZERO)     ← speaker mute OFF ✅
  dspio_set_uint_param(0x96, 0x2A, FLOAT_ZERO)     ← added 28 mars ✅
  dspio_set_uint_param(0x96, 0x74, FLOAT_ZERO)     ← output UNMUTE ✅
  dspio_set_uint_param(0x96, 0x74, FLOAT_ZERO)     ← repeat (x2) ✅
  dspio_set_uint_param(0x96, 0x75, FLOAT_ZERO)     ← output R unmute ✅

Phase 13: NID 0x02 stop (end of init, start playback cycle)
  NID 0x02  SET_CONV tag=0, ch=0              ← STOP converter

Phase 14: SCP execute (pipeline flush)
  SCP_TRIGGER 0x0200, 0x0402, 0x0200

Phase 15: Params 0x18 + 0x1C again (reset)
  CHIPIO_PARAM_EX 0x18 = 0x14                ← same value, sent twice ✅
  CHIPIO_PARAM_SET 0x1C = 0                  ← reset to 0 ✅

Phase 16: More SCP + output enable
  dspio_set_uint_param(0x96, 0x74, FLOAT_ZERO)
  dspio_set_uint_param(0x96, 0x75, FLOAT_ZERO)
  SCP_TRIGGER 0x0200, 0x0402, 0x0200

Phase 17: select_out (disable unused pins)
  NID 0x0B  SET_EAPD=0x00, SET_PIN_CTL=0x00   ← disable line out
  NID 0x0F  SET_PIN_CTL=0x00                   ← disable rear jack
```

### 1.3 Early Boot (from t=3, pre-DSP download)

Captured during CtxHdb.sys early init. Key verbs:

```
ChipIO params (unknown, from CtxHdb.sys):
  CHIPIO_PARAM_SET 0x0F = unknown             ← early param writes
  PLL_PMU[0x55] = 0x19
  PLL_PMU[0xD3] = 0x18
  PLL_PMU[0xE0] = 0x18
  PLL_PMU[0xED] = 0x18
  PLL_PMU[0x14] = 0x19
  PLL_PMU[0x2E] = 0x19
  PLL_PMU[0x48] = 0x19

8051 EXRAM write:
  EXRAM[0xB0A4] = 0x00C2                      ← unknown, early init only

DSP download:
  CHIPIO_STATUS polling loop
  Firmware write via NID 0x16
```

### 1.4 corb_t6 — Pre-Playback Sequence (NEW 29 mars)

**corb_t6 is the most valuable dump** — captured at t=6s, it contains the transition
from boot init to the FIRST playback. Unique sequence not visible in corb_t10:

```
Module 0x37 loopback (repeated 3×, now implemented in ae9_setup_defaults ✅):
  dspio(0x37, 0x06, FLOAT_THREE=3.0)   ← ADDED 29 mars
  dspio(0x37, 0x02, FLOAT_ZERO)        ← ADDED 29 mars
  dspio(0x37, 0x04, FLOAT_THREE=3.0)   ← ADDED 29 mars

Stream 0x05 reconfigure (params 0x1D/0x1E — ADDED 29 mars ✅):
  PARAM_SET[0x18(STREAM_ID)] = 5
  PARAM_EX[0x19(SRC_CONN)]  = 0x43
  PARAM_EX[0x1A(DST_CONN)]  = 0xD0
  PARAM_SET[0x1B(CHANNELS)]  = 2
  PARAM_EX[0x1D(PARAM_1D)]  = 0xD0    ← ADDED 29 mars
  PARAM_EX[0x1E(CPSR)]       = 0x09   ← ADDED 29 mars (96kHz)
  → restore: STREAM_ID=0x14, SRC=0x43, DST=0, 1D=0, CPSR=0x0B, CH=2
```

---

## 2. Boot Sequence — SBX Mode (28 mars 2026)

### 2.1 Capture Method

Same QEMU monitor method, Windows booted in SBX mode (Sound Blaster Command: SBX Concert profile).
11 timed CORB dumps from t=5s to t=60s.

| File | Time | Content |
|------|------|---------|
| corb_sbx_t5 | t=5s | Early SBX init |
| corb_sbx_t10 | t=10s | Post-DSP SBX setup |
| corb_sbx_t12 | t=12s | SBX effects + loopback config |
| ... | ... | (11 dumps total) |
| corb_sbx_t60 | t=60s | SBX steady state |

### 2.2 Key Differences: SBX Mode vs Direct Mode

| Parameter | Direct Mode | SBX Mode | Analysis |
|-----------|-------------|----------|----------|
| NID 0x02 SET_STREAM_FMT | 0x0031 (2ch/32bit) | **0x0035 (6ch/32bit)** | DSP expects 6 channels in SBX |
| PLL_PMU[0x51] | NOT written | **0xDB** | SBX-specific PLL register |
| Module 0x37 (loopback) | FLOAT_ONE (off) | **FLOAT_THREE** | Loopback routing active in SBX |
| NID 0x07 SET_AMP | Not seen | **gain=0x5D** | Input mixer active in SBX |
| BAR2 registers | — | **Identical** | No BAR2 difference between modes |

---

## 3. SBX↔Direct Mode Switch (28 mars 2026)

### 3.1 Capture Method

CORB dumped before switch, after activating Direct Mode in Sound Blaster Command,
and after returning to SBX.

| File | Content |
|------|---------|
| corb_before_switch.txt | SBX steady state (baseline with keepalive) |
| corb_after_direct.txt | After SBX→Direct Mode switch in Sound Blaster Command |
| corb_after_sbx.txt | After Direct→SBX switch |

### 3.2 SBX→Direct Mode Switch Sequence (fully decoded)

```
Phase 1: Unmute ALL output channels (module 0x96)
  dspio(0x96, 0x74, ZERO)   ← output L enable
  dspio(0x96, 0x42, ZERO)   ← SBX ch1 mute off
  dspio(0x96, 0x44, ZERO)   ← SBX ch2 mute off
  dspio(0x96, 0x46, ZERO)   ← SBX ch3 mute off
  dspio(0x96, 0x48, ZERO)   ← SBX ch4 mute off
  dspio(0x96, 0x4A, ZERO)   ← SBX ch5 mute off
  dspio(0x96, 0x4C, ZERO)   ← SBX ch6 mute off
  dspio(0x96, 0x62, ZERO)   ← Direct ch1 mute off
  dspio(0x96, 0x64, ZERO)   ← Direct ch2 mute off
  dspio(0x96, 0x66, ZERO)   ← Direct ch3 mute off
  dspio(0x96, 0x68, ZERO)   ← Direct ch4 mute off
  dspio(0x96, 0x6A, ZERO)   ← Direct ch5 mute off
  dspio(0x96, 0x6C, ZERO)   ← Direct ch6 mute off

Phase 2: Config 2.0ch + speaker tuning
  dspio(0x80, 0x08, EIGHT)  ← 2.0ch output
  dspio(0x96, 0x32, 0.4)    ← speaker crossover
  dspio(0x96, 0x2E, 80.0)   ← speaker threshold
  dspio(0x96, 0x30, ZERO)
  dspio(0x8F, 0x02, ZERO)   ← EQ bypass
  dspio(0x96, 0x3E, ZERO)   ← speaker mute OFF
  dspio(0x96, 0x2A, ZERO)   ← unknown mute OFF

Phase 3: Volume (user values from Sound Blaster Command)
  dspio(0x32, 0x06, -8.5dB) ← volume L (user setting)
  dspio(0x32, 0x08, -8.5dB) ← volume R (user setting)
  dspio(0x32, 0x04, ZERO)   ← balance

Phase 4: Output unmute + SCP execute
  dspio(0x96, 0x74, ZERO)   ← output L unmute
  dspio(0x96, 0x75, ZERO)   ← output R unmute
  SCP_TRIGGER 0x0200, 0x0402, 0x0200

Phase 5: NID HDA amp unmutes
  NID 0x02 SET_AMP OUT L unmute gain=0x5A
  NID 0x02 SET_AMP OUT R unmute gain=0x5A
  NID 0x03 SET_AMP OUT L/R unmute gain=0x5A
  NID 0x04 SET_AMP OUT L/R unmute gain=0x5A
```

**All commands from this sequence are now implemented in the Linux driver (28 mars soir).**

### 3.3 Direct→SBX Switch Sequence

The reverse switch (captured in corb_after_sbx.txt) adds:
- Module 0x37 (loopback) receives FLOAT_THREE
- Module 0x96 req 0x50 and 0x70 (SBX-specific mutes)
- PLL_PMU[0x51] = 0xDB (SBX PLL register)
- Format change to 0x0035 (6ch)

---

## 4. Playback Cycle (from t=6 / t=15 / t=final, 28-29 mars)

Windows repeats this cycle at every audio period (~2-10ms).
Identical to 26 mars capture, now confirmed with multiple captures.

### 4.1 Complete Cycle (annotated)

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

chipio_write(0x190060, 0x40000001)    router entry  ← CORRECTED 29 mars
chipio_write(0x190064, 0x41010001)    router entry  ← CORRECTED 29 mars

PARAM_EX 0x90 = 0x14          I2S output path
PARAM_EX 0x91 = 0x14          I2S output path ch2

chipio_write(0x19042C, 0x00010000)    stream interrupt enable  ← CORRECTED 29 mars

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

chipio_write(0x18b008, 0x00f00000)    DSP pipeline reconfigure trigger  ← CORRECTED 29 mars (was 0x000000f0)

PARAM_EX 0x24 = 0x08          speaker routing
CONN_RATE = 0x00
```

#### Part E: Reconfigure stream 0x05

```
PARAM_SET sid  = 0x05          switch to stream 0x05 (HDA→DSP)
CHIPIO_WR scp  = 0x43         source connection = 0x43
CHIPIO_WR dcp  = 0xd0         dest connection = 0xd0
PARAM_SET sch  = 2            channels = 2

CHIPIO_WR 0x1d = 0xd0         PARAM_1D         ← ADDED 29 mars ✅
CHIPIO_WR cpsr = 0x09         connection rate 96kHz  ← ADDED 29 mars ✅

CHIPIO_WR sid  = 0x14         back to stream 0x14
CHIPIO_WR scp  = 0x43
PARAM_SET dcp  = 0            clear dest
PARAM_SET 0x1d = 0            clear PARAM_1D   ← ADDED 29 mars ✅

CHIPIO_WR cpsr = 0x0b         connection rate 48kHz  ← ADDED 29 mars ✅
CHIPIO_WR sid  = 0x14
PARAM_SET sch  = 2

→ CYCLE RESTARTS (NID 0x02 SET_STREAM_FORMAT = 0x0031)
```

### 4.2 Key Findings (confirmed 28-29 mars)

**Stream 0x14** — control stream started and stopped at every audio period.
Our pcm_prepare now implements this ✅.

**Router write values corrected (29 mars)** — raw CORB verification showed the values
were wrong. Both corb_t10 and corb_during_play_26mars confirm the corrected values ✅.

**0x18b008 value corrected (29 mars)** — 0x00f00000, not 0x000000f0 ✅.

**Params 0x1D and 0x1E** — now added to pcm_prepare stream 0x05 reconfigure ✅.

---

## 5. Comparison: Windows vs Linux (29 mars après-midi — updated)

### 5.1 ChipIO Params

| Param | Name | Windows | Linux | Status |
|-------|------|---------|-------|--------|
| 0x17 | ASI | 0x08 → 0x0F | 0x07 → 0x0F | ✅ (initial differs, final same) |
| 0x0D | DAC2PORT | 0xA1 | 0xA1 (written) | ✅ (readback shows 0x07 — DIAG bug) |
| 0x7D | PARAM_7D | 0x15 | 0x15 | ✅ |
| 0x90 | PARAM_90 | 0x14 | 0x14 | ✅ |
| 0x91 | PARAM_91 | 0x14 | 0x14 | ✅ |
| 0xFC | PIPELINE | 0x07 | 0x07 | ✅ |
| 0x24 | SPK_ROUTE | 0x08 | 0x08 | ✅ |
| 0x18 | PARAM_18 | 0x14 | 0x14 | ✅ (added 28 mars) |
| 0x1C | PARAM_1C | 1 then 0 | 1 then 0 | ✅ (added 28 mars) |
| **0x1D** | **PARAM_1D** | **0xD0 → 0 (stream 0x05)** | **0xD0 → 0** | ✅ added 29 mars |
| **0x1E** | **CPSR** | **0x09 → 0x0B** | **0x09 → 0x0B** | ✅ added 29 mars |

### 5.2 HCI Memory Writes

| Address | Windows (t=10) | Linux | Status |
|---------|---------------|-------|--------|
| 0x189000 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189004 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189008 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189024 | 0x00008005 | 0x00008005 | ✅ |
| 0x189028 | 0x0002000F | 0x0002000F | ✅ |

### 5.3 BAR2 Registers (running state comparison)

| Register | Windows | Linux | Analysis |
|----------|---------|-------|----------|
| 0x01C | 0x00880480 | 0x00880480 | I2S clock ✅ |
| 0x100 | 0x00000700 | 0x00000700 | PLL ✅ |
| 0x208 | **0xFFFF0001** | **0xFFFF0080** | Token handshake differs |
| 0x20C | 0x00800004 | 0x00800004 | ✅ (bit 16 = 0 in both!) |
| 0x304 | 0x000000FF | 0x000000FF | PLL ✅ |
| 0x320 | **0x0105** | **0x0104** | GPIO5+GPIO0 vs GPIO4+GPIO0 |
| 0xC00 | **0x02** | **0x01** | I2S stream CTL differs |
| 0xC04 | **0x80** | **0x00** | I2S LPIB differs |
| 0xC08 | **0xC1** | **0xC7** | I2S flags differ |
| 0xC0C | **0x83 (RUN bit set)** | **0x03 (no RUN bit)** | ❌ DSP refuses to set RUN |
| 0xC14 | 0x40 | 0x61 | Status differs |
| 0xC7C | 0x06 | 0x0F/0x1F | ACM presence (idle vs active) |

### 5.4 SCP DSP Commands

| SCP Command | Windows (source) | Linux | Status |
|-------------|---------|-------|--------|
| dspio(0x96, 0x74, ZERO) | Every cycle | Boot + pcm_prepare | ✅ |
| dspio(0x96, 0x75, ZERO) | Boot init | Boot | ✅ (added 28 mars) |
| dspio(0x96, 0x3E, ZERO) | Boot init | Boot | ✅ |
| dspio(0x96, 0x42-0x4C, ZERO) | Switch sequence | Boot | ✅ (added 28 mars) |
| dspio(0x96, 0x62-0x6C, ZERO) | Boot + switch | Boot | ✅ |
| dspio(0x96, 0x2A, ZERO) | Boot + switch | Boot | ✅ (added 28 mars) |
| dspio(0x80, 0x08, EIGHT) | Boot init | Boot + select_out | ✅ |
| dspio(0x80, 0x04, ONE→EIGHT) | select_out | select_out | ✅ |
| dspio(0x8F, 0x01, ZERO) | Boot init | Boot | ✅ (req 0x01 not 0x02) |
| dspio(0x32, 0x03, vol) | Boot init | Boot | ✅ (req corrected 29 mars) |
| dspio(0x32, 0x04, vol) | Boot init | Boot | ✅ (req corrected 29 mars) |
| dspio(0x32, 0x02, ZERO) | Boot init | Boot | ✅ (req corrected 29 mars) |
| dspio(0x96, 0x32, 0.4) | Boot init | Boot | ✅ (tuning) |
| dspio(0x96, 0x2E, 80.0) | Boot init | Boot | ✅ (tuning) |
| dspio(0x37, 0x08, ONE) | Boot init | Boot | ✅ (loopback off) |
| dspio(0x37, 0x06, FLOAT_THREE) | corb_t6 pre-play | Boot | ✅ added 29 mars |
| dspio(0x37, 0x02, FLOAT_ZERO) | corb_t6 pre-play | Boot | ✅ added 29 mars |
| dspio(0x37, 0x04, FLOAT_THREE) | corb_t6 pre-play | Boot | ✅ added 29 mars |
| Effects loop (all modules) | Boot init | Boot | ✅ (restored 28 mars) |
| **dspio(0x80, 0x00, FLOAT_THREE)** | **corb_windows_boot** | **MISSING** | ❌ not sent |
| **dspio(0x80, 0x7b, FLOAT_ZERO/ONE)** | **corb_windows_boot** | **MISSING** | ❌ not sent |
| **dspio(0x95, 0x00/0x08/0x14/0x26/0x58, ZERO)** | **corb_windows_boot** | **MISSING** | ❌ not sent |
| **dspio(0x47, 0x00, ZERO)** | **corb_windows_boot** | **MISSING** | ❌ not sent |

### 5.5 DSP DMA Registers

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| CHNLSTART (0x110FF0) | 0x00000007 | 0x00000007 | ✅ |
| **ACTIVE (0x110FFC)** | **0x00000007** | **0x00000000 (forced to 7)** | ❌ firmware never sets it |
| **ch0 (HDA→DSP)** | **advances** | **advances** | ✅ |
| **ch1 (DSP→DAC)** | **advances** | **FROZEN 0x00010001** | ❌ |
| **ch2 (DSP→I2S)** | **advances** | **FROZEN 0x00010001** | ❌ |

### 5.6 Remaining Differences (29 mars après-midi)

| Item | Windows | Linux | Priority |
|------|---------|-------|----------|
| **DSP DMA ACTIVE** | **0x07 (firmware sets it)** | **0x00 (forced from driver)** | **HIGH — root cause** |
| **0xC0C I2S RUN** | **0x83 (DSP sets bit 7)** | **0x03 (DSP refuses RUN)** | **HIGH — symptom** |
| **dspio(0x80, 0x00, FLOAT_THREE)** | **corb_windows_boot** | **never sent** | **HIGH — next test** |
| **Module 0x95 reqs** | **corb_windows_boot** | **never sent** | **MEDIUM** |
| **dspio(0x80, 0x7b)** | **corb_windows_boot** | **never sent** | **MEDIUM** |
| **dspio(0x47, 0x00)** | **corb_windows_boot** | **never sent** | **LOW** |
| NID 0x02 stream tag | 1 | 5 | **ELIMINATED** (tested 29 mars, no effect) |
| LED SBX | OFF (Direct Mode) | ON (always) | LOW |

---

## 6. Action Items

### 6.1 Completed (28-29 mars)

- ✅ Router write values corrected (0x190060/64/042C)
- ✅ 0x18b008 corrected (0x00f00000)
- ✅ Module 0x37 reqs 0x06/0x02/0x04 = FLOAT_THREE added
- ✅ Params 0x1D/0x1E added in pcm_prepare stream 0x05 reconfigure
- ✅ Stream tag=1 tested live → ELIMINATED as cause
- ✅ SCP req IDs for module 0x32 corrected (0x03/0x04/0x02 not 0x06/0x08/0x04)
- ✅ 8051 EXRAM write bug (0x70D+0x70E without 0x70C = address set, NOT PLL write) documented

### 6.2 Priority HIGH — next session

**1. dspio(0x80, 0x00, FLOAT_THREE)**
- Sourced in corb_windows_boot
- Module 0x80 (MASTERCONTROL) req 0x00 = probable "master enable" or "mode"
- Our driver never sends req 0x00 to module 0x80 in AE-9 context
- **Action: add in ae9_setup_defaults, test DMA ch1/ch2**

### 6.3 Priority MEDIUM

**2. Module 0x95**
- 5 reqs (0x00/0x08/0x14/0x26/0x58) all = FLOAT_ZERO
- Sent massively by Windows at boot, never by Linux

**3. dspio(0x80, 0x7b)**
- FLOAT_ZERO at boot, FLOAT_ONE during playback

### 6.4 Priority LOW

**4. Module 0x47**
- dspio(0x47, 0x00, FLOAT_ZERO) — unknown module

**5. PARAM_1D=3 in select_out context**
- corb_t15 shows PARAM_SET[0x1D]=3 before ASI=0x0F in select_out
- We only set 0x1D to 0xD0 and 0 in the stream 0x05 reconfigure context

---

## 7. CA0113 MMIO Protocol (unchanged from 26 mars)

### 7.1 Sync + Command Protocol

Windows performs a **sync before every CA0113 command** during playback:

```
1. SYNC:    write 0x210=0x7e, write 0x210=0x5a, read 0x210=0xaa
2. COMMAND: write 0x20c=0x800005, write 0x804=0x48,
            write 0x20c=0x800005, write 0x204=data
3. POLL:    read 0x860=1 (success)
4. END:     write 0x20c=0x800004
5. CLEAR:   write 0x210=0x00
```

### 7.2 CA0113 Sync Issue (Linux)

After boot, the sync (0x210=0x7e/0x5a) returns 0x00 instead of 0xaa.
Confirmed on 28 mars: sync fails even when bit 16 of 0x20c is 0.
CA0113 playback commands are sent in the post-handshake block at boot (0x860=1)
as a workaround.

---

## 8. Diagnostic Results (28-29 mars sessions)

### 8.1 8051 Firmware Status

- `VENDOR_CHIPIO_STATUS (0xF90)` returns 0x0 at ALL boot phases — this verb
  always returns 0 on the CA0132, it is NOT a health indicator.
- `hda-verb` returns 0 on ALL verbs (including standard `GET_PARAM`) —
  **hda-verb is broken on kernel 6.17.0-19-generic**. Not a driver issue.
- The 8051 IS alive during boot: `chipio_8051_read_exram` returns correct values
  (exram[0x0c]=0x0c, stream states=1,1,1).

### 8.2 pcm_prepare Readback (working)

During playback, the pcm_prepare DIAG shows:
```
dac2port=0x7 ASI=0xf s05=1(ex=0c) s11=1(ex=34) s0c=1 s18=1 NID02 tag=0x50 fmt=0x31
DSP DMA ACTIVE=0x00000007 CHNLSTART=0x00000007
```
- ASI = 0x0F ✅ (holds during playback)
- All 4 streams active ✅
- ACTIVE = 0x07 ✅ (forced, stays)
- CHNLSTART = 0x07 ✅
- dac2port readback = 0x07 (not 0xA1) — PARAM_GET readback bug

### 8.3 I2S Stream Descriptor

- 0xC0C = 0x03 (LVI=3, no RUN bit) — write 0x83 from driver is ignored.
  The RUN bit is controlled by the DSP firmware, not directly writable.
- The DSP firmware sets the RUN bit only when the audio pipeline is correctly configured.

### 8.4 DMA Channel Diagnostics (29 mars)

```
ch0 (HDA→DSP)  0x110F08: ADVANCES during playback  ✅ audio data enters DSP
ch1 (DSP→DAC)  0x110F18: FROZEN at 0x00010001      ❌ DSP produces no output
ch2 (DSP→I2S)  0x110F28: FROZEN at 0x00010001      ❌ DSP produces no output
DBGCTL         0x100E30: CHANGES between reads       ✅ DSP cores executing
```

**Interpretation:** The DSP receives audio, its cores run firmware code, but the
firmware's internal processing pipeline does not connect input to output buffers.

### 8.5 Stream Tag Test (29 mars — ELIMINATED)

- Injected `NID02 SET_STREAM_FORMAT=0x0031` + `SET_CONV tag=1, ch=0` via hda-verb
  during active aplay session.
- Result: ch1/ch2 DMA remained frozen.
- **Conclusion: stream tag mismatch (1 vs 5) is NOT the cause of DMA freeze.**

### 8.6 Tests Effectués — Résumé (29 mars après-midi)

| Test | DMA ch1/ch2 | Conclusion |
|------|-------------|------------|
| B2: effets pas désactivés | frozen | Effets disable n'est pas la cause |
| B3: effets FLOAT_ONE pass-through | frozen | FLOAT_ONE ne connecte pas le pipeline |
| B4: MASTERCONTROL FLOAT_ONE→EIGHT | frozen | 2-phase switch insuffisant |
| Router writes corrigés | frozen | Nécessaire mais pas suffisant |
| 0x18b008 corrigé | frozen | Nécessaire mais pas suffisant |
| Module 0x37 FLOAT_THREE | frozen | Nécessaire mais pas suffisant |
| Params 0x1D/0x1E ajoutés | frozen | Nécessaire mais pas suffisant |
| Stream tag=1 (hda-verb live) | frozen | **ÉLIMINÉ — pas la cause** |

---

## 9. Raw CORB Dump Files

| File | Location | Content |
|------|----------|---------|
| corb_t3.txt | ~/corb_t3.txt | Early HDA init (CtxHdb.sys) |
| corb_t6.txt | ~/corb_t6.txt | Post-DSP + **first playback** (most valuable) |
| corb_t10.txt | ~/corb_t10.txt | Post-DSP init (most complete boot sequence) |
| corb_t15.txt | ~/corb_t15.txt | Playback cycling |
| corb_t20.txt | ~/corb_t20.txt | Playback + SCP volumes |
| corb_t25.txt | ~/corb_t25.txt | Playback cycling |
| corb_t30.txt | ~/corb_t30.txt | Playback + volume changes |
| corb_t_final.txt | ~/corb_t_final.txt | Steady-state playback |
| **corb_windows_boot.txt** | ~/corb_windows_boot.txt | **Windows boot state — modules 0x95/0x80/0x47** |
| corb_sbx_t5→t60 | ~/corb_sbx_t*.txt | 11 SBX boot dumps |
| corb_before_switch.txt | ~/corb_before_switch.txt | SBX steady state baseline |
| corb_after_direct.txt | ~/corb_after_direct.txt | After SBX→Direct switch |
| corb_after_sbx.txt | ~/corb_after_sbx.txt | After Direct→SBX switch |
| corb_during_play_26mars.txt | ~/corb_during_play_26mars.txt | Full playback cycle decoded |
| corb_before_play_26mars.txt | ~/corb_before_play_26mars.txt | Pre-playback SCP sequence |
| rirb_windows_boot.txt | ~/rirb_windows_boot.txt | RIRB responses (all 0x0) |

---

## 10. References

- CORB boot dumps (22 mars): `~/ae9_build/docs/corb_boot_1.txt` to `corb_boot_5.txt`
- CORB playback dumps (26 mars): `~/ae9_build/docs/corb_during_play_26mars.txt`
- VFIO playback trace (26 mars): `~/ae9_build/docs/ae9_vfio_playback_26mars.log`
- VFIO boot trace (25 mars): `~/ae9_build/docs/ae9_vfio_boot_25mars.log`
- CORB decoder script: `~/decode_final.py`
- Driver source: `~/ae9_build/build/ca0132.c`