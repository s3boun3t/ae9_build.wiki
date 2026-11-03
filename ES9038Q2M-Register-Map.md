# DAC Register Map — AE-9 Driver Reference

## État de la référence au 3 novembre 2026

Cette page conserve les tableaux issus du travail de mars-avril ; ils ne sont pas une fiche technique exhaustive des deux DAC. Les groupes CA0113 `0x48` et `0x49` doivent rester distincts. La présence des deux DAC sur la carte PCIe et le transport analogique vers l'ACM restent le modèle utilisé par le projet ; le câblage de chaque sortie n'a pas été requalifié ici.

### Ce que fait le pilote publié

- Le [routage `ae9_apply_output_path()`](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L9910) maintient l'ES9038 en fonctionnement et utilise `0x1D=0x80/0x40` comme commande de coupure de la sortie ligne, combinée au bit d'amplificateur casque dans l'ACM. La fonction réelle de ce registre n'est pas déterminable par la seule absence d'une entrée dans une fiche technique publique.
- L'affirmation historique catégorique « `0x1D` n'est PAS un registre de mute » est donc à retirer comme conclusion opérationnelle. Le comportement décrit dans le code repose sur les observations rapportées pour les cartes essayées ; il ne fournit pas une spécification universelle du silicium.
- Le [volume Master actuel](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L6784) passe par le mélangeur d'amplification HDA, avec le DSP à gain unitaire. Il n'applique plus une seconde courbe Windows et ne règle pas le volume courant en écrivant systématiquement les registres de volume des DAC.
- L'affichage ACM reflète le gain effectif, avec un plafond ALSA à 0 dB. Les anciennes valeurs DAC `0x31` ou `0x1E` sont des états de capture/init ; elles ne constituent pas un niveau de test sûr ni la consigne courante du curseur Mint.
- Les transactions UART à `0xC00` ne doivent pas être comptées comme autant d'écritures de configuration ES9038. La précédente piste « environ 18 000 écritures DAC manquantes » mélangeait les transports.
- La sortie casque a été validée sur la machine de référence. Cela ne valide pas à elle seule les sorties RCA, le multicanal, les filtres, les très hautes fréquences ou tous les bits des tableaux.

Les tables ci-dessous restent consultables comme archive datée. Les valeurs qui n'ont pas de preuve de capture ou de documentation identifiée restent à confirmer avant toute écriture matérielle. L'[accueil](home) indique la version publiée et les limites des essais.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# DAC Register Map — AE-9 Driver Reference

**Last updated:** 1er avril 2026 (session soir Opus)

The AE-9 PCIe card contains **two DAC chips**, both accessed via CA0113 MMIO bridge
commands (BAR2+0x200–0x210). The ACM breakout box has **no DAC** — it receives analog
audio from the ES9038Q2M via the HDMI cable.

---

## Critical Warning: 2 Different DACs

| DAC | CA0113 Group | Channels | Location | Register Map |
|-----|-------------|----------|----------|--------------|
| ES9038Q2M | **0x48** | 2 | **PCIe card** (near swappable OpAmps for Front/HP) | ES9038Q2M datasheet |
| SABRE9006(A) | **0x49** | 8 | PCIe card (labeled "ESS 9006 DAC for Surround") | SABRE9006A datasheet |

**PCB photo (1er avril):** Both DACs are on the PCIe card. The ACM breakout box
contains **no DAC** — only the XAMP analog headphone amplifier. The HDMI cable
carries **analog audio** from the ES9038Q2M to the ACM XAMP.

---

## 1. ES9038Q2M Registers (group 0x48)

### Core Configuration

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| 0x00 | System | 0x00 | — | System settings, reset |
| 0x01 | Input Config | 0x8C | 0xC0 | Input selection, I2S/DSD. AE-9: 0xC0 = I2S 32-bit |
| 0x02 | Mixing/Trim | 0x34 | — | Serial data mixing, trim |
| 0x04 | Automute Time | 0x00 | 0x00 | 0x00 = disabled (confirmed by CA0113 type1) |
| 0x05 | Automute Level | 0x42 | — | Signal level threshold |
| 0x06 | Deemphasis | 0x42 | — | Deemphasis filter config |

### I2S/Filter Configuration (CRITICAL)

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| **0x07** | **Filter/Mode** | 0x80 | **0x80** | Bit 7-5: filter select, **Bit 0: MUTE** (1=muted). 0x80 = apodizing fast rolloff, unmuted. 0x81 = MUTED. |
| 0x08 | GPIO Config | 0xFF | 0xFF | GPIO1-4 configuration. 0xFF = all inputs |
| 0x0A | Master Mode | 0x02 | 0x02 | Master/slave, DPLL bandwidth |
| 0x0B | DPLL | 0x20 | 0x20 | DPLL configuration |
| 0x0C | THD Comp | 0x5F | 0x5F | THD compensation |

### Volume Control

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| 0x0E | Soft Ramp | 0x8A | 0x8A | Volume ramp rate |
| **0x0F** | **Volume L** | 0x00 | **0x31** | 0x00=0dB max, 0xFF=-127.5dB. AE-9: 0x31=-24.5dB |
| **0x10** | **Volume R** | 0x00 | **0x31** | Same scale as 0x0F |

### Master Trim (32-bit, registers 0x11-0x14)

| Reg | Name | Default | Windows | Description |
|-----|------|---------|---------|-------------|
| 0x11 | Trim byte 2 | 0xFF | 0xFF | Part of 32-bit master trim |
| 0x12 | Trim byte 3 | 0xFF | 0xFF | |
| 0x13 | Trim byte 4 | 0xFF | 0xFF | |
| 0x14 | Trim MSB | 0x7F | 0x7F | Combined: 0x7FFFFFFF = 0dB |

### Extended Registers

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| 0x17-0x19 | — | 0x00 | 0x00 | Written during Windows keepalive |
| 0x1D | GPIO/Power | — | 0x40 | Connor writes 0x40 as "unmute". On Q2M this is GPIO control, **NOT a mute register** (datasheet only documents up to reg 0x1B). |

### Boot Sequence (condensed)

```
type2(0x48, 0x07, 0x00)    → Reset filter/mode
type1(0x48, 0x07, 0x01)    → I2S config
type1(0x48, 0x1d, 0x40)    → GPIO config
type1(0x48, 0x01, 0xc0)    → Input = I2S 32-bit
type1(0x48, 0x0a, 0x02)    → Master mode
type1(0x48, 0x0b, 0x20)    → DPLL bandwidth
type1(0x48, 0x04, 0x00)    → Automute disabled (×2)
type1(0x48, 0x08, 0xff)    → GPIO all inputs
type1(0x48, 0x0a, 0x06)    → Master mode variant
type1(0x48, 0x0c, 0x5f)    → THD compensation
type2(0x48, 0x0e, 0x00)    → Soft ramp reset
type1(0x48, 0x0e, 0x8a)    → Soft ramp rate
type1(0x48, 0x07, 0x81)    → MUTE (bit 0=1)
type1(0x48, 0x0f, 0x00)    → Volume L = 0dB
...
type2(0x48, 0x07, 0x00)    → Reset filter
type1(0x48, 0x07, 0x80)    → Apodizing, UNMUTED (final)
type1(0x48, 0x0f, 0x31)    → Volume L = -24.5dB
type1(0x48, 0x10, 0x31)    → Volume R = -24.5dB
```

---

## 2. SABRE9006A Registers (group 0x49) — CORRECTED 1er avril

Previously documented as "ES9038PRO (8ch)". **Confirmed SABRE9006A** by register map
comparison with ESS SABRE9006A Datasheet v1.3 (March 2021).

### Per-Channel Volume (8 channels)

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| 0x00 | Volume DAC0 | 0x00 | — | Volume in dB = -REG/2. 0x00=0dB, 0xFF=-127.5dB |
| 0x01 | Volume DAC1 | 0x00 | — | |
| **0x02** | **Volume DAC2** | 0x00 | **0x31** | **-24.5dB** (written by our driver) |
| **0x03** | **Volume DAC3** | 0x00 | **0x31** | **-24.5dB** |
| **0x04** | **Volume DAC4** | 0x00 | **0x31** | **-24.5dB** |
| **0x05** | **Volume DAC5** | 0x00 | **0x31** | **-24.5dB** |
| 0x06 | Volume DAC6 | 0x00 | — | |
| 0x07 | Volume DAC7 | 0x00 | — | |

Note: our driver writes 4 channels (0x02-0x05), not all 8. This matches Center/LFE/Rear surround layout.

### Control Registers

| Reg | Name | Default | AE-9 Boot | Description (from SABRE9006A datasheet) |
|-----|------|---------|-----------|----------------------------------------|
| 0x08 | Automute_lev | 0x68 | — | [7]: SPDIF_ENABLE, [6:0]: automute threshold |
| 0x09 | Automute_time | 0x04 | — | Time = 2096896/(REG × DATA_CLK) seconds |
| **0x0A** | **Mode Control 1** | 0x06 | **0x07** | [7:6]: bit depth (00=24bit), [5:4]: format (00=I2S), [2]: jitter reduction, [1]: bypass deemph, **[0]: MUTE** (0=unmute, 1=mute). AE-9 writes 0x07 = 24bit I2S, jitter ON, deemph bypass, **MUTE=1** |
| 0x0B | Mode Control 2 | 0x05 | — | [4:2]: DPLL bandwidth, [1:0]: deemph select |
| 0x0E | FIR Rolloff | 0x01 | — | [0]: 0=slow, 1=fast rolloff |
| 0x10 | Volume Config | 0x78 | — | [7]: channel mapping (0=8ch, 1=2ch), [3]: automute loopback |

### FIR Filter / Extended Registers

| Reg | Name | Default | AE-9 Boot | Description |
|-----|------|---------|-----------|-------------|
| **0x18** | — | — | **0xFF** | Possibly FIR Programmable Filter Coefficient (datasheet reg 19-23) |
| **0x19** | — | — | **0xFF** | |
| **0x1A** | — | — | **0x00** | |
| **0x1B** | — | — | **0x70** | |

### Master Trim (32-bit, registers 24-27, SABRE9006A only)

| Reg | Name | Default | Description |
|-----|------|---------|-------------|
| 0x18 (24) | Trim LSB | — | 32-bit signed, max 0x7FFFFFFF |
| 0x19 (25) | Trim | — | |
| 0x1A (26) | Trim | — | |
| 0x1B (27) | Trim MSB | — | |

**Note:** Registers 24-27 overlap with our 0x18-0x1B writes. Our values (0xFF, 0xFF, 0x00, 0x70)
as a 32-bit master trim = `0x7000FFFF` — not full scale. This may be intentional (reduced
output level for surround channels) or a coincidence if Creative uses different register mapping.

### Status Registers (read-only)

| Reg | Name | Description |
|-----|------|-------------|
| 64 (0x40) | DAC Status | [7:5]: Chip_id (returns 4 for SABRE9006A), [1]: automute status, [0]: lock status |
| 66-69 | DPLL_NUM | 32-bit, Fin = (DPLL_NUM × FMCLK) / 2³² |

---

## 3. Key Findings from Debug Sessions

1. **Group 0x48 reg 0x07 bit 0 is MUTE**: Writing 0x81 mutes the DAC. Fixed in driver.
2. **Group 0x48 reg 0x1D is NOT a mute register**: Connor assumed soft-unmute. On Q2M it's GPIO control.
3. **Volume scale (both DACs)**: 0x00 = 0dB (max), 0xFF = -127.5dB (min), 0.5dB steps.
4. **Automute disabled** on group 0x48 (reg 0x04=0x00) to prevent silence during DSP init.
5. **Windows keepalive**: Writes master trim + volume to group 0x48 every ~500ms during playback.
6. **Group 0x49 reg 0x0A = 0x07**: This sets MUTE=1 on the SABRE9006A. Possibly intentional during init, but the driver never unmutes it (writes 0x06 to clear bit 0). This could mean surround channels are muted — investigate if rear PCIe output is ever needed.

---

## 4. CA0113 Command Protocol (shared by both groups)

### Type1 (register write)

```
0x210 = 0x7e, 0x5a              (sync)
0x20c = ctrl | 0x01              (mode 5 = type1 trigger)
0x804 = group                    (0x48 or 0x49)
0x204 = (val << 8) | reg         (data: value high, register low)
wait → read 0x860               (expect 1 = done)
0x20c = 0x800004                 (back to idle)
0x210 = 0x00                     (clear sync)
```

### Type2 (register reset-then-write)

```
Same as type1, but uses mode 3 first (0x800003) to reset register to default,
then mode 5 (0x800005) to write the new value.
```

---

## References

- ES9038Q2M Datasheet Rev 1.3 (July 2019)
- **SABRE9006A Datasheet v1.3 (March 2021)** — confirmed register map match for group 0x49
- `AE9_ACM_PROTOCOL_updated.md` — CA0113 command protocol
- `ca0132.c` — CA0113 boot command sequence
- PCB photo analysis (1er avril 2026) — DAC chip identification

</details>
