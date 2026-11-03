# Creative Sound Blaster AE-9 — Analyse des fichiers driver Windows

## Analyse des fichiers Windows de mars 2026 — relecture du 3 novembre 2026

Les inventaires de fichiers, versions, chaînes et exports restent utiles pour retrouver les observations du package `CtxHda v6.0.105.0065`. Les priorités d'implémentation et les hypothèses de silence sont historiques.

- `CtxHda.sys` a aussi un intérêt pour le firmware : le pilote actuel demande un overlay de sortie `ae9-dsp-output-overlay.bin`, extrait du pilote Creative. Le réduire à une couche PCI de faible intérêt ne reflète plus les connaissances utilisées par le projet.
- L'absence de son n'est plus le statut général : la lecture casque, le volume et le muet sont validés sur la machine de référence avec la version publiée.
- Ne pas assimiler `UseSPDIFDAC` à la cause confirmée du silence ni déduire un trajet physique ou des GPIO du seul nom des clés.
- Les valeurs de champs et les listes d'exports décrivent cette version Windows seulement. Les fichiers `.hda` identifiés plus loin comme catalogues ne doivent pas rester présentés comme firmwares à extraire dans le tableau initial.
- La valeur signée `0xfffff682 = -2430` représente −24,3 dB si l'unité est 0,01 dB ; l'autre libellé −25,0 dB de la page est une erreur numérique.
- Les services Windows n'impliquent pas qu'un service Linux équivalent soit obligatoire. Le service ACM tourne déjà dans le pilote ; notre dépôt minimal ne distribue pas les scripts de session de DarkNikGr.
- Aucune nouvelle analyse des binaires propriétaires ou de leur DRM n'a été faite ici. Les affirmations sur le lieu exact d'exécution des effets restent attribuées à l'analyse historique.

Pour le fonctionnement actuel, consulter l'[accueil](home), le [protocole ACM](AE9_ACM_PROTOCOL.md) et le [code publié](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c).

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# Creative Sound Blaster AE-9 — Analyse des fichiers driver Windows
## Package: CtxHda v6.0.105.0065 (2022-11-24)
## Analysé le 2026-03-17 pour handoff Opus

---

## Tableau récapitulatif

| Fichier | Taille | Type | Rôle | Utile pour AE-9 Linux |
|---------|--------|------|------|----------------------|
| `CtxHda.sys` | 1.2MB | Kernel driver | HDA controller driver (couche PCI) | ⚠️ Moyen — contient `DspImage` registry ref |
| `CtxHdb.sys` | 64KB | Kernel driver | Codec config driver — envoie init verbs HDA au boot | ✅ Critique — lit `InitVerbs_%08X` depuis registre |
| `ctxhda.inf` | 1569 lignes | INF | Script d'installation Windows — contient **toute la config codec** | ✅✅ GOLD — pin configs, GPIO, DAC routing AE-9 |
| `CtxRFX64.dll` | 2.2MB | DLL effets | Processing DSP host-side (Reverb/FX/SBX) | ❌ Hors sujet — effets logiciels avec DRM |
| `CtxAs64.dll` | 189KB | DLL ASIO | Interface ASIO pour DAW (PCM) | ❌ Hors sujet — interface pro audio |
| `CtxDsd64.dll` | 188KB | DLL ASIO | Interface ASIO DSD (Direct Stream Digital) | ❌ Hors sujet — format DSD haute résolution |
| `CtxDco64.dll` | 250KB | DLL installer | Co-installer driver Windows | ❌ Hors sujet — installation uniquement |
| `CtxDef32.exe` | 41KB | EXE | Default endpoint setter | ❌ Hors sujet — UI Windows uniquement |
| `CtxHdC32/64.dll` | N/A | DLL codec | Codec interface DLL | Non analysé |
| `CtxMLX32/64.dll` | N/A | DLL | Machine Learning effects | Non analysé |
| `CtxMLX64.hda` | N/A | Blob | Probablement firmware ML | Non analysé |
| `CtxRFX64.hda` | N/A | Blob | Probablement firmware RFX | Non analysé |

---

## 1. ctxhda.inf — FICHIER LE PLUS IMPORTANT ✅✅

### Ce que c'est
Script d'installation Windows qui configure **toute la chaîne** au moment de
l'installation du driver. C'est la source de vérité officielle Creative pour
la configuration hardware de l'AE-9.

### AE-9 Pin Configuration (SUBSYS 11020071)
Verbs envoyés via `CtxHdb.sys` → `InitVerbs_%08X` au boot Windows.

| NID  | Valeur HDA  | Description Windows                        |
|------|-------------|--------------------------------------------|
| 0x0b | 0x01017010  | Port G — LineOut Front L/R                 |
| 0x0c | 0x414510f0  | SPDIF Out — **Not connected** (marqué off) |
| 0x0f | 0x01017114  | Port A — Rear L/R, PresenceDetectOverride  |
| 0x10 | 0x01017011  | Port D — Center/LFE or FP HP               |
| 0x11 | 0x41a170ff  | Port B — LineMicIn2 or BackPanel HP        |
| 0x12 | 0x01a170f0  | Port C — LineMicIn1                        |

### AE-9 GPIO Mapping (CodecConfig 11020071)
| GPIO | Paramètre              | Valeur       | Signification                        |
|------|------------------------|--------------|--------------------------------------|
| 4    | HPAMP_SHDNPin          | 0x02010004   | HP amp shutdown — output, active-low |
| 5    | ExternalDACReset_Pin   | 0x00000005   | Reset ES9038 — notre GPIO5 keepalive |
| 7    | Front_MutePin          | 0x00010007   | Mute frontal — output                |
| 1    | ExternalDAC_192KSR_SelPin | 0x00000001 | Sélecteur 192kHz pour ES9038         |
| 2    | FP_DetectPin           | 0x03010002   | Front panel detect                   |

### Différences CRITIQUES AE-9 vs AE-7

| Paramètre               | AE-9 (0071)    | AE-7 (0081)    | Impact                          |
|-------------------------|----------------|----------------|---------------------------------|
| **UseSPDIFDAC**         | **1**          | **0**          | ⚠️ AE-9 utilise path SPDIF DAC |
| **UseAltDACMapping**    | **0**          | **1**          | ⚠️ Mapping DAC différent        |
| AltPortDualHPMapping    | 0x02020001     | 0x02020100     | Mapping HP différent            |
| MultichannelBasicRatesOnly | 4           | 2              | Rates multicanal différents     |

### ⚠️ UseSPDIFDAC = 1 — PISTE CRITIQUE POUR LE SILENCE

**L'AE-9 utilise le path SPDIF DAC interne au CA0132.**
L'AE-7 n'utilise PAS ce path.

Implications pour notre driver Linux :
- Notre code copie le comportement AE-7 (`dac2port=0xa1`, routing ChipIO AE-7)
- Le CA0132 sur AE-9 route peut-être le signal via le path SPDIF **avant** d'atteindre l'ES9038
- `UseAltDACMapping=0` signifie que l'AE-9 utilise le mapping DAC standard (pas l'alternatif AE-7)
- Notre `dspio_set_uint_param` pour le routing DAC est peut-être incorrect pour l'AE-9

### AE-9 HwSettings (valeurs de volume au boot Windows)
| Paramètre   | Valeur      | En dB       |
|-------------|-------------|-------------|
| Volume_0..5 | 0xfffffbe6  | -10.5 dB   |
| HPVolume_0..5 | 0xfffff682 | -25.0 dB  |
| Mute_0..5   | 0x0         | non muté   |
| HPMute_0..5 | 0x0         | non muté   |

---

## 2. CtxHdb.sys — Driver codec config

### Ce que c'est
Kernel driver 64KB qui s'insère comme **lower filter** du bus HDA
(`LowerFilters = CtxHdb`). Il intercepte le chargement du codec et envoie
des verbs HDA d'initialisation **avant** que le driver audio principal prenne
le relais.

### Fonctionnement
Au boot Windows, `CtxHdb.sys` :
1. Lit le type de codec depuis la registry : `CodecType_%08X` → `"XAE9"` pour SUBSYS 11020071
2. Charge la config depuis `HKLM\...\CtxHdb\CodecConfig\11020071`
3. Envoie les verbs `InitVerbs_%08X` et `Verb_N` au codec
4. Configure les pins HDA selon `PinConfig\11020071\Config_XX`

### Strings importantes trouvées
```
InitVerbs_%08X      ← template pour les verbs d'init par SUBSYS
CodecType_%08X      ← détection codec par SUBSYS ID
F_InitCodec         ← fonction d'init codec
CodecConfig\%s      ← path registry par type codec
Verb_%d             ← verbs individuels
PCIeConfig          ← config PCI Express (registre 0x1C ?)
```

### Implication pour Linux
Les verbs exacts envoyés par `CtxHdb.sys` ne sont PAS dans le `.inf` —
ils sont dans la **registry Windows** après installation. Pour les capturer :
```
regedit → HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CtxHdb\
```
C'est faisable depuis la VM Windows. Ces verbs sont probablement
la différence entre notre init AE-9 (copié AE-7) et l'init Windows réelle.

---

## 3. CtxHda.sys — HDA Controller driver

### Ce que c'est
Driver principal 1.2MB qui gère le bus HDA PCI. Référence `DspImage` en
registry pour charger le firmware DSP. Contient les strings `dsp96k`, `dsp5`,
`adsp8x` — support multi-DSP.

### Strings importantes
```
DspImage        ← registry key → path du firmware DSP
DspLoaded       ← état DSP
DSPLoadFail     ← échec chargement
DSPVersion      ← version firmware
dsp96k / dsp5 / adsp8x  ← types de DSP supportés
```

### Implication
Le **firmware CA0132** n'est PAS embarqué dans ce fichier. Il est chargé
depuis un fichier séparé référencé par la registry key `DspImage`.
Sur le système Windows installé, chercher dans :
```
HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\DspImage
```
pour trouver le chemin du fichier firmware.

---

## 4. CtxRFX64.dll — Effects DSP (host-side)

### Ce que c'est
DLL 2.2MB implémentant les effets audio côté CPU (SBX Pro Studio, Reverb,
EQ, etc.). Rien à voir avec le firmware du chip.

### Points notables
- Référence 36 fichiers `.kga` = kernels DSP chiffrés avec DRM Creative
- **`ctae90c24a.kga`** = kernel spécifique AE-9 (CTAE9 = CT AE-9)
- Système de licence : `IsLicenseValid1..5`, `GetLicenseType`
- `\\Creative\\SoftwareLock\\` = chemin DRM

### Pour Linux
Totalement inutile pour le driver kernel. Ces effets seraient à implémenter
côté ALSA (plugins LADSPA/LV2) si souhaité, bien après avoir le son de base.

---

## 5. CtxAs64.dll — ASIO Interface (PCM)

### Ce que c'est
DLL ASIO (Audio Stream Input/Output) pour les DAW (Ableton, Reaper, etc.).
Permet l'accès audio bas-latence depuis les applications pro audio Windows.

### Points notables
- `IDD_ASIOCP_MALCOLM` = dialog ASIO control panel, codename "Malcolm" = AE-9
- Latency control dialog
- `PCM Audio Capture / PCM Audio Render` — pas DSD
- Registry : `Software\Creative Tech\CtHdAsio\`

### Pour Linux
Hors scope pour notre problème. Équivalent Linux = JACK audio.

---

## 6. CtxDsd64.dll — ASIO DSD Interface

### Ce que c'est
Variante DSD (Direct Stream Digital) du driver ASIO. Permet la lecture de
fichiers audio DSD (format audiophile haute résolution SACD).

### Points notables
- Quasi-identique à `CtxAs64.dll` mais pour le flux DSD
- `IDD_ASIOCP_MALCOLM` — même codename AE-9
- Registry : `Software\Creative Tech\CtxDsd\`
- L'ES9038Q2M supporte nativement le DSD — c'est pour ça que l'AE-9 a ce driver

### Pour Linux
Hors scope pour notre problème actuel. Serait utile pour implémenter le
support DSD plus tard (DSD over PCM via ALSA).

---

## 7. CtxDco64.dll — Co-installer

### Ce que c'est
DLL co-installer Windows (s'exécute pendant l'installation du driver via
le gestionnaire de périphériques). Gère l'installation des composants
logiciels supplémentaires Creative.

### Pour Linux
Aucun intérêt.

---

## 8. CtxDef32.exe — Default Endpoint setter

### Ce que c'est
Petit exécutable 41KB qui configure le périphérique audio par défaut Windows.
Détecte le type de codec (`IsMalcolm` = AE-9, `IsMars` = Realtek) et définit
le bon endpoint audio par défaut.

### Strings importantes
```
IsMalcolm           ← détection AE-9 (codename interne = Malcolm)
IsMars RealTek Codec Chip  ← détection Realtek
Use SoundCoreX=TRUE ← active SoundCore3D
SUBSYS_%s           ← matching par SUBSYS ID
NoRenderDef         ← pas de render par défaut
SpdifOutDef         ← SPDIF comme sortie par défaut
```

### Pour Linux
Hors scope. Mais confirme que le codename interne Creative pour l'AE-9 est
**"Malcolm"** (visible dans CtxAs64, CtxDsd64, CtxDef32 et même dans le PDB
path : `malcolm_5dot1\malcolm_driver`).

---

## Synthèse pour Opus — Pistes directes

### Piste 1 : UseSPDIFDAC = 1 (HIGH PRIORITY)
Le driver Windows déclare explicitement que l'AE-9 utilise un path SPDIF DAC
que l'AE-7 n'utilise pas. Notre code Linux copie l'AE-7.

**Question pour Opus :** Dans `ae9_post_dsp_stream_setup()`, quels ChipIO
params correspondent au routing SPDIF DAC ? Est-ce que `dac2port=0xa4`
(speakers, via SPDIF ?) plutôt que `0xa1` (headphone direct) ?

### Piste 2 : InitVerbs dans registry Windows
`CtxHdb.sys` envoie des verbs HDA spécifiques à l'AE-9 au boot, lus depuis
la registry. Ces verbs ne sont PAS dans le `.inf`.

**Action :** Depuis la VM Windows, dumper :
```
HKLM\SYSTEM\CurrentControlSet\Control\CtxHdb\CodecConfig\11020071\
HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\
```

### Piste 3 : Firmware path
`CtxHda.sys` charge le firmware via registry key `DspImage`.

**Action :** Depuis la VM Windows :
```
HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\DspImage
```
→ path du fichier firmware CA0132 → peut être comparé avec notre `ca0132`
firmware Linux.

### Piste 4 : Codename "Malcolm" confirmé
Tous les fichiers du package créés par `malcolm_driver` build system.
L'AE-9 est le projet "Malcolm" chez Creative. Utile pour chercher
des leaks/RE supplémentaires sur ce codename.

---

## Fichiers non analysés (à uploader si pertinent)

| Fichier | Intérêt estimé |
|---------|----------------|
| `CtxHdC64.dll` | Moyen — codec interface DLL |
| `CtxMLX64.dll` | Faible — ML effects |
| `CtxMLX64.hda` | Potentiel — blob firmware ? |
| `CtxRFX64.hda` | Potentiel — blob firmware ? |

Les `.hda` sont les plus intéressants — extension inhabituelle,
taille inconnue, potentiellement des blobs de données DSP.

---

## SESSION 2 — Fichiers supplémentaires (2026-03-17)

### Tableau récap nouveau lot

| Fichier | Taille | Type | Rôle | Utile pour AE-9 Linux |
|---------|--------|------|------|----------------------|
| `ctxhda.PNF` | 121KB | Compiled INF | Cache binaire de ctxhda.inf (Windows pre-compile) | ❌ Aucun intérêt — doublon binaire de ctxhda.inf |
| `CtxHda.ini` | 22KB | INI installer | Script install/uninstall Creative Installer | ⚠️ Faible — liste tous les fichiers du package, révèle `.hda` |
| `CtxHda.sys` | 1.2MB | Kernel driver | HDA controller (déjà analysé en session 1) | ⚠️ Déjà analysé |
| `CtxHda64.cat` | 89KB | Catalog PKCS#7 | Signatures numériques des fichiers — no data | ❌ Aucun intérêt |
| `CtxHdb.sys` | 64KB | Kernel driver | Codec config driver (déjà analysé en session 1) | ✅ Déjà analysé |
| `CtxHdC64.dll` | 666KB | DLL COM | **Interface de contrôle hardware AE-9 — API Malcolm complète** | ✅✅ Très utile |

---

## 9. CtxHdC64.dll — Interface de contrôle hardware AE-9 (NOUVEAU)

### Ce que c'est
DLL COM 666KB = **CtHdaCtl** (Creative HDA Control). C'est l'interface de
programmation complète entre les applications Windows et le hardware AE-9.
Contient l'API `MalcolmDeviceControl` — tous les paramètres matériels
contrôlables sur l'AE-9.

PDB: `c:\j\malcolm_5dot1\malcolm_driver\build\WinLH\fre\amd64\CtxHdC64.pdb`
→ confirme le codename interne "Malcolm 5.1" pour le projet AE-9.

### Modules DSP internes
```
DSPDecoder          ← Dolby/DTS decoder
DSPMiscEffects      ← effects processing
DSPVIPManager       ← Voice/mic processing
DSPPlaybackManager  ← playback management
HdaContext          ← HDA context manager
```

### API MalcolmDeviceControl — paramètres hardware AE-9

Ces paramètres sont les contrôles directs du hardware AE-9 exposés via l'API :

| Paramètre | Signification |
|-----------|---------------|
| `LineOutConfig` | Configuration sortie ligne |
| `LineMic1Config` | Configuration mic ligne 1 |
| `LineMic2Config` | Configuration mic ligne 2 |
| `SpdifOutSourceSelect` | **Sélection source SPDIF Out** |
| `SPDIFIn_Status` | Statut entrée SPDIF |
| `SPDIFIn_BitMatchedRecord` | Enregistrement SPDIF bit-perfect |
| `HeadphoneJack_MuteSpeaker` | Mute speaker quand HP branché |
| `HeadphoneJack_OptimizeHP` | Optimisation casque (impédance?) |
| `JackInfo` | Info jack physique |
| `JackStatus` | Statut jack |
| `DeviceConfiguration` | Configuration device |
| `EnumDeviceConfiguration` | Enumération configs |
| `MultiplexInput` | Sélection entrée multiplex |
| `MultiplexOutput` | Sélection sortie multiplex |
| `HeadphoneLoadSelect` | **Sélection charge casque (impédance)** |
| `RetainHeadphoneLoadSetting` | Mémoriser réglage charge HP |
| `HeadphoneOutputSelect` | **Sélection sortie casque** |
| `RolloffFilterSelect` | Sélection filtre rolloff |
| `DACFilterTypeSelect` | **Sélection type filtre DAC ES9038** |
| `EnumDACFilterTypeSelect` | Enumération filtres DAC |
| `FirmwareVersionString` | Version firmware ACM |
| `FirmwareVersionStringEx` | Version firmware étendue |
| `AutoSleepMode` | Mode veille automatique |
| `DeviceStates` | États device |
| `AcmVolumeLinearMode` | **Mode volume linéaire ACM** |
| `InternalLEDControl` | Contrôle LED internes |
| `HDBMaxBurstRate` | Taux burst max HDB |

### API ProcessingControl — paramètres traitement

| Paramètre | Signification |
|-----------|---------------|
| `DirectMode` | **Mode direct (bypass DSP)** |
| `StereoDirectMode` | Mode direct stéréo |
| `SPDIFInPassThrough` | Pass-through SPDIF In |
| `SPDIFOutPassThrough` | Pass-through SPDIF Out |
| `HighPowerAmplifier` | Amplificateur haute puissance |
| `MasterSampleRate` | Sample rate maître |
| `VIPSourceSelect` | Sélection source VIP (mic) |

### Valeurs de volume par défaut (embarquées en XML)

```xml
lineouttopo:    Volume = '-10.5' dB  (Mute=0)
lineoutextopo:  Volume = '-10.5' dB  (Mute=0)
mic1topo:       Volume = '3.0' dB, MicBoost = '10.0' dB
digitalouttopo: Volume = '0.0' dB
espdifouttopo:  Volume = '0.0' dB
espdifintopo:   Volume = '0.0' dB
```

### Pour Opus — Points critiques

**1. `SpdifOutSourceSelect`** confirme que l'AE-9 a une sélection de source
pour SPDIF Out — cohérent avec `UseSPDIFDAC=1` dans ctxhda.inf.
Notre driver Linux ne configure pas cette sélection.

**2. `HeadphoneLoadSelect`** = sélection d'impédance du casque. L'ES9038Q2M
a des modes différents selon l'impédance (32Ω, 150Ω, 300Ω+). Notre driver
ne configure jamais ce paramètre — pourrait affecter le niveau/qualité du son.

**3. `DACFilterTypeSelect`** = sélection du filtre numérique de l'ES9038
(Sharp, Slow, Minimum phase, etc.). Non configuré dans notre driver.

**4. `DirectMode` / `StereoDirectMode`** = bypass DSP complet.
C'est exactement ce qu'on voulait tester pour isoler le DSP du problème
de silence. Cette API confirme que le bypass est possible.

**5. `AcmVolumeLinearMode`** = le volume ACM peut être en mode linéaire.
Pertinent pour comprendre pourquoi le volume du casque ne répond pas
correctement sous Linux.

---

## 10. CtxHda.ini — Script installateur

### Ce que c'est
Script d'installation Creative (format `.ini` propriétaire). Pas de contenu
hardware direct, mais révèle la liste complète des fichiers du package.

### Fichiers `.hda` confirmés
```
AddMCat.exe,X,CtxRFX32.hda   ← inscrit CtxRFX32.hda dans le catalogue Windows
AddMCat.exe,X,CtxMLX32.hda
AddMCat.exe,X,CtxRFX64.hda
AddMCat.exe,X,CtxMLX64.hda
```

**`.hda` = fichiers de catalogue audio Creative** — enregistrés via `AddMCat.exe`
(Add Media Catalog). Ces fichiers sont des catalogues d'effets, pas du firmware
chip. `CtxRFX64.hda` = catalogue des effets RFX (Reverb/FX).

### Conclusion sur les `.hda`
Pas du firmware CA0132. À ne pas uploader — pas d'intérêt pour le silence.

---

## Synthèse finale — Tous fichiers analysés

### Ce qui reste à trouver

Le **firmware CA0132** (blob binaire chargé dans le chip DSP) n'est dans
**aucun** des fichiers analysés. Il est chargé via la registry key `DspImage`
pointant vers un fichier quelque part sur le système Windows installé.

Sur la VM Windows, chercher :
```
HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\DspImage
```
Ce chemin pointe vers le vrai fichier firmware.

Alternativement, le firmware Linux existant (`/lib/firmware/ctefx.bin` ou
similaire) peut être comparé avec ce que Windows charge.

### Actions prioritaires pour Opus

1. **Dumper la registry Windows** depuis la VM :
   - `HKLM\SYSTEM\CurrentControlSet\Control\CtxHdb\CodecConfig\11020071\`
   - `HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\DspImage`

2. **Tester `DirectMode`** (bypass DSP) depuis Linux pour isoler :
   si son en DirectMode → le DSP est le problème
   si silence en DirectMode → le problème est en aval (ES9038, GPIO, ampli)

3. **Vérifier `SpdifOutSourceSelect`** dans notre init AE-9 — probablement
   lié au `UseSPDIFDAC=1` et à notre silence actuel.

---

## SESSION 3 — Derniers fichiers (2026-03-17, fin de lot)

### Tableau récap dernier lot

| Fichier | Taille | Type | Rôle | Utile pour AE-9 Linux |
|---------|--------|------|------|----------------------|
| `CtxMLX64.hda` | 8KB | PKCS#7 catalog | Catalogue signé pour CtxMLX — no data | ❌ Aucun intérêt |
| `CtxRFX64.hda` | 18KB | PKCS#7 catalog | Catalogue signé pour CtxRFX — no data | ❌ Aucun intérêt |
| `CtxMLX64.dll` | 439KB | DLL APO | Machine Learning FX (OPTMLFX) — effets audio ML | ❌ Hors scope |
| `CtxRFX64.dll` | 2.1MB | DLL APO | Effets RFX — déjà analysé session 1 | ❌ Déjà documenté |
| `CtxSvc32.exe` | 163KB | Service Windows | "Sound Blaster Audio Service" — daemon de monitoring | ⚠️ Intéressant (voir ci-dessous) |
| `CtxSvc64.exe` | 172KB | Service Windows | Identique CtxSvc32 en 64-bit | ⚠️ Intéressant |

---

## 11. CtxMLX64.dll — Machine Learning Effects

### Ce que c'est
DLL APO (Audio Processing Object) 439KB.
PDB: `C:\J\MLXAPO\ProjectFiles\...\CtxMLX64.pdb`
— projet séparé "MLXAPO", pas "malcolm_driver".

Copyright: `Optimal Sound LLC` (sous-traitant, pas Creative directement).
Classe COM: `OPTMLFX` = Optimal Machine Learning FX.

### Pour Linux
Purement côté CPU, aucun lien avec le hardware CA0132.
Hors scope total pour notre problème.

---

## 12. CtxMLX64.hda / CtxRFX64.hda — Catalogues signés

Les deux fichiers `.hda` sont des **catalogues PKCS#7** (signatures numériques),
pas des blobs de données audio ou firmware. Même conclusion que `CtxHda64.cat`.
Aucune donnée utile.

**Conclusion définitive sur les `.hda`** : Ce ne sont PAS des fichiers firmware.
Ce sont des catalogues de signatures numériques enregistrés dans le magasin
de certificats Windows via `AddMCat.exe`. Le nom `.hda` est une extension
propriétaire Creative pour leurs catalogues audio.

---

## 13. CtxSvc32/64.exe — Sound Blaster Audio Service

### Ce que c'est
Service Windows (daemon background) qui tourne en permanence pendant
l'utilisation de la carte. PDB: `malcolm_5dot1\malcolm_driver` — projet Malcolm.

### Ce qu'il fait
- Monitore les endpoints audio Windows (`CEndpointMonitor`)
- Réagit aux événements : branchement/débranchement périphérique, changement d'état
- Gère les "Context Switch" entre modes (retry si device busy)
- Communique avec `CtHdaCtl` via la registry :
  `SYSTEM\CurrentControlSet\Control\Creative Tech\CtHdaCtl`

### Strings révélatrices
```
'Context Switch failed...device busy...retrying...'
'CEndpointMonitor::OnDeviceStateChanged DEVICE_STATE_ACTIVE: m_activeEndpointId is %ls'
'CEndpointMonitor::OnDeviceAdded Matched: %ls'
'Activate IAudioEndpointVolume failed!!!'
```

### Analogie Linux
Ce service fait exactement ce que notre driver fait avec `ae9_keepalive_callback()`
et `ca0132_alt_select_out()` — monitorer l'état des endpoints et réagir aux
changements. Rien de nouveau techniquement.

### GUID notable
`\\Device Parameters\\e5b3b5ac-9725-4f78-963f-03dfb1d828c7` — GUID de
l'interface device AE-9. Potentiellement utile pour identifier l'interface
dans la VM Windows mais pas directement utile pour notre driver Linux.

---

## BILAN COMPLET DU PACKAGE — Tous fichiers

### Ce qu'on a et ce que ça apporte

| Fichier | Analysé | Utile | Apport |
|---------|---------|-------|--------|
| `ctxhda.inf` | ✅ | ✅✅ | Pin configs, GPIO map, UseSPDIFDAC=1 |
| `CtxHdC64.dll` | ✅ | ✅✅ | API Malcolm complète, DirectMode, SpdifOutSourceSelect |
| `CtxHdb.sys` | ✅ | ✅ | Confirme InitVerbs dans registry, CodecType |
| `CtxHda.sys` | ✅ | ⚠️ | Référence DspImage registry, strings DSP |
| `CtxRFX64.dll` | ✅ | ❌ | Effets DRM host-side, hors scope |
| `CtxMLX64.dll` | ✅ | ❌ | ML Effects host-side, hors scope |
| `CtxSvc32/64.exe` | ✅ | ❌ | Service monitoring, rien de nouveau |
| `CtxAs64.dll` | ✅ | ❌ | ASIO PCM, hors scope |
| `CtxDsd64.dll` | ✅ | ❌ | ASIO DSD, hors scope |
| `CtxDco64.dll` | ✅ | ❌ | Co-installer, hors scope |
| `CtxDef32.exe` | ✅ | ❌ | Default endpoint setter, hors scope |
| `ctxhda.PNF` | ✅ | ❌ | Cache INF binaire, doublon |
| `CtxHda64.cat` | ✅ | ❌ | Signatures numériques, no data |
| `CtxMLX64.hda` | ✅ | ❌ | Catalogue signé, no data |
| `CtxRFX64.hda` | ✅ | ❌ | Catalogue signé, no data |
| `CtxHda.ini` | ✅ | ❌ | Script install, rien de hardware |

### Ce qui N'EST PAS dans ce package

**Le firmware CA0132** (blob DSP binaire) est absent. Il est chargé depuis
la registry (`DspImage`) et se trouve ailleurs sur le système Windows installé.
Probablement dans `C:\Windows\System32\drivers\` ou un répertoire Creative.

Pour le trouver : depuis la VM Windows, dans regedit :
```
HKLM\SYSTEM\CurrentControlSet\Control\CtxHda\DspImage
```

</details>
