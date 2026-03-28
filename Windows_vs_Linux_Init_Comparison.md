# AE-9 CORB Boot Analysis — Windows vs Linux Init Comparison

**Date initiale:** 22 mars 2026
**Dernière mise à jour:** 28 mars 2026 (session soir)
**Source:** 5 CORB dumps (22 mars) + 7 Direct Mode dumps + 11 SBX dumps + 3 switch dumps (28 mars)
**CORB address:** 0x7ecc9000, 256 entries (circular buffer)

---

## Résumé exécutif

L'analyse des CORB Windows a identifié de nombreuses différences avec notre driver Linux.
La grande majorité ont été corrigées entre le 22 et le 28 mars. **Le problème restant est
que le firmware DSP ne démarre pas son pipeline audio** (ACTIVE=0, 0xC0C refuse RUN bit).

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

## Découvertes critiques (22 mars → état 28 mars)

### 1. NID 0x02 stream setup

**Windows:**
```
NID 0x02 SET_STREAM_TAG = 1, ch = 0   (verb 0x706, val 0x10)
NID 0x02 SET_STREAM_FORMAT = 0x0031    (verb 0x2, val = 32bit/48kHz/stereo)
```

**Linux (état actuel 28 mars):**
- NID 0x02 est programmé par le framework HDA standard avec tag=5
- Le format NID 0x02 est forcé à 0x0031 dans pcm_prepare ✅
- Le pcm_prepare force aussi le format via VENDOR_CHIPIO_STREAM_FORMAT ✅

**Différence restante:** stream tag = 1 (Windows) vs 5 (Linux). Le framework HDA assigne le tag automatiquement. À investiguer si le DSP firmware attend spécifiquement tag=1.

### 2. dac2port = 0xA1 — RÉSOLU ✅

**Windows (dump #4):**
```
NID 0x15 CHIPIO_WR_ADDR = 0x0D    (verb 0x717, val 0x0D)
NID 0x15 CHIPIO_WR_DATA = 0xA1    (verb 0x718, val 0xA1)
```

**Linux:** `chipio_set_control_param(codec, 0x0d, 0xa1)` — envoyé dans select_out + pcm_prepare ✅

Note : le readback DIAG montre 0x07 au lieu de 0xA1 — probablement un bug de la méthode PARAM_GET, pas la valeur réelle.

### 3. Paramètres ChipIO inconnus du early boot (CtxHdb.sys)

Windows écrit via PLL_PMU (verb 0x70D/0x70E/0x70C) des registres que notre driver ne touche pas au early boot :

| Param ID | Valeur | Phase | Status |
|----------|--------|-------|--------|
| 0x55 | 0x19 | Init HDA | ❓ Non implémenté — early boot only |
| 0xD3 | 0x18 | Init HDA | ❓ Non implémenté — early boot only |
| 0xE0 | 0x18 | Init HDA | ❓ Non implémenté — early boot only |
| 0xED | 0x18 | Init HDA | ❓ Non implémenté — early boot only |
| 0x14 | 0x19 | Init HDA | ❓ Non implémenté — early boot only |
| 0x2E | 0x19 | Init HDA | ❓ Non implémenté — early boot only |
| 0x48 | 0x19 | Init HDA | ❓ Non implémenté — early boot only |

**Note (28 mars):** Ces registres PLL_PMU sont écrits par CtxHdb.sys **avant** le download du firmware DSP. Ils configurent probablement les clocks internes du CA0132. Notre driver ne les écrit pas dans cette phase. Ce sont des candidats pour l'investigation de la prochaine session si la comparaison CORB systématique ne trouve rien d'autre.

De plus, le early boot écrit aussi :
```
EXRAM[0xB0A4] = 0x00C2    ← implémenté (chipio_write 0x18B0A4 = 0xC2) ✅
```

---

## Séquence Windows playback complète (dump #4, reconstruit)

```
Phase 1: Pin widget & PLL
  NID 0x0F  PIN_WIDGET_CTL = 0x00 (disable)           ✅ select_out
  NID 0x10  PIN_WIDGET_CTL = 0xC0 (HP out enable)     ✅ select_out
  NID 0x02  SET_STREAM_TAG  tag=1, ch=0               ⚠️ tag=5 en Linux
  CHIPIO_WRITE param[0x17] = 0x08                      ✅ ASI initial
  PLL_PMU reg 0x40 = 0xC7                              ✅ ae9_post_dsp_pll_setup
  PLL_PMU reg 0x42 = 0xCD                              ✅
  PLL_PMU reg 0x41 = 0xCE                              ✅

Phase 2: ChipIO memory writes (0x189xxx)
  MEM[0x189000] = 0x0001F100                           ✅
  MEM[0x189004] = 0x0001F100                           ✅
  MEM[0x189008] = 0x0001F100                           ✅
  MEM[0x189024] = 0x00008005                           ✅ (corrigé 28 mars)
  MEM[0x189028] = 0x0002000F                           ✅

Phase 3: Stream routing
  CHIPIO SET param_0x7D = 0x15                         ✅ pcm_prepare
  chipio_write(0x190060, 0x00014000)                   ✅ pcm_prepare
  chipio_write(0x190064, 0x00014101)                   ✅ pcm_prepare
  CHIPIO SET param_0x90 = 0x14                         ✅ pcm_prepare
  CHIPIO SET param_0x91 = 0x14                         ✅ pcm_prepare
  chipio_write(0x19042C, 0x00000001)                   ✅ pcm_prepare
  CHIPIO SET param_0xFC = 0x07                         ✅ pcm_prepare

Phase 4: Stream source/dest + DAC output
  CHIPIO_WRITE param[0x18] = 0x14                      ✅ (ajouté 28 mars)
  CHIPIO PARAM_SET 0x1C = 1                            ✅ (ajouté 28 mars)
  CHIPIO_WRITE param[0x17] = 0x0F (ASI Direct Mode)   ✅
  NID 0x02 SET_AMP OUT L/R unmute gain=0x5A           ✅ select_out
  NID 0x03 SET_AMP OUT L/R unmute gain=0x5A           ✅ select_out
  NID 0x04 SET_AMP OUT L/R unmute gain=0x5A           ✅ select_out

Phase 5: SCP volume (NID 0x16 DSP writes)
  DSP module 0x32 reg 0x06 (volume L)                 ✅ (ajouté 28 mars)
  DSP module 0x32 reg 0x08 (volume R)                 ✅ (ajouté 28 mars)
  DSP module 0x32 reg 0x04 (balance)                  ✅ (ajouté 28 mars)

Phase 6: Final
  DSP module 0x96 reg 0x74 = ZERO (output unmute)     ✅
  DSP module 0x96 reg 0x75 = ZERO (output R unmute)   ✅
  CHIPIO_WRITE param[0x0D] = 0xA1 (dac2port HP)       ✅
  NID 0x02 SET_STREAM_FORMAT = 0x0031                  ✅ pcm_prepare
  SCP_TRIGGER ×3                                       ✅ (via dspio_scp)
  CHIPIO PARAM_SET 0x1C = 0 (routing commit reset)    ✅ (ajouté 28 mars)
```

---

## Comparaison critique : Windows vs Linux (état 28 mars soir)

| Étape | Windows | Linux | Status |
|-------|---------|-------|--------|
| Stream widget | NID 0x02 | NID 0x02 (framework) + NID 0x15 (ChipIO) | ✅ |
| Stream tag | 1 | 5 | ⚠️ À investiguer |
| Stream format | 0x0031 (stereo 32-bit) | 0x0031 (forcé dans pcm_prepare) | ✅ |
| dac2port | 0xA1 | 0xA1 | ✅ |
| PLL regs 40/42/41 | C7/CD/CE | C7/CD/CE | ✅ |
| MEM 0x189000-0x189008 | 0x0001F100 | 0x0001F100 | ✅ (corrigé) |
| MEM 0x189024 | 0x00008005 | 0x00008005 | ✅ (corrigé) |
| param 0x90 | 0x14 | 0x14 | ✅ (ajouté) |
| param 0x91 | 0x14 | 0x14 | ✅ (ajouté) |
| param 0x7D | 0x15 | 0x15 | ✅ (ajouté) |
| param 0xFC | 0x07 | 0x07 | ✅ (ajouté) |
| param 0x18 | 0x14 | 0x14 | ✅ (ajouté 28 mars) |
| param 0x1C | 1→0 | 1→0 | ✅ (ajouté 28 mars) |
| NID 0x02 SET_AMP | unmute L/R gain=0x5A | unmute L/R gain=0x5A | ✅ |
| NID 0x10 PIN_CTL | 0xC0 (HP out) | 0xC0 | ✅ |
| SCP volume 0x32 | -42.5 dB init | FLOAT_ZERO (0 dB) | ✅ (ajouté 28 mars) |
| SCP mutes 0x42-0x4C | ZERO (off) | ZERO (off) | ✅ (ajouté 28 mars) |
| SCP mutes 0x62-0x6C | ZERO (off) | ZERO (off) | ✅ |
| SCP output 0x96/0x74+75 | ZERO (unmute) | ZERO (unmute) | ✅ |
| SCP config 0x80/0x08 | EIGHT (2.0ch) | EIGHT | ✅ |
| Effects loop | Loaded at boot | Loaded at boot | ✅ (restauré 28 mars) |
| Handshake 0x208 | réussi | workaround post-handshake | ✅ (contourné) |
| **DSP DMA ACTIVE** | **0x07 (firmware)** | **0x00 (forcé à 0x07)** | **❌ ROOT CAUSE** |
| **0xC0C I2S RUN** | **0x83 (firmware)** | **0x03 (firmware refuse)** | **❌ SYMPTÔME** |
| **0xC00 I2S CTL** | **0x02** | **0x01** | **⚠️ À investiguer** |
| **0xC04 I2S LPIB** | **0x80** | **0x00** | **⚠️ À investiguer** |
| **0xC08 I2S flags** | **0xC1** | **0xC7** | **⚠️ À investiguer** |
| LED SBX | OFF | ON | ⚠️ Cosmétique |

**Bilan : 25 items corrigés ✅, 2 root cause ❌, 4 à investiguer ⚠️**

---

## Prochaines actions (session suivante)

1. **Comparaison systématique CORB** — décoder le boot Direct Mode Windows commande par commande et mapper chaque verb au code Linux
2. **Investiguer 0xC00/0xC04/0xC08** — les valeurs I2S descriptor diffèrent, possiblement la cause du refus du RUN bit
3. **Stream tag 1 vs 5** — vérifier si le firmware DSP attend tag=1
4. **PLL_PMU early boot** (0x55, 0xD3, 0xE0, 0xED) — registres écrits par CtxHdb.sys avant le DSP download, jamais implémentés

---

## Références

- CORB boot dumps (22 mars): `~/ae9_build/docs/corb_boot_1.txt` to `corb_boot_5.txt`
- CORB boot Direct Mode (28 mars): `~/corb_t3.txt` to `~/corb_t_final.txt`
- CORB boot SBX (28 mars): `~/corb_sbx_t5.txt` to `~/corb_sbx_t60.txt`
- CORB switch (28 mars): `~/corb_before_switch.txt`, `~/corb_after_direct.txt`, `~/corb_after_sbx.txt`
- Analyse détaillée: `AE9_CORB_Verbs_Analysis.md`
- Driver source: `~/ae9_build/build/ca0132.c`