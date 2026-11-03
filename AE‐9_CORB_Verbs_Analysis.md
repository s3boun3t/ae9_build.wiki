# AE-9 CORB Verbs Analysis — Windows Direct Mode

## Archive Direct Mode du 16 mars — relecture du 3 novembre 2026

Cette page utilise un tiret Unicode dans son nom et constitue une analyse plus ancienne que la [page CORB combinée](AE-9_CORB_Verbs_Analysis). Elle est conservée pour ses captures ; les deux URL ne sont pas des doublons strictement identiques.

- Les propositions d'ajout dans `pcm_prepare` sont historiques et ne sont pas des étapes restant automatiquement à réaliser sur le pilote publié.
- Les identifiants sélectionnés par PARAM_EX `0x717/0x718` ne sont pas à confondre avec des adresses mémoire ChipIO.
- `0x0031` se décode en 48 kHz / 24 bits / 2 canaux ; `0x0035` en 48 kHz / 24 bits / 6 canaux selon les en-têtes HDA, et non en 44,1 kHz / 16 bits.
- Un numéro de stream tag Windows n'est pas une valeur à imposer à ALSA : les tags dépendent de l'allocation effective.
- Les mentions « notre driver n'écrit pas… » se rapportent au code de mars. Aucun rejeu des écritures 8051 ou du routeur n'a été autorisé par cette relecture.

Voir l'[accueil](home) pour l'état publié.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# AE-9 CORB Verbs Analysis — Windows Direct Mode

## Source
CORB ring buffer dumped via `qemu-monitor-command xp /256xw 0x7ecc9000`
pendant playback Windows en Direct Mode (SBX OFF, 24bit/48kHz, casque).
Date: 16/03/2026

## Captures disponibles
- `ae9_corb_dump_sbx_off.txt` — SBX désactivé, lecture en cours
- `ae9_corb_dump_sbx_on.txt` — SBX activé, lecture en cours
- `ae9_corb_dump_direct_mode.txt` — Direct Mode activé, lecture en cours
- `corb_during_play.txt` — Pendant playback Direct Mode (2ème capture)
- `corb_after_stop.txt` — Après arrêt du playback
- `corb_idle.txt` — Idle (plus de lecture)
- `rirb_direct.txt` — Réponses RIRB pendant Direct Mode

## Format des verbs HDA

```
32 bits: [Codec(4)] [NID(8)] [Verb(12)] [Param(8)]
Ou pour les verbs SET (4-bit): [Codec(4)] [NID(8)] [Verb(4)] [Param(16)]
```

Le CA0132 utilise deux NIDs pour les vendor verbs:
- **NID 0x15** (WIDGET_CHIP_CTRL) — ChipIO, 8051, streams, registres
- **NID 0x16** (WIDGET_DSP_CTRL) — DSP SCP commands, paramètres float

## Verbs Vendor CA0132 (12-bit, NID 0x15)

| Verb | Nom | Encodage CORB | Description |
|------|-----|---------------|-------------|
| 0x000 | ADDR_LOW | `0x115000xx` | Adresse basse chipio |
| 0x090 | ADDR_LOW_90 | `0x115090xx` | Adresse basse (variante 0x90xx) |
| 0x0B0 | ADDR_LOW_B0 | `0x1150B0xx` | Adresse basse (variante 0xB0xx) |
| 0x100 | ADDR_HIGH | `0x115100xx` | Adresse haute chipio |
| 0x300 | DATA_LOW | `0x1153xxxx` | Donnée basse (16 bits via set3) |
| 0x400 | DATA_HIGH | `0x1154xxxx` | Donnée haute (16 bits via set4) |
| 0x702 | PORT_ALLOC_GET | `0x11570200` | Lecture port allocation |
| 0x70C | 8051_ADDR_LOW | `0x11570Cxx` | Adresse 8051 basse |
| 0x70D | 8051_ADDR_HIGH | `0x11570Dxx` | Adresse 8051 haute |
| 0x70E | 8051_DATA | `0x11570Exx` | Donnée 8051 |
| 0x710 | CHIPIO_FLAG | `0x115710xx` | Flag/contrôle chipio |
| 0x717 | CHIPIO_REG_ADDR | `0x115717xx` | Adresse registre chipio |
| 0x718 | CHIPIO_REG_DATA | `0x115718xx` | Donnée registre chipio |
| 0xF01 | STATUS | `0x115F0100` | Lecture statut (barrier) |
| 0xF03 | STATUS3 | `0x115F0300` | Lecture statut (variante) |
| 0xF07 | STATUS7 | `0x115F0700` | Lecture statut (variante) |

## Verbs DSP SCP (12-bit, NID 0x16)

| Verb | Nom | Encodage CORB | Description |
|------|-----|---------------|-------------|
| 0x020 | SCP_MODULE | `0x116020xx` | Sélection module DSP |
| 0x108 | SCP_OFFSET | `0x116108xx` | Sélection offset dans module |
| 0x000 | SCP_DATA_LOW | `0x116000xx` | Donnée basse SCP |
| 0x100 | SCP_DATA_HIGH | `0x116100xx` | Donnée haute SCP |
| 0x140 | SCP_DATA_H40 | `0x116140xx` | Donnée haute SCP (alt) |
| 0x1C0 | SCP_DATA_HC0 | `0x1161C0xx` | Donnée haute SCP (alt2) |
| 0x1BE | SCP_DATA_HBE | `0x1161BExx` | Donnée haute SCP (alt3) |
| 0xF01 | SCP_EXEC | `0x116F0100` | Exécuter/valider commande SCP |
| 0xF02 | SCP_EXEC2 | `0x116F0200` | Exécuter (variante) |
| 0xF04 | SCP_EXEC4 | `0x116F0400` | Exécuter (variante) |
| 0x702 | SCP_CTRL | `0x11670200` | Contrôle SCP |
| 0x704 | SCP_CTRL4 | `0x11670402` | Contrôle SCP (variante) |

### Protocole SCP (NID 0x16)

Chaque commande SCP suit le pattern :
```
1. SCP_MODULE(module_id)    — sélectionner le module DSP cible
2. SCP_OFFSET(offset)       — sélectionner l'offset/paramètre
3. SCP_EXEC (0x116F0100)    — préparer
4. SCP_DATA_LOW(lo_byte)    — octet bas de la valeur
5. SCP_DATA_HIGH(hi_byte)   — octet haut de la valeur
6. SCP_EXEC (0x116F0100)    — valider l'écriture
```

Les valeurs 32 bits sont encodées comme `(DATA_HIGH << 16) | (DATA_LOW << 8)` et représentent souvent des flottants IEEE 754.

### Modules DSP connus

| Module | Description | Utilisé par |
|--------|-------------|-------------|
| 0x80 | DSP core control | SBX ON |
| 0x8F | DSP aux control | SBX ON |
| 0x95 | Output router | SBX OFF (routing direct) |
| 0x96 | Speaker tuning | Tous modes |

## Cycle de playback complet (Direct Mode)

### Phase 1: Stream Stop
```
NID02: SET_CTRL(0x0600)           — Stop stream (tag=6, channel=0)
```

### Phase 2: 8051 Setup
```
NID15: 8051_ADDR_HIGH(0xfc)       — Adresse 8051 = 0xfc07
NID15: 8051_DATA(0x07)
NID15: STATUS7                     — Barrier
```

### Phase 3: ChipIO Register Config
```
NID15: STATUS                      — Barrier
NID15: CHIPIO_REG_ADDR(0x18)      — Reg 0x18
NID15: CHIPIO_REG_DATA(0x14)      — = 0x14
NID15: CHIPIO_FLAG(0x1c)          — Flag
```

### Phase 4: DSP SCP Reset
```
NID16: SCP_MODULE(0x96)           — Module Speaker Tuning
NID16: SCP_OFFSET(0x74)           — Offset 0x74
NID16: SCP_EXEC
NID16: SCP_DATA_LOW(0x00)         — Valeur = 0x00000000
NID16: SCP_DATA_HIGH(0x00)
NID16: SCP_EXEC
```

### Phase 5: Stream Read + Config
```
NID15: ADDR_LOW_B0(0x08)          — Adresse chipio = 0x18B008
NID15: ADDR_HIGH(0x18)
NID15: PORT_ALLOC_GET              — Lecture allocation port
NID15: STATUS                      — Barrier
NID15: STATUS3                     — Barrier 2

NID15: ADDR_LOW_B0(0x08)          — Même adresse
NID15: ADDR_HIGH(0x18)
NID15: DATA_LOW(0xf0)             — Écriture = 0x000000f0
NID15: DATA_HIGH(0x00)
```

### Phase 6: 8051 Config
```
NID15: 8051_ADDR_HIGH(0x24)       — 8051 addr = 0x2408
NID15: 8051_DATA(0x08)
NID15: STATUS7
```

### Phase 7: ChipIO Register Sequence (CRITIQUE)
```
NID15: CHIPIO_FLAG(0xb8)
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x19)  →  DATA(0x43)    — Reg 0x19 = 0x43
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x1a)  →  DATA(0xd0)    — Reg 0x1a = 0xd0
NID15: CHIPIO_FLAG(0x5b)
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x1d)  →  DATA(0xd0)    — Reg 0x1d = 0xd0
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x1e)  →  DATA(0x09)    — Reg 0x1e = 0x09
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x18)  →  DATA(0x14)    — Reg 0x18 = 0x14
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x19)  →  DATA(0x43)    — Reg 0x19 = 0x43 (repeat)
NID15: CHIPIO_FLAG(0x1a)
NID15: CHIPIO_FLAG(0x1d)
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x1e)  →  DATA(0x0b)    — Reg 0x1e = 0x0b
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x18)  →  DATA(0x14)    — Reg 0x18 = 0x14
NID15: CHIPIO_FLAG(0x5b)
```

### Phase 8: Stream Start
```
NID02: SET_STREAM_FMT(0x0031)     — 44.1kHz/16bit/stereo
NID02: SET_CTRL(0x0610)           — Start stream tag=6, channel=0x10
```

### Phase 9: Post-start config
```
NID15: 8051_ADDR_HIGH(0x7d)       — 8051 addr = 0x7d15
NID15: 8051_DATA(0x15)
NID15: STATUS7

— ChipIO write 0x190060 = 0x00014000
NID15: ADDR_LOW(0x60)
NID15: ADDR_HIGH(0x19)
NID15: PORT_ALLOC_GET              — Lire port
NID15: STATUS
NID15: STATUS3
NID15: ADDR_LOW(0x60)
NID15: ADDR_HIGH(0x19)
NID15: DATA_LOW_40(0x00)           — = 0x00014000
NID15: DATA_HIGH(0x01)

— 8051 addr 0x9014
NID15: 8051_ADDR_HIGH(0x90)
NID15: 8051_DATA(0x14)
NID15: STATUS7

— ChipIO write 0x190064 = 0x00014101
NID15: ADDR_LOW(0x64)
NID15: ADDR_HIGH(0x19)
NID15: PORT_ALLOC_GET
NID15: STATUS / STATUS3
NID15: ADDR_LOW(0x64)
NID15: ADDR_HIGH(0x19)
NID15: DATA_LOW_41(0x01)           — = 0x00014101
NID15: DATA_HIGH(0x01)

— 8051 addr 0x9114
NID15: 8051_ADDR_HIGH(0x91)
NID15: 8051_DATA(0x14)
NID15: STATUS7

— ChipIO write 0x19042c = 0x00000001
NID15: ADDR_LOW_04(0x2c)
NID15: ADDR_HIGH(0x19)
NID15: DATA_LOW(0x01)
NID15: DATA_HIGH(0x00)
```

### Phase 10: Post-config
```
NID15: 8051_ADDR_HIGH(0xfc)       — 8051 addr = 0xfc07
NID15: 8051_DATA(0x07)
NID15: STATUS7
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x18)  →  DATA(0x14)
NID15: CHIPIO_FLAG(0x3c)
NID15: STATUS
NID15: CHIPIO_REG_ADDR(0x17)  →  DATA(0x0f)
```

### Phase 11: DSP cleanup
```
NID16: SCP_MODULE(0x96)
NID16: SCP_OFFSET(0x74)
NID16: SCP_EXEC
NID16: SCP_DATA_LOW(0x00) + SCP_DATA_HIGH(0x00)    — Reset
NID16: SCP_EXEC
```

### Phase 12: Stream Stop (fin du cycle)
```
NID02: SET_CTRL(0x0600)           — Stop stream
```

## Différences SBX OFF vs SBX ON

### SBX OFF uniquement
- Module 0x95 (output router) avec offsets 0x14-0x36
- Valeurs float non-nulles pour les gains
- Verbs NID 0x15 pour stream setup
- NID 0x12 SET_AMP_GAIN_MUTE

### SBX ON uniquement
- Module 0x80 (DSP core) et 0x8F (DSP aux)
- Offsets 0x44-0x70 (EQ/surround)
- Valeurs 0x3f80 (float 1.0), 0x3ecc (~0.4), 0x4100 (8.0), 0x42a0 (80.0)

### Commun aux deux
- Module 0x96 (speaker tuning) offset 0x74 = reset
- Stream format 0x0031 (44.1kHz/16bit/stereo) ou 0x0035 (48kHz)
- Stream tag 6 (SET_CTRL 0x0610)

## Registres ChipIO critiques (verb 0x717/0x718)

Windows écrit ces registres à chaque cycle de playback :
```
Reg 0x17 = 0x08 (ou 0x0f)
Reg 0x18 = 0x14
Reg 0x19 = 0x43
Reg 0x1a = 0xd0
Reg 0x1d = 0xd0
Reg 0x1e = 0x09 (ou 0x0b)
```

Notre driver n'écrit PAS ces registres. Ils peuvent contrôler le routage I2S/I2C
vers l'ACM et l'ES9038Q2M.

## Adresses ChipIO écrites pendant playback

| Adresse | Valeur | Description probable |
|---------|--------|---------------------|
| 0x18B008 | 0x000000F0 | Stream config |
| 0x190060 | 0x00014000 | Port allocation stream A |
| 0x190064 | 0x00014101 | Port allocation stream B |
| 0x19042C | 0x00000001 | Stream enable |

## 8051 Firmware addresses écrites

| Adresse 8051 | Valeur | Quand |
|---------------|--------|-------|
| 0x2408 | 0x08 | Pre-stream setup |
| 0xFC07 | 0x07 | Stop et post-config |
| 0x7D15 | 0x15 | Post-stream start |
| 0x9014 | 0x14 | Post-stream config |
| 0x9114 | 0x14 | Post-stream config |

## Conclusion et prochaines étapes

1. **Les registres ChipIO 0x17-0x1e** ne sont pas écrits par notre driver.
   Ils contrôlent probablement le routage audio vers le DAC.
   → **Implémenter dans pcm_prepare ou ae9_post_dsp_setup_ports**

2. **Les écritures 8051** (0x2408, 0xFC07, 0x7D15, 0x9014, 0x9114) ne sont
   pas faites par notre driver. Elles configurent le firmware DSP pour le playback.
   → **Implémenter dans pcm_prepare**

3. **Le stream format** Windows est 0x0031 (44.1/16/stereo) pendant le playback
   et 0x0035 (48kHz) au boot. Notre driver fait la même chose.

4. **Le stream tag** est 6 (0x0610). À vérifier que notre driver utilise le même.

5. **L'écriture à 0x19042C = 1** est un stream enable qui n'est pas dans notre code.

</details>
