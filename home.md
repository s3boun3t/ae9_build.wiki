# AE-9 Linux Driver — Project Wiki

Native Linux support for the Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071).

**Hardware:** Dual CA0132 codec (D1+D2) · ESS ES9038Q2M + SABRE9006AS DACs · ACM breakout box (analog only)  
**Target:** Mainline kernel submission  
**Base file:** `ca0132.c` (out-of-tree module)  
**Kernel:** 6.19.9-x64v3-xanmod1 (clang-19)  
**GitHub:** [Repository](https://github.com/s3boun3t/ae9_build) · [Project Board](https://github.com/s3boun3t/ae9_build/projects)

---

## Current Status

🔴 **Silence — DSP DMA ch1/ch2 gelés.** DSP reçoit audio (ch0 avance), firmware tourne (DBGCTL change, ACTIVE=7), mais ne produit aucune sortie. ch1 (DSP→DAC) et ch2 (DSP→I2S) gelés à 0x00010001.

### Ce qui fonctionne ✅

- DSP firmware téléchargé et exécuté (ctefx-desktop.bin, vérifié identique à Windows)
- CA0113 handshake + 50 commandes DAC avec 0x860=1 (premier appel)
- 8051 XRAM correct : dac2port=0xa1, ASI=0x0f
- Streams configurés : 0x05, 0x0c, 0x11, 0x18
- Router writes identiques à Windows
- ACM init I2C complet (29 paquets, handshake + key + config)
- GPIO4 (HP amp) + GPIO5 (DAC power) keepalive actif
- BAR2 MMIO writes vérifiées identiques à Windows (trace VFIO boot 2.6M lignes)
- 0xC14=0x40 au moment de l'ACM bus init (identique à Windows)
- HDA DMA ch0 fonctionne (LPIB avance, DSP reçoit les données)

### Ce qui ne fonctionne pas ❌

- ch1/ch2 DSP DMA gelés à 0x00010001 — aucune sortie audio
- 0xC14=0x61 pendant le playback (Windows=0x40) — bit 5 (0x20) apparaît ~2s après le boot
- 0xC0C=0x03 (pas de RUN bit) — write de 0x83 fonctionne à l'init mais retombe à 0x03
- LED SBX allumée en permanence — le firmware DSP ignore toutes les commandes SCP
- ACM status 0xC7C=0x0F-0x1F (Windows=0x06)

---
## Découvertes confirmées

### Firmware
- `ctefx-desktop.bin` (655,856 bytes) extrait de `CtxHda.sys` offset 0x3a4b0 = **même code** que notre firmware (142 bytes footer diff seulement)
- Le firmware est partagé entre SBZ, AE-5, AE-7 et AE-9

### Hardware (confirmé par PCB + datasheets)
- **ES9038Q2M** (2ch, group 0x48) sur carte PCIe — Front + HP
- **SABRE9006AS** (8ch, group 0x49) sur carte PCIe — Surround RCA
- **ACM = pas de DAC** — reçoit l'audio analogique du ES9038Q2M via HDMI
- **HDMI cable** = audio analogique + I2C + 5V (pas I2S)
- **IDT TSI381** = PCIe-to-PCI bridge chip

### CA0113 / bit 16
- Bit 16 de 0x20c est set par le 8051 au premier HDA verb → toutes les commandes CA0113 group 0x48/0x49 échouent silencieusement (0x860=0)
- Solution : envoyer les commandes DAC dans le bloc post-handshake, AVANT tout HDA verb
- Le deuxième reset + handshake récupère 0x860=1

### 0xC14 status I2C
- Au moment de l'ACM bus init : 0xC14=**0x40** (identique à Windows) ✅
- Après les paquets I2C ACM init : 0xC14=0x43
- Après select_out + keepalive : 0xC14=0x41
- Au pcm_prepare (~2s plus tard) : 0xC14=**0x61** (bit 5 = 0x20 apparaît) ❌
- Windows n'a **jamais** le bit 5 (0x20) sur 1.2M lectures

### VFIO playback (30s YouTube Direct Mode)
- Pendant le playback, Windows ne fait que : I2C keepalive (0xC00) + GPIO (0x320) + poll status (0xC14/0xC7C)
- Aucun write BAR2 inhabituel pendant le playback
- 3 paquets I2C keepalive : status (0x81), "Acm1" (0x54), "1mcA" (0x54 inversé)

---
## Documentation

### Architecture
- [AE9 ACM Protocol](AE9-ACM-PROTOCOL) — I2C protocol, keepalive, ACM components
- [DSP & ChipIO Architecture](DSP-ChipIO-Architecture) — DSP DMA, streams, BAR2 registers
- [ES9038Q2M Register Map](ES9038Q2M-Register-Map) — DAC register documentation

### Analysis
- [Windows vs Linux Init Comparison](Windows-vs-Linux-Init-Comparison)
- [AE-9 CORB Verbs Analysis](AE9-CORB-Verbs-Analysis) — 42 confirmed facts, 24 dead ends
- [Creative oem19.inf Analysis](Creative-oem19-inf-Analysis)
- [Analyse des fichiers driver Creative](Analyse-des-fichiers-driver-Creative)

### Resources
- [GitHub Repo](https://github.com/s3boun3t/ae9_build)
- [Project Board](https://github.com/s3boun3t/ae9_build/projects)
- CLAUDE.md — session state, confirmed facts, dead ends, build commands

