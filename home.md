# Creative Sound Blaster AE-9 sous Linux

**État documentaire : 3 novembre 2026.**

Ce projet développe une prise en charge Linux de la Creative Sound Blaster AE-9,
PCI `1102:0010`, sous-système `1102:0071`, à partir du pilote CA0132 existant.
La carte comporte un codec principal D1 et un codec secondaire D2 ; le boîtier
externe ACM est distinct de ces codecs.

**La sortie casque ACM fonctionne sur la configuration de référence.**
Le silence décrit dans les anciennes pages de mars-avril n'est plus le statut
général du projet. Ces pages restent accessibles comme archives d'investigation.

## Version publiée et configuration de référence

- Dépôt : [s3boun3t/ae9_build](https://github.com/s3boun3t/ae9_build).
- Référence de cette page : [`bb232128326ab991e97d446e344d709ce6ae21bb`](https://github.com/s3boun3t/ae9_build/commit/bb232128326ab991e97d446e344d709ce6ae21bb),
  variante `hpauto5-displayui1`, dérivée de
  [DarkNikGr `f33f44c`](https://github.com/DarkNikGr/sb-ae9/tree/f33f44c7c49d127aff3d9e9133a8ab51732b9966).
- Sources : `driver/ca0132/` et `driver/hda-core/` ; l'ancien répertoire `build/`
  n'est plus le chemin de compilation.
- Configuration de validation initiale : Linux Mint 22.3, XanMod
  `7.2.14-x64v3-xanmod1`, LLVM 21, Ryzen 7 5700X3D, ASUS B550-A et pont Tundra Tsi381.
- Il s'agit de modules externes en développement. Leur publication ne vaut
  ni intégration au noyau officiel ni compatibilité certifiée avec tous les noyaux.

## Ce qui est établi, et dans quel périmètre

| Fonction | État de la version publiée |
|---|---|
| Son au casque sur l'ACM | Confirmé par écoute sur la machine de référence. |
| Volume et muet ACM ↔ Mint | Confirmés avec le mélangeur matériel actif et le contrôle partagé `Headphone+LO`. |
| Insertion/retrait du casque | Bascule vers `Headphone` à l'insertion et `Speakers` au retrait observée. Cela ne constitue pas une validation audible de toutes les sorties. |
| Échelle de volume | Gain HDA et décibels ALSA alignés, plafond à 0 dB ; −90 dB représente environ 3,2 % dans l'échelle de Mint, distinct du muet. |
| Affichage ACM depuis Mint | Amélioration confirmée avec `displayui1`. Des retards résiduels, jusqu'à environ 696 ms dans l'essai documenté, subsistent. |
| Premier mouvement de molette | Un délai reste possible. Les optimisations locales suivantes ne sont pas incluses dans la référence publiée ici. |
| Micro/capture et What U Hear | Chemins présents dans le code, mais non qualifiés comme fonctionnalités utilisables par les validations de publication. Une capture qui se termine ne prouve pas une voix intelligible ni son intégration dans Mint. |
| Sorties RCA, multicanal, S/PDIF, veille/reprise | Pas de validation complète sur la machine de référence dans ce lot. |
| Autres cartes Creative et autres noyaux | Préservation recherchée ; absence de campagne matérielle de non-régression complète. |

### Mélangeur matériel et ancienne règle de dépannage

Dans une configuration PipeWire/WirePlumber standard, il n'est pas nécessaire
d'ajouter une règle de volume spécifique pour ce point. Si une ancienne installation
force `api.alsa.soft-mixer=true`, elle garde le volume et le muet en logiciel :
les changements Mint ne sont alors pas transmis au mélangeur matériel.

Pour la synchronisation essayée ici, cette ancienne option a été remise à
`false`. Cela concerne les configurations qui conservaient le contournement ;
le pilote noyau ne modifie pas les fichiers de la session.
[Référence PipeWire](https://pipewire.pages.freedesktop.org/pipewire/page_man_pipewire-props_7.html).

## Compilation : cible documentée uniquement

Le dépôt contient les deux modules, leurs en-têtes et Makefiles, `dkms.conf`,
la licence et le README. Il ne distribue pas l'installateur, les scripts de
session/reprise, l'interface graphique ou les outils de diagnostic de DarkNikGr.

Depuis un terminal, avec les en-têtes de XanMod 7.2.14 et LLVM 21 disponibles :

```bash
git clone https://github.com/s3boun3t/ae9_build.git
cd ae9_build
test "$(uname -r)" = "7.2.14-x64v3-xanmod1"
test -d /lib/modules/7.2.14-x64v3-xanmod1/build
make -C driver/hda-core KDIR=/lib/modules/7.2.14-x64v3-xanmod1/build LLVM=-21
make -C driver/ca0132 KDIR=/lib/modules/7.2.14-x64v3-xanmod1/build LLVM=-21
```

Résultats attendus : `driver/hda-core/snd-hda-core.ko` et
`driver/ca0132/snd-hda-codec-ca0132.ko`. Ces commandes ne les installent pas.

Une autre cible nécessite une vérification spécifique des en-têtes privés HDA
et de l'ABI. L'ajout de `share_spdif_kctl` à `hda_multi_out` a corrigé un
chevauchement de structure sur la cible étudiée ; la compilation seule
n'établit pas cette compatibilité.

### Firmware

Le code prévoit `ctefx-desktop.bin`, avec repli sur `ctefx.bin`, ainsi que
l'overlay `ae9-dsp-output-overlay.bin` de 432 octets. Les firmwares propriétaires
ne sont pas redistribués par ce dépôt.
Voir les [instructions et sources d'origine de DarkNikGr](https://github.com/DarkNikGr/sb-ae9/tree/f33f44c7c49d127aff3d9e9133a8ab51732b9966).

### Installation et essais

Il n'existe pas encore ici de procédure d'installation générique qualifiée pour
toutes les distributions et tous les noyaux. Le cœur HDA est partagé avec les
autres périphériques audio : un remplacement demande une vérification de
compatibilité et un retour arrière avec un noyau/module connu fonctionnel.

Les anciennes commandes de suppression d'un module compressé, d'installation
dans les chemins du noyau 6.19 ou de lecture via `hw:0,0` appartiennent aux
archives. Elles ne constituent pas la procédure courante.

La capture principale est masquée par défaut dans la source publiée ;
`ae9_capture` et `ae9_mic` valent 0 par défaut. Leur activation relève d'un
protocole séparé, compte tenu des gels rapportés historiquement.

## Publication et travaux locaux ne sont pas identiques

Des écoutes sans `iommu=pt` ont réussi dans des essais locaux. Un cœur HDA
à portée PCI (`pci1`) et une optimisation d'émission de la requête molette
(`knobtx1`) ont ensuite été essayés séparément. Une variante pour les boutons
(`buttontx1`) était encore en préparation lors de cette relecture.

**Ces changements ne figurent pas dans la référence GitHub `bb23212` ci-dessus.**
Les essais locaux ne permettent pas de garantir universellement le fonctionnement
sans `iommu=pt`, la capture, la veille ou la stabilité à long terme.

## Étapes déjà publiées

| Changement | Commit |
|---|---|
| Import des sources DarkNikGr, contenu minimal | [`86e70b0`](https://github.com/s3boun3t/ae9_build/commit/86e70b0712d5d619e8f56e9c7d40067d87a1f305) |
| Adaptation ABI pour XanMod 7.2.14 | [`aef878a`](https://github.com/s3boun3t/ae9_build/commit/aef878a37e6f2860136a2237e825e64c4605d70d) |
| Bascule automatique du casque | [`9925425`](https://github.com/s3boun3t/ae9_build/commit/99254256d17cd9814b69efd4630e316da06782dd) |
| Contrôles partagés casque/ligne et muet | [`1343ebc`](https://github.com/s3boun3t/ae9_build/commit/1343ebc195c6bd311a9d8ef88fff49da764f5b1a) |
| Gain ALSA et affichage du volume | [`da1e462`](https://github.com/s3boun3t/ae9_build/commit/da1e462f78c50ee789ab08682da70962f57ee3e8) |
| Rafraîchissement de l'affichage ACM | [`bb23212`](https://github.com/s3boun3t/ae9_build/commit/bb232128326ab991e97d446e344d709ce6ae21bb) |

## Références et archives du wiki

Les références techniques s'ouvrent désormais par une relecture datée. Leurs
anciennes tables et captures sont conservées dans une section d'archive repliable.

- [Protocole ACM : UART, trames, commandes et détection casque](AE9_ACM_PROTOCOL.md)
- [Architecture DSP, ChipIO et intégration HDA](DSP-%26-ChipIO-Architecture)
- [DAC ES9038Q2M et SABRE9006 : portée des anciennes tables](ES9038Q2M-Register-Map)
- [Captures CORB combinées de mars-avril](AE-9_CORB_Verbs_Analysis)
- [Première analyse CORB Direct Mode du 16 mars](AE%E2%80%909_CORB_Verbs_Analysis)
- [Comparaison Windows/Linux du 4 avril](Windows_vs_Linux_Init_Comparison)
- [Analyse initiale du fichier INF](Analyse-des-fichiers-driver-creativ...)
- [Révision de l'analyse INF du 27 mars](Creative-oem19.inf-Analysis)
- [Analyse des fichiers du package Windows](Analyse-des-fichiers-driver-creative-Windows)
- [Compte rendu du 16 mars](driver_status_16032026)
- [Compte rendu du 22 mars](driver_status_22032026%282%29)
- [Ancienne page d'accueil d'avril, conservée pour historique](Archive-accueil-avril-2026)

Les traces Windows restent des observations liées à une version et à un scénario.
Les noms de registres, mappings de prises et hypothèses de causalité non prouvés
ne doivent pas être transformés en recettes d'écriture matérielle.
