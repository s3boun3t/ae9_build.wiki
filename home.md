# AE-9 Linux Driver — Project Wiki

Native Linux support for the Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071).

**Hardware:** Dual CA0132 codec (D1+D2 ACM) · ESS ES9038Q2M DAC · ACM breakout box
**Target:** Mainline kernel submission
**Base file:** `patch_ca0132.c` (out-of-tree module)

## Current Status
🔴 **Silence — DSP DMA ch1/ch2 gelés.** DSP reçoit audio (ch0 avance), firmware tourne (DBGCTL change, ACTIVE=7), mais ne produit aucune sortie. 0xC0C=0x03 (pas de RUN bit).

**Fixes appliqués cette session :**
- Router writes corrigés (0x190060=0x40000001, 0x190064=0x41010001, 0x19042C=0x00010000)
- 0x18b008 corrigé (0x00f00000, pas 0x000000f0)
- Module 0x37 reqs 0x06/0x02/0x04 = FLOAT_THREE ajoutés au boot
- Params 0x1D/0x1E ajoutés dans pcm_prepare (stream 0x05 reconfigure)
- Stream tag=1 testé en live → éliminé comme cause

**Piste suivante :** `dspio(0x80, 0x00, FLOAT_THREE)` identifié dans corb_windows_boot — pas encore testé.
## Navigation

### Architecture & Hardware
| Page | Content |
|------|---------|
| [AE9 ACM PROTOCOL](AE9_ACM_PROTOCOL.md) | Hardware map, boot sequence, I2C protocol |
| [DSP & ChipIO Architecture](DSP-&-ChipIO-Architecture) | Quartet DSP, 8051, streams, DMA channels |
| [ES9038Q2M Register Map](ES9038Q2M-Register-Map) | DAC register reference, CA0113 commands |

### Analysis & Comparison
| Page | Content |
|------|---------|
| [Windows vs Linux Init Comparison](Windows_vs_Linux_Init_Comparison) | CORB boot sequence, 3 critical gaps |
| [AE-9 CORB Verbs Analysis](AE-9_CORB_Verbs_Analysis) | Windows Direct Mode CORB decode |
| [Creative oem19.inf Analysis](Creative-oem19.inf-Analysis) | Pin configs, CodecConfig, UseSPDIFDAC |
| [Analyse des fichiers driver Creative](Analyse-des-fichiers-driver-creativ...) | Windows driver package analysis |

## Resources

- **Repo:** https://github.com/s3boun3t/ae9_build
- **Project Board:** https://github.com/users/s3boun3t/projects/2
- **Kernel:** 6.17.0-19-generic (dev) / 6.19 xanmod (VM Windows)
- **Tools:** `ca0132-tools` (8051 console), `chipio-simulator` (verb injection)

## Quick Reference

```bash
# Build
cd ~/ae9_build && make -C /lib/modules/$(uname -r)/build M=$(pwd)/build modules
# Install
sudo rm -f /lib/modules/$(uname -r)/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko.zst
sudo cp build/snd-hda-codec-ca0132.ko /lib/modules/$(uname -r)/kernel/sound/hda/codecs/
sudo depmod -a && sudo poweroff
# Test
systemctl --user stop pipewire pipewire-pulse wireplumber 2>/dev/null
sox -n -r 48000 -b 16 -c 2 /tmp/test.wav synth 10 sine 440
aplay -D hw:0,0 /tmp/test.wav
# 8051 console
cd ~/ca0132-tools && sudo ./ca0132-8051-command-line /dev/snd/hwC0D1
# Emergency restore
sudo cp ~/ae9_build/snd-hda-codec-ca0132-stock.ko \
  /lib/modules/$(uname -r)/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko \
  && sudo depmod -a && sudo poweroff
```