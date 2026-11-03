# DSP & ChipIO Architecture — AE-9 Technical Reference

## État de la référence au 3 novembre 2026

La référence logicielle actuelle est [`bb23212`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c), dérivée de DarkNikGr `f33f44c`, avec deux modules externes : `snd-hda-core` et `snd-hda-codec-ca0132`. Les diagrammes et tableaux de l'archive ci-dessous décrivent l'ancien travail, pas automatiquement cette version.

### Corrections établies ou limites à respecter

- **D1/D2 :** D2 n'est pas le boîtier ACM. Le [code de construction des PCM](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L7700) expose aussi de la capture analogique secondaire. Les anciennes captures sans verbes D2 pendant la lecture casque ne prouvent pas une fonction matérielle exclusivement S/PDIF.
- **ACM :** BAR2+`0xC00`/`0xC0C`/`0xC14` est utilisé comme UART par le pilote. Le « RUN bit I²S » attribué à `0xC0C` ne doit plus servir de preuve que le DSP produit ou non du son. Voir le [protocole ACM](AE9_ACM_PROTOCOL.md).
- **Moteur DAC :** les commandes CA0113 `0x48`/`0x49` et le transport UART ACM sont distincts. La correction interne du 11 avril, déjà conservée dans l'archive, contredit l'ancien verrouillage supposé par le bit 16 ; un readback `0x860=0` ne suffit pas à conclure à un échec.
- **SCP GET :** l'archive rapporte des réponses spontanées reçues au boot, puis des difficultés de rapprochement des en-têtes. Elle ne justifie donc ni « callback jamais déclenché » ni « tous les CA0132 sont défectueux ». Aucun nouveau diagnostic SCP global n'a été réalisé pour cette mise à jour documentaire.
- **Firmware :** le [code demande aussi `ae9-dsp-output-overlay.bin`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L9070), fragment de programme DSP de 432 octets. L'identité supposée du seul firmware principal avec Windows ne suffit pas à déclarer toute l'initialisation identique.
- **DMA et routeur :** les valeurs de mars-avril sont liées à leurs captures. Ne pas déduire le résultat audible du seul registre `ACTIVE`, ni transformer les anciens compteurs figés en panne actuelle.
- **Découpage des champs du routeur :** la description historique « bits 31:18 = 1 » est incompatible avec l'exemple `0x0001E0C0` (ces bits valent 0). Le découpage exact doit être revalidé avant d'écrire un décodeur.
- **Espaces d'adressage :** offsets MMIO BAR2, paramètres ChipIO/8051 et adresses mémoire DSP ne sont pas interchangeables. Les verbs PARAM_EX `0x717/0x718` transportent un identifiant puis sa valeur ; ils ne sont pas à traiter automatiquement comme des adresses de mémoire ChipIO.

### Intégration ALSA et ABI

Le conflit de profil casque qui coupait `Front` est traité par un contrôle partagé `Headphone+LO`. Le Master utilise les pas dB annoncés par ALSA ; l'ACM affiche le gain effectif. La synchronisation volume/muet utilise le mélangeur matériel ; une ancienne règle `api.alsa.soft-mixer=true` doit être corrigée si elle subsiste.

L'adaptation de [`hda_multi_out`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/hda_local.h#L205) ajoute `share_spdif_kctl` pour le noyau XanMod 7.2.14 étudié. Son absence faisait chevaucher une écriture du helper SPDIF natif avec les broches de sortie. Cette compatibilité de structure doit être vérifiée pour toute nouvelle cible ; compiler ne suffit pas.

Les essais locaux plus récents du cœur HDA à portée PCI et de l'émission molette ne sont pas inclus dans le commit publié ci-dessus. Voir l'[accueil](home) pour la séparation entre publication et expérimentation.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# DSP & ChipIO Architecture — AE-9 Technical Reference

Technical reference for the CA0132 DSP, 8051 microcontroller, ChipIO audio router,
stream management, and dual-codec architecture for the Sound Blaster AE-9.

**Last updated:** 11 avril 2026 (soir)

---

## 1. Hardware Block Diagram

```
┌──────────────────────────── PCIe Card ──────────────────────────────────┐
│                                                                          │
│  ┌─────────────┐   HDA Link (BAR0)    ┌─────────────────────────────┐  │
│  │ HDA         ├──────────────────────►│  CA0132 D1  (addr=1)        │  │
│  │ Controller  │   verbs + DMA         │  ┌────────┐  ┌───────────┐ │  │
│  │ (BAR0)      ├──────────────────┐    │  │ 8051   │  │ Quartet   │ │  │
│  └─────────────┘  verbs only      │    │  │ µCtrl  ├──► DSP  ─────┼─┼──── I2S bus ──┐
│                   (D2: idle unless │    │  └────────┘  └───────────┘ │  │              │
│  ┌─────────────┐   EQ/DTS active) │    └────────────────────────────┘  │              │
│  │ Creative    │                  │                                     │              │
│  │ Extensions  ├──► MMIO (BAR2)  │    ┌──────────────────┐             │              │
│  │ (BAR2)      │                  │    │  CA0132 D2       │             │              │
│  └──────┬──────┘                  │    │  (addr=2)        │             │              │
│         │                         └───►│  SPDIF Out ──────┼─► [Opt]    │              │
│  ┌──────▼──────┐                       └──────────────────┘             │              │
│  │   CA0113    │                                                         │              │
│  │  (bridge)   │  DAC control (MMIO 0x200-0x210)                        │              │
│  └──┬────┬────┘                                                          │              │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │    I2S ch0-1 │
│     │    ├───────►│ ES9038Q2M (2ch) — Front + HP (group 0x48)   ◄────┼──┼─────────────┘
│     │    │        └───────────────────────────────────────────────────┘  │       │
│     │    │ ctrl   ┌───────────────────────────────────────────────────┐  │  I2S ch2-7
│     │    └───────►│ ESS SABRE9006AS (8ch) — Surround (group 0x49)◄───┼──┼───────┘
│     │             └───────────────────────────────────────────────────┘  │
│     │  I2C (0xC00) → HDMI cable → ACM                                   │
└─────┼────────────────────────────────────────────────────────────────────┘
```

---

## 2. Dual-Codec Architecture

### 2.1 Overview

The AE-9 has two CA0132 codecs on the HDA link:

| Codec | Address | SSID | Role |
|-------|---------|------|------|
| D1 | 1 | 1102:0071 | Main audio (DSP, DAC, headphone, mic, streams) |
| D2 | 2 | 1102:0072 | SPDIF I/O only (idle unless EQ/DTS active) |

### 2.2 D2 Activation Conditions

| Windows Feature | D2 verbs | What D2 does |
|-----------------|----------|--------------|
| Boot / headphone / mic | 0 | idle |
| SBX profil | 0 | idle |
| EQ active | 44 | configure SPDIF stream on NID 0x05 |
| DTS Connect | 79 | route DTS-encoded stream to SPDIF optical |

### 2.3 D2 NID Map

```
Audio Outputs:
  NID 0x02 → NID 0x0f (HP Out Ext Rear)
  NID 0x03 → NID 0x10 (HP Out Ext Front)
  NID 0x04 → NID 0x11 (Line In RCA, bidirectional)
  NID 0x05 → NID 0x0c (SPDIF Out Optical — active for EQ/DTS)
  NID 0x06 → NID 0x0d (SPDIF Out 2)

Audio Inputs:
  NID 0x07 ← NID 0x12 (Mic XLR/Analog)
  NID 0x08 ← NID 0x11 (Line In RCA)
  NID 0x09 ← NID 0x0e (SPDIF In Optical)

Vendor Widgets:
  NID 0x15 = ChipIO (responds 0x0 to GET_PARAM)
  NID 0x16 = DSP Control (responds 0x1)
```

All D2 pin DefaultAssociation = 0xF (unused). No analog PCM exposed.

---

## 3. CA0132 D1 Internal Architecture

### 3.1 The 8051 Microcontroller

The CA0132 contains an Intel 8051-compatible microcontroller that:

- Manages the HDA verb interface (receives verbs from host, sends responses)
- Controls the ChipIO audio router (0x189000–0x190xxx regions)
- Manages stream descriptors and DMA channel allocation
- Handles SCP communication with the DSP
- Runs firmware from internal ROM (not the uploaded ctefx-desktop.bin)

NID 0x15 `SET_CHANNEL_STREAMID` is received by the 8051 but takes no action.
Stream setup is done entirely through ChipIO verbs (PARAM_EX: 0x717/0x718).

### 3.2 The Quartet DSP

A 4-core 32-bit TIMD (Thread Interleaved Multiple Data) processor.

**Firmware:** `ctefx-desktop.bin` — 655,856 bytes, 7 MXFL sections, DEADBEEF end marker.

**Memory map:**
- XRAM: 0x00000–0x37FFF (32-bit words, 0xE000 entries)
- AXRAM: 0x3C000–0x3FFFF (auxiliary XRAM, 0x1000 entries)
- YRAM: 0x40000–0x5FFFF (32-bit words, 0x8000 entries)
- AYRAM: 0x78000–0x7BFFF (auxiliary YRAM, 0x1000 entries)
- Program memory (UC): 0x80000–0xBFFFF (25-bit instruction words)
- DSP config/DMA: 0x100000+ (DSPDMAC registers)

### 3.3 Signal Flow

```
Host ──HDA verbs──► 8051 ──SCP──► DSP Quartet
              │                        │
              │ ChipIO router          │ DMA (ch0/1/2)
              ▼                        ▼
        Stream mgmt              Audio processing
        (0x189xxx)              (SBX, EQ, CrystalVoice)
                                       │
                                       ▼ I2S
                                  ES9038Q2M DAC
                                       │
                                  Analog → HDMI → ACM
```

---

## 4. ChipIO Audio Router

### 4.1 Overview

Memory-mapped region at **HCI 0x190000–0x1903FC**. Each 32-bit entry connects one audio
channel from a source port to a destination port.

### 4.2 Entry Format

```
Bits [31:18] = 0x0001 (active marker)
Bits [17:16] = Status: 0=inactive, 1=active, 3=SRC port
Bits [15:8]  = Source port ID
Bits [7:0]   = Destination port ID
```

### 4.3 AE-9 Router State (at boot)

**Stream 0x0c (DSP→DAC) — 12 entries at 0x190030:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190030 | 0x0001E0C0 | E0→C0 |
| 0x190034 | 0x0001E1C1 | E1→C1 |
| ... | ... | (12 channels total) |
| 0x19005C | 0x0001EDCB | ED→CB |

**Stream 0x18 (DSP→I2S) — 6 entries at 0x1900D0:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x1900D0 | 0x000140C0 | 40→C0 |
| 0x1900D4 | 0x000141C1 | 41→C1 |
| 0x1900D8 | 0x000150C2 | 50→C2 |
| 0x1900DC | 0x000151C3 | 51→C3 |
| 0x1900E0 | 0x000160C4 | 60→C4 |
| 0x1900E4 | 0x000161C5 | 61→C5 |

**Stream 0x05 (HDA→DSP) — 6 entries at 0x190090:**

| Offset | Value | Source→Dest |
|--------|-------|-------------|
| 0x190090 | 0x0001B904 | B9→04 |
| 0x190094 | 0x0001A905 | A9→05 |
| 0x190098 | 0x0003B0B9 | B0→B9 (SRC) |
| 0x19009C | 0x0003A0A9 | A0→A9 (SRC) |
| 0x1900A0 | 0x000191C0 | 91→C0 |
| 0x1900A4 | 0x000181C1 | 81→C1 |

---

## 5. Stream Architecture

### 5.1 AE-9 Streams

| Stream ID | Function | Src | Dst | Channels |
|-----------|----------|-----|-----|----------|
| 0x05 | HDA → DSP | 0x43 | 0x00 | 6 |
| 0x0C | DSP → DAC (internal) | — | — | 12 |
| 0x14 | Aux stream | 0x48 | 0x70 | 2 |
| 0x18 | DSP → I2S (to ES9038Q2M) | 0x09 | 0xD0 | 6 |

### 5.2 HCI Stream Descriptors (0x189000)

| Address | Value | Description |
|---------|-------|-------------|
| 0x189000 | 0x0001F101 | Stream descriptor 0 (bit 0 = enable) |
| 0x189004 | 0x0001F101 | Stream descriptor 1 |
| 0x189008 | 0x0001F101 | Stream descriptor 2 |
| 0x189024 | 0x00014004 | Stream config |
| 0x189028 | 0x0002000F | Stream config |

### 5.3 EXRAM Offset Table

| XRAM Addr | Stream | Offset |
|-----------|--------|--------|
| 0x1584 | 0x0C (DSP→DAC) | 0x0C |
| 0x157D | 0x05 (HDA→DSP) | 0x24 |
| 0x1590 | 0x18 (DSP→I2S) | 0x34 |

### 5.4 Control Parameters

| ID | Name | AE-9 Value | Description |
|----|------|-----------|-------------|
| 0x0D | DAC2PORT | 0xA1 | Output routing (headphone) |
| 0x17 | ASI | 0x0F | Audio Stream Input (active) |
| 0x1B | NUM_CHANNELS_OUT | 6 | Normal Mode output channels |
| 0x1D | CONN_RATE_OUT | 0xD0 | Connection point for rate |
| 0x1E | CONN_RATE_TYPE | 0x0B | Rate type (96kHz) |

### 5.5 ASI Initialization Cycle

The ASI parameter requires a specific initialization sequence used by AE-5, AE-7, and ZxR:

```
1. chipio_set_control_flag(CONTROL_FLAG_ASI_96KHZ, 1)
2. SET_PROC_STATE 0x83 on NID 0x15
3. ASI = 0 (reset)
4. SET_COEF_INDEX 0x00 on NID 0x17
5. chipio_8051_write_exram(0xFA92, 0x22)  ← RET instruction prevents 8051 override
6. PLL setup
7. Stream setup (ASI transitions: 0 → 4/8 → 7/0xF)
```

The exram write at 0xFA92 patches a function entry point with a RET instruction,
preventing the 8051 from reconfiguring ASI autonomously.

---

## 6. DSP DMA System

### 6.1 Global Registers

| HCI Offset | Name | Description |
|------------|------|-------------|
| 0x110F00 | DMACFG ch0 | DMA config channel 0 (HDA→DSP) |
| 0x110F04 | DSPADROFS ch0 | DSP address offset ch0 |
| 0x110F08 | XFRCNT ch0 | Transfer count ch0 |
| 0x110F0C | IRQCNT ch0 | IRQ count ch0 |
| 0x110F10 | DMACFG ch1 | DMA config channel 1 (DSP→DAC) |
| 0x110F18 | XFRCNT ch1 | Transfer count ch1 |
| 0x110F20 | DMACFG ch2 | DMA config channel 2 (DSP→I2S) |
| 0x110F28 | XFRCNT ch2 | Transfer count ch2 |
| 0x110FC0–FC8 | AUDCHSEL ch0–2 | Audio channel selection bitmask |
| 0x110FF0 | CHNLSTART | Channel start bitmask (bits 0–11 = enable) |
| 0x110FF4 | CHNLSTATUS | Channel status + interrupt enables |
| 0x110FF8 | CHNLPROP | Channel properties |
| 0x110FFC | ACTIVE | Active channels bitmask (0x07 = ch0+ch1+ch2 running) |

### 6.2 DMACFG Register Format

```
Bits [16:0]   = DBADR — DMA base address
Bit  [17]     = LP — 0=single, 1=looping
Bit  [18]     = AINCR — address increment mode
Bit  [19]     = DWR — 0=DMA read, 1=DMA write
Bits [23:20]  = AJUMP — address jump
Bits [25:24]  = AMODE — 0=linear, 2=word interleave, 3=group interleave
Bit  [26]     = LK — link
Bits [31:27]  = AICS — audio input channel select
```

### 6.3 I2S RUN Bit (0xC0C bit 7)

The I2S controller RUN bit at BAR2+0xC0C bit 7 is set by the DSP firmware
when the audio pipeline is correctly established. CPU writes of 0x83 are accepted
at init but subsequently ignored. Under working conditions (Windows), 0xC0C reads
0x83; when the DSP pipeline is not active, it reads 0x03.

---

## 7. BAR2 MMIO Register Map

### 7.1 Register Zones

| Offset Range | Purpose |
|-------------|---------|
| 0x01C | HW control (I2S clock reset) |
| 0x100 | Clock/interrupt config |
| 0x200–0x210 | CA0113 command interface (DAC register access) |
| 0x304 | GPIO mask |
| 0x320 | GPIO data (0x0105=DAC power, 0x0104=HP amp) |
| 0x400–0x4FC | Stream/interrupt init (one-shot at boot) |
| 0x800–0x86C | DMA/clock config |
| 0xC00–0xC0C | I2C controller (ACM communication) |
| 0xC14 | I2C status |
| 0xC7C | ACM presence |

### 7.2 CA0113 Command Interface

The CA0113 bridge provides a MMIO command interface at BAR2+0x200-0x210 for controlling
the ES9038Q2M and SABRE9006AS DACs (volume, filter, mute, gain).

**Command protocol (type1 = ca0113_mmio_command_set):**
```
1. Sync: writel(0x7e, 0x210); readl(0x210); writel(0x5a, 0x210); readl(0x210); readl(0x210)
2. Mode:  writel(0x00800005, 0x20c)
3. Group: writel(group, 0x804)          — 0x48=ES9038Q2M, 0x49=SABRE9006AS, 0x30=CA0113
4. Mode:  writel(0x00800005, 0x20c)
5. Data:  writel((value<<8)|target, 0x204)
6. Wait:  msleep(20)
7. Read:  readl(0x860); readl(0x854); readl(0x840)
8. End:   writel(0x00800004, 0x20c)
```

**Command protocol (type2 = ca0113_mmio_command_set_type2):**
Same as type1 but step 2 uses `writel(0x00800003, 0x20c)` (mode3 instead of mode5).

Key rules:
- The `0x860` readback may be 0 after the 8051 processes its first HDA verb — this does
  NOT mean the command failed. Commands still reach the DAC regardless of the 0x860 value.
- No handshake is required before sending CA0113 commands.
- Token 0xffffff80 at 0x208 is normal (not an error).
- `msleep(20)` between commands is required for consistent behavior.

> **CORRECTION (11 avril 2026):** Earlier versions of this page stated that "bit 16
> of 0x20c permanently blocks DAC commands" and that "all DAC init commands must be
> sent before any HDA verb." Both claims are **incorrect**. Testing confirmed that
> CA0113 commands reach the DAC even when 0x860 reads 0. No pre-HDA-verb ordering
> constraint exists.

### 7.3 Post-Handshake DAC Commands

**ES9038Q2M (group 0x48) — Front/HP DAC:**

| Target | Value | Function |
|--------|-------|----------|
| 0x07 | 0x01→0x81→0x80 | Filter select |
| 0x0a | 0x02, 0x06, 0x02 | Input / automute config |
| 0x0b | 0x20 | THD compensation |
| 0x0c | 0x5f | Soft ramp / DPLL |
| 0x0e | 0x8a (type2) | GPIO/status |
| 0x04 | 0x00 (×2) | SPDIF config |
| 0x06 | 0x40 | Deemphasis |
| 0x08 | 0xff | Volume ramp rate |
| 0x01 | 0xc0 | System config |
| 0x0f | 0x00→0x1e→0x31 | Volume L |
| 0x10 | 0x00→0x1e→0x31 | Volume R |
| 0x11–0x14 | 0xff/0x7f | Master trim |
| 0x0d | 0x40→0x00 | Automute config |
| 0x1d | 0x40→0x80 | Soft start → normal |

**SABRE9006AS (group 0x49) — Surround DAC:**

| Target | Value | Function |
|--------|-------|----------|
| 0x0a | 0x07, 0x06, 0x07 | System config |
| 0x0e | 0x01 (type2) | Clock/DSD |
| 0x00–0x01 | 0xff | Volume ch1–2 |
| 0x02–0x05 | 0x31/0x1e | Config/volume |
| 0x06–0x07 | 0xff | Volume ch7–8 |
| 0x10 | 0x7f | Master trim |
| 0x18–0x19 | 0xff | Mute config |
| 0x1a | 0x00 | GPIO |
| 0x1b | 0x70 | DPLL/jitter |

### 7.4 I2C Controller (0xC00–0xC7F)

See [AE9_ACM_PROTOCOL](AE9_ACM_PROTOCOL) §4 for full I2C protocol.

Key registers:

| Offset | Name | Description |
|--------|------|-------------|
| 0xC00 | I2C_DATA | Write/read data bytes |
| 0xC04 | I2C_TRIGGER | Data trigger |
| 0xC08 | I2C_FIFO | TX FIFO control |
| 0xC0C | I2C_STATUS | Controller status (bit 7 = RUN) |
| 0xC14 | I2C_STATE | Bus state (Windows = 0x40) |
| 0xC7C | ACM_PRESENCE | 0x06=idle, 0x0f=alive, 0x1f=alive+headphone |

> **WARNING:** `readl()` on 0xC00–0xC7F during I2C sends corrupts controller state.

### 7.5 GPIO (0x320)

| Value | Function |
|-------|----------|
| 0x0105 | GPIO5 = DAC board power ON (keepalive every 500ms) |
| 0x0104 | GPIO4 = HP amplifier relay ON |

---

## 8. SCP (Shared Command Protocol)

### 8.1 Overview

SCP is the communication protocol between the 8051 and the Quartet DSP.
Commands are sent via NID 0x16 using HDA verbs.

**Float encoding:** SCP data uses IEEE 754 float32, transmitted as two 16-bit words:
- DATA_LOW verb (0x000) + 16-bit param = low word
- DATA_HIGH verb (0x100) + 16-bit param = high word

> **Note:** These verbs use 16-bit parameters that overflow into the verb field of the
> CORB. A CORB entry like `0x11609000` is verb=0x000 param=0x9000, not verb=0x090 param=0x00.

### 8.2 Key DSP Modules

| Module | Function | Key Requests |
|--------|----------|--------------|
| 0x31 | Unknown | req 0x00 |
| 0x32 | Volume | req 0x02 (balance), 0x03 (vol L), 0x04 (vol R) |
| 0x37 | CrystalVoice mic | req 0x02 (mode), 0x04/0x06 (levels, real-time) |
| 0x47 | Unknown | req 0x00 = ZERO |
| 0x80 | MASTERCONTROL | req 0x00 (FLOAT_ONE=Normal Mode), 0x02, 0x0A, 0x1A, 0x1C, 0x7B |
| 0x8F | EQ bypass | req 0x01 |
| 0x95 | EQ/routing | req 0x00, 0x08, 0x14, 0x26, 0x58 |
| 0x96 | Output mutes | req 0x42–0x6E (channel pairs), 0x74/0x75 (L/R output) |

### 8.3 Module 0x96 Request Map

| Req | Function |
|-----|----------|
| 0x00, 0x04, 0x08, 0x0e | SBX enables (Crystalizer, Bass, Smart Vol) |
| 0x12–0x28 | EQ bands (10 bands × 2) |
| 0x2a | Mute control |
| 0x2e | Speaker size (80Hz crossover) |
| 0x30 | Bass redirection |
| 0x3a, 0x3c, 0x3e | Headroom, speaker mute |
| 0x42–0x4e | SBX channel mutes ch1–7 |
| 0x50 | Dialog+ level |
| 0x62–0x6e | Direct channel mutes ch1–7 |
| 0x70 | Smart Vol level |
| 0x74, 0x75 | Output L/R (mute/unmute) |

### 8.4 SCP GET Limitation

SCP GET commands (read DSP parameter values) require an unsolicited response from the
DSP via a polling loop. The DSP **does** generate unsolicited responses — approximately
96 are received at boot via the `ca0132_process_dsp_response` callback. However,
`dspio_get_response_data()` often fails to match the expected SCP header, causing
GET requests to time out. SCP SET commands (fire-and-forget) work normally with
zero failures when the DSP is in a healthy state.

> **CORRECTION (11 avril 2026):** Earlier versions stated that unsolicited responses
> "never fire." This is incorrect — they fire ~96 times at boot. The issue is in the
> response header matching logic, not in IRQ delivery.

---

## 9. HDA Pin Configuration (Normal Mode)

| NID | Function | PIN_CTL | Notes |
|-----|----------|---------|-------|
| 0x02 | DAC converter | — | SET_STREAM_FORMAT 0x0035 (6ch 48kHz 32bit) |
| 0x07 | Input mixer | — | Amp gains set during init |
| 0x0B | Line out | 0x00 (OFF) | Disabled in headphone mode |
| 0x0F | Rear HP | 0x00 (OFF) | Disabled in headphone mode |
| 0x10 | Front HP | 0xC0 (OUT+HP) | Active headphone output |
| 0x12 | Mic in (3.5mm) | — | D1 codec |

---

## 10. AE-9 vs AE-7 Differences

| Feature | AE-7 | AE-9 |
|---------|------|------|
| SSID | 1102:0070 | 1102:0071 |
| UseSPDIFDAC (oem19.inf) | 0 | 1 |
| UseAltDACMapping | 0 | 0 |
| SPDIF2OUT control flag | 0 | 1 |
| Stream 0x18 dest | 0xD0 | 0xD0 |
| MASTERCONTROL 0x80/0x00 | FLOAT_THREE | FLOAT_ONE (Normal Mode) |
| Headphone NID | out_pins[1] = 0x0F | out_pins[2] = 0x10 |
| ACM | No | Yes (XAMP, OLED, XLR mic, volume knob) |
| I2C traffic at boot | Minimal | ~18,000 writes (28 unique packets — all ACM keepalive, no DAC config) |
| PLL PMU registers | 5 entries | 7 entries (0x44, 0x43, 0x45, 0x40, 0x42, 0x41, 0x51) |
| register_set data[0],[2] | 0x0f | 0x3f |
| 0x01c value | 0x00880680 | 0x00880480 |
| 0x18b030 value | 0x00000020 | 0x00000027 |
| ca0132_alt_init GPIO | ca0113_mmio_command_set(0x30, 0x32, 0x3f) | ca0113_mmio_gpio_set(3, false) |
| Output cmd_cnt | 6 | 4 |
| ae5_register_set | SFR 0x90 writes | No SFR 0x90 writes |

</details>
