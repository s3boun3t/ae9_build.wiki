# PASSATION — Session 22 mars 2026 (fin)

## Archive du 22 mars 2026 — relecture du 3 novembre 2026

Cette passation conserve les observations et hypothèses du 22 mars. Le statut « silence persiste » ne décrit plus l'état du pilote actuel.

- Une modification appliquée, ou une commande acceptée, n'est pas à elle seule un correctif matériel validé.
- Les octets décrits comme « connection rates » doivent être redécodés dans leur protocole PARAM_EX ; ne pas les recopier comme fréquences d'échantillonnage.
- `0x0031` se décode en 48 kHz / 24 bits / 2 canaux sur le lien HDA, pas en 32 bits. Les tags de stream sont alloués et ne sont pas des constantes à imposer.
- Les propositions d'ajout dans `pcm_prepare` et les tests de simulateur sont des suites proposées à cette époque, pas la feuille de route actuelle.
- Le dépôt publié utilise `driver/ca0132/ca0132.c` et `driver/hda-core/`, avec des sources et une ABI vérifiées pour la cible documentée sur l'[accueil](home).

Aucun ancien correctif, accès matériel ou protocole de capture n'est réappliqué par cette relecture.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# PASSATION — Session 22 mars 2026 (fin)

## Statut : SILENCE PERSISTE — Analyse CORB terminée, écarts identifiés

---

## Fix appliqués cette session (tous validés)

1. **Keepalive CA0113 MMIO** — supprimé, 0x20c stable ✅
2. **pcm_prepare Phase 5 mute** — supprimé, DAC unmuted au boot ✅
3. **Stream 0x05/0x0c exram** — restart protégé, streams vivants ✅
4. **Params 0x7D/0x90/0x91/0xFC** — ajoutés au boot ✅
5. **Module 0x80/0x08 = FLOAT_EIGHT** — ajouté dans select_out ✅

---

## Découverte CORB Direct Mode (corb_dump_direct.txt)

### Séquence décodée (script decode_corb.py)

Windows envoie ~15 connection rates via PARAM_EX (verb 0x717/0x718) 
pendant le setup playback que notre driver N'ENVOIE PAS :

```
chipio_set_conn_rate(codec, 0x19, 0x43);   // 96kHz ?
chipio_set_conn_rate(codec, 0x1a, 0xd0);   // rate ?
chipio_set_conn_rate(codec, 0x1d, 0xd0);
chipio_set_conn_rate(codec, 0x1e, 0x09);
chipio_set_conn_rate(codec, 0x18, 0x14);   // 48kHz ?
chipio_set_conn_rate(codec, 0x19, 0x43);
... (séquence complète dans le dump décodé)
```

Ces conn rates configurent le sample rate de chaque connexion du
routeur audio DSP. Sans elles, le DSP ne sait pas à quel débit
traiter les données sur chaque connexion → silence.

### ChipIO memory writes (lignes 125-144)

Windows écrit dans la zone 0x189000 (stream descriptors) :
```
MEM[0x189000] = 0x0001F100
MEM[0x189004] = 0x0001F100
MEM[0x189008] = 0x0001F100
MEM[0x189024] = 0x00008005  (=identique à nous)
MEM[0x189028] = 0x0002000F  (=identique à nous)
```

### NID 0x02 setup
```
NID 0x02 SET_STREAM_FORMAT = 0x0031  (48kHz/32bit/stereo)
NID 0x02 SET_CHANNEL_STREAMID tag=1, ch=0
```
Notre driver assigne tag=5 via snd_hda_codec_setup_stream().
Le tag est dynamique (ALSA l'attribue) — pas forcément un problème.

### SCP DSP commands
```
dspio_set_uint_param(codec, 0x96, 0x3E, FLOAT_ZERO);  // speaker mute off
dspio_set_uint_param(codec, 0x96, 0x2A, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x74, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x75, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x96, 0x62-0x6C, FLOAT_ZERO);  // 6 params zéro
dspio_set_uint_param(codec, 0x80, 0x08, FLOAT_EIGHT);  // ← AJOUTÉ
dspio_set_uint_param(codec, 0x96, 0x32, 0.4f);   // crossover?
dspio_set_uint_param(codec, 0x96, 0x2E, 80.0f);  // threshold?
dspio_set_uint_param(codec, 0x96, 0x30, FLOAT_ZERO);
dspio_set_uint_param(codec, 0x8F, 0x02, FLOAT_ZERO);  // nous envoyons 0x01
```

---

## Prochaines actions (par priorité)

### P1 — Ajouter les connection rates manquantes
C'est la différence la plus flagrante. Windows envoie ~15 
chipio_set_conn_rate() pendant le playback. À extraire du dump
décodé et ajouter dans ae9_setup_defaults() ou pcm_prepare.

### P2 — Comparer avec chipio-simulator
Charger le save state ae9-live, injecter les verbs Windows du
corb_dump_direct.txt un par un, observer ce que le 8051 fait.
Puis injecter nos verbs et comparer.

### P3 — Vérifier les SCP params restants
- Module 0x96 reqs 0x62-0x6C = 0 (speaker tuning désactivé)
- Module 0x96 req 0x32 = 0.4 (crossover ?)
- Module 0x96 req 0x2E = 80.0 (threshold ?)
- Module 0x8F req 0x02 vs notre 0x01

### P4 — Tester avec le chipio-simulator en mode trace
Injecter le verb pcm_prepare NID 0x15 SET_CHANNEL_STREAMID et
observer comment le 8051 configure stream 0x11 (HDA→DSP).

---

## Outils créés cette session

- `decode_corb.py` — décodeur de dumps CORB en verbs lisibles
- Traps `dump_stack()` dans chipio_set_stream_control
- Checkpoints exram dans ca0132_init

---

## Fichiers à mettre à jour

- `ca0132.c` dans le projet Claude (version avec tous les fix)
- `CLAUDE.md` (kernel 6.17.0-19, état actuel)
- `AE9_ACM_PROTOCOL_wiki.md` (ajouter les conn rates)
- GitHub ae9_build (sync)

</details>
