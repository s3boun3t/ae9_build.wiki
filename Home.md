# AE-9 Linux Driver — Project Wiki

Native Linux support for the Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071).

**Hardware:** Dual CA0132 codec (D1+D2 ACM) · ESS ES9038Q2M DAC · ACM breakout box  
**Target:** Mainline kernel submission  
**Base file:** `patch_ca0132.c` (out-of-tree module)

## Current Status
🔴 **Silence** — CA0113 handshake resolved, streams active, DMA confirmed.  
Active investigation: CORB conn_rates manquants (session 22 mars).

## Navigation
| Page | Contenu |
|------|---------|
| [AE9_ACM_PROTOCOL](AE9_ACM_PROTOCOL) | Hardware map, boot sequence, pistes actives |
| [AE-9_CORB_Verbs_Analysis](AE-9_CORB_Verbs_Analysis) | Windows Direct Mode CORB decode |
| [driver_status_22032026(2)](driver_status_22032026(2)) | Dernière session — passation Opus |

## Resources
- Repo: https://github.com/s3boun3t/ae9_build
- Kernel: 6.17.0-14-generic (dev) / 6.18 xanmod (VM Windows)
