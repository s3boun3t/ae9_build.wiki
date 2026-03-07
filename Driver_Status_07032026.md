# AE-9 Linux Driver — État au 07/03/2026 (session après-midi)

## Ce qui fonctionne ✅

### Audio pipeline (DSP)
- DSP CA0132 se charge et tourne correctement (`ca0132 DSP downloaded and running`)
- Stream states au boot : `0x05=1, 0x0c=1, 0x18=1` (tous actifs)
- Timing PCM correct : ~3s/période à 48kHz (le DSP consomme les données au bon rythme)
- NID 0x02 : CONV=0x50 (tag=5 ✅), FMT=0x0011 (48kHz/16bit ✅), PWR=0x00 (D0 ✅)
- Pin 0x0f : pin-ctls=0xc0 (OUT+HP ✅), forcé sans jack-detect (ACM n'a pas de jack sense)
- DSP param 0x80/0x04 = FLOAT_ONE envoyé avec err=0 ✅

### ACM (Audio Control Module)
- Bus init TX#1 : STATUS=0x03 ✅
- D2 identity : 0xf07=0xd1, 0xf0f=0x01c31fd9 ✅
- MCU vivant : DAC affiche "-HP-" → commandes d'affichage reçues ✅
- Phases 2+3 (audio config + DAC routing) s'exécutent sans erreur
- Heartbeat ACM actif (bouton SBX allumé)
- Delayed worker : fire à t+5s après GPIO 4+5 ✅

### Problèmes résolus cette session
- **FLOAT_ZERO→FLOAT_ONE** : `dspio_set_uint_param(0x80, 0x04, FLOAT_ONE)` pour AE-9 dans HEADPHONE_OUT
- **chipio_remap_stream supprimé** : `stream_remap_data[1]` (SBZ/AE-7 seulement) retiré de `ae9_post_dsp_setup_ports()` — le mapping séquentiel 8051 est correct pour l'AE-9
- **Buffer ALSA** : ajout `.open` callback `ae9_playback_pcm_open()` avec `buffer_bytes_max=65536` — corrige "Ne peut allouer de la mémoire"
- **Stream 0x05** : ajouté à `ae9_dma_stream_ids` et démarré après `ae9_post_dsp_asi_setup()` (pas avant, sinon le 8051 verrouille src=0x3b/dst=0x4d)
- **headphone_nid** : forcé à `out_pins[1]` (NID 0x0f) pour AE-9 sans jack detect
- **PCM rates** : `ae9_pcm_analog_playback` avec rates 44100/48000/88200/96000 explicites

## Ce qui ne fonctionne pas encore ❌

### Silence total (problème principal)
- Signal entre dans le DSP (timing correct), mais **rien ne sort du CS43198**
- ACM Phase 1 (handshake) : D2 status=0x00 au lieu de 0x83
- Cause probable : CS43198 reste muté par défaut, TX#29 (unmute final) n'est peut-être pas accepté
- `AE9_ACM_VERB_STATUS = 0xf03` sur NID 0x15 de D2 retourne 0x00 — peut être un faux négatif (mauvais verb pour ce codec)

## Architecture confirmée

### Streams ChipIO AE-9
| Stream | Source | Dest | Rôle |
|--------|--------|------|------|
| 0x05 | 0x3b (8051 default) | 0x4d | HDA→DSP input |
| 0x0c | — | — | DSP→audio router |
| 0x18 | 0x09 | 0xd0 | DSP→I2S CS43198 |

**Note** : `chipio_set_stream_source_dest(0x05, 0x43, 0x00)` dans `ae9_post_dsp_stream_setup()` ne prend pas effet — le 8051 garde ses valeurs par défaut (0x3b/0x4d). Ces valeurs sont probablement **correctes** pour l'AE-9.

### Audio router PRE-remap (séquentiel, correct pour AE-9)
```
0x190030: 0x0001e0c0  (c0→e0)
0x190034: 0x0001e1c1  (c1→e1)
...séquentiel jusqu'à cb→ed
```
**Ne pas appliquer `stream_remap_data[1]`** — c'est spécifique SBZ/AE-7.

### NID mapping D1 (confirmed)
- NID 0x02 : Audio Output DAC, tag=5
- NID 0x0b : Line Out Rear (bracket PCIe)
- NID 0x0f : HP Out → ACM headphone jack (target)
- NID 0x15 : ChipIO
- NID 0x16 : DspIO

### ACM I2C (MMIO BAR2)
- CMD=0xc00, DATA=0xc04, FIFO=0xc08, STATUS=0xc0c, PRESENCE=0xc7c
- TX#1 séquence : STATUS=0x80→CMD=0x30→DATA=0x00→STATUS=0x00→STATUS=0x03×3→FIFO×5→DATA=0x80→STATUS=0x83→CMD=0x0d→DATA=0x00→STATUS=0x03→reset f0 81 00
- TX#2-TX#29 : format `0xf0` + payload, **PAS de terminateur 0xf7**

## Prochaine étape

Le problème est dans l'ACM : soit le handshake Phase 1 échoue réellement et le DAC reste muté, soit `AE9_ACM_VERB_STATUS` lit le mauvais registre (faux négatif). À investiguer :

1. Vérifier si `0xf03` sur D2 NID 0x15 est le bon verb pour lire le status ACM
2. Tester si TX#29 (`22 02 01 01` = unmute final) arrive bien et est accepté
3. Vérifier si le CS43198 a un état de mute par défaut indépendant de l'ACM

## Commandes de diagnostic utiles
```bash
# Boot log ACM complet
sudo journalctl -k -b 0 | grep "ca0132.*AE-9 ACM\|ca0132.*Phase\|ca0132.*bus init\|ca0132.*I2C" | head -30

# État stream pendant lecture
speaker-test -c 2 -t wav -D plughw:0,0 &
sleep 3
cat /proc/asound/card0/pcm0p/sub0/status
kill %1

# Build
cp ~/Téléchargements/ca0132.c ~/ae9_build/build/ca0132.c
cd ~/ae9_build/build
make -C /lib/modules/$(uname -r)/build M=$(pwd) modules 2>&1 | tail -5
sudo cp snd-hda-codec-ca0132.ko /lib/modules/$(uname -r)/kernel/sound/hda/codecs/
sudo depmod -a && sudo reboot
```