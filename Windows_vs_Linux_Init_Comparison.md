# AE-9 CORB Boot Analysis — Windows vs Linux Init Comparison

## Comparaison historique du 4 avril — relecture du 3 novembre 2026

La comparaison ci-dessous conserve la trace de l'ancien silence. Ses conclusions « aucune différence connue », « tout est identique » et « le problème est dans un état firmware inaccessible » ne sont pas un diagnostic actuel.

Les observations plus récentes à prendre en compte :

- Le pilote publié dérive de DarkNikGr, demande un overlay DSP de sortie et possède des chemins ACM et ALSA différents de ceux comparés en avril.
- Une incompatibilité de structure `hda_multi_out` avec les helpers ALSA du noyau XanMod 7.2.14 a été corrigée avant validation du son. La réussite du téléchargement DSP ne suffit donc pas à exclure un problème de pilote ou d'ABI.
- `0xC0C` et `0xC14` sont traités comme LCR/LSR UART. Leur ancienne interprétation I²C/I²S ne démontre pas un état interne du DSP.
- Le mot de format HDA `0x0031` correspond à 48 kHz, 24 bits, stéréo ; il n'est pas un format 32 bits sur le lien HDA.
- La lecture casque est validée sur la configuration de référence. Les sorties RCA, le multicanal, la capture et la veille ne deviennent pas validés par cette seule observation.
- Les conclusions sur le rôle de chaque keepalive et sur l'identité de toutes les écritures restent limitées aux captures examinées. Ne pas rejouer leurs valeurs comme réglage matériel.

Les anciennes commandes, valeurs et conclusions sont gardées dans l'archive ci-dessous. Voir l'[accueil](home) pour l'état courant et le périmètre publié.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# AE-9 CORB Boot Analysis — Windows vs Linux Init Comparison

**Date initiale:** 22 mars 2026
**Dernière mise à jour:** 4 avril 2026 (session nuit Opus)
**Sources:**
- 5 CORB boot dumps (22 mars)
- 7 Direct Mode + 11 SBX Mode + 3 switch CORB dumps (28 mars)
- VFIO boot trace 2.6M lignes (25 mars, analysé 4 avril)
- VFIO playback trace 94459 lignes (3 avril)
- Firmware extraction from CtxHda.sys (4 avril)
- 8051 console verification (3-4 avril)

---

## Résumé exécutif

Toutes les commandes Windows identifiables (CORB verbs, BAR2 MMIO writes, firmware)
ont été implémentées et vérifiées dans le driver Linux. **Aucune différence connue ne
subsiste.** Le DSP firmware reçoit l'audio (ch0 avance) et exécute du code (DBGCTL change)
mais ne connecte pas son pipeline de sortie (ch1/ch2 gelés à 0x00010001).

Le problème est dans l'état interne du firmware DSP Quartet — un état que nous ne
pouvons pas observer ni modifier directement depuis les outils disponibles.

---

## Séquence Windows playback complète (reconstruit depuis CORB + VFIO)

```
Phase 1: Pin widget & stream setup
  NID 0x0F  PIN_WIDGET_CTL = 0x00 (disable rear jack)      ✅ select_out
  NID 0x10  PIN_WIDGET_CTL = 0xC0 (HP out enable)          ✅ select_out
  NID 0x02  SET_STREAM_TAG  tag=1, ch=0                    ✅ (tag=5, testé tag=1 → éliminé)
  NID 0x02  SET_STREAM_FORMAT = 0x0031 (32-bit/48k/stereo) ✅ pcm_prepare
  SD_FORMAT register = 0x47 (8ch) → 0x41 (2ch) → 0x31     ✅ (testé 0x47→0x41→0x31 → éliminé)

Phase 2: PLL + ChipIO params
  PLL_PMU reg 0x40 = 0xC7                                  ✅ ae9_post_dsp_pll_setup
  PLL_PMU reg 0x42 = 0xCD                                  ✅
  PLL_PMU reg 0x41 = 0xCE                                  ✅
  CHIPIO_WRITE param[0x17] = 0x08 (ASI initial)            ✅
  CHIPIO_WRITE param[0x18] = 0x14                          ✅
  CHIPIO PARAM_SET 0x1C = 1 (routing commit)               ✅

Phase 3: ChipIO memory writes
  MEM[0x189000] = 0x0001F100                               ✅
  MEM[0x189004] = 0x0001F100                               ✅
  MEM[0x189008] = 0x0001F100                               ✅
  MEM[0x189024] = 0x00008005                               ✅
  MEM[0x189028] = 0x0002000F                               ✅

Phase 4: Stream routing (pcm_prepare)
  CHIPIO SET param 0x7D = 0x15                             ✅ pcm_prepare
  chipio_write(0x190060, 0x40000001)                       ✅ pcm_prepare
  chipio_write(0x190064, 0x41010001)                       ✅ pcm_prepare
  CHIPIO SET param 0x90 = 0x14                             ✅ pcm_prepare
  CHIPIO SET param 0x91 = 0x14                             ✅ pcm_prepare
  chipio_write(0x19042C, 0x00000001)                       ✅ pcm_prepare
  CHIPIO SET param 0xFC = 0x07                             ✅ pcm_prepare

Phase 5: DSP output config (SCP via NID 0x16)
  dspio(0x80, 0x00, FLOAT_THREE)   master enable           ✅ ae9_setup_defaults
  dspio(0x80, 0x7b, FLOAT_ZERO)    req 0x7b                ✅ ae9_setup_defaults
  dspio(0x80, 0x04, FLOAT_EIGHT)   direct 2ch              ✅ ae9_setup_defaults
  dspio(0x8F, 0x01, FLOAT_ZERO)    EQ bypass               ✅ ae9_setup_defaults
  dspio(0x96, 0x3E, FLOAT_ZERO)    speaker mute OFF        ✅ ae9_setup_defaults
  dspio(0x96, 0x74, FLOAT_ZERO)    output L unmute         ✅ ae9_setup_defaults
  dspio(0x96, 0x75, FLOAT_ZERO)    output R unmute         ✅ ae9_setup_defaults
  dspio(0x96, 0x42-0x4C, ZERO)     SBX ch mutes OFF        ✅ ae9_setup_defaults
  dspio(0x96, 0x62-0x6C, ZERO)     Direct ch mutes OFF     ✅ ae9_setup_defaults
  dspio(0x96, 0x2A, FLOAT_ZERO)    unknown mute OFF        ✅ ae9_setup_defaults
  dspio(0x96, 0x3A, FLOAT_ONE→ZERO) routing toggle         ✅ ae9_setup_defaults

Phase 6: Volume (ctefx-desktop.bin request IDs)
  dspio(0x32, 0x03, volume_L)      volume L                ✅ (req 0x03, not 0x06)
  dspio(0x32, 0x04, volume_R)      volume R                ✅ (req 0x04, not 0x08)
  dspio(0x32, 0x02, balance)       balance                 ✅ (req 0x02, not 0x04)

Phase 7: DAC config (dac2port + HDA amps)
  CHIPIO param[0x0D] = 0xA1 (dac2port HP)                  ✅ select_out
  NID 0x02 SET_AMP OUT L/R unmute gain=0x5A                ✅ select_out
  NID 0x03 SET_AMP OUT L/R unmute gain=0x5A                ✅ select_out
  NID 0x04 SET_AMP OUT L/R unmute gain=0x5A                ✅ select_out

Phase 8: ASI + routing commit
  CHIPIO param[0x17] = 0x0F (ASI Direct Mode)              ✅
  CHIPIO param[0x18] = 0x14 (repeat)                       ✅
  CHIPIO PARAM_SET 0x1C = 0 (commit reset)                 ✅

Phase 9: Crossover + EQ (select_out AE-9 block)
  dspio(0x96, 0x00/0x04/0x08/0x0e, ZERO)                   ✅ select_out
  dspio(0x95, 0x4e/0x50/0x52/0x54/0x56, freqs)             ✅ select_out

Phase 10: Final unmute
  dspio(0x96, SPEAKER_TUNING_MUTE, FLOAT_ZERO)             ✅ select_out
```

**Bilan : TOUTES les phases implémentées ✅**

---

## Comparaison critique : Windows vs Linux (état 4 avril)

### Commandes vérifiées identiques ✅

| Catégorie | Éléments | Status |
|-----------|----------|--------|
| Stream config | tag, format 0x0031, NID 0x02/0x15 | ✅ |
| dac2port | 0xA1 (XRAM confirmé) | ✅ |
| ASI | 0x0F (Direct Mode) | ✅ |
| PLL regs | 0x40=0xC7, 0x42=0xCD, 0x41=0xCE | ✅ |
| MEM 0x189xxx | Toutes les valeurs | ✅ |
| ChipIO params | 0x7D, 0x90, 0x91, 0xFC, 0x18, 0x1C, 0x0D | ✅ |
| Router writes | 0x190060, 0x190064, 0x19042C | ✅ |
| SCP modules | 0x80, 0x8F, 0x96, 0x95, 0x32, 0x37, 0x47, 0x31 | ✅ |
| SCP mutes | 0x42-0x4C, 0x62-0x6C, 0x74, 0x75, 0x3E, 0x2A | ✅ |
| HDA amps | NID 0x02/0x03/0x04 unmute gain=0x5A | ✅ |
| Pin widget | NID 0x0F=0x00, 0x10=0xC0, 0x0B=EAPD | ✅ |
| BAR2 MMIO | ALL writes match (VFIO boot 2.6M lines compared) | ✅ |
| Firmware | ctefx-desktop.bin = CtxHda.sys offset 0x3a4b0 (142 bytes footer diff) | ✅ |
| CA0113 DAC | 50 commands with 0x860=1 at first call | ✅ |
| GPIO | GPIO4 (HP amp) + GPIO5 (DAC power) keepalive | ✅ |
| ACM I2C | 29 packets, handshake + key + audio config + routing | ✅ |

### Différences mesurées ❌

| Registre | Windows | Linux | Impact |
|----------|---------|-------|--------|
| BAR2+0xC14 (I2C status) | 0x40 | 0x61 (bit 5 set) | ❓ Inconnu — symptôme |
| BAR2+0xC7C (ACM presence) | 0x06 | 0x0F-0x1F | ❓ Inconnu — symptôme |
| BAR2+0xC0C (I2C control) | 0x03 (0x83 flash) | 0x03 | ✅ Identique (0x83 fonctionne à l'init) |
| DSP ACTIVE (0x110FFC) | 0x07 (firmware) | 0x00 (forcé à 7) | ❓ Firmware ne le set pas |
| DSP ch1 XFRCNT | Avance | 0x00010001 gelé | ❌ ROOT SYMPTOM |
| DSP ch2 XFRCNT | Avance | 0x00010001 gelé | ❌ ROOT SYMPTOM |
| LED SBX | OFF (Direct Mode) | ON (toujours) | ❓ DSP ignore SCP |

### Chronologie 0xC14 pendant le boot Linux

| Moment | C14 | Windows ref | Notes |
|--------|-----|-------------|-------|
| ACM bus init (write 0x83) | **0x40** | 0x40 | ✅ Identique |
| ACM Phase 1 (avant I2C) | 0x00 | — | État vierge |
| ACM Phase 2 (après handshake) | 0x43 | — | I2C activity sets bits |
| ACM init complete | 0x43 | — | C7C=0x1f |
| GPIO 4 set | 0x41 | — | Bit 1 cleared |
| Avant select_out | 0x41 | 0x40 | Très proche |
| Après select_out | 0x43 | — | Bit 1 re-set |
| Keepalive START | 0x41 | — | |
| pcm_prepare (~2s later) | **0x61** | 0x40 | ❌ Bit 5 appears |

---

## Hypothèses éliminées (ne pas revisiter)

| Test | Résultat | Session |
|------|----------|---------|
| Stream tag=1 (hda-verb live) | Pas la cause | 29 mars |
| 7 PLL_PMU early boot (0x55, 0xD3, etc.) | Bug décodage CORB, casse DSP | 29 mars |
| SCP volume reqs 0x06/0x08/0x04 | Mauvais reqs — corrigé en 0x03/0x04/0x02 | 31 mars |
| ACTIVE=0 comme root cause | Forcer ACTIVE=7 → DSP sort silence quand même | 29 mars |
| 0xC0C=0x83 refusé | Fonctionne à l'ACM bus init (readback=0x83), retombe après | 4 avril |
| 0xC00/0xC04/0xC08 "I2S descriptor" | Ce sont des registres I2C, pas I2S. Zone 0xC00-0xC7F = I2C controller | 4 avril |
| readl() sur 0xC00 dans keepalive | Retiré, C14 passe de 0x61→0x63, toujours pas 0x40 | 4 avril |
| SCP_TRIGGER (0x0200/0x0402/0x0200) | Ajouté en 3 endroits, aucun effet | 4 avril |
| PLAY_ENHANCEMENT=1 (SBX mode) | ch1/ch2 gelés, LED SBX inchangée | 4 avril |
| Format 8ch NID 0x02 (0x47→0x41→0x31) | Pas d'effet | 4 avril |
| Firmware différent pour AE-9 | Identique dans CtxHda.sys (même code DSP) | 4 avril |
| BAR2 writes différentes | Toutes identiques (VFIO boot 2.6M lignes comparées) | 4 avril |
| Keepalive "Acm1" heartbeat 52 pkt/s | ch1/ch2 gelés | 3 avril |

---

## Conclusion (4 avril)

**Tout ce qui est observable et contrôlable depuis le driver a été vérifié et matche Windows.**

Le problème est dans le **firmware DSP Quartet interne** — son état XRAM/YRAM propre
qui contrôle la connexion entre le pipeline d'entrée (ch0, HDA→DSP) et les pipelines
de sortie (ch1 DSP→DAC, ch2 DSP→I2S). Cet état n'est pas accessible via les outils
disponibles (ni SCP GET, ni console 8051, ni VFIO).

**Indices restants :**
- LED SBX toujours allumée = le DSP croit que SBX est actif malgré PLAY_ENHANCEMENT=0
- 0xC14 bit 5 (0x20) apparaît sous Linux mais jamais sous Windows
- Le DSP ignore toutes les commandes SCP qu'on lui envoie (LED, mode, pipeline)

**Test décisif attendu :** enceintes sur les sorties RCA arrière pour isoler si le
problème est DSP (silence partout) ou routing ACM (son sur RCA mais pas sur casque).

---

## Références

- CORB dumps : `~/ae9_build/docs/corb_*.txt` (22 captures)
- VFIO boot : `~/ae9_build/docs/ae9_vfio_boot_25mars.log` (2.6M lignes)
- VFIO playback : `~/ae9_build/docs/ae9_playback_vfio_3avril.log` (94459 lignes)
- Windows driver : `~/Documents/DEV/claude/fichier ref projet ae9/creativetreiber/`
- Firmware in CtxHda.sys : offset 0x3a4b0, 655856 bytes
- Driver source : `~/ae9_build/build/ca0132.c`
- Analyse CORB détaillée : [AE9 CORB Verbs Analysis](AE9-CORB-Verbs-Analysis)
- Architecture : [DSP & ChipIO Architecture](DSP-ChipIO-Architecture)
- ACM Protocol : [AE9 ACM Protocol](AE9-ACM-PROTOCOL)

</details>
