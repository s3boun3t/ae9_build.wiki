# HANDOFF — Session Opus 16 mars 2026 (session 2)

## Archive du 16 mars 2026 — relecture du 3 novembre 2026

Ce document est un compte rendu d'investigation, pas un guide d'installation ou un état actuel.

- Son début annonce un bit 23 impossible à écrire ; sa propre mise à jour finale indique au contraire qu'une écriture depuis le noyau fonctionne. Ces observations doivent être lues dans leur ordre historique.
- Le lien causal entre ordre BAR2/BAR0 et panne n'est pas établi par la seule chronologie Windows. Les propositions de hook dans `snd-hda-intel`, de registre PCI ou d'écriture MMIO ne sont pas des tests à relancer automatiquement.
- La lecture casque fonctionne désormais sur la configuration de référence avec une autre base de pilote et une adaptation ABI.
- Les chemins `build/ca0132.c`, adresses PCI et noyaux de cette page ne correspondent pas au dépôt courant.
- Les symboles « validé », « confirmé » et « root cause » du texte désignent les affirmations de cette session, sans requalification matérielle dans cet audit.

Voir l'[accueil](home) pour la version publiée. Les données historiques sont conservées ci-dessous.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# HANDOFF — Session Opus 16 mars 2026 (session 2)

## Statut : BLOQUÉ — Root cause identifiée

## Résumé direct

Le **CA0113 MMIO command interface** (BAR2+0x200-0x210) **ne fonctionne pas sous Linux**. Le registre de réponse `BAR2+0x208` reste à `0xffffffff` — aucune commande ES9038 n'a jamais été exécutée depuis le premier jour du projet. Toutes les corrections ES9038 (reg7, volumes, mute) étaient envoyées dans le vide.

Sous Windows (VFIO passthrough), `BAR2+0x208` retourne des valeurs valides (`0xffffff00`, `0x0000ffff`). La différence : Windows initialise BAR2 **AVANT** BAR0, alors que Linux (`snd-hda-intel`) initialise BAR0 en premier.

## Root cause

Le bit 23 du registre `BAR2+0x20C` (command execute flag) n'est jamais accepté par le hardware quand on écrit depuis Linux :
- On écrit `0x00800005`, on relit `0x00000005`
- Windows écrit `0x00800000`, relit `0x00800000`

Ce bit est nécessaire pour que le CA0113 traite les commandes vers le DAC ES9038Q2M.

## Confirmé

| Élément | Statut | Preuve |
|---------|--------|--------|
| Stream 0x11 (HDA→DSP) Active=1 | ✓ | Format 0x0047 sur NID 0x15 fonctionne |
| Stream 0x05 (interne) Active=1 pendant playback | ✓ | Restart dans pcm_prepare |
| Stream 0x0c (DSP→DAC) ports réalloués | ✓ | exram 0x1584=0x14 pendant playback |
| Stream 0x18 (DSP→I2S) DestConnID=0xd1 | ✓ | Router 0x50-0x71 |
| DMA flag=1, hw_ptr avance | ✓ | state=RUNNING, avail=295 |
| GPIO5 watchdog actif | ✓ | BAR2+0x320=0x0105 |
| ACM init STATUS=0x03, PRESENCE=0x0F | ✓ | Bus I2C opérationnel |
| BAR2+0x208 = 0xffffffff toujours | ✓ | Testé avec reset, init, timing varié |
| BAR2+0x01C = 0x00880480 (dual-codec) | ✓ | Identique à Windows |
| Format Windows playback : 0x4015 (44.1kHz/16bit/6ch) | ✓ | VFIO trace session 2 |
| Windows init BAR2 AVANT BAR0 | ✓ | Trace boot: BAR2 t=175.025, BAR0 t=175.069 |

## Écarté

| Piste | Raison |
|-------|--------|
| Mute ES9038 (reg 0x1d) | Commandes jamais exécutées (0x208=0xff) |
| Volume DSP (SPEAKER_TUNING_MUTE) | Unmute err=0, chipio verbs fonctionnent |
| Stream 0x11 inactif | Fixé (Active=1 avec format 0x0047) |
| Stream 0x0c ports perdus | Fixé (réallocation dans pcm_prepare) |
| DestConnID 0xd0 vs 0xd1 | Les deux testés, même silence |
| SD_CTL RUN bit timing | Windows met RUN aussi (0x1e) |
| Bypass DSP (NID 0x02→0x0f direct) | Pas de son non plus (pas de DAC interne) |
| Valeurs ES9038 incorrectes | Commandes jamais exécutées de toute façon |
| 44.1kHz bloqué | Ré-autorisé, même silence |

## Hypothèse principale : Init order BAR2/BAR0

**Niveau : Probable**

Windows (driver Creative) initialise BAR2 (CA0113) en premier :
1. BAR2+0x400 = DMA controller init
2. BAR2+0x100 = I2S/clock config (0x0600 → 0x060F → 0x070F)
3. BAR2+0x20C = CA0113 command reset (0x800000)
4. BAR2+0x01C = clock toggle (0x880480 → 0x480 → 0x880480)
5. Attente 400ms
6. BAR2+0x20C = init (0x800001) → bit 23 accepté
7. ENSUITE BAR0 (HDA controller) init

Linux fait l'inverse : `snd-hda-intel` probe BAR0 d'abord, initialise le HDA controller (GCTL, CORB/RIRB), PUIS le codec driver touche BAR2. Le HDA controller running peut verrouiller l'interface de commande CA0113.

**Test recommandé :** Ajouter un hook dans `snd-hda-intel` (ou un quirk PCI) qui fait l'init BAR2 AVANT l'init HDA standard. Ou modifier l'ordre de probe dans `azx_first_init()`.

## Hypothèse secondaire : PCI config space

**Niveau : Possible**

Le bit 23 pourrait être contrôlé par un registre PCI config space non-standard (capabilities Creative). Windows pourrait écrire un registre PCI qui active l'interface CA0113 command.

**Test recommandé :** Comparer le PCI config space complet entre Windows (via lspci dans la VM ou outil Windows) et Linux (`sudo lspci -vvv -xxx -s 25:00.0`).

## État du driver

Fichier : `~/ae9_build/build/ca0132.c` (11649 lignes)

Corrections cumulées dans le driver actuel :
- Stream 0x18 DestConnID 0xd1
- ES9038 reg7/0x0e/0x0b type2 reset (séquence Windows)
- ES9038 0x49 regs 0x31→0x1e, 0x48 regs 0x0f/0x10 0x1e
- NID 0x15 format 0x0047 (active stream 0x11)
- 44.1kHz/88.2kHz ré-autorisés
- Stream 0x05 restart dans pcm_prepare
- Stream 0x0c port reallocation dans pcm_prepare
- hrtimer IOCE-clearing pour period updates
- GPIO5 watchdog keepalive

## Prochaines actions

### Priorité haute
1. **Capturer le PCI config space** : `sudo lspci -vvv -xxx -s 25:00.0` sous Linux, comparer avec Windows (si possible via outil dans la VM)
2. **Tester l'init BAR2 avant BAR0** : Modifier `azx_first_init()` dans `sound/hda/intel/hda_intel.c` pour détecter le PCI ID Creative 1102:0010 et faire l'init BAR2 avant `azx_bus_init()`
3. **Vérifier si le DSP firmware monte le bit 23** : Le CA0113 command interface est peut-être activé par le firmware DSP après son chargement. Tester en lisant 0x20c immédiatement après le DSP download (avant ae9_setup_defaults)

### Priorité moyenne
4. **Intercepter les verbs CORB Windows** : Patcher QEMU pour logger les verbs HDA, ou compiler un outil de dump pour Windows
5. **Comparer BAR2 complet** : Dumper les 16KB de BAR2 sous Linux et Windows pour trouver les différences

### Priorité basse
6. **Investiguer Fernando RE doc** : Il mentionne un timing spécifique pour le CA0113 — relire avec cette nouvelle info

## Environnement

- Linux Mint 22.3, kernel 6.17.0-14-generic
- PCI 25:00.0 (1102:0010, SSID 1102:0071)
- BAR0 = 0xfc500000 (HDA), BAR2 = 0xfc504000 (CA0113)
- Driver : `snd-hda-codec-ca0132` (out-of-tree, modifié)
- VM VFIO : kernel xanmod + QEMU passthrough pour captures
- GitHub : https://github.com/s3boun3t/ae9_build

## Fichiers de référence

- VFIO boot trace (décompressé) : `ae9_mmio_capture_txt` (179MB, 2.2M lignes)
- VFIO playback trace (session 2) : `ae9_trace_log` (17MB, 214K lignes)
- Ancien VFIO playback : `ae9_vfio_trace_sbx_session.log`
- Driver actuel : `~/ae9_build/build/ca0132.c`
- Outils Connor : `~/ca0132-tools/`

## UPDATE — Découverte finale session 2

### Le CA0113 n'est JAMAIS initialisé !

Notre driver n'écrit jamais `0x800000` (reset) ni `0x800001` (init) à BAR2+0x20C.
Il saute directement aux commandes `0x800005` (type1) et `0x800004` (end).

Windows fait cette séquence au boot :
```
t+0.000: 0x20C = 0x800000 (CA0113 reset)
t+0.400: 0x20C = 0x800001 (CA0113 init) — attente 400ms !
t+0.415: 0x20C = 0x800003 (type2 command)
t+0.415: 0x204 = 0x0007 (premier data: ES9038 reg 0x07)
t+0.430: 0x208 = 0xffffff00 (réponse valide!)
```

Sans le reset+init initial, le CA0113 accepte les commandes (bit 23 de 0x20c fonctionne
depuis le kernel) mais ne les EXÉCUTE PAS (0x208 reste à 0xffffffff).

### Confirmation diagnostique kernel

Le `writel(0x00800005)` depuis le kernel **fonctionne** — readback = `0x00800005`.
C'est seulement les accès userspace (mmap /dev/mem) qui ne pouvaient pas écrire le bit 23.
Le handshake 0x210 (0x7e → 0x5a) produit le même `0xaa` sous Windows et Linux — c'est normal.

### Fix

Ajouter dans le driver, AVANT la première commande `ca0113_mmio_command_set` :
```c
/* CA0113 command interface init — REQUIRED before any command */
writel(0x00800000, spec->mem_base + 0x20c);  /* reset */
msleep(400);                                   /* Windows waits 400ms */
writel(0x00800001, spec->mem_base + 0x20c);  /* init */
msleep(50);
```

Le meilleur endroit est dans `ca0132_alt_init_chip()` ou au début de
`ae5_post_dsp_setup_ports()` — avant toute commande CA0113.

</details>
