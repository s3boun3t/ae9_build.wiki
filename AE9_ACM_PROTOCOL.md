# Sound Blaster AE-9 — ACM Protocol Documentation

## Last updated

2026-03-06

## Background

The Creative Sound Blaster AE-9 (PCI ID 1102:0010, SSID 1102:0071) contains
two CA0132 HDA codecs on the same PCI device:

| Codec | HDA Address | SSID       | Role                           |
|-------|-------------|------------|--------------------------------|
| D1    | addr=1      | 0x11020071 | Main CA0132 DSP codec          |
| D2    | addr=2      | 0x11020072 | ACM board codec (diagnostic)   |

The ACM (Audio Control Module) is the external breakout box providing the
AE-9's premium analog outputs (CS43198 DAC, headphone amp, relay).

---

## Protocol — confirmed 2026-03-06

ACM initialisation uses **CA0113 MMIO registers** (BAR0 of PCI 25:00.0,
mapped as `spec->mem_base` in the driver).

The I2C controller lives at offsets `0xc00–0xc0c` of `spec->mem_base`.

### Register map

| Offset | Name       | Access         | Description                          |
|--------|------------|----------------|--------------------------------------|
| 0xc00  | I2C_CMD    | **Read/Write** | Command bytes; `0xf0` = packet start |
| 0xc04  | I2C_DATA   | **Read/Write** | Data trigger register                |
| 0xc08  | I2C_FIFO   | **Read only**  | FIFO state (writing causes PCI fault)|
| 0xc0c  | I2C_STATUS | **Read only**  | Bus status (writing causes PCI fault)|

> ⚠️ **CRITICAL**: Writing to `0xc08` or `0xc0c` via `writel()` or `devmem2`
> causes an immediate PCI bus fault — the device header becomes `0x7f` and
> all subsequent reads return `0xFFFFFFFF`. A full power-off (not reboot) is
> required to recover. Confirmed by hardware testing 2026-03-06.

### STATUS values (read-only)

| Value  | Meaning                             |
|--------|-------------------------------------|
| `0x80` | Idle (initial state at boot)        |
| `0x00` | Transition in progress              |
| `0x03` | Bus ready (CMD+DATA accepted)       |
| `0x83` | ACM MCU running and ready           |

---

## TX #1 — I2C bus init + ACM MCU release from reset

This is the first transaction in `ae9_init_unique_transactions.txt`.
The `I2C_STATUS` and `I2C_FIFO` lines in that file are **reads** (polls),
not writes. Only `I2C_CMD` and `I2C_DATA` are written.

```
READ  STATUS         → 0x80 (idle — confirm state before starting)
WRITE CMD  = 0x30   → clock divider / bus enable
WRITE DATA = 0x00   → kicks controller; STATUS: 0x80 → 0x00 → 0x03
READ  STATUS × 3    → poll until 0x03
READ  FIFO × 5      → observe FIFO state (reads only, not writes)
WRITE DATA = 0x80   → triggers FIFO processing; releases ACM MCU from reset
                      STATUS: 0x03 → 0x83
READ  STATUS         → 0x83 (ACM MCU running)
WRITE CMD  = 0x0d   → finalize clock config
WRITE DATA = 0x00   → commit
READ  STATUS         → 0x03
WRITE CMD  = 0xf0   → ACM reset packet: start marker
WRITE CMD  = 0x81   → ACM reset opcode
WRITE CMD  = 0x00   → ACM reset parameter
```

---

## TX #2–#29 — ACM command packets

All 29 command packets use only `I2C_CMD` (`0xc00`).

Each packet: write `0xf0` (start marker) then payload bytes sequentially.

```c
writel(0xf0, base + 0xc00);
writel(byte0, base + 0xc00);
writel(byte1, base + 0xc00);
/* ... */
usleep_range(500, 1000);  /* ~500 µs between packets */
```

### Full packet list

| TX   | Name       | Payload (hex)                                              |
|------|------------|------------------------------------------------------------|
| #2   | reset      | `81 00`                                                    |
| #3   | hs_fwd     | `54 04 41 63 6d 31`                                        |
| #4   | hs_rev     | `54 04 31 6d 63 41`                                        |
| #5   | cfg        | `d5 03 00 20 04`                                           |
| #6   | stchk      | `54 04 11 11 11 11`                                        |
| #7   | key        | `55 07 00 20 04 de c0 ad de`                               |
| #8   | gpio1      | `03 03 05 03 03`                                           |
| #9   | sr48       | `32 03 02 b8 0b`                                           |
| #10  | vol        | `43 04 64 00 f4 01`                                        |
| #11  | sr96       | `32 03 01 88 13`                                           |
| #12  | ch         | `05 03 02 01 00`                                           |
| #13  | unmute     | `22 02 01 00`                                              |
| #14  | mute2      | `22 02 02 01`                                              |
| #15  | gpio2      | `03 03 02 00 40`                                           |
| #16  | name       | `11 09 41 45 2d 39 00 00 00 00 00`  ("AE-9")               |
| #17  | pwr        | `21 03 02 00 00`                                           |
| #18  | out1       | `83 01 02`                                                 |
| #19  | out2       | `83 01 07`                                                 |
| #20  | reset2     | `81 00`                                                    |
| #21  | query      | `c2 00`                                                    |
| #22  | insel      | `85 01 02`                                                 |
| #23  | dac1       | `b1 01 01`                                                 |
| #24  | dac2       | `b1 01 02`                                                 |
| #25  | dac3       | `b1 01 03`                                                 |
| #26  | label_hp   | `11 09 2d 48 50 2d 00 00 00 00 00`  ("-HP-")               |
| #27  | label_24   | `11 09 2d 32 34 2e 35 00 00 00 00`  ("-24.5")              |
| #28  | gpio3      | `03 03 02 40 40`                                           |
| #29  | label_15   | `11 09 2d 31 35 2e 30 00 00 00 00`  ("-15.0")              |
| #30  | unmute2    | `22 02 01 01`                                              |

---

## D2 codec — diagnostic use only

D2 (addr=2) is claimed with `is_d2_acm_only=true` so it does not attract
a full ca0132 probe. Its HDA verbs are **not used in the init path** but
are valid for diagnostic reads.

### Identity verbs (confirm D2 is alive)

| Verb   | Expected value | Description           |
|--------|----------------|-----------------------|
| `0xf07`| `0xd1`         | Firmware constant     |
| `0xf0f`| `0x01c31fd9`   | Firmware build ID     |
| `0xf03`| `0x83`         | ACM status after init |

### Tool

```bash
# Read ACM status via D2
hda-verb /dev/snd/hwC0D2 0x15 0xf03 0
# Read firmware ID
hda-verb /dev/snd/hwC0D2 0x15 0xf07 0
hda-verb /dev/snd/hwC0D2 0x15 0xf0f 0
```

---

## GPIO (DAC power-on)

GPIO is controlled via CA0113 MMIO (`ca0113_mmio_gpio_set()`), not via
HDA verbs. Must be set **after** DSP download and **before** ACM init.

| GPIO | Function                  | Value to set |
|------|---------------------------|--------------|
| 5    | ExternalDACReset_Pin      | `true` (release reset = DAC ON) |
| 4    | HPAMP_SHDNPin             | `true` (headphone amp ON)       |

---

## Init sequence (driver flow)

```
1. ca0132_download_dsp()          ← D1 DSP downloaded
2. ae9_setup_defaults()
   ├── ca0113_mmio_gpio_set(5, true)   ← DAC board powered
   ├── ca0113_mmio_gpio_set(4, true)   ← headphone amp on
   └── schedule_delayed_work(5s)
3. [5 seconds later] ca0132_ae9_acm_delayed()
   ├── ae9_find_d2_codec()             ← locate D2 in codec_list
   └── ae9_acm_init(d1, d2)
       ├── ae9_acm_bus_init(d1)        ← TX #1: I2C controller + MCU reset
       └── ae9_i2c_send() × 29        ← TX #2–#30: ACM config packets
```

---

## ca0132_mmio_init_ae5() — AE-9 skip

The AE-5 MMIO init table (`ca0113_mmio_init_address_ae5[]`) contains
indices 23–35 which write to `0xc00–0xc0c`. For the AE-9 these are
**skipped** in `ca0132_mmio_init_ae5()` to avoid corrupting the I2C bus
before the DAC board is powered. `ae9_acm_bus_init()` replays them
correctly after GPIO 5 is asserted.

---

## What was wrong in earlier attempts

| Attempt | Error |
|---------|-------|
| Verbs `0x707`/`0xf07` on D2 | These are read-only diagnostics; not the init path |
| Writing `0xc0c` (STATUS) | Read-only register — causes PCI bus fault |
| Writing `0xc08` (FIFO) | Read-only register — causes PCI bus fault |
| Poll failed with STATUS=0x00 | Controller was mid-transition; poll window was fine but preceded by a STATUS write that broke the state machine |
| Poll failed with STATUS=0x80 | A prior `writel(0x80, STATUS)` had locked the controller in reset |

---

## References

- Connor McAdams AE-5/AE-7 patches (mainlined Linux 5.10)
- `ae9_init_unique_transactions.txt` — Windows I2C bus capture (2026-02-25)
- `ca0113_mmio_init_address_ae5[]` / `ca0113_mmio_init_data_ae5[]` in ca0132.c
- Hardware register testing with `devmem2` (2026-03-06)