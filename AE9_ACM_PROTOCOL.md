# Sound Blaster AE-9 — ACM Protocol Documentation

## Discovery Date
2026-02-28 (initial), updated 2026-02-28 (evening session)

## Background

The Creative Sound Blaster AE-9 (PCI ID 1102:0010, SSID 1102:0071) contains
two CA0132 HDA codecs on the same PCI device:

| Codec | HDA Address | SSID       | Role                        |
|-------|-------------|------------|-----------------------------|
| D1    | addr=1      | 0x11020071 | Main CA0132 DSP codec       |
| D2    | addr=2      | 0x11020072 | Secondary codec (unused?)   |

The ACM (Audio Control Module) is the external breakout box that provides the
AE-9's premium analog outputs (headphone amp, DAC, volume knob, etc.).

## What We Got Wrong Initially

### Wrong assumption #1: MMIO I2C registers

Early reverse engineering assumed the ACM was controlled via MMIO registers
at offsets 0xC00-0xC0C within CA0132's BAR2 (mapped as `spec->mem_base`).

**This was completely wrong.**

- BAR2+0xC00 (CMD), BAR2+0xC04 (DATA), BAR2+0xC08 (FIFO), BAR2+0xC0C (STATUS)
  are unrelated to ACM communication
- Writing to STATUS (0xC0C) or CMD (0xC00) via devmem2 **crashes the PCI
  device** and requires a full reboot
- `writel()` via `pci_iomap` (inside the kernel driver) does not crash the
  device, but the writes are silently ignored — the ACM never receives them
- The AE-5 table (`ca0113_mmio_init_data_ae5`) writes to these registers as
  part of its own init — these writes configure the AE-5 chip state but have
  no effect on AE-9 ACM communication

### Wrong assumption #2: ACM is on codec D2

Initial testing with `hda-verb` on D2 appeared to show ACM responses.
**This was incorrect.** D2 does not support vendor verbs at all.

- D2 responds to basic HDA verbs (vendor ID = `0x11020011`) but returns
  `0xbad0add` for all vendor-specific verbs (0x707, 0xf03, 0xf07)
- This remains true even after codec reset (`0x7ff`) and CT extensions
  enable (`0x70E 0x01`)
- The driver skips D2 at probe: `if (codec->addr >= 2) return -ENODEV`
- D2 likely has **no role** in ACM communication

## The Real Protocol

ACM communication uses **HDA vendor verbs** on **codec D1, NID 0x15**.

The verb `VENDOR_CHIPIO_8051_DATA_WRITE` (0x707) is the data channel.
This is the **same verb** the existing CA0132 driver already uses in
`ca0132_init_verbs0[]` for DSP configuration.

### Key Verbs (on D1, NID 0x15)

| Verb  | Kernel define                       | Direction | Description                    |
|-------|-------------------------------------|-----------|--------------------------------|
| 0x707 | VENDOR_CHIPIO_8051_DATA_WRITE       | WRITE     | Send one byte to ACM           |
| 0xf07 | VENDOR_CHIPIO_8051_DATA_READ        | READ      | Read ACM response byte         |
| 0xf08 | VENDOR_CHIPIO_8051_PMEM_READ        | READ      | Mirror of 0xf07 (same value)   |

### Protocol Behavior

The protocol is **full-duplex SPI-like**: every byte written via `0x707`
produces an immediate response readable via `0xf07`.

### Verified Handshake (experimental, 2026-02-28)

Tested via `hda-verb /dev/snd/hwC0D1 0x15`:

```
=== Reset {0x81, 0x00} ===
sent=0x81 → f07=0x41
sent=0x00 → f07=0x14

=== Handshake forward {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31} ===
sent=0x54 → f07=0xB2
sent=0x04 → f07=0x41
sent=0x41 → f07=0xBC
sent=0x63 → f07=0x42
sent=0x6d → f07=0x7E
sent=0x31 → f07=0x3C

=== Handshake reverse {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41} ===
sent=0x54 → f07=0x7A
sent=0x04 → f07=0x14
sent=0x31 → f07=0xD1
sent=0x6d → f07=0x7E
sent=0x63 → f07=0x00  ← ACM stops responding here via hda-verb
sent=0x41 → f07=0x00
```

**Note**: Response values vary between boots (likely crypto/session state).
The ACM stops responding mid-sequence when using hda-verb because the
tool is too slow (~50-100ms per command due to fork/exec). The kernel
driver sends verbs in ~1µs, which should respect the protocol's timing
requirements.

### Observed Command Sequences (from VFIO capture)

```
reset:          {0x81, 0x00}
handshake_fwd:  {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}
handshake_rev:  {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41}
cfg:            {0xd5, 0x03, 0x00, 0x20, 0x04}
stchk:          {0x54, 0x04, 0x11, 0x11, 0x11, 0x11}
key:            {0x55, 0x07, 0x00, 0x20, 0x04, 0xde, 0xc0, 0xad, 0xde}
gpio1:          {0x03, 0x03, 0x05, 0x03, 0x03}
sr48:           {0x32, 0x03, 0x02, 0xb8, 0x0b}
vol:            {0x43, 0x04, 0x64, 0x00, 0xf4, 0x01}
sr96:           {0x32, 0x03, 0x01, 0x88, 0x13}
ch:             {0x05, 0x03, 0x02, 0x01, 0x00}
unmute1:        {0x22, 0x02, 0x01, 0x00}
mute2:          {0x22, 0x02, 0x02, 0x01}
gpio2:          {0x03, 0x03, 0x02, 0x00, 0x40}
name:           {0x11, 0x09, 0x41, 0x45, 0x2d, 0x39, 0x00, ...}
pwr:            {0x21, 0x03, 0x02, 0x00, 0x00}
out1:           {0x83, 0x01, 0x02}
out2:           {0x83, 0x01, 0x07}
query:          {0xc2, 0x00}
insel:          {0x85, 0x01, 0x02}
dac1:           {0xb1, 0x01, 0x01}
dac2:           {0xb1, 0x01, 0x02}
dac3:           {0xb1, 0x01, 0x03}
```

### HDA Device Path

- Device: `/dev/snd/hwC0D1` (NOT hwC0D2)
- NID: `0x15`
- Tool: `hda-verb /dev/snd/hwC0D1 0x15 0x707 <byte>`

## GPIO Requirements

From the Creative INF (`CtxHda.inf`) and confirmed in AE-5 driver code:

| GPIO Pin | INF Name                  | Function                    |
|----------|---------------------------|-----------------------------|
| GPIO 5   | ExternalDACReset_Pin      | DAC power (true = ON)       |
| GPIO 4   | HPAMP_SHDNPin             | Headphone amp (true = ON)   |
| GPIO 1   | ExternalDAC_192KSR_SelPin | Sample rate selection        |

The AE-5 driver activates these in `ae5_setup_defaults()`:
```c
ca0113_mmio_gpio_set(codec, 5, false);   /* Reset DAC */
ca0113_mmio_gpio_set(codec, 4, true);    /* HP amp ON */
ca0113_mmio_gpio_set(codec, 5, true);    /* DAC power ON */
```

**`ae9_setup_defaults()` calls `ae7_setup_defaults()` which only sets
GPIO 0 and 1. GPIO 4 and 5 are NEVER activated for QUIRK_AE9.**
This must be fixed.

**Test result**: GPIO 4+5 alone (without ACM init) do NOT power on the DAC.
Both GPIO activation AND ACM init via HDA verbs are likely required.

## Critical Warning: Verb 0x707 is Shared

`VENDOR_CHIPIO_8051_DATA_WRITE` (0x707) is used by the CA0132 driver for
**two completely different purposes**:

1. **DSP 8051 microcontroller communication** — used throughout the driver
   for DSP configuration (init_verbs0, init_verbs1, chipio functions)
2. **ACM communication** — our discovery for the AE-9 breakout box

Sending ACM sequences while the DSP is still being configured **crashes
the codec probe**:
```
snd_hda_intel: Codec #1 probe error; disabling it...
```

**The ACM init MUST happen AFTER the DSP is fully initialized.**
The correct location is inside `ae9_setup_defaults()`, which is called
after `ca0132_download_dsp()` completes.

However, even at that point there may be conflicts with other 0x707 verbs.
A mutex or careful sequencing may be needed.

## MMIO Register Map (BAR2, spec->mem_base)

Physical BAR2 address (this system): `0xFC504000`

### Registers used by the driver

| Offset | Purpose              | Notes                          |
|--------|----------------------|--------------------------------|
| 0x01c  | PLL/clock control    | Written 0x00880680             |
| 0x20c  | DSP command register | AE-9 uses 0x00800001           |
| 0x204  | DSP status           | Read during init               |
| 0x320  | GPIO control         | Used by ca0113_mmio_gpio_set() |
| 0x800  | GPIO control         | Written during AE5 init        |
| 0x804  | GPIO data            | Written during AE5 init        |
| 0x830  | Analog control       | Written during AE5 init        |
| 0x86c  | Analog status        | Written during AE5 init        |

### Registers NOT to write on AE-9

| Offset | Label              | Read value | Write behavior                |
|--------|--------------------|------------|-------------------------------|
| 0xC00  | (not I2C CMD)      | 0x00       | devmem2: crashes PCI bus      |
| 0xC04  | (not I2C DATA)     | —          | devmem2: crashes PCI bus      |
| 0xC08  | (not I2C FIFO)     | 0x01       | devmem2: crashes PCI bus      |
| 0xC0C  | (not I2C STATUS)   | 0x03*      | devmem2: crashes PCI bus      |

*STATUS reads 0x03 after driver loads because `ca0132_mmio_init_ae5()`
writes 0x03 to it via the AE5 init table (indices 27-29). This is a
written value, not a hardware response.

## Codec D2 Status

| Test | Result |
|------|--------|
| Vendor ID (0xf00) | 0x11020011 (CA0132) ✓ |
| Subsystem ID (0xf02) | 0x00000000 (not configured) |
| Vendor verbs (0x707, 0xf03, 0xf07) | 0xbad0add (not supported) |
| After codec reset + CT enable | Still 0xbad0add |
| Driver behavior | Skipped at probe (`addr >= 2`) |

D2 appears to be a secondary codec that is not initialized and does not
participate in ACM communication.

## Methods Tested and Results

| Method | Result | Notes |
|--------|--------|-------|
| writel on BAR2 I2C regs (kernel) | ❌ Fail | Writes accepted but ignored, STATUS stuck at 0x03 |
| devmem2 write on 0xC00-0xC0C | ❌ PCI crash | Device dies, requires reboot |
| hda-verb D2 NID 0x15 verb 0x707 | ❌ 0xbad0add | D2 does not support vendor verbs |
| hda-verb D1 NID 0x15 verb 0x707 | ✅ ACM responds | Partial sequence works, timing-sensitive |
| ACM init in driver via 0x707 | ❌ Probe error | Conflicts with DSP init verbs |
| GPIO 4+5 only (no ACM) | ❌ DAC stays off | Necessary but insufficient |

## Next Steps

1. **Fix ACM init timing** — ensure no conflict with DSP 0x707 verbs
2. **Combine GPIO 4+5 + ACM init** — both are likely needed to power on DAC
3. **Consider delayed workqueue** — `schedule_delayed_work()` to run ACM
   init after all DSP verbs are complete
4. **Test from kernel at correct timing** — the driver sends verbs much
   faster than hda-verb, which should fix the timeout issue seen in shell

## References

- Connor McAdams AE-5/AE-7 driver (mainlined Linux 5.10)
- ae9_init_unique_transactions.txt (VFIO capture, partially misleading)
- Creative CtxHda.inf (GPIO pin assignments)
- Linux kernel bugzilla (AE-9 discussion)
- This reverse engineering project (February 2026)
