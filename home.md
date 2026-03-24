# AE-9 Linux Driver — Project Wiki

Native Linux support for the Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071).

**Hardware:** Dual CA0132 codec (D1+D2 ACM) · ESS ES9038Q2M DAC · ACM breakout box
**Target:** Mainline kernel submission
**Base file:** `patch_ca0132.c` (out-of-tree module)

## Current Status

🔴 **Silence** — DSP DMA ACTIVE=0 confirmed as root cause. Streams active, DMA channels configured but firmware does not activate transfer. Zone BAR2 0x400–0x4FC (stream interrupts) missing from Linux init. Pin config NID 0x0F differs from Windows INF.

**Last session:** 23 mars 2026 — chipio-simulator confirms NID 0x15 noop, DSP DMA investigation, oem19.inf analysis reveals pin config differences.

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

### Session Logs
| Date | Key findings |
|------|-------------|
| [[22-23/03|driver_status_22032026]] | CA0113 keepalive fix, exram steal fix, CORB decode, DMA ACTIVE=0 |
| [[21/03|driver_status_21032026]] | CA0113 handshake resolved |
| [[17/03|driver_status_17032026]] | Stream 0x11 discovery, HDA DMA confirmed |
| [[16/03|driver_status_16032026]] | ACM init complete, GPIO5 power |
| [[15/03|Driver_status_15032026]] | DSP download working |
| [[07/03|Driver_Status_07032026]] | Initial driver setup |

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