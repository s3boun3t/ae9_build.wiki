# AE-9 ACM Protocol — Complete Documentation

> **Last updated:** 2026-03-01  
> **Status:** ACM protocol confirmed, D2 reprobe via `snd_hda_codec_new` pending implementation

---

## Table of Contents

1. [Hardware Architecture](#1-hardware-architecture)
2. [Discovery History](#2-discovery-history)
3. [The D2 Probe Problem](#3-the-d2-probe-problem)
4. [ACM Communication Protocol](#4-acm-communication-protocol)
5. [Full Init Sequence](#5-full-init-sequence)
6. [Driver Implementation Status](#6-driver-implementation-status)
7. [Next Steps](#7-next-steps)

---

## 1. Hardware Architecture

The Sound Blaster AE-9 exposes **two simultaneous CA0132 codecs** on the same HDA bus:

```
HDA Controller (snd_hda_intel, PCI 0000:25:00.0)
│
├── D1  addr=1  SSID=1102:0071  /dev/snd/hwC0D1
│   ├── Primary CA0132 codec (DSP, EQ, effects)
│   ├── NID 0x15 : WIDGET_CHIP_CTRL — DSP 8051 command interface
│   │             verb 0x707 = write to DSP (shared with ACM channel!)
│   └── BAR2 MMIO GPIO (0x320 / 0x800)
│         GPIO 4 = HPAMP_SHDNPin      (headphone amp power)
│         GPIO 5 = ExternalDACReset_Pin (DAC board power)
│
└── D2  addr=2  SSID=1102:0072  /dev/snd/hwC0D2  (when accessible)
    └── ACM board codec (external DAC breakout box)
        └── NID 0x15 : ACM communication interface
              verb 0x707 → write byte to ACM  (WRITE)
              verb 0xf07 → read ACM response  (READ, full-duplex)
              verb 0xf03 → read ACM status    (0x83 = ready)
```

### Why two codecs?

The AE-9's external DAC board (ACM — Audio Control Module) contains its own
CA0132 chip acting as a bridge between the HDA bus and the DAC hardware.
D2 is the firmware interface to this board. All DAC routing, sample rate
configuration, volume and output selection go through D2 NID 0x15.

---

## 2. Discovery History

### What we got wrong initially

Early attempts assumed the ACM communicated via **MMIO registers at BAR2
offsets 0xC00–0xC0C** (I2C-like interface). This was wrong and caused:
- PCI crashes when writing to 0xC0C (STATUS register, read-only on AE-9)
- No ACM response whatsoever

The MMIO BAR2 on the AE-9 is used **only** for:
- GPIO control: `0x320` / `0x800`
- MMIO init sequence: `0x01c` / `0x20c` (value `0x00880480`, not `0x00880680` like AE-5)

### The breakthrough (2026-02-28)

Testing with `hda-verb` on `/dev/snd/hwC0D2` revealed the real protocol:

```bash
# D2 NID 0x15 returns 0x83 = ACM ready (after DSP init on D1)
sudo hda-verb /dev/snd/hwC0D2 0x15 0xf03 0x00
# value = 0x83

# Sending bytes via 0x707 produces immediate responses via 0xf07
sudo hda-verb /dev/snd/hwC0D2 0x15 0x707 0x54
sudo hda-verb /dev/snd/hwC0D2 0x15 0xf07 0x00
# value = 0x90   ← ACM responded!
```

**Conclusion:** The ACM communicates entirely via **HDA vendor verbs on D2
NID 0x15**. No MMIO, no I2C, no USB. Pure HDA.

---

## 3. The D2 Probe Problem

### Root cause

The HDA controller enumerates all codecs at boot before any codec driver
loads. D2 requires D1's DSP to be running before it responds to HDA commands.
At boot, D1's DSP is not yet loaded → D2 times out → controller marks it
as failed:

```
[  6.594s] snd_hda_intel 0000:25:00.0: Codec #2 probe error; disabling it...
[  6.618s] snd_hda_codec_ca0132: loading out-of-tree module...
[  7.335s] ca0132 DSP downloaded and running
```

D2 is disabled **24ms before our driver even loads**, and **1.7 seconds
before the DSP is running**.

### Consequences

- No `hdaudioC0D2` device in `/sys/bus/hdaudio/devices/`
- No `/dev/snd/hwC0D2` hwdep node
- No `struct hda_codec` for D2 in `codec->bus->core.codec_list`
- `snd_hdac_bus_exec_verb_unlocked(bus, 2, cmd, &res)` returns 0x00 silently

### What does NOT work

| Approach | Why it fails |
|----------|-------------|
| `return -ENODEV` for D2 in probe | Hands D2 to `snd_hda_codec_generic` → bus spam |
| `snd_hda_codec_read/write(d2, ...)` | No `struct hda_codec` for D2 |
| `snd_hdac_bus_exec_verb_unlocked(bus, 2, ...)` | D2 disabled, verbs never reach hardware |
| `snd_hda_intel.probe_only=1` kernel param | Works but requires grub edit, not mainlinable |
| Walking `codec_list` to find D2 | D2 not in list |

### The correct mainlinable solution

Use `snd_hda_codec_new()` (exported as `EXPORT_SYMBOL_GPL`, confirmed in
`Module.symvers` for kernel 6.17.0-14-generic) from within our driver,
**after the DSP is running**, to force-create a `struct hda_codec` for D2:

```c
/* After ca0132_download_dsp() succeeds, in delayed_work: */
struct hda_codec *d2;
int err = snd_hda_codec_new(codec->bus, codec->bus->card, 2, &d2);
if (!err)
    snd_hda_codec_write(d2, AE9_ACM_NID, 0, AE9_ACM_VERB_WRITE, byte);
```

This is the standard kernel mechanism for late-appearing codecs and is
appropriate for mainline submission.

---

## 4. ACM Communication Protocol

### Verb map (D2, NID 0x15)

| Verb    | Direction | Meaning |
|---------|-----------|---------|
| `0x707` | WRITE     | Send one byte to ACM |
| `0xf07` | READ      | Read ACM response byte (call after each 0x707) |
| `0xf03` | READ      | ACM general status |
| `0xf08` | READ      | Mirror of 0xf07 in some states |

### Status values

| Value  | Meaning |
|--------|---------|
| `0x00` | ACM not initialized (before init sequence) |
| `0x33` | Partial init (DSP running but ACM init incomplete) |
| `0x83` | ACM ready and operational |

### Protocol characteristics

- **Full-duplex SPI-like**: every byte written via `0x707` produces an
  immediate response readable via `0xf07`
- **No explicit flow control**: send next byte immediately after reading response
- **Stateful**: sequences must be sent in order; partial sequences leave ACM
  in undefined state
- **Status persistent**: `0xf03` stays at `0x83` throughout normal operation

### Critical timing constraint

ACM init **must happen after** `ca0132_download_dsp()` completes. The verb
`0x707` is shared between the DSP 8051 interface (on D1 NID 0x15) and the ACM
interface (on D2 NID 0x15). Sending ACM verbs during DSP init causes probe
error spam:

```
out of range cmd 1:15:707:xxxxxxxx
```

**Recommended:** schedule ACM init via `schedule_delayed_work()` with a 5-second
delay after DSP boot confirmation.

---

## 5. Full Init Sequence

Derived from Windows USB protocol capture, confirmed working via `hda-verb`
testing on real hardware (2026-02-28).

All bytes sent via verb `0x707` on **D2 NID 0x15**. Read response via `0xf07`
after each byte (responses not shown here for brevity).

```c
/* Phase 1: Reset ACM */
{0x81, 0x00}
/* delay 2ms */

/* Phase 2: Handshake + config + encryption key */
hs_fwd: {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}
hs_rev: {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41}
cfg:    {0xd5, 0x03, 0x00, 0x20, 0x04}
stchk:  {0x54, 0x04, 0x11, 0x11, 0x11, 0x11}
hs_fwd: {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}
hs_rev: {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41}
key:    {0x55, 0x07, 0x00, 0x20, 0x04, 0xde, 0xc0, 0xad, 0xde}
stchk:  {0x54, 0x04, 0x11, 0x11, 0x11, 0x11}
/* delay 5-10ms */

/* Phase 3: Audio routing config */
gpio1:  {0x03, 0x03, 0x05, 0x03, 0x03}
sr48:   {0x32, 0x03, 0x02, 0xb8, 0x0b}   /* 48 kHz */
vol:    {0x43, 0x04, 0x64, 0x00, 0xf4, 0x01}
sr96:   {0x32, 0x03, 0x01, 0x88, 0x13}   /* 96 kHz */
ch:     {0x05, 0x03, 0x02, 0x01, 0x00}
unmute: {0x22, 0x02, 0x01, 0x00}
mute2:  {0x22, 0x02, 0x02, 0x01}
gpio2:  {0x03, 0x03, 0x02, 0x00, 0x40}

/* Phase 4: Identification + output routing */
name:   {0x11, 0x09, 0x41, 0x45, 0x2d, 0x39, 0x00, 0x00, 0x00, 0x00, 0x00}
pwr:    {0x21, 0x03, 0x02, 0x00, 0x00}
out1:   {0x83, 0x01, 0x02}
out2:   {0x83, 0x01, 0x07}
reset:  {0x81, 0x00}
/* delay 2ms */
hs_fwd, hs_rev, cfg, stchk
query:  {0xc2, 0x00}
insel:  {0x85, 0x01, 0x02}
dac1:   {0xb1, 0x01, 0x01}
dac2:   {0xb1, 0x01, 0x02}
dac3:   {0xb1, 0x01, 0x03}
```

### Expected responses during hs_fwd (confirmed on hardware)

```
sent=0x54 → f07=0x90
sent=0x04 → f07=0xd1
sent=0x41 → f07=0xae
sent=0x63 → f07=0x02
sent=0x6d → f07=0xf6
sent=0x31 → f07=0x22
```

After full init: `0xf03 = 0x83` ✅

---

## 6. Driver Implementation Status

### Working ✅

- D1 DSP download and boot (`ca0132 DSP downloaded and running`)
- GPIO 4+5 activation via BAR2 MMIO (DAC power + HP amp)
- MMIO init with AE-9-specific value `0x00880480` (vs `0x00880680` on AE-5)
- PLL: `chipio_8051_write_pll_pmu(codec, 0x44, 0xc8)`
- `delayed_work` fires correctly 5s after GPIO activation
- Boot stable and fast (~7s to desktop), no bus spam
- Stub probe for D2 prevents `snd_hda_codec_generic` from polluting the bus
- Audio outputs visible in PulseAudio/PipeWire

### Blocked ❌

- ACM init: D2 unreachable (disabled by HDA controller before driver loads)
- DAC board: screen off, relay never fires, no audio through external DAC

### Boot timeline (current state)

```
t=6.594s  HDA controller: "Codec #2 probe error; disabling it"
t=6.618s  ca0132 module loads
t=6.699s  ca0132_codec_probe(D1) → full AE-9 init path
t=6.699s  ca0132_codec_probe(D2) → stub (spec=NULL, return 0)
t=7.335s  DSP downloaded and running
t=7.335s  ae9_setup_defaults() → GPIO 4+5 set
t=8.825s  schedule_delayed_work(&ae9_acm_work, 5s)
t=14.18s  ae9_acm_delayed() fires
t=14.23s  ae9_acm_init() → FAILS (D2 disabled, verbs return 0x00)
```

---

## 7. Next Steps

### Implement D2 reprobe via `snd_hda_codec_new()`

`snd_hda_codec_new` is exported (`EXPORT_SYMBOL_GPL`) and available in
kernel 6.17. The plan for `ae9_acm_init()`:

```c
static int ae9_acm_init(struct hda_codec *codec)
{
    struct hda_codec *d2 = NULL;
    int err;

    /* Re-create D2 codec struct — it was disabled at boot because
     * the DSP was not yet running during initial codec enumeration.
     * Now that DSP is up, D2 will respond correctly. */
    err = snd_hda_codec_new(codec->bus, codec->bus->card, 2, &d2);
    if (err < 0) {
        codec_warn(codec, "AE-9: failed to create D2 codec: %d\n", err);
        return err;
    }

    /* Verify ACM is alive */
    status = snd_hda_codec_read(d2, AE9_ACM_NID, 0,
                                AE9_ACM_VERB_STATUS, 0);
    /* ... send full init sequence ... */
}
```

### Mainline submission checklist

- [ ] Implement D2 reprobe via `snd_hda_codec_new()`
- [ ] Confirm `0xf03 = 0x83` after ACM init
- [ ] Confirm DAC board powers on (screen + relay)
- [ ] Confirm audio output through external DAC
- [ ] Test no regression on AE-5, AE-7, ZxR, SBZ
- [ ] Replace debug `pr_err` / `codec_info` with `codec_dbg`
- [ ] Write commit messages per kernel contribution guidelines
- [ ] Submit to `alsa-devel` mailing list

### References

- Connor McAdams (Conmanx360) patches 0001–0010 — AE-5/AE-7 support, mainlined Linux 5.10
- `oem19.inf` — Creative official INF, GPIO pin assignments
- `ae9_init_unique_transactions.txt` — Windows init sequence reference
- `ae9_analysis_report.txt` — Full protocol analysis (849 KB)