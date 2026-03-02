# Sound Blaster AE-9 — ACM Protocol Documentation

## Discovery Date

2026-02-28 (initial discovery)
2026-03-01 (D2 architecture analysis, driver solution design)

## Background

The Creative Sound Blaster AE-9 (PCI ID 1102:0010, SSID 1102:0071) contains
two CA0132 HDA codecs on the same PCI device:

| Codec | HDA Address | SSID        | Role                           |
|-------|-------------|-------------|--------------------------------|
| D1    | addr=1      | 0x11020071  | Main CA0132 DSP codec          |
| D2    | addr=2      | 0x11020072  | Secondary codec (ACM gateway)  |

The ACM (Audio Control Module) is the external breakout box that provides the
AE-9's premium analog outputs (headphone amp, DAC, volume knob, etc.).

## What We Got Wrong Initially

### Wrong Assumption #1: MMIO I2C registers

Early reverse engineering assumed the ACM was controlled via MMIO registers
at offsets 0xC00-0xC0C within CA0132's BAR2 (mapped as `spec->mem_base`).

**This was completely wrong.**

- BAR2+0xC00 (CMD), BAR2+0xC04 (DATA), BAR2+0xC08 (FIFO), BAR2+0xC0C (STATUS)
  are unrelated to ACM communication on the AE-9
- Writing to STATUS (0xC0C) via devmem2 crashes the PCI device
- The AE-5 table (`ca0113_mmio_init_data_ae5`) writes to these registers as
  part of its own I2C init — this sequence is NOT applicable to the AE-9
- The `writel()` via `pci_iomap` does not crash the device but leaves the
  I2C bus in a corrupted state

### Wrong Assumption #2: ACM is exclusively on D2

Initial testing used `hda-verb /dev/snd/hwC0D2` and concluded ACM was
"on D2". In reality, the verbs 0x707/0xf07 (`VENDOR_CHIPIO_8051_DATA_WRITE`
/ `VENDOR_CHIPIO_8051_DATA_READ`) are **standard CA0132 vendor verbs** on
NID 0x15 (`WIDGET_CHIP_CTRL`). They work on **both D1 and D2**.

The key distinction is:
- On **D1**, verb 0x707 is **shared** with the DSP 8051 firmware communication
  (used by `init_verbs0`, `chipio_write`, etc.). Sending ACM bytes on D1
  during or before DSP init causes conflicts.
- On **D2**, verb 0x707 reaches the ACM directly because D2 has no DSP loaded.

**Current understanding**: ACM communication should go through D2's NID 0x15
to avoid any conflict with D1's DSP 8051 communication channel.

## The D2 Boot Problem

### The core issue

At boot, `snd_hda_intel` (the HDA bus controller driver) tries to enumerate
all codecs. D2 requires D1's DSP to be running to respond properly to
enumeration. Since D1's DSP isn't loaded yet during bus enumeration, D2
either:
- Fails to respond → `snd_hda_intel` logs `Codec #2 probe error; disabling it`
- Responds minimally but without CT extensions

### Timeline

```
t=0.000s  snd_hda_intel loads, scans bus
t=0.001s  D1 (addr=1) responds to vendor ID read → codec created
t=0.002s  D2 (addr=2) responds to vendor ID read → codec created
t=4.500s  ca0132 driver matches D1 → full probe (DSP download starts)
t=4.600s  ca0132 driver matches D2 → currently returns -ENODEV (skip)
t=5.200s  D1 DSP fully loaded and running
t=5.500s  D1 ae9_setup_defaults() runs (GPIO, MMIO, effects)
```

D2 is created by `snd_hda_intel` and **does exist as a `struct hda_codec`
in kernel memory**. This was confirmed in session 12: when we removed the
D2 skip, D2 reached our `ca0132_codec_probe()` and failed with `-EBUSY`
(BAR2 already mapped by D1).

### What happens if D2 is not claimed

If our driver returns `-ENODEV` for D2, the HDA bus may hand it to
`snd_hda_codec_generic`, which causes `azx_single_send_cmd` spam as the
generic driver tries to enumerate widgets on an uninitialized codec.

## The Real Protocol

### Verb definitions

ACM communication uses standard CA0132 vendor verbs on NID 0x15:

| Verb   | Define Name                         | Direction | Description               |
|--------|-------------------------------------|-----------|---------------------------|
| 0x707  | VENDOR_CHIPIO_8051_DATA_WRITE       | WRITE     | Send one byte to ACM      |
| 0xf07  | VENDOR_CHIPIO_8051_DATA_READ        | READ      | Read ACM response byte    |
| 0xf08  | —                                   | READ      | Mirror of 0xf07           |
| 0xf03  | —                                   | READ      | ACM/codec general status  |

### Status Values (0xf03)

| Value  | Meaning          |
|--------|------------------|
| 0x83   | ACM ready/idle   |
| 0x01   | D1 after DSP load (normal) |

### Protocol Behavior

The protocol is **full-duplex SPI-like**: every byte written via `0x707`
produces an immediate response readable via `0xf07`.

Example — handshake forward sequence `{0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}`:

```
sent=0x54 → f07=0x90
sent=0x04 → f07=0xd1
sent=0x41 → f07=0xae
sent=0x63 → f07=0x02
sent=0x6d → f07=0xf6
sent=0x31 → f07=0x22
```

The ACM responds to each byte. The response values vary by sequence context.

### Complete ACM Init Sequence

29 transactions, derived from Windows driver capture
(`ae9_init_unique_transactions.txt`):

| #  | Name          | Data                                             | Purpose                |
|----|---------------|--------------------------------------------------|------------------------|
| 1  | bus_init      | (special MMIO preamble — see note)               | I2C bus initialization |
| 2  | handshake_fwd | {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}            | "Acm1" forward         |
| 3  | handshake_rev | {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41}            | "1mcA" reverse         |
| 4  | cfg           | {0xd5, 0x03, 0x00, 0x20, 0x04}                  | Configuration          |
| 5  | stchk         | {0x54, 0x04, 0x11, 0x11, 0x11, 0x11}            | Status check           |
| 6  | key           | {0x55, 0x07, 0x00, 0x20, 0x04, 0xde, 0xc0, 0xad, 0xde} | Auth key (0xDEADC0DE) |
| 7  | gpio1         | {0x03, 0x03, 0x05, 0x03, 0x03}                  | GPIO setup             |
| 8  | sr48          | {0x32, 0x03, 0x02, 0xb8, 0x0b}                  | 48kHz sample rate      |
| 9  | vol           | {0x43, 0x04, 0x64, 0x00, 0xf4, 0x01}            | Volume setting         |
| 10 | sr96          | {0x32, 0x03, 0x01, 0x88, 0x13}                  | 96kHz sample rate      |
| 11 | ch            | {0x05, 0x03, 0x02, 0x01, 0x00}                  | Channel config         |
| 12 | unmute1       | {0x22, 0x02, 0x01, 0x00}                        | Unmute output 1        |
| 13 | mute2         | {0x22, 0x02, 0x02, 0x01}                        | Mute output 2          |
| 14 | gpio2         | {0x03, 0x03, 0x02, 0x00, 0x40}                  | GPIO config 2          |
| 15 | name          | {0x11, 0x09, 0x41, 0x45, 0x2d, 0x39, ...}       | "AE-9" identification  |
| 16 | pwr           | {0x21, 0x03, 0x02, 0x00, 0x00}                  | Power management       |
| 17 | out1          | {0x83, 0x01, 0x02}                               | Output routing 1       |
| 18 | out2          | {0x83, 0x01, 0x07}                               | Output routing 2       |
| 19 | reset2        | {0x81, 0x00}                                     | Second reset           |
| 20 | hs_fwd2       | (same as #2)                                     | Re-handshake           |
| 21 | hs_rev2       | (same as #3)                                     | Re-handshake           |
| 22 | cfg2          | (same as #4)                                     | Re-configure           |
| 23 | stchk2        | (same as #5)                                     | Re-check               |
| 24 | query         | {0xc2, 0x00}                                     | Query ACM              |
| 25 | insel         | {0x85, 0x01, 0x02}                               | Input selection        |
| 26 | dac1          | {0xb1, 0x01, 0x01}                               | DAC channel 1          |
| 27 | dac2          | {0xb1, 0x01, 0x02}                               | DAC channel 2          |
| 28 | dac3          | {0xb1, 0x01, 0x03}                               | DAC channel 3          |
| 29 | (end)         | —                                                | Sequence complete      |

**Note on TX #1**: The Windows capture shows MMIO register writes for
TX #1 (I2C_STATUS, I2C_CMD, I2C_DATA reads/writes). This was the original
I2C bus init via BAR offsets 0xC00-0xC0C. For the HDA verb implementation,
TX #1 is replaced by a simple ACM status check (`0xf03` → expect `0x83`).
Transactions 2-28 are sent as HDA verb sequences.

### Other Interesting Verbs on D2/0x15

| Verb   | Value      | Notes                          |
|--------|------------|--------------------------------|
| 0xf03  | 0x83       | ACM status (ready)             |
| 0xf07  | variable   | Last ACM response byte         |
| 0xf08  | variable   | Mirror of f07                  |
| 0xf09  | 0xda       | Unknown, non-zero              |
| 0xf0d  | 0x93fa     | Possibly firmware version      |
| 0xf0e  | 0x93fa     | Mirror of f0d                  |
| 0xf0f  | 0x1c31fd9  | Possibly firmware build ID     |
| 0xf17  | 0x17       | Unknown                        |
| 0xf18  | 0x10       | Unknown                        |
| 0xf19  | 0x03       | Unknown                        |
| 0xf1f  | 0x2057     | Possibly product ID            |

### D2 Node 0x16

Also has `Unsolicited: tag=03, enabled=1` — may receive async ACM events.

- `0xf08 = 0x83` (same as D2/0x15/0xf03)
- Purpose not yet determined

## Driver Architecture: D2 Claim Strategy

### Chosen approach: Option A — Minimal D2 claim

Instead of skipping D2 (`return -ENODEV`), the driver **claims D2 with
minimal initialization**:

1. `ca0132_codec_probe()` detects `addr >= 2 && subsystem_device == 0x0071`
2. Allocates a minimal `ca0132_spec` with `is_d2_acm_only = true`
3. Returns 0 — D2 is now owned by our driver (prevents generic driver spam)
4. No DSP download, no BAR2 map, no mixer controls for D2

From D1's `ae9_setup_defaults()`, after DSP boot + GPIO setup:
1. `schedule_delayed_work(3 seconds)` triggers `ae9_acm_delayed_init()`
2. Helper `ae9_find_d2_codec()` walks `bus->codec_list` to find D2
3. `ae9_acm_init()` sends the full ACM sequence via
   `snd_hda_codec_write(d2, 0x15, 0, 0x707, byte)`

### Why not `snd_hda_codec_new()`?

`snd_hda_codec_new()` is exported GPL and could re-create D2, but it's
unnecessary: D2 already exists (created by `snd_hda_intel` at bus enum).
Re-creating risks double-registration and lifecycle issues.

### Why not raw bus verbs?

`snd_hdac_bus_exec_verb_unlocked()` bypasses the codec abstraction entirely.
Testing showed it returns 0x00 silently. It's also not acceptable for
mainline submission.

### Key API for ACM communication

```c
/* Send one byte to ACM via D2 */
snd_hda_codec_write(d2_codec, 0x15, 0,
                    VENDOR_CHIPIO_8051_DATA_WRITE, byte);

/* Read ACM response */
val = snd_hda_codec_read(d2_codec, 0x15, 0,
                         VENDOR_CHIPIO_8051_DATA_READ, 0);

/* Read ACM status */
status = snd_hda_codec_read(d2_codec, 0x15, 0, 0xf03, 0);
```

### Critical timing constraint

ACM init MUST happen AFTER D1's DSP is fully loaded. Verb 0x707 on D1's
NID 0x15 is used by both DSP 8051 communication and (potentially) ACM.
The `delayed_work` with 3-second delay ensures DSP setup is complete before
ACM sequences begin on D2.

## MMIO Register Map (BAR2, spec->mem_base)

These are the CORRECT MMIO registers actually used by the driver:

| Offset | Purpose               | Notes                           |
|--------|-----------------------|---------------------------------|
| 0x01c  | PLL/clock control     | AE-9: 0x00880480 (not 0x680)   |
| 0x20c  | DSP command register  | AE-9 uses 0x00800001            |
| 0x204  | DSP status            | Read during init                |
| 0x320  | GPIO pin control      | ca0113_mmio_gpio_set()          |
| 0x800  | MMIO command group    | ca0113_mmio_command_set()       |
| 0x804  | MMIO command target   | ca0113_mmio_command_set()       |
| 0x830  | Analog control        | Written during init             |
| 0x86c  | Analog status         | Written during init             |
| 0xC00  | (**NOT** I2C CMD)     | Do not write — not ACM on AE-9  |
| 0xC04  | (**NOT** I2C DATA)    | Do not write — not ACM on AE-9  |
| 0xC08  | (**NOT** I2C FIFO)    | Reads 0x01 always               |
| 0xC0C  | (**NOT** I2C STATUS)  | **Writing crashes PCI bus**     |

## GPIO Pin Map

| Pin | Function              | Set by                    |
|-----|-----------------------|---------------------------|
| 0   | Unknown               | ae9_setup_defaults (false)|
| 1   | Unknown               | ae9_post_dsp_asi (false)  |
| 2   | Unknown               | ae9_post_dsp_asi (false)  |
| 3   | Output select (spk/hp)| ae9_post_dsp_asi + output |
| 4   | HPAMP_SHDN_Pin        | ae9_setup_defaults (true) |
| 5   | ExternalDACReset_Pin  | ae9_setup_defaults (true) |

Source: oem19.inf (Creative's official driver INF file)

## References

- Connor McAdams AE-5/AE-7 patches (mainlined Linux 5.10):
- `ae9_init_unique_transactions.txt` — Windows driver USB capture (29 unique TX)
- `oem19.inf` — Creative's official Windows driver INF file (GPIO definitions)
