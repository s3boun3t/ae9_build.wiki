# HANDOFF — Session 16-17 mars 2026 (marathon nuit)

## Statut : EN COURS — CORB verbs Windows capturés, Direct Mode pcm_prepare implémenté, pas de son

## Résumé

Session marathon de ~8h. Progression majeure sur la compréhension du protocole :
- CA0113 MMIO command interface (BAR2+0x208) confirmé MORT sous Linux
- Découverte que Windows utilise les **CORB HDA verbs** (pas le CA0113 MMIO) pour configurer le DSP
- Dump complet du CORB ring buffer Windows via QEMU monitor (`xp /256xw 0x7ecc9000`)
- Protocole I2C ACM complet documenté (init + keepalive 500ms)
- Séquence Direct Mode complète décodée et implémentée dans pcm_prepare
- **Le son ne sort toujours pas** — le pcm_prepare s'exécute sans erreur mais sans log visible

## Découvertes critiques

### 1. CORB verbs Windows — GOLD
Capturés via `sudo virsh qemu-monitor-command win11 --hmp 'xp /256xw 0x7ecc9000'`

Windows utilise **deux NIDs** pour les vendor verbs :
- **NID 0x15** (WIDGET_CHIP_CTRL) — ChipIO, 8051, streams, registres
- **NID 0x16** (WIDGET_DSP_CTRL) — DSP SCP commands, paramètres float

Captures disponibles dans `~/ae9_build/docs/` :
- `ae9_corb_dump_sbx_off.txt` — SBX désactivé
- `ae9_corb_dump_sbx_on.txt` — SBX activé
- `ae9_corb_dump_direct_mode.txt` — Direct Mode (notre cible)
- `corb_during_play.txt` — Pendant playback Direct Mode
- `corb_after_stop.txt` — Après arrêt
- `corb_after_vol.txt` — Après changement volume molette

### 2. Cycle playback Windows Direct Mode (décodé)
1. Stop stream : `NID 0x02 SET_CTRL(0x0600)`
2. 8051 state check : addr 0x07FC
3. ChipIO write : 0x18B008 = 0xF0
4. 8051 addr 0x0824
5. Stream 0x05 config : source=0x43, dest=0xd0, 2ch
6. Stream 0x14 config : source=0x43, dest=0, 2ch, rate=0x0B
7. NID 0x15 stream tag + format 0x0047
8. **Start stream** : `NID 0x02 SET_STREAM_FMT(0x0031) + SET_CTRL(0x0610)`
9. Port allocs : 0x190060=0x14000, 0x190064=0x14101
10. **Stream enable : 0x19042C = 1** (MANQUANT dans l'ancien driver)
11. Start stream 0x14, ASI = 0x0F

### 3. Volume via CORB
Module SCP 0x32 (NID 0x16) + HDA standard (NID 0x02/0x03/0x04) :
- NID 0x02 SET_AMP(0xa05a) = gain 0x5a (0dB)
- NID 0x16 module 0x32 offset 0x06/0x08 = volume L/R en float

### 4. Protocole I2C ACM complet
Documenté dans `AE9_ACM_I2C_PROTOCOL.md` (EN + FR) :
- Init : 21 paquets
- Keepalive : 15 paquets / 500ms
- SBX control : paquet `03 03 02 <00|40> 40`
- Volume display : paquet `11 09 <text ASCII 11 bytes>`

### 5. CA0113 MMIO — MORT
- `BAR2+0x208 = 0xffffffff` toujours, quelle que soit la méthode
- Bit 23 de 0x20c fonctionne depuis le kernel (`writel`) mais pas depuis userspace
- Protocoles Connor ET Fernando testés — même résultat
- Reset+clock+init dans le bon ordre — même résultat
- **Conclusion : les commandes ES9038 via CA0113 MMIO ne passent pas sous Linux**
- Windows n'a peut-être pas besoin du CA0113 MMIO pour le son (CORB suffit?)

## État du driver actuel

Fichier : `~/ae9_build/build/ca0132.c` (~11970 lignes)

Changements de cette session :
- SBX OFF dans ae9_acm_init (`tx_gpio3` = `{0x00,0x40}`)
- pcm_prepare réécrit avec séquence Windows Direct Mode
- Keepalive I2C complet (15 paquets/500ms)
- CA0113 avec protocole Fernando (wait bit23)
- CA0113 init (reset+clock+init)
- ca0113_mmio_command_set_type2 avec protocole Fernando

## Problème en cours

Le pcm_prepare s'exécute (pas d'erreur dans aplay) mais aucun log n'apparaît dans dmesg.
Hypothèses :
1. **pcm_prepare ne passe pas dans la branche QUIRK_AE9** — vérifier que le quirk est bien détecté au moment du pcm_prepare
2. **Les verbs dans pcm_prepare échouent silencieusement** — ajouter des logs à chaque phase
3. **Le SBX LED reste allumée** — la commande I2C `0x03 0x03 0x02 0x00 0x40` ne désactive pas le SBX

## Prochaines actions

### Priorité haute
1. **Ajouter des logs dans pcm_prepare** — un `codec_info()` au début de chaque phase pour confirmer l'exécution
2. **Vérifier que QUIRK_AE9 est actif dans pcm_prepare** — logger `ca0132_quirk(spec)`
3. **Le LED SBX** — envoyer `03 03 02 00 40` APRÈS le boot complet (dans le keepalive?)
4. **Comparer notre pcm_prepare avec le CORB Windows** verb par verb

### Priorité moyenne
5. **Volume molette** — implémenter unsol event pour les paquets I2C volume ACM
6. **Le stream 0x14** — c'est un stream interne qu'on ne configure pas au boot. Windows le configure à chaque playback cycle.

### Priorité basse
7. **Nettoyer le code** — retirer les diagnostics CA0113
8. **Tester avec PulseAudio/PipeWire** une fois le son basique fonctionnel

## Fichiers wiki créés/mis à jour
- `AE9_ACM_I2C_PROTOCOL.md` (EN)
- `AE9_ACM_I2C_PROTOCOLE_FR.md` (FR)
- `AE9_CORB_VERBS_ANALYSIS.md`
- `handoff_16mars_session3.md`

## Environnement
- Linux Mint 22.3, kernel 6.17.0-14-generic (dev)
- Kernel xanmod (VM VFIO)
- PCI 25:00.0 (1102:0010, SSID 1102:0071)
- GitHub : https://github.com/s3boun3t/ae9_build