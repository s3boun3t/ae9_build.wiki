— Session 22 mars 2026

## Statut : EN COURS — CA0113 handshake résolu, silence persiste

---

## Résumé direct

- **CA0113 handshake RÉSOLU** — sync 0xaa OK, token 0xffffff80, re-sync OK, première commande exécutée (0x860=1)
- **Protocole CA0113 corrigé** — mode3→group→mode5→data avec readl barriers (plus wmb)
- **Les commandes CA0113 passent toutes** — bit 23 ack, ca0113_ready=true, aucune erreur
- **Silence total persiste** — malgré tout le pipeline fonctionnel
- **Prochaine action** : diagnostiquer pourquoi le son ne sort pas (DAC mute? routing? I2S?)

---

## Environnement

- Système : Linux Mint 22.3
- Kernel : 6.17.0-19-generic (dev), 6.19.9-x64v3-xanmod1 (VM)
- Matériel : Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071)
- Casque : Beyerdynamic MMX300 v2 (32Ω), jack 3.5mm ACM
- Driver : `~/ae9_build/build/ca0132.c` (out-of-tree module)
- GitHub : https://github.com/s3boun3t/ae9_build
- PipeWire : masqué pour les tests (`systemctl --user stop pipewire pipewire-pulse wireplumber`)

---

## Symptômes observés

1. Silence total sur casque MMX300 branché à l'ACM
2. `Front Headphone Jack = off` dans le mixer (casque pourtant branché)
3. SBX LED allumée sur l'ACM malgré commande SBX off
4. `0x854=0, 0x860=0` pendant le playback (mais =1 au boot pendant le handshake)
5. `0x208=0xffffff80` (Windows obtient 0xffffff00) — handshake partiel
6. Le sync CA0113 (0x210=0x7e/0x5a) ne fonctionne plus après le boot (retourne 0x00)

---

## Tests effectués cette session

### T1 — CA0113 handshake avec readl barriers
- But : faire répondre le CA0113 au sync
- Commande : ajout readl après chaque writel dans le handshake
- Résultat : `0x210=0xaa` (SYNC OK), `0x208=0xffffff80` (token reçu)
- Conclusion : le CA0113 bridge répond
- Statut : **confirmé**

### T2 — Re-sync après handshake + première commande type1
- But : vérifier que les commandes CA0113 passent après le handshake
- Commande : ajout re-sync (0x7e/0x5a) + envoi commande group=0x48 mode5 data=0x0107
- Résultat : `0x860=1` — commande exécutée !
- Conclusion : le CA0113 bridge fonctionne après re-sync
- Statut : **confirmé**

### T3 — Correction protocole ca0113_mmio_command_set
- But : corriger l'ordre des modes (Connor: mode4→group→data→mode5, Windows: mode3→group→mode5→data)
- Commande : réécriture complète des fonctions type1 et type2
- Résultat : aucune erreur CA0113, ca0113_ready=true
- Conclusion : les commandes passent toutes, mais pas de son
- Statut : **confirmé** (commandes OK), **non résolu** (son)

### T4 — Test son pendant playback
- But : vérifier le son et l'état des registres pendant aplay
- Commande : `aplay -D hw:0,0 /tmp/test.wav` + lecture BAR2
- Résultat : silence, 0x854=0 0x860=0 0x208=ffffff80
- Conclusion : les status retombent à 0 après le boot, le DAC ne produit pas de son
- Statut : **non résolu**

### T5 — Console 8051 (ca0132-8051-command-line)
- But : vérifier l'état du firmware via la console série du 8051
- Résultat : `dac2port=0xa1` ✅, `asi=0x0f` ✅, `dma=ON` ✅, `idle=OFF` ✅
- Résultat : `hci[0x189000]=0x0001F100` ✅, `hci[0x189024]=0x00008005` ✅
- Résultat : `ctrl 0x7d/0x90/0x91/0xfc` → "Bad argument" (pas des ctrl params standard)
- Conclusion : le firmware 8051 a les bonnes valeurs, les params ChipIO arrivent
- Statut : **confirmé**

### T6 — chipio-simulator
- But : charger un dump live du 8051 et simuler des verbs
- Commande : `ca0132-8051-dump-state` + `chipio-simulator -s ae9-live`
- Résultat : dump OK, simulateur fonctionnel, verb NID 0x15/0x70D/0xa1 traité en 146 ops
- Conclusion : outil disponible pour diagnostic futur
- Statut : **neutre** (outil prêt)

### T7 — Test commande CA0113 manuelle pendant playback
- But : vérifier si les commandes CA0113 passent pendant le playback
- Commande : script python envoyant sync + mode3 + group + mode5 + data
- Résultat : `sync=0x00` (plus de sync), `0x860=0` (commande pas exécutée)
- Conclusion : le sync CA0113 ne fonctionne plus après les commandes initiales
- Statut : **confirmé** — le sync est one-shot au boot uniquement

### T8 — HP/Speaker Auto Detect
- But : vérifier si l'auto-detect cause le silence
- Commande : `amixer -c 0 sset 'HP/Speaker Auto Detect' on`
- Résultat : pas de changement, toujours silence
- Statut : **écarté** (pas la cause directe)

---

## Ce qui est confirmé

1. CA0113 sync fonctionne au boot (0x210=0xaa) — APRÈS DSP download, AVANT premier ca0113_mmio_command_set
2. CA0113 handshake token reçu (0x208=0xffffff80)
3. CA0113 re-sync fonctionne après le handshake token
4. Première commande CA0113 exécutée (0x860=1) après re-sync
5. Toutes les commandes CA0113 suivantes passent (bit 23 ack, pas d'erreur)
6. Le protocole correct est : mode3→group→mode5→data (type1) avec readl barriers
7. Le protocole type2 est : mode1→group→mode3→data avec readl barriers
8. Le 8051 a les bonnes valeurs (dac2port=0xa1, asi=0x0f, dma=ON)
9. Les params ChipIO arrivent au 8051 (hci[0x189000], hci[0x189024])
10. Le sync CA0113 est one-shot — ne fonctionne plus après le boot
11. Les commandes CA0113 passent sans sync (le bit 23 se set quand même)
12. Les 5 dumps CORB Windows boot sont décodés (ae9_corb_boot_analysis.md)

---

## Ce qui est écarté

1. Read-modify-write sur 0x20c — **fixé** (absolute writes)
2. CA0113 commands silently lost — **fixé** (bit 23 ack fonctionne)
3. CA0113 handshake impossible — **fixé** (sync + token + re-sync)
4. IOCE stalls DSP DMA — **fixé** (bit 2 cleared)
5. I2C keepalive missing — **fixé** (15 packets/500ms)
6. HP/Speaker Auto Detect cause silence — **écarté** (testé ON/OFF, même résultat)
7. Params ChipIO 0x7D/0x90/0x91/0xFC sont des ctrl params — **écarté** ("Bad argument" dans console 8051)

---

## Hypothèses restantes

### H1 — Les commandes CA0113 passent (bit 23) mais ne sont pas réellement exécutées par le DAC
- Niveau : probable
- Pour : 0x860=0 pendant playback (alors que =1 au boot), sync échoue après le boot
- Contre : bit 23 se set, pas d'erreur timeout
- Test : ajouter un log dans ca0113_mmio_command_set pour voir 0x860 après chaque commande

### H2 — Headphone Jack = off → le driver mute la sortie HP
- Niveau : possible
- Pour : `Front Headphone Jack = off` alors que le casque est branché, la détection jack ACM passe par HPD du HDMI
- Contre : Auto Detect est OFF, Output Select est Headphone (devrait forcer)
- Test : forcer le jack report à "on" dans le code, ou bypasser la détection

### H3 — SBX actif dans le DSP → mauvais path de routing
- Niveau : possible
- Pour : LED SBX allumée, le DSP pourrait router via SBX même si le flag dit OFF
- Contre : `ctrl 0x0e ("mpce0") = 0x00` (play enhancement off)
- Test : trouver la commande HDA verb qui désactive SBX dans le DSP

### H4 — ES9038Q2M volume à l'atténuation max (mute)
- Niveau : possible
- Pour : les registres volume (0x0f/0x10) n'ont peut-être pas été écrits correctement
- Contre : on envoie des commandes ES9038 dans pcm_prepare
- Test : lire les registres ES9038 via CA0113 read command (si possible)

### H5 — Le format I2S ne correspond pas à ce que le DAC attend
- Niveau : possible
- Pour : NID 0x02 format 0x0031 forcé, mais le DSP SRC pourrait changer
- Contre : Windows utilise le même format 0x0031
- Test : comparer la séquence MMIO Windows pendant un playback complet

---

## Prochaines actions

### Priorité haute
1. **Ajouter un compteur/log dans ca0113_mmio_command_set** pour voir combien de commandes passent réellement au boot et si 0x860 est à 1 après chacune
2. **Comparer la séquence MMIO Windows pendant playback** (lignes de la capture MMIO après le handshake) vs notre pcm_prepare — identifier les commandes manquantes
3. **Forcer le headphone jack à "on"** dans le code pour éliminer l'hypothèse H2

### Priorité moyenne
4. **Trouver comment désactiver SBX dans le DSP** — chercher dans la capture MMIO ou les CORB dumps quelle commande éteint la LED
5. **Vérifier les registres volume ES9038** — tenter un read-back via CA0113
6. **Tester avec la capture MMIO** — trouver les lignes Windows entre le handshake et le premier playback, reproduire exactement

### Priorité basse
7. Documenter dans le wiki les résultats du chipio-simulator
8. Investiguer pourquoi 0x208=0xffffff80 au lieu de 0xffffff00
9. Volume knob ACM, display text

---

## État des fichiers

| Fichier | État | Notes |
|---------|------|-------|
| `~/ae9_build/build/ca0132.c` | ✅ Patché | CA0113 handshake + protocol fix + readl barriers |
| `CLAUDE.md` | ✅ À jour (22 mars) | Dans `/mnt/user-data/outputs/` — copier dans le repo |
| `AE9_ACM_PROTOCOL_wiki.md` | ✅ À jour (22 mars) | Refonte complète avec hardware, protocol, handshake |
| `ae9_corb_boot_analysis.md` | ✅ Complet | 5 dumps CORB décodés |
| `chipio-simulator/save-states/ae9-live` | ✅ Dump live | État 8051 du boot actuel |

## Commandes utiles

```bash
# Build + install + poweroff
cp ~/Téléchargements/ca0132.c ~/ae9_build/build/ca0132.c
cd ~/ae9_build && make -C /lib/modules/$(uname -r)/build M=$(pwd)/build modules 2>&1 | tail -3
sudo rm -f /lib/modules/$(uname -r)/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko.zst
sudo cp build/snd-hda-codec-ca0132.ko /lib/modules/$(uname -r)/kernel/sound/hda/codecs/
sudo depmod -a && sudo poweroff

# Test audio
systemctl --user stop pipewire pipewire-pulse wireplumber 2>/dev/null
amixer -c 0 sset 'Front' unmute 100% && amixer -c 0 sset 'Master' unmute 100%
amixer -c 0 sset 'Output Select' 'Headphone'
sox -n -r 48000 -b 16 -c 2 /tmp/test.wav synth 10 sine 440
aplay -D hw:0,0 /tmp/test.wav

# Diagnostic CA0113
dmesg | grep "AE-9.*CA0113"

# Console 8051
cd ~/ca0132-tools && sudo ./ca0132-8051-command-line /dev/snd/hwC0D1

# Registres BAR2 live
sudo python3 -c "
import mmap,os,struct
fd=os.open('/sys/bus/pci/devices/0000:25:00.0/resource2',os.O_RDONLY)
m=mmap.mmap(fd,0x1000,mmap.MAP_SHARED,mmap.PROT_READ)
r=lambda o:struct.unpack('<I',m[o:o+4])[0]
print(f'0x20c={r(0x20c):08x} 0x208={r(0x208):08x}')
print(f'0x854={r(0x854)} 0x860={r(0x860)} 0x840={r(0x840)}')
m.close();os.close(fd)
"

# Emergency restore
sudo cp ~/ae9_build/snd-hda-codec-ca0132-stock.ko \
  /lib/modules/$(uname -r)/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko \
  && sudo depmod -a && sudo poweroff