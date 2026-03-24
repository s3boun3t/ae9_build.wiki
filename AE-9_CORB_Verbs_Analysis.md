# AE-9 CORB Boot Analysis — Windows vs Linux

**Date:** 22 mars 2026  
**Source:** 5 CORB dumps captured via QEMU monitor during Windows 11 VM boot (VFIO passthrough)  
**CORB address:** 0x7ecc9000, 256 entries (circular buffer)

---

## Résumé exécutif

L'analyse des 5 dumps CORB Windows révèle **3 différences critiques** entre l'init Windows et notre driver Linux :

1. **Windows utilise NID 0x02 (DAC widget) avec tag=1 et format=0x0031** pour le playback. Notre driver utilise NID 0x15 (CHIP_CTRL) avec tag=5 et format=0x0047.
2. **Windows écrit `dac2port = 0xA1` via CHIPIO_WRITE (verb 0x717/0x718)**, pas via PARAM_EX. Notre valeur 0xA1 était correcte — le test 0x90 était basé sur une mauvaise interprétation du CORB.
3. **Windows configure des paramètres ChipIO inconnus** (0x90, 0x91, 0x7D, 0xFC, 0xD3, 0xE0, 0xED, etc.) que notre driver n'envoie pas.

---

## Chronologie des dumps

| Dump | Phase | Contenu principal |
|------|-------|-------------------|
| #1 | Très tôt (pré-driver) | Vide — CORB pas encore utilisé |
| #2 | Init HDA (ctxhdb.sys) | Pin widget config, GET_PARAM enumeration, params inconnus (0xD3, 0xE0, 0xED, 0x14, 0x2E, 0x48) |
| #3 | DSP download | Boucle répétitive de CHIPIO_STATUS read + firmware write (polling DSP ready) |
| #4 | Post-DSP + playback setup | **CRITIQUE** — PLL, stream config, SCP volume, SET_STREAM_FORMAT, dac2port |
| #5 | Playback + volume | Même séquence que #4 (confirmée), puis SCP volume writes et keepalive |

---

## Découvertes critiques

### 1. NID 0x02 stream setup (DIFFÉRENT de notre driver)

**Windows (dump #4, index 3+248):**
```
NID 0x02 SET_STREAM_TAG = 1, ch = 0   (verb 0x706, val 0x10)
NID 0x02 SET_STREAM_FORMAT = 0x0031    (verb 0x2, val = 32bit/48kHz/stereo)
```

**Notre driver (pcm_prepare):**
```c
snd_hda_codec_read(codec, WIDGET_CHIP_CTRL, 0,  /* NID 0x15 */
    AC_VERB_SET_CHANNEL_STREAMID, (stream_tag << 4) | 0);  /* tag=5 */
snd_hda_codec_read(codec, WIDGET_CHIP_CTRL, 0,
    VENDOR_CHIPIO_STREAM_FORMAT, 0x0047);  /* 48kHz/32bit/8ch */
```

**Analyse:**
- Windows programme le **NID 0x02** (standard DAC converter widget) directement
- Notre driver programme le **NID 0x15** (vendor ChipIO widget)
- Tag Windows = **1**, tag Linux = **5**
- Format Windows = **0x0031** (stereo 32-bit), format Linux = **0x0047** (8ch 32-bit)
- **Verdict:** Notre driver ne programme pas le bon widget. Windows utilise le path standard HDA (NID 0x02 → DAC), pas le path DSP ChipIO.

### 2. dac2port = 0xA1 confirmé

**Windows (dump #4, index 250-251):**
```
NID 0x15 CHIPIO_WR_ADDR = 0x0D    (verb 0x717, val 0x0D)
NID 0x15 CHIPIO_WR_DATA = 0xA1    (verb 0x718, val 0xA1)
→ dac2port = 0xA1 pour headphone
```

**Windows (dump #5, index 181-182):**
```
NID 0x15 CHIPIO_WR_ADDR = 0x0D    (identique)
NID 0x15 CHIPIO_WR_DATA = 0xA1    (identique)
```

Les `PARAM_EX_ID = 0x90, 0x91` vus plus tôt sont des **control params différents**, pas dac2port. Le param 0x0D (dac2port) est écrit via le verb 0x717/0x718 (CHIPIO_WRITE), pas via 0x70D/0x70E (PARAM_EX).

**Verdict:** Notre valeur `dac2port = 0xA1` était correcte depuis le début. Remettre 0xA1.

### 3. Paramètres ChipIO inconnus

Windows écrit via PARAM_EX (verb 0x70D/0x70E) des paramètres que notre driver ne touche pas :

| Param ID | Valeur | Phase | Hypothèse |
|----------|--------|-------|-----------|
| 0x55 | 0x19 | Init HDA | Inconnu — très tôt dans l'init |
| 0xD3 | 0x18 | Init HDA | Possible: routing ou stream config |
| 0xE0 | 0x18 | Init HDA | Possible: routing ou stream config |
| 0xED | 0x18 | Init HDA | Possible: routing ou stream config |
| 0x14 | 0x19 | Init HDA | Stream connection rate? |
| 0x2E | 0x19 | Init HDA | Stream connection rate? |
| 0x48 | 0x19 | Init HDA | Stream connection rate? |
| 0x7D | 0x15 | Post-DSP | Stream ou routing config |
| 0x90 | 0x14 | Post-DSP | I2S output routing? |
| 0x91 | 0x14 | Post-DSP | I2S output routing ch2? |
| 0xFC | 0x07 | Post-DSP | Unknown — sent before stream start |
| 0x24 | 0x08 | Stream setup | Speaker routing value? |

---

## Séquence Windows playback complète (dump #4, reconstruit)

```
Phase 1: Pin widget & PLL
  NID 0x0F  PIN_WIDGET_CTL = 0x00 (disable)
  NID 0x10  PIN_WIDGET_CTL = 0xC0 (HP out enable)
  NID 0x02  SET_STREAM_TAG  tag=1, ch=0
  CHIPIO_WRITE param[0x17] = 0x08
  PLL_PMU reg 0x40 = 0xC7
  PLL_PMU reg 0x42 = 0xCD
  PLL_PMU reg 0x41 = 0xCE

Phase 2: ChipIO memory writes (0x189xxx)
  MEM[0x189000] = 0x0001F100  (via 0x500/0x510/0x530/0x540)
  MEM[0x189004] = 0x0001F100
  MEM[0x189008] = 0x0001F100
  MEM[0x189024] = 0x00058000  (≠ notre 0x00014004)
  MEM[0x189028] = 0x0002000F  (≠ notre 0x0002000F — pareil)

Phase 3: Stream routing
  CHIPIO SET param_0x7D = 0x15
  CHIPIO write addr 0x0060 = 0x4000, val = 0x0001
  CHIPIO SET param_0x90 = 0x14   (I2S output?)
  CHIPIO write addr 0x0064 = 0x4101, val = 0x0001
  CHIPIO SET param_0x91 = 0x14   (I2S output ch2?)
  CHIPIO write addr 0x042C = 0x0001, val = 0x0000
  CHIPIO SET param_0xFC = 0x07

Phase 4: Stream source/dest + DAC output
  CHIPIO_WRITE param[0x18] = 0x14 (stream addr lo)
  CHIPIO PARAM_0x10 = 0x3C        (stream control)
  CHIPIO_WRITE param[0x17] = 0x0F (stream addr hi)
  NID 0x02 SET_AMP OUT L mute → unmute (gain=0x5A)
  NID 0x02 SET_AMP OUT R mute → unmute (gain=0x5A)
  NID 0x03 SET_AMP OUT L/R mute → unmute
  NID 0x04 SET_AMP OUT L/R mute → unmute

Phase 5: SCP volume (NID 0x16 DSP writes)
  DSP module 0x32 regs 0x06, 0x08, 0x04 (volume per channel)
  DSP module 0x37 regs 0x02, 0x04, 0x06 (speaker processing?)
  NID 0x12 SET_AMP IN L/R gain=0x01

Phase 6: Final
  DSP module 0x96 reg 0x74 (SBX/effects?)
  CHIPIO_WRITE param[0x0D] = 0xA1   ← dac2port HEADPHONE
  NID 0x02 SET_STREAM_FORMAT = 0x0031 (32bit/48kHz/stereo)
```

---

## Comparaison critique : Windows vs Linux

| Étape | Windows | Linux | Match? |
|-------|---------|-------|--------|
| Stream widget | NID 0x02 | NID 0x15 | **❌ DIFFÉRENT** |
| Stream tag | 1 | 5 | **❌ DIFFÉRENT** |
| Stream format | 0x0031 (stereo 32-bit) | 0x0047 (8ch 32-bit) | **❌ DIFFÉRENT** |
| dac2port | 0xA1 (CHIPIO_WR) | 0x90 (actuellement) | **❌ À CORRIGER → 0xA1** |
| PLL regs 40/42/41 | C7/CD/CE | C7/CD/CE | ✅ |
| MEM 0x189000-0x189008 | 0x0001F100 | 0x0001F101 | **⚠️ bit 0 diffère** |
| MEM 0x189024 | 0x00058000 | 0x00014004 | **❌ DIFFÉRENT** |
| param 0x90 | 0x14 | non envoyé | **❌ MANQUANT** |
| param 0x91 | 0x14 | non envoyé | **❌ MANQUANT** |
| param 0x7D | 0x15 | non envoyé | **❌ MANQUANT** |
| param 0xFC | 0x07 | non envoyé | **❌ MANQUANT** |
| NID 0x02 SET_AMP | unmute L/R gain=0x5A | non fait | **❌ MANQUANT** |
| NID 0x10 PIN_CTL | 0xC0 (HP out) | non vérifié | **⚠️ À VÉRIFIER** |
| SCP module 0x32 | volume writes | non fait | **❌ MANQUANT** |
| Handshake 0x208 | réussi | échoue | **❌ BLOQUANT** |

---

## Hypothèses mises à jour (par priorité)

### H1 — HAUTE : NID 0x02 pas programmé

Windows programme NID 0x02 (DAC widget) avec tag=1 et format 0x0031. Notre driver ne touche jamais NID 0x02 — il programme NID 0x15 (ChipIO). Le HDA controller fait le DMA vers le stream tag configuré sur le DAC widget, pas sur le ChipIO widget. Si NID 0x02 n'a pas de stream tag, les données n'arrivent peut-être pas au DSP.

**Test:** Ajouter dans pcm_prepare :
```c
snd_hda_codec_write(codec, 0x02, 0, AC_VERB_SET_CHANNEL_STREAMID,
                    (stream_tag << 4) | 0);
snd_hda_codec_write(codec, 0x02, 0, AC_VERB_SET_STREAM_FORMAT, 0x0031);
```

### H2 — HAUTE : Params manquants (0x90, 0x91, 0x7D, 0xFC)

Windows écrit 4 params ChipIO que nous n'envoyons pas. Leur rôle exact est inconnu mais ils pourraient configurer le routing I2S.

**Test:** Ajouter dans la séquence post-DSP :
```c
chipio_set_control_param(codec, 0x7D, 0x15);
chipio_set_control_param(codec, 0x90, 0x14);
chipio_set_control_param(codec, 0x91, 0x14);
chipio_set_control_param(codec, 0xFC, 0x07);
```

### H3 — HAUTE : NID 0x02 SET_AMP unmute manquant

Windows fait un unmute explicite (SET_AMP OUT L/R gain=0x5A) sur NID 0x02, 0x03, 0x04. Notre driver ne fait pas ces unmutes.

### H4 — MOYENNE : MEM 0x189024 diffère

Windows écrit `0x00058000` à l'adresse ChipIO 0x189024, notre driver écrit `0x00014004`. C'est dans la zone audio router et pourrait affecter le pipeline.

### H5 — BASSE : Handshake 0x208

Le handshake CA0113 reste non résolu mais le BAR2 est identique à Windows sauf 0x208. Si H1+H2+H3 ne suffisent pas, le handshake redevient prioritaire.

---

## Plan d'action (prochaine session)

### Étape 1 : Remettre dac2port = 0xA1
La valeur était correcte. Le test 0x90 était une erreur d'interprétation.

### Étape 2 : Programmer NID 0x02 dans pcm_prepare
Ajouter `SET_CHANNEL_STREAMID` et `SET_STREAM_FORMAT` sur NID 0x02 en plus de NID 0x15.

### Étape 3 : Ajouter les params manquants
Envoyer 0x7D=0x15, 0x90=0x14, 0x91=0x14, 0xFC=0x07 dans la séquence post-DSP.

### Étape 4 : Unmute NID 0x02
`SET_AMP_GAIN_MUTE` OUT L/R gain=0x5A sur NID 0x02.

### Étape 5 : Tester
Si silence persiste, corriger MEM 0x189024 (0x00058000 vs 0x00014004).

---

## Fichiers référencés

- `~/ae9_build/docs/corb_boot_1.txt` à `corb_boot_5.txt` — dumps CORB bruts
- `~/ae9_build/docs/corb_during_play.txt` — CORB pendant playback Windows
- `~/ae9_build/docs/ae9_vfio_trace_windows_playback.log` — trace MMIO playback
- `~/ae9_build/docs/bar2_windows.txt` / `bar2_linux.txt` — dumps BAR2 comparés
- `/mnt/project/ca0132.c` — driver source actuel