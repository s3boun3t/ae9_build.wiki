# Creative oem19.inf Analysis

## Analyse INF du 27 mars — relecture du 3 novembre 2026

Conserver les tables du package Windows comme références historiques ; ne pas présenter leur colonne « Our Driver » ni les listes « Done / Not Yet Implemented » comme l'état du pilote publié.

- `1102:0072` est le codec HDA secondaire D2, pas un identifiant du boîtier ACM.
- L'équivalence annoncée `UseSPDIFDAC = SPDIF2OUT=1` n'est pas celle du [code publié](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c#L10438) : son chemin alternatif fixe `CONTROL_FLAG_SPDIF2OUT` à 0. La signification d'une clé Windows ne peut pas être transposée par son nom seul.
- Les interprétations de GPIO, ConfigEx et port mapping demandent le décodage du package Windows et la preuve matérielle correspondante ; les niveaux « high/low » contradictoires entre anciennes pages ne doivent pas être appliqués tels quels.
- La coupure de sortie et la sélection casque utilisent maintenant les commandes décrites dans le [protocole ACM](AE9_ACM_PROTOCOL.md), et le contrôle ALSA partagé `Headphone+LO`.
- Les réglages de volume Windows sont des valeurs du package, pas des valeurs de démarrage recommandées pour Linux. En particulier `0xfffff682` signé vaut −2430, soit −24,3 dB lorsque l'unité est 0,01 dB.
- Aucun recontrôle complet du fichier INF propriétaire n'a été réalisé dans cet audit ; les valeurs brutes ne sont pas certifiées à nouveau.

La [version initiale de l'analyse INF](Analyse-des-fichiers-driver-creativ...) et l'[analyse générale des fichiers Windows](Analyse-des-fichiers-driver-creative-Windows) sont des documents distincts.

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# Creative oem19.inf Analysis

**Last updated:** 27 mars 2026
**Source:** `oem19.inf` from Creative Sound Blaster Windows driver package
**AE-9 SSID:** `11020071` (codec addr 1), `11020072` (codec addr 2, D2/ACM)

---

## 1. Device Identification

The INF registers the AE-9 under multiple PCI device IDs:

| PCI Device | SSID | Driver | Description |
|------------|------|--------|-------------|
| 1102:0010 | 0071 | HDABusFilter | AE-9 HDA bus filter (CtxHdb.sys) |
| 1102:0012 | 0071 | HDABusFilter | AE-9 alternate device ID |
| 1102:0011 | 0071 | SoundCore3D | AE-9 codec D1 (main codec) |
| 1102:0013 | 0071 | SoundCore3D | AE-9 codec alternate |
| 1102:0015 | 0071 | SoundCore3D | AE-9 codec alternate |
| 1102:0011 | 0072 | **MSHDAudio** | AE-9 codec **D2 (ACM)** — uses MS default driver! |

**Critical finding:** D2 (SSID 0072) uses Microsoft's default HDA audio driver (`MSHDAudio`), NOT Creative's SoundCore3D. This means the ACM codec is handled by the standard Windows audio stack, not by Creative's custom driver. Our driver claims D2 with a minimal `is_d2_acm_only` spec.

---

## 2. Pin Configurations

### 2.1 AE-9 Pin Config (SSID 11020071)

| NID | INF Value | Our Driver | Match? | Description |
|-----|-----------|------------|--------|-------------|
| 0x0B | `0x01017010` | `0x01017010` | ✅ | Port G - LineOut Front L/R |
| 0x0C | `0x414510f0` | `0x414510f0` | ✅ | SPDIF Out - Not connected |
| 0x0F | `0x01017114` | `0x01017114` | ✅ | Port A - Line Out, PresDetect=Override |
| 0x10 | `0x01017011` | `0x01017011` | ✅ | Port D - Center/LFE or FP HP |
| 0x11 | `0x41a170ff` | `0x41a170ff` | ✅ | Port B - not-connected |
| 0x12 | `0x01a170f0` | `0x01a170f0` | ✅ | Port C - LineMicIn1 |

**All pin configs now match the Windows INF values.** Fixed in session 23 mars 2026.

### 2.2 NID 0x0F — Line Out (NOT HP Out)

Both Windows and our driver configure NID 0x0F as `0x01017114`:
- Default Device: **Line Out** (not HP Out)
- PresenceDetectOverride = TRUE
- Association = 0x1, Sequence = 0x4 (same group as NID 0x0B)
- Identical to AE-5 pin config

### 2.3 ConfigEx Values

AE-9 only has one explicit ConfigEx in the INF:
```
ConfigEx_12 = 0x00000051    (LineMicIn1)
```

Defaults apply for NID 0x0B and 0x0F:
```
ConfigEx_0B = 0x00000002    (default)
ConfigEx_0F = 0x00000002    (default)
```

AE-5/AE-7 use different ConfigEx values (0x03 and 0x04). This may affect mux routing in the SoundCore3D driver but is not yet implemented in our driver.

---

## 3. Codec Configuration

### 3.1 AE-9 Codec Config (registry values)

| Key | Value | Description | Our Driver |
|-----|-------|-------------|------------|
| **`UseSPDIFDAC`** | **`1`** | Uses SPDIF DAC path | `SPDIF2OUT=1` ✅ |
| `ExternalDACReset_Pin` | `5` | GPIO 5 for DAC reset | GPIO 5 = true ✅ |
| `ExternalDAC_192KSR_SelPin` | `1` | GPIO 1 for 192kHz | Not implemented |
| `FP_DetectPin` | `0x03010002` | Front panel detect (GPIO 2) | GPIO 2 used ✅ |
| `Front_MutePin` | `0x00010007` | Front mute (GPIO 7, active low) | Not implemented |
| `HPAMP_SHDNPin` | `0x02010004` | HP amp (GPIO 4, active high) | GPIO 4 = true ✅ |
| `UseAltDACMapping` | `0` | No alt DAC mapping | N/A |
| `UseAltPortMapping` | `1` | Uses alt port mapping | Not implemented |
| `AltPortMultiChMapping` | `0x02020100` | Multi-ch port map | Not implemented |
| `AltPortDualHPMapping` | `0x02020001` | Dual HP port map | Not implemented |
| `HeadphoneAlwaysDual` | `1` | Always dual HP mode | Not implemented |
| `PortA10KOhmLoad` | `1` | Port A 10kΩ load | `PORTA_160OHM_GAIN=6` ✅ |
| `PortD10KOhmLoad` | `1` | Port D 10kΩ load | `PORTD_160OHM_GAIN=6` set in select_out |

### 3.2 `UseSPDIFDAC = 1`

Set for ALL Creative cards (AE-5, AE-3, AE-7, AE-9). Routes audio through the SPDIF/I2S path to the external DAC. Our driver sets `CONTROL_FLAG_SPDIF2OUT = 1`.

### 3.3 Port Mappings (not yet implemented)

```
AltPortMultiChMapping = 0x02020100
  → [Center/LFE=02] [Rear=02] [Front=01] [Sub=00]

AltPortDualHPMapping = 0x02020001
  → [HP R=02] [HP L=02] [Front=00] [Sub=01]
```

These affect how logical audio channels map to physical output ports. Not yet implemented in our driver.

---

## 4. Hardware Settings

### 4.1 Default Volumes

| Output | Mute | Volume (mB) | dB |
|--------|------|-------------|----|
| Speaker (ch 0-5) | Off | -1050 | -10.5 dB |
| Headphone (ch 0-5) | Off | -2430 | -24.3 dB |

Headphone volume matches ES9038Q2M register 0x31 = -24.5 dB from CA0113 boot trace.

### 4.2 GPIO Pin Map

| GPIO | Function | Active | INF Key |
|------|----------|--------|---------|
| 0 | VIP Source? | — | (set via CONTROL_PARAM) |
| 1 | 192kHz SR Select | High | ExternalDAC_192KSR_SelPin |
| 2 | Front Panel Detect | High | FP_DetectPin |
| 3 | (used in init) | — | — |
| 4 | HP Amp Shutdown | High | HPAMP_SHDNPin |
| 5 | DAC Reset (power) | High | ExternalDACReset_Pin |
| 7 | Front Mute | Low | Front_MutePin |

---

## 5. Driver Settings

| Key | Value | Description |
|-----|-------|-------------|
| `MultichannelBasicRatesOnly` | `4` | Limit multi-ch to basic rates |
| `SpeakerConfigAttrib` | `0x4B` | Speaker config (7.1?) |
| `CTHDASVC_Delay` | `0x2710` (10000) | **10 second delay** before service |
| `MSSpeakerSync` | `0` | MS speaker sync disabled |

The **10 second delay** is notable — Windows waits 10 seconds after boot before starting the Creative audio service.

---

## 6. Comparison with AE-5

| Setting | AE-5 | AE-9 | Same? |
|---------|------|------|-------|
| UseSPDIFDAC | 1 | 1 | ✅ |
| ExternalDACReset_Pin | 5 | 5 | ✅ |
| HPAMP_SHDNPin | 0x02010004 | 0x02010004 | ✅ |
| NID 0x0F pin config | 0x01017114 | 0x01017114 | ✅ |
| ConfigEx_0F | 0x00000004 | default (0x02) | **❌** |
| ConfigEx_0B | 0x00000003 | default (0x02) | **❌** |
| CTHDASVC_Delay | not set | 10000ms | **❌** |

---

## 7. Remaining Action Items

### Not Yet Implemented
1. `AltPortMultiChMapping` / `AltPortDualHPMapping` — channel-to-port mapping
2. `HeadphoneAlwaysDual` — dual HP mode
3. `ExternalDAC_192KSR_SelPin` (GPIO 1) — 192kHz mode select
4. `Front_MutePin` (GPIO 7) — front output mute
5. ConfigEx differences vs AE-5 (0x02 vs 0x03/0x04)

### Verified / Done
- ✅ All pin configs match INF (fixed session 23 mars)
- ✅ UseSPDIFDAC = SPDIF2OUT flag
- ✅ GPIO 4 (HP amp) and GPIO 5 (DAC power)
- ✅ PortA10KOhmLoad via PORTA_160OHM_GAIN

---

## References

- `oem19.inf` — Creative Sound Blaster driver package INF
- `ca0132.c` lines 1349-1380 — AE-9 pin configs (verified match INF)
- `ae9_corb_boot_analysis.md` — CORB comparison document
- `DSP_ChipIO_Architecture.md` — Stream and routing reference

</details>
