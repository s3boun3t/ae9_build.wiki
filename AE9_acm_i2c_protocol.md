# AE-9 Protocole I2C ACM — Référence Complète

## Vue d'ensemble

Le module de contrôle audio (ACM) de l'AE-9 communique avec le DSP CA0132 via un
bus I2C sur BAR2+0xC00. Toutes les commandes utilisent un cadrage SysEx : `0xF0 <payload> 0xF7`.

L'ACM contrôle :
- La configuration du DAC (ES9038Q2M)
- Le volume (molette physique sur l'ACM)
- Le basculement du mode SBX (bouton sur l'ACM)
- Le routage casque/enceintes
- Le texte affiché sur l'écran OLED de l'ACM

**Source :** Capture MMIO VFIO du driver Windows (ae9_trace_log, 16/03/2026)

---

## Protocole du bus

Chaque paquet est écrit octet par octet à BAR2+0xC00 via `writel()` :

```
F0 <octets payload> F7
```

Timing : ~1ms entre les octets d'un paquet, ~20ms entre les paquets.

---

## Phase d'init (21 paquets)

Envoyés une seule fois au démarrage, AVANT le début du cycle keepalive :

| # | Paquet | Description |
|---|--------|-------------|
| 0 | `81 00` | Requête statut / vérification présence ACM |
| 1 | `54 04 41 63 6d 31` | Handshake "Acm1" |
| 2 | `54 04 31 6d 63 41` | Handshake inversé "1mcA" |
| 3 | `d5 03 00 20 04` | Config : fréquence / format |
| 4 | `54 04 11 11 11 11` | Pattern de synchronisation |
| 5 | `54 04 41 63 6d 31` | Handshake "Acm1" (répétition) |
| 6 | `54 04 31 6d 63 41` | Handshake inversé "1mcA" (répétition) |
| 7 | `55 07 00 20 04 de c0 ad de` | Clé d'authentification (0xDEADC0DE) |
| 8 | `54 04 11 11 11 11` | Pattern de synchro (répétition) |
| 9 | `03 03 05 03 03` | Config DSP : mode initial |
| 10 | `32 03 02 b8 0b` | Config audio : fréquence (48000 = 0x0BB8) |
| 11 | `43 04 64 00 f4 01` | Config audio : taille buffer (500 = 0x01F4) |
| 12 | `32 03 01 88 13` | Config audio : débit (5000 = 0x1388) |
| 13 | `05 03 02 01 00` | Config mode de sortie |
| 14 | `22 02 01 01` | Config canal DAC G |
| 15 | `22 02 02 01` | Config canal DAC D |
| 16 | `03 03 02 00 40` | Mode SBX : OFF (0x00) + flags (0x40 = casque) |
| 17 | `11 09 41 45 2d 39 00 00 00 00 00` | Affichage : "AE-9" |
| 18 | `21 03 02 00 00` | ACK / mise à jour statut |
| 19 | `83 01 02` | Commande routage DSP |
| 20 | `83 01 07` | Commande routage DSP |

### Notes sur l'init
- Les paquets 0-8 correspondent à notre implémentation existante `ae9_acm_init()`
- Les paquets 9-20 sont la **phase de configuration audio** qu'il nous MANQUE
- Le paquet 16 (`03 03 02 00 40`) définit l'état initial du SBX
- Le paquet 17 affiche "AE-9" sur l'écran de l'ACM

---

## Cycle Keepalive (~500ms de période)

Après l'init, Windows envoie ce cycle toutes les ~500ms :

| # | Paquet | Description |
|---|--------|-------------|
| 0 | `81 00` | Requête statut / watchdog |
| 1 | `54 04 41 63 6d 31` | Handshake "Acm1" |
| 2 | `54 04 31 6d 63 41` | Handshake inversé "1mcA" |
| 3 | `d5 03 00 20 04` | Rafraîchissement config |
| 4 | `54 04 11 11 11 11` | Pattern de synchro |
| 5 | `c2 00` | Synchro horloge |
| 6 | `83 01 02` | Routage DSP : sortie G/D |
| 7 | `83 01 02` | Routage DSP : sortie G/D (répétition) |
| 8 | `83 01 07` | Routage DSP : config sortie |
| 9 | `85 01 02` | Routage DSP : ampli casque |
| 10 | `83 01 02` | Routage DSP : sortie G/D |
| 11 | `83 01 07` | Routage DSP : config sortie |
| 12 | `b1 01 01` | Activation canal DAC : ch1 |
| 13 | `b1 01 02` | Activation canal DAC : ch2 |
| 14 | `b1 01 03` | Activation canal DAC : ch3 |
| 15 | `21 03 02 00 00` | ACK / rapport volume |

**CRITIQUE :** Notre driver n'envoie actuellement QUE le watchdog GPIO5
(`BAR2+0x320 = 0x0105`) toutes les 500ms. Il N'envoie PAS ce cycle I2C keepalive.
L'ACM a probablement besoin de ce cycle complet pour maintenir le DAC/ampli actif
et le chemin audio ouvert.

---

## Référence des types de paquets

### 0x03 — Contrôle mode SBX/DSP
```
F0 03 03 <mode> <param1> <param2> F7
```
- `03 03 05 03 03` — Mode DSP initial (démarrage)
- `03 03 02 00 40` — SBX OFF, mode casque (0x40 = flag casque)
- `03 03 02 40 40` — SBX ON, mode casque

### 0x05 — Mode de sortie
```
F0 05 03 02 <type_sortie> 00 F7
```
- `05 03 02 01 00` — Sortie casque
- `05 03 02 00 00` — Sortie enceintes (spéculatif)

### 0x11 — Texte d'affichage
```
F0 11 09 <11 octets texte, complétés par des zéros> F7
```
- `11 09 41 45 2d 39 ...` — "AE-9"
- `11 09 2d 48 50 2d ...` — "-HP-"
- `11 09 2d 53 50 2d ...` — "-SP-"
- `11 09 20 2d 39 2e 30 ...` — " -9.0" (volume en dB)

### 0x21 — Statut/ACK
```
F0 21 03 02 00 00 F7
```
Envoyé après les mises à jour d'affichage et comme réponse au keepalive.

### 0x22 — Config canal DAC
```
F0 22 02 <canal> <activer> F7
```
- `22 02 01 01` — Canal 1 (Gauche) activé
- `22 02 02 01` — Canal 2 (Droite) activé

### 0x32 — Config format audio
```
F0 32 03 <param> <valeur_hi> <valeur_lo> F7
```
- `32 03 02 b8 0b` — Fréquence 48000 Hz (0x0BB8)
- `32 03 01 88 13` — Débit 5000 (0x1388)

### 0x43 — Config buffer
```
F0 43 04 <taille_hi> <taille_lo> <param_hi> <param_lo> F7
```
- `43 04 64 00 f4 01` — Buffer: 100 (0x64), période: 500 (0x01F4)

### 0x54 — Handshake/Synchro
```
F0 54 04 <4 octets> F7
```
- `54 04 41 63 6d 31` — "Acm1" (handshake aller)
- `54 04 31 6d 63 41` — "1mcA" (handshake retour)
- `54 04 11 11 11 11` — Pattern de synchro

### 0x55 — Clé d'authentification
```
F0 55 07 00 20 04 de c0 ad de F7
```
Clé d'authentification `0xDEADC0DE`. Envoyée une seule fois à l'init.

### 0x81 — Requête statut / Watchdog
```
F0 81 00 F7
```
Envoyé au début de chaque cycle keepalive (~500ms).

### 0x83 — Routage DSP
```
F0 83 01 <cible> F7
```
- `83 01 02` — Routage vers paire de sortie (G/D)
- `83 01 07` — Config/activation routage

### 0x85 — Contrôle ampli casque
```
F0 85 01 02 F7
```
Activation du routage de l'amplificateur casque.

### 0xB1 — Activation canal DAC
```
F0 b1 01 <canal> F7
```
- `b1 01 01` — Activer canal DAC 1
- `b1 01 02` — Activer canal DAC 2
- `b1 01 03` — Activer canal DAC 3

### 0xC2 — Synchro horloge
```
F0 c2 00 F7
```
Envoyé au début de chaque cycle keepalive, après le handshake.

### 0xD5 — Rafraîchissement config
```
F0 d5 03 00 20 04 F7
```
Rafraîchissement config, envoyé à chaque cycle keepalive.

---

## Contrôle du volume (molette physique)

Quand l'utilisateur tourne la molette de volume sur l'ACM, Windows envoie :
```
F0 11 09 20 2d 39 2e 30 00 00 00 00 F7    (" -9.0" dB)
F0 21 03 02 00 00 F7                        (ACK)
```
Plus des commandes CA0113 MMIO pour les registres volume ES9038 :
```
ca0113_mmio_command_set(0x48, 0x0f, <vol>)  — Canal gauche
ca0113_mmio_command_set(0x48, 0x10, <vol>)  — Canal droit
ca0113_mmio_command_set(0x49, 0x04, <vol>)  — DAC B ch1
ca0113_mmio_command_set(0x49, 0x05, <vol>)  — DAC B ch2
ca0113_mmio_command_set(0x49, 0x02, <vol>)  — DAC B ch3
ca0113_mmio_command_set(0x49, 0x03, <vol>)  — DAC B ch4
```
Valeurs de volume observées : 0x0c, 0x0d, 0x0e, 0x12, 0x1e, 0x31, 0x35, 0x36, 0x37

---

## Basculement SBX

Quand le SBX est basculé, le cycle keepalive change le paquet `0x03` :
- **SBX OFF :** `03 03 02 00 40`
- **SBX ON :** `03 03 02 40 40`

Le second octet (0x40 vs 0x00) est le flag d'activation SBX.

---

## Découvertes critiques

### Interface de commande CA0113 MMIO (BAR2+0x200)
L'interface de commande CA0113 (`BAR2+0x208` registre réponse) retourne `0xFFFFFFFF`
sous Linux. Toutes les écritures de registres ES9038 via `ca0113_mmio_command_set()`
sont silencieusement perdues. Cette interface nécessite probablement un support
firmware qui n'est pas présent dans le firmware DSP Linux (`ctefx.bin`).

### Keepalive manquant
Notre driver n'envoie que le watchdog GPIO5 (`BAR2+0x320`). Le keepalive complet
de Windows inclut 15 paquets I2C par cycle. Sans ces paquets, l'ACM peut :
- Désactiver l'amplificateur casque
- Muter le DAC
- Désactiver le routage audio

### Paquets d'init manquants
Notre `ae9_acm_init()` envoie les paquets 0-8 (handshake + auth). Les paquets 9-20
(config audio, mode SBX, affichage, routage DSP) ne sont pas envoyés. Ils sont
probablement nécessaires pour activer le chemin audio.

---

## Priorité d'implémentation

1. **Ajouter les paquets d'init 9-20** dans `ae9_acm_init()`
2. **Implémenter le cycle keepalive complet** (remplacer le watchdog GPIO5 seul)
3. **Ajouter le contrôle SBX** via paquet `03 03 02 <sbx> 40`
4. **Investiguer l'interface CA0113** séparément