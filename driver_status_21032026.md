# PASSATION — Session 21 mars 2026 (FINAL)

## Statut : PROGRÈS MAJEUR — bit 16 fixé, CA0113 commandes passent, silence persiste

## Victoires de cette session

### 1. Bit 16 de 0x20c FIXÉ
- **Cause** : read-modify-write dans `ca0113_mmio_command_set` propageait le bit 16
- **Fix** : écritures absolues (`0x800004`, `0x800005`) comme Windows
- **Résultat** : `0x20c = 0x800004` (identique à Windows en live)
- **Avant** : `0x20c = 0x810004` (bit 16 set, jamais vu sous Windows)

### 2. Commandes CA0113 passent sans timeout
- `dmesg | grep "CA0113.*no response"` → vide
- `ca0113_mmio_wait_response` réussit (bit 23 set)

### 3. Confirmation via VM VFIO (Windows live)
- Windows : `0x20c=0x800004` `0x208=0xffff0001` — JAMAIS de bit 16

## Problème restant : SILENCE

Le pipeline HDA DMA fonctionne (LPIB avance), DSP chargé, ACM init OK,
DAC allumé, mixer unmute, Output=Headphone. Mais silence total.

Le handshake 0x208 échoue toujours (0xffffffff). Les registres status
0x854 et 0x860 sont à 0 chez nous, à 1 sous Windows.

## Pistes prochaine session
1. Dump complet BAR2 sous Windows VM vs Linux — identifier les différences
2. Analyser lignes 1-4920 de ae9_mmio_capture.txt (init AVANT handshake)
3. Stream 0x05 exram=0xff (non alloué) — le DSP reçoit-il les données HDA ?
4. GCTL reset au bon moment (après 0x1C, comme Windows)

## Driver sur disque
`~/ae9_build/build/ca0132.c` — écritures absolues 0x20c, boot complet normal.
Kernel : 6.17.0-19-generic.