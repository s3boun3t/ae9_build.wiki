# Archive de la page d’accueil — avril 2026

Cette page conserve intégralement l’ancien accueil, qui décrivait le silence et les essais de mars-avril. Les commandes et conclusions ci-dessous sont historiques. Voir [l’accueil actuel](home) pour le code publié et les limites de validation.

<details>
<summary>Afficher l’ancien accueil et ses commandes historiques</summary>

# AE-9 Linux Driver — Project Wiki

Native Linux support for the Creative Sound Blaster AE-9 (PCI 1102:0010, SSID 1102:0071).

**Hardware:** Dual CA0132 codec (D1+D2) · ESS ES9038Q2M + SABRE9006AS DACs · ACM breakout box (analog only)  
**Target:** Mainline kernel submission  
**Base file:** `ca0132.c` (out-of-tree module)  
**Kernel:** 6.19.9-x64v3-xanmod1 (clang-19)  
**GitHub:** [Repository](https://github.com/s3boun3t/ae9_build) · [Project Board](https://github.com/s3boun3t/ae9_build/projects)

---

## Current Status

🔴 **Silence — DSP DMA ch1/ch2 gelés.** DSP reçoit audio (ch0 avance), firmware tourne (DBGCTL change), mais ne produit aucune sortie. ch1 (DSP→DAC) et ch2 (DSP→I2S) gelés à 0x00010001. ACTIVE=0 (firmware ne l'active jamais).

**Découverte clé (11 avril) :** cfg0/cfg1/cfg2 sont fixés pendant le firmware download et ne changent **jamais** quel que soit les modifications post-DSP. pcm_prepare éliminé comme cause (test `if(0&&...)` = résultat identique). Le problème est 100% dans l'init boot.

### Ce qui fonctionne ✅

- DSP firmware téléchargé et exécuté (ctefx-desktop.bin, vérifié identique à Windows)
- CA0113 handshake + 50+ commandes DAC avec 0x860=1
- Streams configurés : 0x05 (HDA→DSP), 0x0C (DSP→DAC), 0x14 (aux), 0x18 (DSP→I2S)
- CORB Normal Mode entièrement décodé (10-11 avril) : valeurs identiques à Windows
- ACM init I2C complet (29 paquets) + keepalive GPIO4/GPIO5
- HDA DMA ch0 fonctionne (LPIB avance, DSP reçoit les données)
- Pin controls : NID 0x10=0xC0 (HP actif), NID 0x0B/0x0F=OFF (confirmé CORB t32)
- ASI init cycle ajouté (SET_PROC_STATE 0x83, ASI=0, exram 0xFA92 RET patch)
- Stream 0x18 dest=0xD0, HCI descriptors=0x0001F101/0x00014004 (corrigés CORB)
- MASTERCONTROL 0x80/0x00 = FLOAT_ONE (Normal Mode, corrigé CORB t12)

### Ce qui ne fonctionne pas ❌

- **ACTIVE=0** — le firmware DSP ne passe jamais ACTIVE de 0 à non-zero
- ch1/ch2 XFRCNT gelés à 0x00010001
- ASI readback = 0x08 (jamais 0x0F malgré les writes et le patch 0xFA92)
- 0xC14=0x61 pendant le playback (Windows=0x40) — bit 5 (0x20) Linux-only
- 0xC0C=0x03 (pas de RUN bit) — write de 0x83 fonctionne à l'init mais retombe
- 18,492 écritures I2C sous Windows vs ~30 dans notre driver
- SCP mod=0x96 req=0x6c/0x09 échouent au boot (SCP GET broken sur tous les CA0132)

---

## Hypothèses éliminées (32 tests)

| # | Test | Résultat | Session |
|---|------|----------|---------|
| 1 | HCI 0x189024=0x00058000 | Pas d'effet | 23 mars |
| 2 | Forcer DSP DMA ACTIVE=7 | DSP sort silence | 23+29 mars |
| 3 | Engine reset + sync après boot | Sync ne récupère pas | 28 mars |
| 4 | Skip effects loop | Silence | 28 mars |
| 5 | Effects FLOAT_ZERO disable | ch1/ch2 gelés | 29 mars |
| 6 | Effects FLOAT_ONE pass-through | ch1/ch2 gelés | 29 mars |
| 7 | FLOAT_ONE→FLOAT_EIGHT MASTERCONTROL | ch1/ch2 gelés | 29 mars |
| 8 | Stream tag=1 (hda-verb live) | Pas la cause | 29 mars |
| 9 | 7 faux PLL_PMU | Casse DSP download | 29 mars |
| 10 | Boot-time stream 0x05 reconfigure | Deadlock | 29 mars |
| 11 | Modules 0x80/0x95/0x47 SCP | ch1/ch2 gelés | 31 mars |
| 12 | select_out 0x96 crossover freqs | ch1/ch2 gelés | 31 mars |
| 13 | xram[0x1316/0x1318] flags | Pas d'effet | 31 mars |
| 14 | D2 pour audio casque | D2 = SPDIF only | 1er avril |
| 15 | SCP GET comme diagnostic | Broken on ALL cards | 1er avril |
| 16 | mmio_init_ae9 vs ae5 | Pas la cause | 1er avril |
| 17 | CODEC_RESET / SFR 0x93 / SFR 0x90 | Pas d'effet | 1er avril |
| 18 | Firmware ctefx.bin vs ctefx-desktop.bin | Pas d'effet | 1er avril |
| 19 | Keepalive "Acm1" heartbeat 52 pkt/s | ch1/ch2 gelés | 3 avril |
| 20 | SCP_TRIGGER (0x0200/0x0402/0x0200) | ch1/ch2 gelés | 3 avril |
| 21 | PLAY_ENHANCEMENT=1 (SBX mode) | ch1/ch2 gelés, LED SBX inchangée | 4 avril |
| 22 | Firmware identité (CtxHda.sys extraction) | Même code DSP (142 bytes footer diff) | 4 avril |
| 23 | BAR2 writes vs Windows | Toutes identiques (VFIO boot 2.6M lignes) | 4 avril |
| 24 | Format 8ch→2ch NID 0x02 (0x47→0x41→0x31) | Pas d'effet | 4 avril |
| 25 | NID headphone 0x0F→0x10 | Corrigé (CORB t32) — pas d'effet DMA | 11 avril |
| 26 | FLOAT_THREE→FLOAT_ONE 0x80/0x00 | Corrigé (CORB t12) — pas d'effet DMA | 11 avril |
| 27 | Stream 0x18 dest 0xD1→0xD0 | Corrigé (CORB + AE-7) — pas d'effet DMA | 11 avril |
| 28 | HCI descriptors 0xF100→0xF101, 0x8005→0x14004 | Corrigé (CORB t12) — pas d'effet DMA | 11 avril |
| 29 | ASI init cycle (0x83 + ASI=0 + exram 0xFA92 RET) | Ajouté (AE-7) — pas d'effet DMA | 11 avril |
| 30 | chipio_write(0x18B008, 0xF0) dans pcm_prepare | Ajouté (CORB t32) — pas d'effet DMA | 11 avril |
| 31 | pcm_prepare AE-9 block désactivé (240 lignes) | Résultat identique → pas le bug | 11 avril |
| 32 | CORB "verbs inconnus" (0x090/0x100/0x3F1/0x400) | = chipio_write() 16-bit param overflow, déjà dans driver | 11 avril |

---

## Découvertes confirmées

### CORB Normal Mode (10-11 avril)
- **CORB playback = ALL ZEROS** — Windows n'envoie rien pendant le playback, le DSP est autonome
- **"Verbs inconnus"** dans le CORB (0x090/0x100/0x3F1/0x400) = chipio_write() avec param 16-bit qui déborde dans le champ verb
- Pin controls Windows : NID 0x0B=OFF, NID 0x0F=OFF, **NID 0x10=0xC0** (HP actif)
- Format : NID 0x02 SET_STREAM_FORMAT 0x0035 (6ch 48kHz 32bit)
- MASTERCONTROL 0x80/0x00 = FLOAT_ONE (Normal Mode), pas FLOAT_THREE (Direct Mode)

### DMA (11 avril — définitif)
- **cfg0/cfg1/cfg2 sont immuables** — fixés pendant le firmware download, ne changent jamais
- **pcm_prepare n'est pas le bug** — désactivé entièrement, résultat identique
- **Le problème est 100% dans l'init boot** (ae9_setup_defaults / ae9_post_dsp_asi_setup)

### Firmware
- `ctefx-desktop.bin` (655,856 bytes) = même code que Windows (vérifié extraction CtxHda.sys)
- Partagé entre SBZ, AE-5, AE-7 et AE-9

### Hardware
- **ES9038Q2M** (2ch, group 0x48) sur carte PCIe — Front + HP
- **SABRE9006AS** (8ch, group 0x49) sur carte PCIe — Surround RCA
- **ACM = pas de DAC** — reçoit l'audio analogique via HDMI
- **IDT TSI381** = PCIe-to-PCI bridge chip
- Codename interne : "Malcolm 5.1" (CtxHdC64.dll)

### CA0113 / bit 16
- Bit 16 de 0x20c set par le 8051 au premier HDA verb → commandes CA0113 group 0x48/0x49 échouent silencieusement
- Solution : envoyer les commandes DAC dans le bloc post-handshake, AVANT tout HDA verb

### I2C (11 avril)
- Windows fait **18,492 écritures I2C** à 0xC00 pendant le boot (config DAC ES9038Q2M + ACM MIDI SysEx heartbeat)
- Notre driver fait ~30 écritures I2C — piste non explorée

---

## Prochaines étapes

### Priorité HAUTE
1. **Comparer `dspload_image()` AE-7 vs AE-9** — seul code qui s'exécute avant les post-DSP et qui pourrait expliquer les cfg figés
2. **Capturer DSPDMAC ACTIVE sous Windows pendant le playback** — à quel moment ACTIVE passe de 0 à non-zero ?
3. **Reproduire les premières séquences I2C Windows** — les 18K écritures I2C sont une piste majeure non explorée

### Priorité MOYENNE
4. **Ajouter les étapes AE-7 manquantes** : chipio_8051_write_direct(0x93,0x10), chipio_set_control_param(3,3), cycle ASI 0→4→7

### Priorité BASSE

5. Essayer QUIRK_AE7 sur hardware AE-9 (test diagnostique)

---

## Build & Test

```bash
# Build (xanmod 6.19, clang-19)
cd ~/ae9_build && make -C /lib/modules/6.19.9-x64v3-xanmod1/build M=$(pwd)/build modules \
  CC=clang-19 LD=ld.lld-19 AR=llvm-ar-19 NM=llvm-nm-19 STRIP=llvm-strip-19 \
  OBJCOPY=llvm-objcopy-19 OBJDUMP=llvm-objdump-19 READELF=llvm-readelf-19 \
  HOSTCC=clang-19 HOSTCXX=clang++-19 LLVM=1 LLVM_IAS=1

# Install
sudo rm -f /lib/modules/6.19.9-x64v3-xanmod1/kernel/sound/hda/codecs/snd-hda-codec-ca0132.ko.zst
sudo cp build/snd-hda-codec-ca0132.ko /lib/modules/6.19.9-x64v3-xanmod1/kernel/sound/hda/codecs/
sudo depmod 6.19.9-x64v3-xanmod1 && sudo poweroff

# Test audio (6ch, regenerate WAV after each boot)
sox -n -r 48000 -b 32 -c 6 /tmp/test6ch.wav synth 30 sine 440
aplay -D hw:0,0 /tmp/test6ch.wav

# Diagnostic
sudo dmesg | grep -E "ACTIVE|ch1=|scp msg|pin 0x|DIAG" | head -20


```

</details>
