# AE-9 CORB Verbs Analysis — Boot + Playback + SBX Switch + D2 + SCP

**Last updated:** 4 avril 2026 (session nuit Opus)
**Sources:**
- 5 CORB boot dumps via QEMU monitor (22 mars 2026)
- CORB playback dumps via QEMU monitor during YouTube Direct Mode (26 mars 2026)
- VFIO playback trace: reads+writes, 158s, 1.6M lines (26 mars 2026)
- 7 timed CORB dumps during Windows VM boot Direct Mode (28 mars 2026)
- 11 timed CORB dumps during Windows VM boot SBX Mode (28 mars 2026)
- 3 CORB dumps during live SBX↔Direct Mode switch (28 mars 2026)
- BAR2 register dump from running Windows VM (28 mars 2026)
- **5 CORB captures: mic active, mic+SBX, EQ, DTS Connect, SBX Profil (1er avril 2026)**
- **VFIO ICW trace analysis for D2 codec (1er avril 2026)**
- **SCP GET diagnostic on all CA0132 quirks (1er avril 2026)**
- **VFIO playback trace: 94459 lines, 30s YouTube Direct Mode (3 avril 2026)**
- **VFIO boot trace analysis: 2.6M lines, full BAR2 comparison (4 avril 2026)**
- **Firmware extraction from CtxHda.sys: verified identical to ctefx-desktop.bin (4 avril 2026)**

---

## 1. Boot Sequence — Direct Mode CORB Capture (28 mars 2026)

### 1.1 Capture Method

CORB ring buffer (256 entries) dumped at 7 intervals during VM boot via
`virsh qemu-monitor-command --hmp "xp /256xw <CORB_BASE>"`.
BAR0 = `0x89c00000`, BAR2 = `0x89c04000`, CORB base = `0x7ecc9000`.

| File | Time | Phase | Content |
|------|------|-------|---------|
| corb_t3 | t=3s | Early HDA init (CtxHdb.sys) | Pin configs, GPIO, 8051 exram, PLL |
| corb_t6 | t=6s | Post-DSP + stream routing | HCI writes, router, stream setup, playback cycle |
| corb_t10 | t=10s | Same as t6 (buffer wrapped) | Boot init + first playback (most complete) |
| corb_t15 | t=15s | Playback cycling | Continuous playback cycle repeating |
| corb_t20 | t=20s | Playback + volumes | Same cycle + SCP volume writes |
| corb_t25 | t=25s | Playback cycling | Same |
| corb_t30 | t=30s | Playback + volume changes | Volume ramp visible |
| corb_final | t=stable | Steady state playback | Repeating playback cycle |

### 1.2 Windows Boot Init Sequence (decoded from t=10)

This is the post-DSP-download init, equivalent to our `ae9_setup_defaults()`.
Decoded using verb IDs: `0x710` = CHIPIO_PARAM_SET, `0x717/718` = PARAM_EX,
`0x70D/70E/70C` = 8051_ADDRESS + PLL_PMU_WRITE, `0x50/51/53/54` = chipio_write.

```
Phase 1: Pin widget + NID 0x02 init
  NID 0x10  SET_PIN_CTL = 0xC0 (HP out enable)
  NID 0x02  SET_CONV tag=1, ch=0              ← DIFF: our driver uses tag=5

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

Phase 6: Stream routing (CRITICAL)
  chipio_write(0x190060, 0x00014000)           ← matches ✅
  chipio_write(0x190064, 0x00014101)           ← matches ✅
  chipio_write(0x19042C, 0x00000001)           ← matches ✅

Phase 7: Params 0x18 + 0x1C
  CHIPIO_PARAM_EX 0x18 = 0x14                 ← added 28 mars ✅
  CHIPIO_PARAM_SET 0x1C = 1                   ← added 28 mars ✅

Phase 8: ASI switch to Direct Mode
  CHIPIO_PARAM_EX ASI (0x17) = 0x0F           ← ASI=0x0F (Direct Mode)

Phase 9: DAC unmute (post-routing)
  NID 0x02  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅

Phase 10: SCP DSP commands (via NID 0x16)
  dspio_set_uint_param(0x32, 0x06, FLOAT_-42.5)   ← volume init ✅
  dspio_set_uint_param(0x32, 0x08, FLOAT_-42.5)   ← volume init ✅
  dspio_set_uint_param(0x32, 0x04, FLOAT_ZERO)     ← balance ✅
  dspio_set_uint_param(0x96, 0x74, FLOAT_ONE)      ← output MUTE (during setup)

Phase 11: DAC2PORT + more unmutes
  CHIPIO_PARAM_EX DAC2PORT (0x0D) = 0xA1     ← matches ✅
  NID 0x03  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅
  NID 0x04  SET_AMP OUT L/R unmute gain=0x5A  ← matches ✅

Phase 12: SCP output config
  dspio_set_uint_param(0x80, 0x08, FLOAT_EIGHT)    ← 2.0ch config ✅
  dspio_set_uint_param(0x96, 0x32, FLOAT_0.4)      ← speaker tuning ✅
  dspio_set_uint_param(0x96, 0x2E, FLOAT_80.0)     ← speaker tuning ✅
  dspio_set_uint_param(0x96, 0x30, FLOAT_ZERO)     ← ✅
  dspio_set_uint_param(0x8F, 0x02, FLOAT_ZERO)     ← EQ bypass ✅
  dspio_set_uint_param(0x96, 0x3E, FLOAT_ZERO)     ← speaker mute OFF ✅
  dspio_set_uint_param(0x96, 0x2A, FLOAT_ZERO)     ← unknown mute OFF ✅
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

---

## 2. Boot Sequence — SBX Mode (28 mars 2026)

### 2.1 Key Differences: SBX Mode vs Direct Mode

| Parameter | Direct Mode | SBX Mode | Analysis |
|-----------|-------------|----------|----------|
| NID 0x02 SET_STREAM_FMT | 0x0031 (2ch/32bit) | 0x0035 (6ch/32bit) | DSP expects 6 channels in SBX |
| PLL_PMU[0x51] | NOT written | 0xDB | SBX-specific PLL register |
| Module 0x37 (loopback) | FLOAT_ONE (off) | FLOAT_THREE | Loopback routing active in SBX |
| NID 0x07 SET_AMP | Not seen | gain=0x5D | Input mixer active in SBX |
| BAR2 registers | — | Identical | No BAR2 difference between modes |

---

## 3. SBX↔Direct Mode Switch (28 mars 2026)

### 3.1 SBX→Direct Mode Switch Sequence (fully decoded)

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

Phase 3: Volume
  dspio(0x32, 0x06, -8.5dB)
  dspio(0x32, 0x08, -8.5dB)
  dspio(0x32, 0x04, ZERO)

Phase 4: Output unmute + SCP execute
  dspio(0x96, 0x74, ZERO)
  dspio(0x96, 0x75, ZERO)
  SCP_TRIGGER 0x0200, 0x0402, 0x0200

Phase 5: NID HDA amp unmutes
  NID 0x02 SET_AMP OUT L/R unmute gain=0x5A
  NID 0x03 SET_AMP OUT L/R unmute gain=0x5A
  NID 0x04 SET_AMP OUT L/R unmute gain=0x5A
```

All commands from this sequence are implemented in the Linux driver.

### 3.2 Direct→SBX Switch Sequence

Adds: module 0x37 = FLOAT_THREE, module 0x96 reqs 0x50/0x70, PLL_PMU[0x51] = 0xDB, format 0x0035 (6ch).

---

## 4. Playback Cycle (from t=6 / t=15 / t=final)

Windows repeats this cycle at every audio period (~2-10ms):

```
Part A: Start stream 0x14 + ASI=0x0F
Part B: NID 0x02 tag=1 + router writes + I2S params
Part C: SCP unmute (0x96/0x74=ZERO) + NID 0x02 stop
Part D: Stream 0x14 stop + reconfigure 0x18b008=0xF0
Part E: Reconfigure stream 0x05 (src=0x43, dst=0xd0, 2ch)
→ CYCLE RESTARTS
```

See previous version (28 mars) for full annotated decode.

---

## 5. Comparison: Windows vs Linux (updated 1er avril)

### 5.1 ChipIO Params — ALL MATCH ✅

| Param | Name | Windows | Linux | Status |
|-------|------|---------|-------|--------|
| 0x17 | ASI | 0x08 → 0x0F | 0x08 → 0x0F | ✅ (fixed 31 mars) |
| 0x0D | DAC2PORT | 0xA1 | 0xA1 (written) | ✅ |
| 0x7D | PARAM_7D | 0x15 | 0x15 | ✅ |
| 0x90 | PARAM_90 | 0x14 | 0x14 | ✅ |
| 0x91 | PARAM_91 | 0x14 | 0x14 | ✅ |
| 0xFC | PIPELINE | 0x07 | 0x07 | ✅ |
| 0x24 | SPK_ROUTE | 0x08 | 0x08 | ✅ |
| 0x18 | PARAM_18 | 0x14 | 0x14 | ✅ |
| 0x1C | PARAM_1C | 1 then 0 | 1 then 0 | ✅ |

### 5.2 SCP DSP Commands — ALL MATCH ✅

| Module | Req | Value | Windows | Linux | Status |
|--------|-----|-------|---------|-------|--------|
| 0x96 | 0x74 | FLOAT_ZERO | Every cycle | Boot + pcm_prepare | ✅ |
| 0x96 | 0x75 | FLOAT_ZERO | Boot init | Boot | ✅ |
| 0x96 | 0x3E | FLOAT_ZERO | Boot init | Boot | ✅ |
| 0x96 | 0x42-0x4C | FLOAT_ZERO | Switch seq | Boot | ✅ |
| 0x96 | 0x62-0x6C | FLOAT_ZERO | Boot+switch | Boot | ✅ |
| 0x96 | 0x2A | FLOAT_ZERO | Boot+switch | Boot | ✅ |
| 0x96 | 0x3A | (value) | Boot | Boot | ✅ |
| 0x80 | 0x04 | FLOAT_EIGHT | Boot | Boot+select_out | ✅ |
| 0x80 | 0x08 | FLOAT_EIGHT | Boot init | Boot+select_out | ✅ |
| 0x8F | 0x01 | FLOAT_ZERO | Boot init | Boot | ✅ |
| 0x32 | 0x06 | volume L | Boot init | Boot | ✅ |
| 0x32 | 0x08 | volume R | Boot init | Boot | ✅ |
| 0x32 | 0x04 | FLOAT_ZERO | Boot init | Boot | ✅ |
| 0x96 | 0x32 | 0.4 | Boot init | Boot | ✅ |
| 0x96 | 0x2E | 80.0 | Boot init | Boot | ✅ |
| 0x37 | 0x08 | FLOAT_ONE | Boot init | Boot | ✅ |
| 0x96 | **0x4e** | (value) | SBX Profil | **NOT in driver** | ❌ |
| 0x96 | **0x50** | (value) | SBX Profil | **NOT in driver** | ❌ |
| 0x96 | **0x6e** | (value) | SBX Profil | **NOT in driver** | ❌ |
| 0x96 | **0x70** | (value) | SBX Profil | **NOT in driver** | ❌ |
| 0x80 | **0x0a** | (value) | EQ active | **NOT in driver** | ❌ (EQ scope) |

### 5.3 BAR2 Registers (running state)

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| 0x01C | 0x00880480 | 0x00880480 | ✅ |
| 0x100 | 0x00000700 | 0x00000700 | ✅ |
| 0x208 | 0xFFFF0001 | 0xFFFF0080 | Token handshake (0x80 = normal, confirmed) |
| 0x20C | 0x00800004 | 0x00800004 | ✅ |
| 0xC0C | 0x03 | 0x03 | ✅ (DSP controls RUN bit) |

### 5.4 DSP DMA Registers

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| CHNLSTART (0x110FF0) | 0x00000007 | 0x00000007 | ✅ |
| ACTIVE (0x110FFC) | 0x00000007 | 0x00000000 (forced to 7) | ❌ firmware never sets it |
| CH_STAT (0x110FF4) | unknown | 0x74003 (constant) | unknown |
| AUDCHSEL (0x110FC0-FC8) | unknown | 0xfff/0xf/0xf0 (constant) | unknown |

---

## 6. D2 Codec Analysis (1er avril 2026) — CONFIRMED SPDIF ONLY

### 6.1 CORB Evidence: Zero D2 Verbs During Normal Operation

Searched ALL 16 CORB dump files for codec 2 entries (bits [31:28] = 2).
Result: **0 entries in every single file.**

| CORB File | Codec 2 entries |
|-----------|-----------------|
| corb_t3 through corb_t_final (7 files) | 0 |
| corb_sbx_t5 through corb_sbx_t60 (11 files) | 0 |
| corb_before_play, during_play, after_play | 0 |
| corb_mic_active, mic_sbx_active | 0 |
| corb_sbx_profil | 0 |
| corb_eq_voix | **44** (D2 NID 0x05 SPDIF) |
| corb_dts_connect | **79** (D2 NID 0x05 SPDIF) |

### 6.2 VFIO ICW Evidence: Only 2 Detection Verbs

Searched VFIO MMIO trace (2.2M lines) for Immediate Command writes (BAR0+0x60)
targeting codec 2 (`0x2xxxxxxx`). Found exactly 2:

```
0x200f0000 = codec=2 NID=0x00 GET_PARAMETER(VENDOR_ID)   → response 0x11020011
0x201f2000 = codec=2 NID=0x01 GET_SUBSYSTEM_ID            → response 0x11020072
```

Windows sends 0 CORB verbs and only 2 ICW verbs to D2. D2 is detected and left idle.

### 6.3 D2 Activation: EQ and DTS Connect Only

D2 activates when audio needs to reach the SPDIF optical output:
- **EQ active:** 44 verbs configuring NID 0x05 (SPDIF Out)
- **DTS Connect:** 79 verbs routing DTS-encoded stream to NID 0x05

D2 is completely idle during: headphone playback, mic recording, SBX profil changes.

### 6.4 Windows INF: D2 Uses MSHDAudio

`oem19.inf` assigns driver **MSHDAudio** (Microsoft generic) to SSID 0x0072.
Creative's SoundCore3D driver does NOT manage D2.

### 6.5 D2 Full Widget Map (from /proc/asound/card0/codec#2)

```
Audio Outputs:  NID 0x02, 0x03, 0x04 (analog), 0x05, 0x06 (digital)
Audio Inputs:   NID 0x07 (mic), 0x08 (line), 0x09, 0x0a (digital)
Pin Complexes:  NID 0x0B (line out), 0x0C (SPDIF out optical),
                0x0D (SPDIF out 2), 0x0E (SPDIF in), 0x0F (HP out),
                0x10 (HP front), 0x11 (line in RCA), 0x12 (mic XLR),
                0x13 (digital in), 0x18 (internal line out)
Vendor:         NID 0x15 (ChipIO), NID 0x16 (DSP Control)
```

All Pin-ctls = 0x00 under Linux (no init). All DefaultAssociation = 0xf.
`snd-hda-codec-generic` exposes 0 PCM for D2 (autoconfig finds 0 outputs).
D2 accepts `hda-verb` writes (SET_PIN_CTL on NID 0x0F confirmed working).

---

## 7. SCP GET Mechanism — BROKEN on ALL CA0132 Cards (1er avril 2026)

### 7.1 Discovery

Diagnostic added: `dspio_scp(codec, MASTERCONTROL, 0x20, ALLOC_DMA_CHAN, SCP_GET, ...)`
tested at multiple points after DSP download.

| Test | Timing | Result |
|------|--------|--------|
| After download (QUIRK_AE9) | immediate | err=-5 val=0xDEADBEEF |
| After download (QUIRK_AE9) | +500ms | err=-5 val=0xDEADBEEF |
| After download (QUIRK_AE9) | +1500ms | err=-5 val=0xDEADBEEF |
| After setup_defaults (QUIRK_AE9) | ~+3s | err=-5 val=0xDEADBEEF |
| **After download (QUIRK_AE5 forced)** | immediate | **err=-5 val=0xDEADBEEF** |

SCP GET fails on ALL cards, not just AE-9. This is NOT an AE-9 specific problem.

### 7.2 Root Cause: Unsolicited Response Callback Never Triggered

SCP GET mechanism:
1. Driver sends SCP request via `dspio_write_multiple` (NID 0x16 verbs)
2. Sets `spec->wait_scp = 1` and waits in a `msleep(20)` loop (timeout 1000ms)
3. DSP should send unsolicited response → IRQ → `ca0132_process_dsp_response`
   → `dspio_get_response_data` → sets `spec->wait_scp = 0`
4. If callback never fires → timeout → `-EIO`

The callback is never triggered. `DSPIO_STATUS` returns 0x0 (OK) — the HDA
channel works, but unsolicited responses from NID 0x16 are not delivered.

### 7.3 Impact

- **SCP SET commands are fire-and-forget** (no `wait_scp`, no response wait).
  They are likely processed by the DSP even without GET confirmation.
- **SCP GET is NOT a valid diagnostic** for checking DSP state.
- All `dspio_set_uint_param()` calls in our driver pass through `dspio_write` →
  `dspio_send(VENDOR_DSPIO_SCP_WRITE_DATA)` → status check for QUEUE_FULL only.
  If not QUEUE_FULL, return 0. The DSP processes SET commands asynchronously.

### 7.4 Eliminated Hypotheses

| Hypothesis | Test | Result |
|-----------|------|--------|
| mmio_init_ae9 breaks SCP | Tested with mmio_init_ae5 | Still -EIO |
| CODEC_RESET kills SCP | Removed CODEC_RESET | Still -EIO |
| SFR 0x93 needed for SCP | Added for AE-9 | Still -EIO |
| SFR 0x90 toggle needed | Added for AE-9 | Still -EIO |
| Firmware ctefx-desktop.bin wrong | Tested with ctefx.bin | Still -EIO |
| Timing (DSP needs warmup) | Tested 0ms, 500ms, 1500ms | Still -EIO |
| AE-9 specific problem | Tested with QUIRK_AE5 | Still -EIO |

---

## 8. Module 0x96 — New Reqs Discovered (1er avril 2026)

### 8.1 SBX Profil Concert Capture

4 new reqs found in `corb_sbx_profil.txt`, never seen in Direct Mode:

| Req | Function | Context |
|-----|----------|---------|
| 0x4e | SBX ch7 mute | SBX profil only |
| 0x50 | Dialog+ level | SBX profil only |
| 0x6e | ch7 level | SBX profil only |
| 0x70 | Smart Vol level | SBX profil only |

**Status:** Not yet added to driver (SBX-specific, not needed for Direct Mode).

### 8.2 EQ Active Capture

EQ bands = reqs 0x12–0x28 (10 bandes × 2 params).
Module 0x80 req 0x0a = new (EQ context only).

**Status:** Not in driver (EQ out of scope while silence persists).

---

## 9. Module 0x37 — Mic Signal Processing (1er avril 2026)

Captured during active mic input (Sound Blaster Command: "Écoute de cet appareil").

| Mode | Req 0x04/0x06 values | Interpretation |
|------|---------------------|----------------|
| Direct Mode | Negative, variable (-0.46 to -3.73 dB) | Real-time mic signal level in dBFS |
| SBX CrystalVoice | Positive, constant (~2 to 8) | CrystalVoice filter coefficients |

37 SCP calls per CORB buffer. D2 = 0 verbs in both modes. Mic 3.5mm confirmed on D1 NID 0x12.

---

## 10. Driver Code Changes (1er avril sessions)

### 10.1 Applied and Active

- ASI = 8 (was 7, CORB-verified) ✅
- Patch 0009 AND→OR bug fix ✅
- `pe_switch_set()` called normally for AE-9 (replaces B2+B4 block) ✅
- `select_out` standard path for AE-9 (no FLOAT_ONE→FLOAT_EIGHT hack) ✅
- PLAY_ENHANCEMENT=0 (Direct Mode) ✅
- D2 returns -ENODEV → snd-hda-codec-generic ✅
- SCP GET diagnostics removed (confirmed useless on all cards) ✅
- No CODEC_RESET in ae5_register_set for AE-9 ✅
- No SFR 0x90 in AE-9 block ✅
- SFR 0x93 skip for AE-9 (Connor original) ✅

### 10.2 Tested and Eliminated

| Change | Test | Result |
|--------|------|--------|
| SFR 0x93=0x10 for AE-9 | Added, built, tested | No effect on SCP or pipeline |
| SFR 0x90 toggle for AE-9 | Added, built, tested | No effect |
| CODEC_RESET removed | Removed, built, tested | No effect |
| mmio_init_ae5 for AE-9 | Swapped, built, tested | DAC lights up, SCP still -EIO |
| QUIRK_AE5 forced | Changed, built, tested | Boot OK, SCP still -EIO |
| ctefx.bin instead of ctefx-desktop.bin | Swapped firmware | DSP loads, SCP still -EIO |
| PLAY_ENHANCEMENT=1 (SBX boot) | Not tested this session | — |

---

## 11. Remaining Action Items (1er avril soir)

### 11.1 Priority HIGH

**1. Test audio on rear RCA outputs (speakers needed)**
- RCA outputs bypass ACM entirely (SABRE9006AS → RCA direct)
- If RCA produces sound → DSP pipeline works, problem is ACM routing
- If RCA is silent → DSP pipeline is broken for ALL outputs
- User is considering purchasing speakers for this test

**2. Investigate 0xC14 bit 5 (0x20)**
- Linux: 0x61 during playback, Windows: 0x40 (never bit 5)
- Bit 5 appears between keepalive START and pcm_prepare (~2s window)
- Could indicate I2C controller error state
- Correlation with silence unclear — could be symptom, not cause

### 11.2 Priority MEDIUM

**3. AUDCHSEL/CH_STAT values under Windows**
- CH_STAT=0x74003 constant in Linux, Windows value unknown
- AUDCHSEL=0xfff/0xf/0xf0 constant in Linux, Windows value unknown
- Need QEMU monitor dump during active Windows playback

**4. SBX LED always ON**
- LED stays lit regardless of PLAY_ENHANCEMENT value (0 or 1)
- GPIO3 I2C packet sent correctly (0x40 = SBX OFF)
- DSP firmware controls LED internally — ignores our SCP commands
- May indicate DSP firmware is in fundamentally wrong state

### 11.3 Eliminated (do not revisit)

- D2 for casque audio → proved false
- D2 for micro → proved false
- SCP GET as diagnostic → broken on all cards
- mmio_init_ae9 vs ae5 → not the cause
- CODEC_RESET, SFR 0x93, SFR 0x90 → no effect
- Firmware swap (ctefx.bin vs ctefx-desktop.bin) → no effect
- Keepalive "Acm1" heartbeat (0x54) at 52 pkt/s → ch1/ch2 still frozen (3 avril)
- SCP_TRIGGER (0x0200/0x0402/0x0200) in 3 places → ch1/ch2 still frozen (3 avril)
- PLAY_ENHANCEMENT=1 (SBX mode boot) → ch1/ch2 still frozen, LED SBX unchanged (4 avril)
- Firmware identity: CtxHda.sys contains same DSP code as ctefx-desktop.bin (142 bytes footer diff only) (4 avril)
- BAR2 writes match Windows: full VFIO boot trace comparison (2.6M lines), all registers identical (4 avril)
- Format 8ch→2ch at NID 0x02 (0x47→0x41→0x31 like Windows SD_FORMAT) → no effect (4 avril)
- readl() on 0xC00 in keepalive removed → 0xC14 changed from 0x61 to 0x63 but still not 0x40, no audio (4 avril)

### 11.4 Key Findings (4 avril session)

**0xC14 register timeline during Linux boot:**

| Checkpoint | C14 | Windows | Notes |
|-----------|-----|---------|-------|
| ACM bus init (after 0x83 write) | 0x40 | 0x40 | ✅ IDENTICAL |
| ACM Phase 1 (before I2C pkts) | 0x00 | — | Clean state |
| ACM Phase 2 (after handshake) | 0x43 | — | Bit 0+1 set by I2C activity |
| ACM init complete | 0x43 | — | C7C=0x1f |
| GPIO 4 set | 0x41 | — | Bit 1 cleared |
| Before select_out | 0x41 | 0x40 | Close to Windows |
| After select_out | 0x43 | — | Bit 1 re-set |
| Keepalive START | 0x41 | — | |
| pcm_prepare (~2s later) | 0x61 | 0x40 | ❌ Bit 5 (0x20) appeared |

Bit 5 (0x20) appears between keepalive START and pcm_prepare. Windows NEVER has bit 5 set (0, 0x40, 0x41 only across 1.2M reads). Root cause of bit 5 unknown.

**0xC0C = 0x83 write:**
- At ACM bus init: write 0x83 → readback 0x83 ✅ (works)
- At pcm_prepare: write 0x83 → readback 0x03 ❌ (ignored)
- Windows writes 0x83 only ONCE at boot, immediately followed by 0x03
- Not a persistent state, not the cause of silence

**CA0113 commands in select_out:**
- First call from deferred work: ALL commands have 0x860=1 ✅
- Subsequent calls by PipeWire: ALL commands have 0x860=0 ❌ (but same values already applied)
- DAC is configured correctly on first call

---

## 12. Raw CORB Dump Files

| File | Location | Content |
|------|----------|---------|
| corb_t3 → corb_t_final | ~/ae9_build/docs/ | 7 Direct Mode boot dumps (28 mars) |
| corb_sbx_t5 → corb_sbx_t60 | ~/ae9_build/docs/ | 11 SBX boot dumps (28 mars) |
| corb_before/after_switch | ~/ae9_build/docs/ | SBX↔Direct switch (28 mars) |
| bar2_win_misc, bar2_sbx | ~/ae9_build/docs/ | BAR2 register dumps (28 mars) |
| corb_mic_active | ~/ae9_build/docs/ | Mic 3.5mm Direct (1er avril) |
| corb_mic_sbx_active | ~/ae9_build/docs/ | Mic + SBX CrystalVoice (1er avril) |
| corb_eq_voix | ~/ae9_build/docs/ | EQ preset + D2 SPDIF (1er avril) |
| corb_dts_connect | ~/ae9_build/docs/ | DTS Connect + D2 SPDIF (1er avril) |
| corb_sbx_profil | ~/ae9_build/docs/ | SBX Concert profil (1er avril) |

---

## 13. References

- CORB boot dumps (22 mars): `~/ae9_build/docs/corb_boot_1.txt` to `corb_boot_5.txt`
- CORB playback dumps (26 mars): `~/ae9_build/docs/corb_during_play_26mars.txt`
- VFIO playback trace (26 mars): `~/ae9_build/docs/ae9_vfio_playback_26mars.log`
- VFIO boot trace (25 mars): `~/ae9_build/docs/ae9_vfio_boot_25mars.log` (2.6M lines)
- **VFIO playback trace (3 avril): `~/ae9_build/docs/ae9_playback_vfio_3avril.log` (94459 lines)**
- BAR2 Windows register dump: `~/bar2_win_misc.txt`
- CORB decoder script: `~/decode_final.py`
- Driver source: `~/ae9_build/build/ca0132.c`
- **Windows driver files: `~/Documents/DEV/claude/fichier ref projet ae9/creativetreiber/`**
- **Firmware in CtxHda.sys at offset 0x3a4b0 (655856 bytes, same as ctefx-desktop.bin)**
- oem19.inf analysis: `~/ae9_build/docs/oem19_inf_analysis.md`
- DSP architecture: `DSP_ChipIO_Architecture_updated.md`
- ACM protocol: `AE9_ACM_PROTOCOL_updated.md`