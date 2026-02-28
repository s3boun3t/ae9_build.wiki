# Sound Blaster AE-9 — ACM Protocol Documentation

## Discovery Date
2026-02-28

## Background

The Creative Sound Blaster AE-9 (PCI ID 1102:0010, SSID 1102:0071) contains
two CA0132 HDA codecs on the same PCI device:

| Codec | HDA Address | SSID       | Role                        |
|-------|-------------|------------|-----------------------------|
| D1    | addr=1      | 0x11020071 | Main CA0132 DSP codec       |
| D2    | addr=2      | 0x11020072 | ACM board codec (I/O board) |

The ACM (Audio Control Module) is the external board that provides the
AE-9's premium analog outputs (headphone amp, DAC, etc.).

## What We Got Wrong Initially

Early reverse engineering assumed the ACM was controlled via MMIO registers
at offsets 0xC00-0xC0C within CA0132's BAR2 (mapped as `spec->mem_base`).

**This was completely wrong.**

- BAR2+0xC00 (CMD), BAR2+0xC04 (DATA), BAR2+0xC08 (FIFO), BAR2+0xC0C (STATUS)
  are unrelated to ACM communication
- Writing to STATUS (0xC0C) via devmem2 crashes the PCI device
- The AE-5 table (`ca0113_mmio_init_data_ae5`) writes to these registers as
  part of its own I2C init — this sequence is NOT applicable to the AE-9
- The `writel()` via `pci_iomap` does not crash the device but leaves the
  I2C bus in a corrupted state that prevents any useful communication

## The Real Protocol

ACM communication uses **HDA vendor verbs** on **codec D2, node 0x15**.

### Key Verbs

| Verb  | Direction | Description                              |
|-------|-----------|------------------------------------------|
| 0x707 | WRITE     | Send one byte to ACM                     |
| 0xf07 | READ      | Read ACM response byte (after each write)|
| 0xf08 | READ      | Mirror of 0xf07 (same value)             |
| 0xf03 | READ      | ACM general status                       |

### Status Values (0xf03)

| Value | Meaning        |
|-------|----------------|
| 0x83  | ACM ready/idle |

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
`0xf03` remains `0x83` throughout normal operation.

### Observed Sequences

```
reset:          {0x81, 0x00}
handshake_fwd:  {0x54, 0x04, 0x41, 0x63, 0x6d, 0x31}
handshake_rev:  {0x54, 0x04, 0x31, 0x6d, 0x63, 0x41}
```

### HDA Device Path

- Device: `/dev/snd/hwC0D2`
- NID: `0x15`
- Tool: `hda-verb /dev/snd/hwC0D2 0x15 0x707 <byte>`

### Other Interesting Verbs on D2/0x15

| Verb  | Value    | Notes                              |
|-------|----------|------------------------------------|
| 0xf03 | 0x83     | ACM status (ready)                 |
| 0xf07 | variable | Last ACM response byte             |
| 0xf08 | variable | Mirror of f07                      |
| 0xf09 | 0xda     | Unknown, non-zero                  |
| 0xf0d | 0x93fa   | Unknown, possibly firmware version |
| 0xf0e | 0x93fa   | Mirror of f0d                      |
| 0xf0f | 0x1c31fd9| Possibly firmware build ID         |
| 0xf17 | 0x17     | Unknown                            |
| 0xf18 | 0x10     | Unknown                            |
| 0xf19 | 0x03     | Unknown                            |
| 0xf1f | 0x2057   | Unknown, possibly product ID       |

### D2 Node 0x16

Also has `Unsolicited: tag=03, enabled=1` — listens for ACM events.
- `0xf08 = 0x83` (same as D2/0x15/0xf03)
- May receive async notifications from ACM

## Required Driver Changes

The `ae9_acm_init()` function in `patch_ca0132.c` must be completely
rewritten to:

1. Use `snd_hda_codec_write()` on codec D2 (addr=2), NID 0x15, verb 0x707
   instead of `writel()` on MMIO registers
2. Use `snd_hda_codec_read()` on codec D2, NID 0x15, verb 0xf07 to read
   ACM responses
3. Skip the MMIO I2C init entirely (indices 23-35 of `ca0113_mmio_init_ae5`
   are already skipped for AE-9 in `ca0132_mmio_init_ae5()`)

### Key API

```c
/* Send one byte to ACM */
snd_hda_codec_write(d2_codec, 0x15, 0, 0x707, byte);

/* Read ACM response */
val = snd_hda_codec_read(d2_codec, 0x15, 0, 0xf07, 0);

/* Read ACM status */
status = snd_hda_codec_read(d2_codec, 0x15, 0, 0xf03, 0);
```

The challenge: `ae9_acm_init()` runs in the context of codec D1's probe.
It needs a reference to codec D2. This requires either:
- Finding D2 via `snd_hda_codec_get_from_addr(bus, 2)`
- Or storing D2's pointer during its own (failed) probe

## MMIO Register Map (BAR2, spec->mem_base)

These are the CORRECT MMIO registers actually used by the driver:

| Offset | Purpose                    | Notes                    |
|--------|----------------------------|--------------------------|
| 0x01c  | PLL/clock control          | Written 0x00880680       |
| 0x20c  | DSP command register       | AE-9 uses 0x00800001     |
| 0x204  | DSP status                 | Read during init         |
| 0x800  | GPIO control               | Written during AE5 init  |
| 0x804  | GPIO data                  | Written during AE5 init  |
| 0x830  | Analog control             | Written during AE5 init  |
| 0x86c  | Analog status              | Written during AE5 init  |
| 0xC00  | (NOT I2C CMD on AE-9)      | Do not write             |
| 0xC04  | (NOT I2C DATA on AE-9)     | Do not write             |
| 0xC08  | (NOT I2C FIFO on AE-9)     | Reads 0x01 always        |
| 0xC0C  | (NOT I2C STATUS on AE-9)   | Writing crashes PCI bus  |

## References

- Connor McAdams AE-5/AE-7 driver (mainlined Linux 5.10)
- ae9_init_unique_transactions.txt (USB protocol capture, partially misleading)
- This reverse engineering session (February 2026)
