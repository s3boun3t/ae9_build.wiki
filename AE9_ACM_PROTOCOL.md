# AE-9 ACM Protocol — Linux Driver Implementation

**Last updated:** 2026-03-15  
**Status:** ✅ ACM board initializes, DAC display active, DSP unmuté.
Audio output pipeline complete. ES9038 DAC silent — root cause under investigation.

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

### GPIO pins (BAR2+0x320)

| Value  | Pin | Effect |
|--------|-----|--------|
| 0x0105 | 5   | DAC board power ON (repeated watchdog ~500ms by Windows) |
| 0x0104 | 4   | Headphone amp ON |
| 0x0103 | 3   | GPIO 3 enable (during init, disabled before RUN) |
| 0x0100 | 0   | GPIO 0 enable (during init) |

> **Windows watchdog:** Windows re-écrit 0x0105 toutes les ~500ms pendant la
> lecture. Notre driver ne fait pas ce watchdog actuellement.

### HDA stream descriptor (BAR0+0x100)

| Value  | Meaning |
|--------|---------|
| 0x1e   | SD_CTL avec IOCE (bit2) — **stalle le DSP CA0132** |
| 0x1a   | SD_CTL sans IOCE — DMA normal, 85ms/période |

> **IOCE fix:** `snd_hdac_stream_start()` écrit 0x1e inconditionnellement.
> Notre hrtimer efface bit2 via `readb/writeb(sd_addr)` 1ms après le trigger.

---

## Boot sequence (driver flow)

```
t=0s    ca0132_mmio_init_ae5()
          indices 0-22 + 36 exécutés (MMIO init normal)
          index 22 : write 0x880480 (dual-codec I2S clock routing AE-9)
          indices 23-35 SKIPPÉS (I2C regs — fait après GPIO)

t=+1s   ca0132_download_dsp()       D1 DSP running

t=+2s   ae9_setup_defaults()
          ae9_post_dsp_mmio_commands() — BAR2+0x100/0x304 I2S clock init
          chipio stream 0x0c, 0x18, 0x05 configurés
          ae9_post_dsp_asi_setup() — CONTROL_PARAM_ASI=0x0f
          ca0113_mmio_gpio_set(5, true) ← GPIO5: DAC board power ON
          ca0113_mmio_gpio_set(4, true) ← GPIO4: HP amp ON
          msleep(3000)
          ae9_acm_bus_init() + ae9_acm_init() (TX #1-#29)
          ca0132_alt_select_out() ← dac2port=0xa1, SPEAKER_TUNING_MUTE=FLOAT_ZERO
```

---

## DSP pipeline

### ChipIO streams actifs pendant playback

| Stream | src  | dst  | Ch | Description |
|--------|------|------|----|-------------|
| 0x0c   | 0x09 | 0x70 | 6  | DSP internal |
| 0x11   | 0x40 | 0x10 | 1  | HDA DMA → DSP (Node 0x15, tag=5) |
| 0x18   | 0x09 | 0xd0 | 6  | DSP → I2S → ES9038 |
| 0x05   | 0x43 | 0x00 | 2  | HDA → DSP (inactif pendant lecture — normal) |

### Paramètres DSP pendant playback

```
dac2port     (0x0d) = 0xa1   headphone routing ✓
ga16         (0x08) = 0x06   HP amp gain ✓
ga10k        (0x09) = 0x06   HP amp gain ✓
dualhp       (0x0c) = 0x02
SPEAKER_TUNING_MUTE (0x96/0x3a) = FLOAT_ZERO  ← DSP démuté ✓
0x80/0x04 = FLOAT_ONE  ← DSP bypass activé ✓
```

### ChipIO flags actifs

C_MGR, DMA, TRACKER, ADC_B/C_96KHZ, DAC_96KHZ, **DSP_96KHZ**, SRC_CLOCK_196MHZ,
SRC_RATE_96KHZ, DECODE_LOOP, ADC_B/C_HIGH_PASS, PORT_A_10KOHM_LOAD, **ASI_96KHZ**,
DACS_CONTROL_PORTS, CONTROL_STOP_OK_ENABLE

---

## TX #1 — Exact sequence (VFIO confirmed)

```
READ  0xc7c → 0x06   ACM presence check
READ  0xc0c → 0x00   observe initial state
WRITE 0xc0c = 0x80   reset-hold
WRITE 0xc00 = 0x30   clock divider
WRITE 0xc04 = 0x00   data kick
WRITE 0xc0c = 0x00   force transition
WRITE 0xc0c = 0x03   force bus-ready
WRITE 0xc08 = 0x01, 0xf1, 0x01, 0xc7, 0xc1   FIFO load
WRITE 0xc04 = 0x80   commit FIFO
WRITE 0x01c = 0x480  GPIO pulse: clear bit 23
WRITE 0x01c = 0x880480  GPIO restore
```

### TX #2 preamble (~3s later for our driver)

```
WRITE 0xc0c = 0x83   driver writes 0x83 explicitly
WRITE 0xc00 = 0x0d   reset command
WRITE 0xc04 = 0x00
WRITE 0xc0c = 0x03   revert to ready
WRITE 0x320 = 0x0105 GPIO5 enable
```

---

## TX #2–#29 — ACM command packets

### Packet format

```
WRITE CMD = 0xf0              start-of-packet
WRITE CMD = byte0..byteN      payload
WRITE CMD = 0xf7              end-of-transaction
usleep_range(500, 1000)
```

### Full packet table (VFIO verified, 100% match Windows)

| TX  | Label     | Payload |
|-----|-----------|---------|
| #2  | reset     | `81 00` |
| #3  | hs_fwd    | `54 04 41 63 6d 31` |
| #4  | hs_rev    | `54 04 31 6d 63 41` |
| #5  | cfg       | `d5 03 00 20 04` |
| #6  | stchk     | `54 04 11 11 11 11` |
| #7  | key       | `55 07 00 20 04 de c0 ad de` |
| #8  | gpio1     | `03 03 05 03 03` |
| #9  | sr48      | `32 03 02 b8 0b` |
| #10 | vol       | `43 04 64 00 f4 01` |
| #11 | sr96      | `32 03 01 88 13` |
| #12 | ch        | `05 03 02 01 00` |
| #13 | unmute    | `22 02 01 00` (ch1 unmute) |
| #14 | mute2     | `22 02 02 01` (ch2 mute) |
| #15 | gpio2     | `03 03 02 00 40` |
| #16 | name      | `11 09 41 45 2d 39 00 00 00 00 00` ("AE-9") |
| #17 | pwr       | `21 03 02 00 00` |
| #18 | out1      | `83 01 02` |
| #19 | out2      | `83 01 07` |
| #20 | reset2    | `81 00` |
| #21 | query     | `c2 00` |
| #22 | insel     | `85 01 02` |
| #23 | dac1      | `b1 01 01` |
| #24 | dac2      | `b1 01 02` |
| #25 | dac3      | `b1 01 03` |
| #26 | label_hp  | `11 09 2d 48 50 2d 00 00 00 00 00` ("-HP-") |
| #27 | label_24  | `11 09 2d 32 34 2e 35 00 00 00 00` ("-24.5") |
| #28 | gpio3     | `03 03 02 40 40` |
| #29 | label_15  | `11 09 2d 31 35 2e 30 00 00 00 00` ("-15.0") |
| #29+| unmute2   | `22 02 01 01` (tx_unmute2 — dernier paquet) |

> **Note tx_unmute2 :** `22 02 01 01` = commande 0x22, ch=1, val=0x01.
> Comparé à tx_unmute `22 02 01 00` (ch1, val=0x00 = unmute).
> La valeur 0x01 ici semble être un état différent — pas un simple mute.
> Windows envoie ça en dernier et ça fonctionne.

---

## Problème actuel : ES9038 silencieux

Toute la chaîne numérique est fonctionnelle. Le silence vient de l'ES9038.

### Hypothèses actives (priorité décroissante)

| # | Hypothèse | Test |
|---|-----------|------|
| 1 | ES9038 en automute (signal I2S = zéros) | Envoyer paquet ACM pour désactiver automute (registre 0x04 bit 0) |
| 2 | Signal DSP nul malgré MUTE=FLOAT_ZERO | Bypass DSP : router HDA directement vers DAC ports ChipIO |
| 3 | BAR2+0x0100 Linux=0x700 vs Windows=0x000 | Impact sur clock I2S ? Tester write 0x000 avant playback |
| 4 | Watchdog GPIO5 manquant | Windows ré-écrit 0x0105 toutes 500ms — implémenter dans driver |
| 5 | Séquences BAR2+0x020c/0x0210 manquantes | Windows les envoie ~8Hz pendant lecture |

---

## D2 codec — diagnostic reads

D2 (addr=2) est claimed avec `is_d2_acm_only=true`.

```bash
hda-verb /dev/snd/hwC0D2 0x15 0xf07 0   # → 0xd1
hda-verb /dev/snd/hwC0D2 0x15 0xf0f 0   # → 0x01c31fd9
```

---

## Known false leads (do not repeat)

| Hypothesis | Why wrong |
|-----------|-----------|
| DAC chip = CS43198 | Hardware confirmed = ES9038Q2M |
| STATUS (0xc0c) is read-only | devmem2 fault = ioremap conflict |
| IOCE dans SD_CTL est normal | Stalle le DSP CA0132 — doit être effacé |
| BAR2+0x0100=0x1e pendant playback Windows | C'était BAR0+0x100 lu par erreur |
| runtime->no_period_wakeup supprime wakeups | Pas confirmé comme cause |
| Paquets ACM incorrects | 100% identiques trace Windows — pas le problème |
| DSP muté (SPEAKER_TUNING_MUTE) | Corrigé — unmute OK confirmé |
| tick_count dans hrtimer callback | Bug (static local dans callback) — supprimé |

---

## References

- `ae9_vfio_trace_sbx_session.log` — VFIO trace BAR0+BAR2 pendant Windows playback
- `ae9_init_unique_transactions.txt` — transactions I2C extraites
- ES9038Q2M datasheet — automute registres 0x04, 0x08, 0x09
- Connor McAdams AE-5/AE-7 patches (mainlined Linux 5.10)
- Project repo: https://github.com/s3boun3t/ae9_build