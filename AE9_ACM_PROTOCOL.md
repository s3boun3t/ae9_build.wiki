# AE-9 ACM Protocol — Linux Driver Implementation

**Last updated:** 2026-03-15 (session 2 — ES9038 interface fully decoded)
**Status:** 🔧 Pipeline complet. ES9038 toujours silencieux — rootcause I2S router 0x189000.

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

> ⚠️ **Inversion BAR0/BAR2 confirmée:** dmesg BAR 0 = 0xfc504000, BAR 2 = 0xfc500000.
> Le driver mappe BAR2 via `pci_iomap(..., 2, ...)` = `spec->mem_base`.
> `/sys/bus/pci/devices/0000:25:00.0/resource2` est le bon fichier pour lire BAR2.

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

### ES9038 command interface (BAR2) — NOUVEAU

L'ES9038Q2M reçoit ses commandes via une interface MMIO distincte de l'I2C FIFO :

| Offset | Role |
|--------|------|
| 0x804  | Adresse I2C codec (0x48=ES9038A, 0x49=ES9038B) |
| 0x204  | Commande : `(data << 8) | reg` |
| 0x20c  | Machine d'état : 0x800000=reset, 0x800005=write, 0x800004=end |
| 0x210  | Sync bytes : 0x7e, 0x5a (requis avant chaque commande) |

Fonction C : `ca0113_mmio_command_set(codec, addr_i2c, reg_es9038, data)`.

#### Séquence keepalive (VFIO trace, ~16ms) — IMPLÉMENTÉ

Windows envoie cette séquence toutes les ~16ms **pendant tout le playback** :
```
writel(0x0000007e, base + 0x210)   sync
writel(0x0000005a, base + 0x210)   sync
writel(0x00800005, base + 0x20c)   state=write
writel(addr,       base + 0x804)   I2C addr
writel(0x00800005, base + 0x20c)   state=write
writel(cmd,        base + 0x204)   (data<<8)|reg
writel(0x00800004, base + 0x20c)   state=end
writel(0x00000000, base + 0x210)   reset sync
```

Notre `ae9_keepalive_callback()` envoie les sync bytes seulement — **les cmds
ES9038 sont envoyées dans `pcm_prepare` uniquement** (4 commandes at-a-time).

### GPIO pins (BAR2+0x320)

| Value  | Pin | Effect |
|--------|-----|--------|
| 0x0105 | 5   | DAC board power ON |
| 0x0104 | 4   | Headphone amp ON |
| 0x0103 | 3   | GPIO 3 (init sequence) |

### HDA stream descriptor (BAR0+0x100)

| Value  | Meaning |
|--------|---------|
| 0x1e   | SD_CTL avec IOCE (bit2) — **stalle le DSP CA0132** |
| 0x1a   | SD_CTL sans IOCE — DMA normal |

---

## Boot sequence (driver flow)

```
t=0s    ca0132_mmio_init_ae5()
          index 21: write 0x800001 (AE-9/AE-7 spécifique)
          indices 23-35 SKIPPÉS (I2C regs — init après GPIO)

t=+1s   ca0132_download_dsp()       D1 DSP running

t=+3s   ae9_setup_defaults()
          1. ae9_post_dsp_mmio_commands()
               ES9038A: 0x0d=0x00, 0x17=0x00, 0x19=0x00
               vol: 0x11=0xff, 0x12=0xff, 0x13=0xff, 0x14=0x7f
               0x1d=0x80  ← MUTED at end of this function
          2. ca0132_alt_start_dsp_audio_streams()
               stops 0x0c, free DMA channels, restart 0x0c + msleep(75)
          3. ae9_post_dsp_asi_setup()
               type2: 0x48, 0x07, 0x81  ← I2S 32-bit format ON
               0x49, 0x0a, 0x07         ← DPLL B wide
               0x48, 0x1d, 0x40         ← UNMUTE
               ae9_post_dsp_stream_setup(true):
                 src/dst 0x05 (0x43→0x00) et 0x18 (0x09→0xd0)
                 0x48, 0x01, 0xc0        ← system enable
                 0x48, 0x04, 0x00        ← automute OFF
                 0x48, 0x1d, 0x40        ← UNMUTE
                 0x48, 0x07, 0x81        ← I2S format ON
                 chipio_write 0x189000..0x189028  ← I2S router entries
               type2: 0x48, 0x07, 0x80  ← soft mute ON
               ae9_post_dsp_stream_setup(false):
                 0x48, 0x0f=0x37, 0x10=0x37
               type2: 0x48, 0x07, 0x00  ← I2S FORMAT RESET
          4. start stream 0x05
          5. msleep(3000) + ae9_acm_bus_init() + ae9_acm_init() (TX#1-#29)
          6. ca0132_alt_select_out() ← dac2port=0xa1, unmute DSP

État final ES9038 après boot:
  reg=0x07 = 0x00  (format reset — pcm_prepare doit le remettre à 0x81)
  reg=0x1d = 0x40  (UNMUTED — ae9_post_dsp_asi_setup unmute survit)
```

---

## DSP pipeline

### ChipIO streams pendant playback

| Stream | src  | dst  | Ch | État au boot | Description |
|--------|------|------|----|-------------|-------------|
| 0x0c   | 0x09 | 0x70 | 6  | actif       | DSP internal (DMA peut mourir et se redémarrer) |
| 0x05   | 0x43 | 0x00 | 2  | actif       | HDA→DSP (NID 0x15, tag=5) — redémarré dans pcm_prepare |
| 0x11   | 0x40 | 0x10 | 1  | actif       | HDA DMA→DSP (géré firmware) |
| 0x18   | 0x09 | 0xd0 | 6  | actif       | DSP→I2S→ES9038 |

> **Note critique streams 0x05 et 0x0c :** Ces deux streams deviennent inactifs
> (control=0) entre le boot et le premier `pcm_prepare`. Le driver les redémarre
> dans `ca0132_playback_pcm_prepare()` si inactifs. Quand 0x0c est redémarré,
> les entrées ChipIO 0x189000-0x189028 doivent être réécrites.

### ChipIO 0x189000 — I2S router entries

Ces 5 writes configurent le path DSP→I2S→ES9038. Ils sont écrits au boot et
**doivent être répliqués dans pcm_prepare si stream 0x0c est redémarré** :

```c
chipio_write_no_mutex(codec, 0x189000, 0x0001f101);
chipio_write_no_mutex(codec, 0x189004, 0x0001f101);
chipio_write_no_mutex(codec, 0x189008, 0x0001f101);
chipio_write_no_mutex(codec, 0x189024, 0x00014004);
chipio_write_no_mutex(codec, 0x189028, 0x0002000f);
chipio_set_conn_rate_no_mutex(codec, 0xd0, SR_96_000);
chipio_set_stream_channels(codec, 0x18, 6);
```

### Paramètres DSP pendant playback

```
dac2port     (0x0d) = 0xa1   headphone routing ✓
SPEAKER_TUNING_MUTE (0x96/0x3a) = FLOAT_ZERO  ← DSP démuté ✓
```

### ES9038Q2M — Séquence init playback (pcm_prepare)

```c
/* 4 commandes envoyées à chaque pcm_prepare */
ca0113_mmio_command_set(codec, 0x48, 0x07, 0x00);  // reset format
ca0113_mmio_command_set(codec, 0x48, 0x07, 0x81);  // I2S 32-bit slave
ca0113_mmio_command_set(codec, 0x49, 0x0a, 0x07);  // DPLL B wide
ca0113_mmio_command_set(codec, 0x48, 0x1d, 0x40);  // UNMUTE
```

### ES9038Q2M — Init complète (boot, ae9_post_dsp_stream_setup)

```c
// Appelé via ae9_post_dsp_asi_setup → ae9_post_dsp_stream_setup(true)
ca0113_mmio_command_set(codec, 0x48, 0x01, 0xc0);  // system enable
ca0113_mmio_command_set(codec, 0x48, 0x0a, 0x02);  // DPLL A mode
ca0113_mmio_command_set(codec, 0x48, 0x0b, 0x20);  // THD compensation
ca0113_mmio_command_set(codec, 0x48, 0x04, 0x00);  // automute time=0 (off)
ca0113_mmio_command_set(codec, 0x48, 0x08, 0xff);  // GPIO config
ca0113_mmio_command_set(codec, 0x48, 0x1d, 0x40);  // UNMUTE
ca0113_mmio_command_set(codec, 0x48, 0x0a, 0x06);  // DPLL A bandwidth
ca0113_mmio_command_set(codec, 0x48, 0x0c, 0x5f);  // automute level
ca0113_mmio_command_set(codec, 0x48, 0x0e, 0x8a);  // GPIO IIR
ca0113_mmio_command_set(codec, 0x48, 0x07, 0x81);  // I2S 32-bit format ON
// ES9038B (0x49) — 0x00=0xff, 0x01=0xff, 0x06=0xff, 0x07=0xff, 0x10=0x7f
// vol: 0x48 0x11=0xff, 0x12=0xff, 0x13=0xff, 0x14=0x7f
```

---

## pcm_prepare flow (driver)

```
1. snd_hda_codec_setup_stream(NID 0x02, tag=5, fmt=0x0047)
   — direct verbs bypass cache (NID 0x15 AC_VERB_SET_CHANNEL_STREAMID + FORMAT)
   — hstr->no_period_wakeup = 1  (SD_CTL=0x1a sans IOCE)

2. Check+restart streams (chipio_mutex):
   a. stream 0x05: si ctrl=0 → chipio_set_stream_control(0x05, 1)
   b. stream 0x0c: si ctrl=0 →
      - chipio_set_stream_channels(0x0c, 6)
      - chipio_set_stream_control(0x0c, 1)
      - chipio_write 0x189000..0x189028  ← re-route I2S
      - chipio_set_conn_rate(0xd0, SR_96_000)
      - chipio_set_stream_channels(0x18, 6)
   c. si 0x0c était dead → msleep(75)  (8051 DMA setup time)

3. Program ES9038 (4 cmds via ca0113_mmio_command_set, ~80ms total):
   0x48 reg=0x07=0x00, 0x07=0x81, 0x49 reg=0x0a=0x07, 0x48 reg=0x1d=0x40

4. ae9_period_timer_start() + ae9_keepalive_start()
```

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
| #13 | unmute    | `22 02 01 00` |
| #14 | mute2     | `22 02 02 01` |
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
| #29+| unmute2   | `22 02 01 01` |

---

## Problème actuel : ES9038 silencieux

### État confirmé (2026-03-15)

- ✅ DSP téléchargé et en fonctionnement
- ✅ ACM init : STATUS=0x03, PRESENCE=0x0f
- ✅ GPIO 4+5 actifs
- ✅ DMA hw_ptr avance (48kHz confirmé)
- ✅ SD_CTL=0x1a (IOCE effacé par hrtimer)
- ✅ Streams 0x05=1, 0x0c=1, 0x11=1, 0x18=1 pendant playback (fixes pcm_prepare)
- ✅ ES9038 reçoit 4 commandes init via 0x804/0x204 à chaque playback
- ✅ keepalive 16ms tourne (sync bytes envoyés)
- ❌ **Silence total**

### Hypothèses actives

| # | Hypothèse | Priorité | Test |
|---|-----------|----------|------|
| 1 | **0x189000 router corrompus quand 0x0c redémarre** | 🔴 HAUTE | Fix implémenté — à tester |
| 2 | msleep(75) manquant après restart 0x0c | 🟡 MOYENNE | Fix implémenté avec #1 |
| 3 | ES9038 reg=0x07=0x00 (format reset) non ré-armé | 🟡 MOYENNE | Notre pcm_prepare envoie 0x07=0x81 — normalement OK |
| 4 | DSP output = zéros (pipeline DSP brisé) | 🟡 MOYENNE | Bypasser le DSP ? |
| 5 | Keepalive sans cmds ES9038 (0x804/0x204 manquants) | 🟠 BASSE | Windows envoie des cmds ES9038 dans keepalive aussi |

### Piste de diagnostic suivante (si #1 ne résout pas)

Lire les entrées 0x190000 audio router **avant et après** un restart 0x0c :
```bash
# Pendant playback, via hda-verb ou /dev/mem
```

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
| Paquets ACM incorrects | 100% identiques trace Windows — pas le problème |
| DSP muté (SPEAKER_TUNING_MUTE) | Corrigé — unmute OK confirmé |
| Stream 0x05 toujours inactif | Faux — actif au boot, mais meurt entre boot et playback. Fix: restart dans pcm_prepare |
| Stream 0x0c toujours inactif | Faux — même cause. Fix: restart + re-écriture 0x189000 |
| Keepalive 16ms = cause du silence | Non — le pipeline ChipIO est correct indépendamment |
| 4 cmds ES9038 insuffisantes | L'init complète est dans ae9_post_dsp_stream_setup au boot. 4 cmds suffisent si état boot correct |

---

## References

- `ae9_vfio_trace_sbx_session.log` — VFIO trace BAR0+BAR2 pendant Windows playback (15MB)
- `ae9_init_unique_transactions.txt` — transactions I2C extraites
- ES9038Q2M datasheet — registres: 0x01=system, 0x04=automute time, 0x07=input format, 0x1d=mute
- Connor McAdams AE-5/AE-7 patches (mainlined Linux 5.10)
- Project repo: https://github.com/s3boun3t/ae9_build