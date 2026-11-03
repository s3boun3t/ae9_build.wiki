# AE-9 ACM Protocol

## État de la référence au 3 novembre 2026

Le transport décrit ci-dessous est celui du [pilote publié `bb23212`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L9552). Les anciens décodages de mars-avril sont conservés dans l'archive en bas de page ; ils ne constituent pas une procédure d'accès matériel.

### Transport ACM : UART, distinct des commandes DAC

Le pilote utilise une UART dans BAR2 pour les trames ACM encadrées par `F0 … F7`. Il ne traite pas ces octets comme des adresses I²C de DAC. Le moteur de commandes CA0113 des groupes `0x48`/`0x49` est un autre chemin.

| Offset BAR2 | Symbole dans le pilote | Usage dans le pilote |
|---|---|---|
| `0xC00` | `AE9_U_RBR` / `AE9_U_THR` / `AE9_U_DLL` | Réception, émission ou diviseur selon le mode UART |
| `0xC04` | `AE9_U_DLM` | Partie haute du diviseur |
| `0xC0C` | `AE9_U_LCR` | Configuration de ligne ; pas un indicateur I²S RUN |
| `0xC14` | `AE9_U_LSR` | État de ligne ; bit 0 utilisé pour RX, bit 5 consulté par l'ancien émetteur |
| `0xC7C` | `AE9_U_STS` | Le nouvel émetteur d'affichage teste le bit 1 du DWORD avant émission |

Cette table décrit le code et les transactions essayées, pas une fiche technique complète du bloc CA0113. Les anciennes interprétations « I2C_TRIGGER », « I2S RUN » et « ACM_PRESENCE » ne doivent plus servir à diagnostiquer ces offsets.

### Trames utilisées actuellement

| Fonction | Requête | Réponse / interprétation retenue |
|---|---|---|
| Lecture d'un registre ACM | `F0 83 01 reg F7` | `F0 83 02 reg valeur F7`, contrôlée sur 6 octets pour le firmware ACM `0x019589c8` |
| Écriture de bits ACM | `F0 03 03 reg valeur masque F7` | Mise à jour masquée d'un registre ACM |
| Bouton | `F0 B1 01 n F7` | Requête de bouton ; B1 n'est pas un simple « DAC channel enable » |
| Molette | `F0 C2 00 F7` | Réponse de mouvement de molette ; C2 n'est pas une simple synchronisation d'horloge |
| Affichage | Trame de type `0x11` | Texte volume, muet ou mode |
| Sonde ACM | `F0 81 00 F7` | Échange conservé dans l'entretien |

La présence physique du casque est obtenue dans le [registre ACM 2, bit `0x20` actif bas](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L9962). L'amplificateur casque utilise un autre bit : registre 2, bit `0x40`. Ces deux rôles ne doivent pas être confondus avec les offsets BAR2.

### Entretien et réactivité

Le [worker ACM](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L10187) écrit la commande GPIO `0x0105` au début d'un passage de service complet. Le maintien de communication conserve cinq échanges dans `ae9_acm_keepalive()` ; les boutons, la molette, le mode et l'affichage ont leurs propres traitements.

Les délais programmés de service sont 500 ms au repos et 50 ms en mode rapide. Ils s'ajoutent au temps des transactions : ce ne sont pas des périodes réelles garanties. Les changements Mint peuvent demander un travail d'affichage après 20 ms, avec un espacement de 50 ms lorsque le canal est disponible. Un entretien déjà en cours reste bloquant.

L'affirmation historique « 15 paquets I²C toutes les 500 ms » ne décrit pas ce code. Le rôle indispensable de chaque échange, et un éventuel délai de watchdog matériel, n'ont pas été isolés par des essais de suppression ; ne pas les présenter comme prouvés.

### D1, D2 et câblage

D2 est un codec HDA secondaire, pas le nom du boîtier ACM. Le code expose aussi un chemin de capture analogique secondaire : « D2 exclusivement S/PDIF » est donc une généralisation excessive des anciennes captures Windows. Cela ne démontre pas à lui seul le câblage de chaque prise XLR/3,5 mm ni le bon fonctionnement de toutes les entrées.

### Identifiants de flags : correction

Dans l'enum [`control_flag_id`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L940), `SPDIF2OUT=4`, `DAC_96KHZ=8` et `DSP_96KHZ=9`. Les identifiants historiques 12/17/16 donnés plus bas pour ces mêmes noms ne sont pas ceux du pilote publié. L'initialisation alternative fixe `SPDIF2OUT` à 0 ; une clé Windows `UseSPDIFDAC` ne doit pas être assimilée directement à ce flag.

Les tableaux physiques, GPIO et DAC historiques restent des relevés ou interprétations à qualifier par leur capture et leur version. Voir l'[accueil](home) pour l'état testé.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# AE-9 ACM Protocol

**Last updated:** 11 avril 2026

---

![cartepci](https://github.com/user-attachments/assets/f8d5531e-df28-4b41-982b-4bf7eacc418c) 
![be2592ddac329bb8bf7ed7313f5af7971e8c0c68_xlarge](https://github.com/user-attachments/assets/4e58b16f-4dea-452e-9f75-038131210951)
![ae-9-acm-has-regular-hdmi-to-mini-hdmi-cable-v0-fj9m22e0f9j51](https://github.com/user-attachments/assets/44561a42-54e7-419b-aee5-f375ed40fdc0)

## 1. Hardware Architecture

### 1.1 System Overview

The Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071, codename "Malcolm")
is a two-part audio system: a half-height PCIe card and an external breakout box
called the ACM (Audio Control Module). They communicate via a proprietary HDMI cable.

```
┌──────────────────────────── PCIe Card ──────────────────────────────────┐
│                                                                          │
│  ┌─────────────┐   HDA Link (BAR0)    ┌─────────────────────────────┐  │
│  │ HDA         ├──────────────────────►│  CA0132 D1  (addr=1)        │  │
│  │ Controller  │   verbs + DMA         │  ┌────────┐  ┌───────────┐ │  │
│  │ (BAR0)      ├──────────────────┐    │  │ 8051   │  │ Quartet   │ │  │
│  └─────────────┘  verbs only      │    │  │ µCtrl  ├──► DSP  ─────┼─┼──── I2S bus ──┐
│                   (2 ICW at boot, │    │  └────────┘  └───────────┘ │  │              │
│  ┌─────────────┐  EQ/DTS active)  │    └────────────────────────────┘  │              │
│  │ Creative    │                  │                                     │              │
│  │ Extensions  ├──► MMIO (BAR2)  │    ┌──────────────────┐             │              │
│  │ (BAR2)      │                  │    │  CA0132 D2       │             │              │
│  └──────┬──────┘                  │    │  (addr=2)        │             │              │
│         │                         └───►│  SPDIF Out ──────┼─► [Opt]    │              │
│         │                              │  (idle unless    │             │              │
│  ┌──────▼──────┐                       │   EQ/DTS active) │             │              │
│  │   CA0113    │                       └──────────────────┘             │              │
│  │ (PCI-HDA   │                                                         │              │
│  │  bridge)   │  DAC control (MMIO 0x200-0x210)                        │              │
│  └──┬────┬────┘  volume, filter, mute, gain                            │              │
│     │    │       (NOT audio signal — control only)                      │              │
│     │    │                                                               │              │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │    I2S ch0-1 │
│     │    ├───────►│ ES9038Q2M (2ch) — Front + HP (group 0x48)   ◄────┼──┼─────────────┘
│     │    │        │ → Swappable OpAmps (NJM2114D)                     │  │       │
│     │    │        │ → rear 3.5mm jacks                                │  │       │
│     │    │        │ → HDMI cable (analog out to ACM)                  │  │       │
│     │    │        └───────────────────────────────────────────────────┘  │       │
│     │    │                                                               │       │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │  I2S ch2-7
│     │    └───────►│ ESS SABRE9006AS (8ch) — Surround (group 0x49)◄───┼──┼───────┘
│     │             │ → OpAmps → rear RCA outputs                       │  │
│     │             └───────────────────────────────────────────────────┘  │
│     │                                                                    │
│     │  I2C bus                                                           │
│     │  (0xC00-0xC7F)    [ADC] ◄── Aux In                               │
│     │                                                                    │
│     │  HDMI cable: Analog audio (from ES9038Q2M) + I2C + 5V + HPD      │
└─────┼────────────────────────────────────────────────────────────────────┘
      │
      │ I2C (0xC00)
      │
┌─────▼────────────────────────────────────────────────────────────────────┐
│                    ACM Breakout Box (ANALOG ONLY)                         │
│                                                                          │
│  [XLR+48V]   [Mic 3.5mm]      [HP 3.5mm]   [HP 6.3mm]   [Volume Knob] │
│      │             │                 │            │            │         │
│  (hypothesis:  D1 NID 0x12    ┌──────▼────────────▼──────┐    │         │
│   D2 NID 0x12, (confirmed)    │ XAMP Discrete Bi-Amp     │  encoder    │
│   unconfirmed)                │ (receives analog from    │  → I2C      │
│                               │  ES9038Q2M via HDMI)     │  status     │
│                               └───────────────────────────┘             │
│                                                                          │
│  No DAC — audio arrives already analog from PCIe card ES9038Q2M         │
│                                                                          │
│  [OLED Display]   [RGB LEDs]   [SBX Button + LED]                       │
│   (I2C 0x11)      (I2C)        LED = DSP firmware internal state        │
└──────────────────────────────────────────────────────────────────────────┘
```

### 1.2 PCIe Card Components

**CA0132 D1** (HDA address 1, SSID 1102:0071) — main SoC. Contains:
- Custom "Quartet" DSP (runs `ctefx-desktop.bin`, 655,856 bytes, MXFL format)
- Intel 8051 microcontroller — handles verb processing, stream routing, parameter management
- HDA codec interface (NIDs 0x01–0x23)

**CA0132 D2** (HDA address 2, SSID 1102:0072) — secondary codec. Exclusively a SPDIF I/O
interface: receives no verbs at boot unless EQ or DTS Connect is active, in which case
it routes the encoded stream to the optical SPDIF output (NID 0x05).

| Windows Feature | D2 verbs | What D2 does |
|-----------------|----------|--------------|
| Boot / headphone / mic | 0 | idle |
| SBX profil seul | 0 | idle |
| EQ active | 44 | configure SPDIF stream on NID 0x05 |
| DTS Connect | 79 | route DTS-encoded stream to SPDIF optical |

**CA0113** — PCI-to-HDA bridge chip. Provides BAR2 MMIO registers for:
- ES9038 DAC register access (command interface 0x200–0x210)
- I2C bus controller (0xC00–0xC7C) for ACM communication
- GPIO pins (0x320)
- PLL/clock configuration

**ESS ES9038Q2M** (on PCIe card) — 2-channel DAC for Front + Headphone outputs.
CA0113 group address 0x48. Output goes to rear jacks AND via HDMI cable as analog
signal to ACM XAMP. Configured via ~18,000 I2C writes at boot under Windows.

**ESS SABRE9006AS** (on PCIe card) — 8-channel DAC for Surround channels.
CA0113 group address 0x49.

### 1.3 ACM Breakout Box Components

The ACM contains **no DAC** — digital-to-analog conversion happens on the PCIe card.

**XAMP Discrete Headphone Bi-Amp** — relay-switched amplifier. Receives analog audio
from the ES9038Q2M via HDMI cable. Impedance ranges: Low (16–31Ω), Medium (32–149Ω),
High (150–600Ω). Controlled by I2C packet `F0 85 01 02 F7`.

**OLED display** — shows volume level in dB (e.g. "-15.0"), mode ("-HP-"/"-SP-"),
or "AE-9" on boot. Controlled via I2C packet type 0x11.

**Volume knob** — hardware rotary encoder with LED ring. Generates I2C status packets
read during keepalive cycle.

**SBX button + LED** — toggles SBX audio enhancement. LED controlled by DSP firmware
internal state, not directly via I2C.

**Microphone inputs:**
- **XLR combo jack (+48V phantom)** — on ACM front panel. Likely connected to D2 NID 0x12
  (unconfirmed — no CORB capture with XLR hardware).
- **3.5mm TRS mic jack** — connected to D1 NID 0x12 (confirmed by CORB during mic use).

### 1.4 HDMI Cable

Standard HDMI Type-A to mini-HDMI cable carrying a proprietary bus (NOT standard HDMI A/V):

| Signal | Direction |
|--------|-----------|
| +5V DC power | Card → ACM |
| Analog audio L (from ES9038Q2M) | Card → ACM |
| Analog audio R (from ES9038Q2M) | Card → ACM |
| I2C SDA | Bidirectional |
| I2C SCL | Card → ACM |
| HPD (Hot Plug Detect) | ACM → Card |

### 1.5 Two DACs on PCIe Card

| Property | ES9038Q2M | SABRE9006AS |
|----------|-----------|-------------|
| Channels | 2 | 8 |
| CA0113 group | 0x48 | 0x49 |
| Output | Front + HP + HDMI analog to ACM | Center/LFE/Rear RCA |
| OpAmps | Swappable (NJM2114D) | Fixed |

---

## 2. PCI / BAR Layout

| BAR | Purpose |
|-----|---------|
| BAR0 | HDA controller (managed by `snd-hda-intel`) |
| BAR2 | Creative extensions (`spec->mem_base`) |

All ACM/DAC/GPIO communication goes through BAR2.

---

## 3. CA0113 MMIO Command Interface

### 3.1 Register Map (BAR2)

| Offset | Name | Description |
|--------|------|-------------|
| 0x204 | CMD_DATA | Command data: `(value << 8) \| target_reg` |
| 0x208 | CMD_RESPONSE | Handshake/response register |
| 0x20c | CMD_STATE | State machine control |
| 0x210 | CMD_SYNC | Sync pattern (0x7e/0x5a → expect 0xaa) |
| 0x804 | CMD_GROUP | Group address (0x48=ES9038Q2M, 0x49=SABRE9006AS) |
| 0x320 | GPIO_CTL | GPIO pin control |
| 0x854 | STATUS_1 | Command execution status (1=done) |
| 0x860 | STATUS_2 | Command completion flag (1=complete) |

### 3.2 State Machine (0x20c)

| Value | Mode | Description |
|-------|------|-------------|
| 0x800000 | Reset | Initial state after PCI reset |
| 0x800001 | Enable | After PLL/clock init. Handshake possible |
| 0x800002 | End handshake | Written after handshake token exchange |
| 0x800003 | Mode 3 | Type2 trigger / intermediate mode |
| 0x800004 | End command | Written to end each command |
| 0x800005 | Mode 5 | Type1 write trigger |

> ⚠️ **CRITICAL:** NEVER use read-modify-write on 0x20c. Always write absolute values.
> Bit 16 (8051 ACK) permanently corrupts the state if propagated.

> ⚠️ **CRITICAL:** Once the 8051 sets bit 16 of 0x20c (triggered by any HDA verb),
> group 0x48/0x49 commands are silently dropped (0x860=0). All CA0113 DAC init
> commands MUST be sent in the post-handshake block BEFORE any HDA verb.

### 3.3 Command Protocol — Type1

Writes a register value to the DAC.

```
Sync:    writel(0x7e, 0x210); readl(0x210)
         writel(0x5a, 0x210); readl(0x210); readl(0x210)

Mode 3:  writel(0x800003, 0x20c); readl(0x20c)
Group:   writel(group, 0x804);    readl(0x804)
Mode 5:  writel(0x800005, 0x20c); readl(0x20c)
Data:    writel((val << 8) | reg, 0x204); readl(0x204)

Wait:    poll bit 23 of 0x20c = 1 (response ready)

End:     writel(0x800004, 0x20c); readl(0x20c)
         writel(0x00, 0x210);     readl(0x210)
```

Ordering: mode3 → group → mode5 → data. Every `writel` is followed by a `readl` (PCI posting barrier).

### 3.4 Command Protocol — Type2

Uses mode 1 → mode 3 sequence:

```
Sync:    (same as type1)
Mode 1:  writel(0x800001, 0x20c); readl(0x20c)
Group:   writel(group, 0x804);    readl(0x804)
Mode 3:  writel(0x800003, 0x20c); readl(0x20c)
Data:    writel((val << 8) | reg, 0x204); readl(0x204)
Wait:    poll bit 23
End:     (same as type1)
```

### 3.5 Boot Handshake

```
Phase 1 — Sync
  GPIO 0x320 = 0x100 (pin 0 only)
  0x210 = 0x7e, read → 0x00
  0x210 = 0x5a, read → 0xaa          ← SYNC OK

Phase 2 — Token exchange
  0x20c = 0x800001 (mode 1)
  0x20c = 0x800003 (mode 3)
  0x208 = 0xffff (token write)
  Wait 16ms
  Read 0x208 → 0xffffff80            ← TOKEN NORMAL

Phase 3 — End handshake + re-sync
  0x20c = 0x800002 (end)
  0x210 = 0x00 (clear sync)
  Second re-sync: 0x210 = 0x7e → 0x5a → 0xaa

Phase 4 — Send ALL DAC init commands (before any HDA verb)
  All CA0113 type1/type2 for ES9038Q2M (group 0x48) and SABRE9006AS (group 0x49)
```

---

## 4. I2C Bus Protocol (ACM Communication)

### 4.1 Physical Interface (BAR2+0xC00)

| Offset | Register | Description |
|--------|----------|-------------|
| 0xC00 | I2C_DATA | Write/read data bytes |
| 0xC04 | I2C_TRIGGER | Data trigger (write 0x80 to send) |
| 0xC08 | I2C_FIFO | TX FIFO control |
| 0xC0C | I2C_STATUS | Controller status (bit 7 = RUN, set by DSP firmware) |
| 0xC14 | I2C_STATE | Bus state (Windows = 0x40 throughout boot) |
| 0xC7C | ACM_PRESENCE | 0x06=idle, 0x0f=alive, 0x1f=alive+headphone |

> **WARNING:** `readl()` on 0xC00–0xC7F during I2C sends corrupts controller state.
> Never read these registers while a transaction is in progress.

Each packet is MIDI SysEx-style framed: `0xF0 <payload bytes> 0xF7`

### 4.2 I2C Send Protocol

```
1. Write 0x83 to 0xC0C (set bit 7 = start transaction)
2. Write I2C address byte to 0xC00 (e.g. 0x0D for OLED, 0x30 for init)
3. Write 0x00 to 0xC04 (trigger)
4. Clear 0xC0C to 0x03 (clear bit 7)
5. Write 0x03 to 0xC0C repeatedly (FIFO sync — 3 times)
6. Write data bytes to 0xC08 (FIFO) with read-back after each
7. Write final byte 0xC1 to 0xC08 (end marker)
8. Write 0x80 to 0xC04 (trigger send)
9. Wait ~700µs, then read response bytes from 0xC00
```

### 4.3 ACM Init Sequence

29 SysEx packets configure the ACM at boot: display text, output mode, sample rate,
buffer config, channel enables, headphone amp, authentication handshake ("Acm1"), and
SBX state.

### 4.4 Keepalive Cycle (~500ms)

15 I2C packets sent every 500ms:
- GPIO5 watchdog (`BAR2+0x320 = 0x0105`) — **MUST** be sent or ACM powers off
- GPIO4 HP amp (`BAR2+0x320 = 0x0104`)
- ACM heartbeat ("Acm1" / "1mcA" handshake)
- Volume knob status read
- Display update

### 4.5 Packet Type Reference

| Type | Format | Description |
|------|--------|-------------|
| 0x03 | `03 03 <mode> <p1> <p2>` | SBX control. OFF: `03 03 02 00 40` |
| 0x05 | `05 03 02 <out> 00` | Output select. HP: `05 03 02 01 00` |
| 0x11 | `11 09 <9 bytes text>` | OLED display text (e.g. "AE-9") |
| 0x21 | `21 03 02 00 00` | ACK / status query |
| 0x22 | `22 02 <ch> <en>` | Channel enable. Ch1: `22 02 01 01` |
| 0x32 | `32 03 <p> <hi> <lo>` | Sample rate. 48kHz: `32 03 02 b8 0b` |
| 0x43 | `43 04 <4 bytes>` | Buffer configuration |
| 0x54 | `54 04 41 63 6d 31` | Heartbeat handshake ("Acm1") |
| 0x55 | `55 07 00 20 04 de c0 ad de` | Authentication |
| 0x81 | `81 00` | Watchdog query |
| 0x83 | `83 01 <target>` | DSP routing target |
| 0x85 | `85 01 02` | HP amp enable (triggers relay click) |
| 0xB1 | `b1 01 <ch>` | DAC channel enable |
| 0xC2 | `c2 00` | Clock sync |
| 0xD5 | `d5 03 00 20 04` | Config refresh |

---

## 5. GPIO Pins (BAR2+0x320)

| Value | Pin | Effect |
|-------|-----|--------|
| 0x0100 | 0 | Used during CA0113 handshake only |
| 0x0103 | 3 | Init sequence toggle |
| 0x0104 | 4 | Headphone amplifier power ON |
| 0x0105 | 5 | DAC board power ON (keepalive every 500ms — CRITICAL) |

> ⚠️ GPIO5 (0x0105) must be written every ~500ms or the ACM powers off,
> resetting the ES9038Q2M to power-on defaults.

---

## 6. 8051 ChipIO Parameters

### 6.1 Key Control Parameters

| Param ID | Name | Values |
|----------|------|--------|
| 0x0D | DAC2PORT | 0x04=line out, 0xA1=headphone |
| 0x17 | ASI | 0x00=reset, 0x08=initial, 0x0F=active |
| 0x1B | NUM_CHANNELS_OUT | 6 (Normal Mode) |
| 0x1D | CONN_RATE_OUT | Connection point rate |
| 0x1E | CONN_RATE_TYPE | Rate type |

### 6.2 Key Control Flags

| Flag | Name | AE-9 Value |
|------|------|------------|
| 12 | SPDIF2OUT | 1 (AE-9 only — routes via I2S to external DAC) |
| 16 | DSP_96KHZ | 1 |
| 17 | DAC_96KHZ | 1 |
| 22 | ASI_96KHZ | 1 |

### 6.3 Stream Architecture

| Stream | Function | Source | Dest | Channels |
|--------|----------|--------|------|----------|
| 0x05 | HDA → DSP | 0x43 | 0x00 | 6 |
| 0x0C | DSP → DAC (internal) | — | — | 12 |
| 0x14 | Aux stream | 0x48 | 0x70 | 2 |
| 0x18 | DSP → I2S (to DAC) | 0x09 | 0xD0 | 6 |

### 6.4 HCI Stream Descriptors (0x189000–0x189028)

| Address | Value | Description |
|---------|-------|-------------|
| 0x189000 | 0x0001F101 | Stream descriptor 0 (bit 0 = enable) |
| 0x189004 | 0x0001F101 | Stream descriptor 1 |
| 0x189008 | 0x0001F101 | Stream descriptor 2 |
| 0x189024 | 0x00014004 | Stream config |
| 0x189028 | 0x0002000F | Stream config |

### 6.5 DSPDMAC Registers (0x110000+)

| Offset | Name | Description |
|--------|------|-------------|
| 0x110F00 | DMACFG ch0 | DMA config channel 0 (HDA→DSP) |
| 0x110F10 | DMACFG ch1 | DMA config channel 1 (DSP→DAC) |
| 0x110F20 | DMACFG ch2 | DMA config channel 2 (DSP→I2S) |
| 0x110FF0 | CHNLSTART | Channel start control (bits 0–11 = enable) |
| 0x110FF4 | CHNLSTATUS | Channel status |
| 0x110FF8 | CHNLPROP | Channel properties |
| 0x110FFC | ACTIVE | Active channels bitmask (0x07 = ch0+ch1+ch2 running) |

---

## 7. SCP DSP Modules

The DSP firmware exposes modules accessible via SCP (Serial Command Protocol) through
HDA verbs on NID 0x16.

| Module | Name | Key Requests |
|--------|------|--------------|
| 0x31 | Unknown | req 0x00 |
| 0x32 | Volume/routing | req 0x00, 0x04, 0x06, 0x08 |
| 0x37 | CrystalVoice mic | req 0x02, 0x04, 0x06 |
| 0x47 | Unknown | req 0x00 |
| 0x80 | MASTERCONTROL | req 0x00 (FLOAT_ONE=Normal), 0x02, 0x0A, 0x1A, 0x1C, 0x7B |
| 0x8F | EQ bypass | req 0x01 |
| 0x95 | EQ/routing | req 0x00, 0x08, 0x14, 0x26, 0x58 |
| 0x96 | Output mutes | req 0x42–0x4E, 0x62–0x6E (channel pairs), 0x74, 0x78 |

Normal Mode: MASTERCONTROL 0x00 = FLOAT_ONE (0x3F800000).

---

## 8. HDA Pin Configuration (Normal Mode)

From Windows CORB captures:

| NID | Function | PIN_CTL | Notes |
|-----|----------|---------|-------|
| 0x02 | DAC converter | — | SET_STREAM_FORMAT 0x0035 (6ch 48kHz 32bit) |
| 0x07 | Input mixer | — | Amp gains set during init |
| 0x0B | Line out | 0x00 (OFF) | Disabled in headphone mode |
| 0x0F | Rear HP | 0x00 (OFF) | Disabled in headphone mode |
| 0x10 | Front HP | 0xC0 (OUT+HP) | Active headphone output |
| 0x12 | Mic in (3.5mm) | — | D1, confirmed by CORB |


</details>
