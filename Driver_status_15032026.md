# AE-9 Driver Handoff — 2026-03-15 ~03h00

## Résumé session 14-15 mars (~12h)

Deux bugs majeurs corrigés. Silence total persiste malgré chaîne numérique complète.

---

## État au moment du handoff

### Ce qui fonctionne ✅
- DSP téléchargé, ACM init PRESENCE=0x0f ✓
- GPIO 4+5 activés, DMA 48kHz exact (5s joue en 5.157s) ✓
- SD_CTL=0x1a (IOCE effacé via hrtimer) ✓
- Streams 0x0c, 0x11, 0x18 actifs ✓
- dac2port=0xa1, SPEAKER_TUNING_MUTE=FLOAT_ZERO ✓
- unmute err=0 / unmute OK confirmés dans logs ✓
- 29 paquets ACM identiques byte-pour-byte à trace Windows ✓

### Ce qui ne fonctionne pas ❌
- **Silence total** casque MMX300 v2 (32Ω) jack 3.5mm ACM
- speaker-test bloqué à 5.97s/période (normal = 85ms) — problème hrtimer restant
- Cause du silence : inconnue, en aval du DSP

---

## Bugs corrigés cette session

### Bug 1 — DSP muté en permanence ✅ RÉSOLU
ca0132_vnode_switch_set + unsol_hp_delayed appelaient select_out ~12× au boot
pendant l'init. Chaque appel faisait MUTE puis était interrompu avant UNMUTE.

Fix : guard dans ca0132_unsol_hp_delayed :
```c
if (ca0132_quirk(spec) == QUIRK_AE9 && spec->dsp_state != DSP_DOWNLOADED)
    return;
```

### Bug 2 — Logs debug parasites ✅ NETTOYÉ
- static int tick_count dans hrtimer callback → supprimé
- pr_info("ae9_timer:...") → supprimés
- codec_info verbeux select_out → codec_dbg
- SNDRV_PCM_INFO_BATCH → supprimé
- unmute err=/unmute OK logs → restaurés

### Bug 3 — Hrtimer architecture ⚠️ PARTIELLEMENT RÉSOLU
pcm_prepare appelé ~14× pendant format probing → timer annulé/relancé en boucle.
Fix actuel : callback vérifie SNDRV_PCM_STATE_RUNNING → HRTIMER_NORESTART si pas running.
Résultat : aplay joue correctement mais speaker-test reste bloqué à 5.97s.
Le DMA tourne, le timing n'est PAS la cause du silence.

---

## Fichiers

- Source : ~/ae9_build/build/ca0132.c
- Traces VFIO : ~/ae9_build/docs/ae9_vfio_trace_sbx_session.log
- GitHub : https://github.com/s3boun3t/ae9_build

---

## Problème central : pourquoi le silence ?

Paquets ACM = corrects (100% identiques Windows). DSP démuté. DMA parfait.

**Hypothèses par priorité :**

1. **ES9038 en automute** — si signal I2S = zéros, l'ES9038 automute hardware.
   Registre 0x04 bit 0 = automute enable. Accès via MCU ACM non documenté.
   → Test : envoyer paquet ACM pour désactiver automute ES9038.

2. **Signal DSP nul** — le DSP reçoit le PCM mais output = 0 sur stream 0x18.
   → Test : bypass DSP, router HDA directement vers DAC ports.

3. **BAR2+0x0100 = 0x700 Linux vs 0x000 Windows** — différence après init.
   Peut affecter clock I2S vers ES9038.

4. **Séquences BAR2+0x020c/0x0210** — Windows les envoie ~8Hz pendant lecture.
   Peut-être keepalive nécessaire pour l'ES9038.

---

## Control params DSP pendant playback

```
dac2port=0xa1, ga16=0x06, ga10k=0x06, dualhp=0x02
gaout=0x00, gdout=0x00 (valeurs float zero — normal?)
```

---

## Setup post-boot

```bash
systemctl --user mask pipewire.socket pipewire-pulse.socket pipewire pipewire-pulse wireplumber
systemctl --user stop pipewire.socket pipewire-pulse.socket pipewire pipewire-pulse wireplumber 2>/dev/null
amixer -c 0 sset 'Master' 99 unmute
amixer -c 0 sset 'Front' 90 unmute
amixer -c 0 sset 'Output Select' 'Headphone'
python3 -c "
import struct, math
rate=48000; duration=5; freq=1000
samples=[]
for i in range(rate*duration):
    s=int(32767*math.sin(2*math.pi*freq*i/rate))
    samples.extend([s,s])
with open('/tmp/test_stereo.wav','wb') as f:
    data=struct.pack('<'+'h'*len(samples),*samples)
    f.write(b'RIFF'); f.write(struct.pack('<I',36+len(data)))
    f.write(b'WAVEfmt '); f.write(struct.pack('<IHHIIHH',16,1,2,rate,rate*4,4,16))
    f.write(b'data'); f.write(struct.pack('<I',len(data))); f.write(data)
"
aplay -D hw:0,0 /tmp/test_stereo.wav
```

## Install

```bash
cd ~/ae9_build
make -C /lib/modules/$(uname -r)/build M=$(pwd)/build modules 2>&1 | grep -E "error:|LD \[M\]"
sudo rm -f /lib/modules/$(uname -r)/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko.zst
sudo cp build/snd-hda-codec-ca0132.ko /lib/modules/$(uname -r)/kernel/sound/hda/codecs/
sudo depmod -a && sudo poweroff
```

## Règles absolues
- `sudo poweroff` JAMAIS `sudo reboot`
- Supprimer .ko.zst avant installer .ko
- PipeWire masqué avant tout test