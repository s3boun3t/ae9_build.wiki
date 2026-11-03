# Creative oem19.inf Analysis — AE-9 Driver Configuration

## Analyse INF initiale — relecture du 3 novembre 2026

Le titre historique de cette page est trompeur : son contenu est une analyse initiale de `oem19.inf`, avec des comparaisons contre un ancien pilote. La [page INF du 27 mars](Creative-oem19.inf-Analysis) en est une révision différente ; elles sont conservées séparément.

- Les valeurs du package Windows restent des relevés à rattacher à ce package. Les colonnes « Our Driver » et les listes d'actions ne décrivent pas le code `bb23212`.
- D2 / `1102:0072` désigne le codec secondaire ; son association à un pilote Microsoft n'en fait pas le boîtier ACM.
- `UseSPDIFDAC` n'est pas une preuve suffisante du trajet audio physique et ne se transpose pas directement en `CONTROL_FLAG_SPDIF2OUT`. Le code publié définit ce flag à 4 et l'initialise à 0 dans le chemin alternatif.
- Un nom de clé tel que `Front_MutePin` ne suffit pas à transformer son encodage en numéro de GPIO à écrire. Le pilote utilise aussi des commandes DAC et des registres ACM.
- Le conflit casque de `Front` a depuis été traité par `Headphone+LO`. Les anciennes priorités de pin config ne sont donc pas une procédure d'installation.
- Les interprétations de port mapping et du délai de service Windows restent à confirmer dans leur contexte ; aucun ajout de temporisation arbitraire n'est recommandé.

Voir l'[accueil](home) et la [référence de code](https://github.com/s3boun3t/ae9_build/blob/bb232128326ab991e97d446e344d709ce6ae21bb/driver/ca0132/ca0132.c).

---

<details>
<summary>Archive originale de mars-avril 2026 — interprétations historiques, ne pas utiliser comme procédure actuelle</summary>

# Creative oem19.inf Analysis — AE-9 Driver Configuration

Analysis of the Creative Windows driver INF file (`oem19.inf`) for AE-9 specific settings. This file contains pin configurations, codec settings, and hardware parameters that the Windows driver reads from the registry at boot time.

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

**Critical finding:** D2 (SSID 0072) uses Microsoft's default HDA audio driver (`MSHDAudio`), NOT Creative's SoundCore3D. This means the ACM codec is handled by the standard Windows audio stack, not by Creative's custom driver.

---

## 2. Pin Configurations

### 2.1 AE-9 Pin Config (SSID 11020071)

| NID | INF Value | Our Driver | Match? | Windows Description |
|-----|-----------|------------|--------|---------------------|
| 0x0B | `0x01017010` | `0x01014110` | **❌** | Port G - LineOut Front L/R |
| 0x0C | `0x414510f0` | `0x014510f0` | **❌** | SPDIF Out - Not connected (bit 30=1) |
| 0x0F | **`0x01017114`** | **`0x02214020`** | **❌ CRITICAL** | Port A - **Line Out** (NOT HP!), PresDetect=Override |
| 0x10 | `0x01017011` | `0x01016011` | **⚠️** | Port D - Center/LFE or FP HP |
| 0x11 | `0x41a170ff` | `0x41013014` | **❌** | Port B - disabled (bit 30=1) |
| 0x12 | `0x01a170f0` | default | OK | Port C - LineMicIn1 |

### 2.2 NID 0x0F — Critical Difference

**Windows:** `0x01017114`
```
Port Connectivity: 0x01 = Jack, Internal
Default Device:    0x01 = Line Out    ← NOT HP Out!
Connection Type:   0x7  = Other analog
Misc:              0x1  = PresenceDetectOverride = TRUE
Association:       0x1  = Same group as NID 0x0B
Sequence:          0x4
```

**Our driver:** `0x02214020`
```
Port Connectivity: 0x02 = Jack
Default Device:    0x21 = HP Out      ← We say HP!
Connection Type:   0x4  = 1/4" jack
Color:             0x0  = Unknown
Association:       0x2  = Separate group from NID 0x0B
Sequence:          0x0
```

**Impact:** Windows treats NID 0x0F as a **Line Out** in the same association group as NID 0x0B. Our driver treats it as a **separate HP Out** in its own group. This changes:
- How `snd_hda_parse_pin_defcfg()` classifies the outputs
- The `autoconfig` result (line_outs vs hp_outs)
- How `select_out` routes audio

### 2.3 ConfigEx Values

AE-9 only has one ConfigEx in the INF:
```
ConfigEx_12 = 0x00000051    (LineMicIn1)
```

AE-5/AE-7 have additional ConfigEx values for NID 0x0B and 0x0F that configure mux routing. The AE-9 uses the defaults from `[PinConfig.AddReg]`:
```
ConfigEx_0B = 0x00000002    (default, applies to AE-9)
ConfigEx_0F = 0x00000002    (default, applies to AE-9)
```

---

## 3. Codec Configuration

### 3.1 AE-9 Codec Config (registry values)

| Key | Value | Description |
|-----|-------|-------------|
| **`UseSPDIFDAC`** | **`1`** | **Uses SPDIF DAC path** — same as AE-5/AE-3/AE-7 |
| `AntiPop_MutePin` | `0` | No anti-pop mute pin |
| `ExternalDACReset_Pin` | `5` | GPIO 5 for DAC reset |
| `ExternalDAC_192KSR_SelPin` | `1` | GPIO 1 for 192kHz mode |
| `FP_DetectPin` | `0x03010002` | Front panel detect pin (GPIO 2, active high) |
| `Front_MutePin` | `0x00010007` | Front mute pin (GPIO 7, active low) |
| `HPAMP_SHDNPin` | `0x02010004` | HP amp shutdown pin (GPIO 4, active high) |
| `UseAltDACMapping` | `0` | No alternate DAC mapping |
| `AltDACMapping` | `0xff010200` | (unused since UseAltDACMapping=0) |
| `UseAltPortMapping` | `1` | Uses alternate port mapping |
| `AltPortMultiChMapping` | `0x02020100` | Multi-channel port map |
| `AltPortDualHPMapping` | `0x02020001` | Dual HP port map |
| `Mic1MaxBoost` | `0x7d0` (2000) | +20dB mic boost |
| `AltMiniportName_LineOut` | `LineOutEx` | Extended line out miniport |
| `PMR1_SNSP` | `0` | Power management |
| `HeadphoneAlwaysDual` | `1` | Always use dual HP mode (global, all cards) |
| `PortA10KOhmLoad` | `1` | Port A 10kΩ load (global) |
| `PortD10KOhmLoad` | `1` | Port D 10kΩ load (global) |

### 3.2 `UseSPDIFDAC = 1` — Analysis

This is set for ALL cards (AE-5, AE-3, AE-7, AE-9, AE-5 Plus). It tells the Creative driver to route audio through the SPDIF/I2S path to the external DAC.

**Comparison with our driver:**
- Our `CONTROL_FLAG_SPDIF2OUT` is set to **0** (OFF) for all alt_functions cards
- The reference flag dump (before our code) had `SPDIF2OUT = 1` (ON)
- Tested SPDIF2OUT=1 live — no immediate effect
- May need to be set at boot time, not during playback, or combined with other config

### 3.3 `AltPortMultiChMapping` and `AltPortDualHPMapping`

These 32-bit values encode 4 bytes each, mapping logical channels to physical ports:

```
AltPortMultiChMapping = 0x02020100
  → [Center/LFE=Port 02] [Rear=Port 02] [Front=Port 01] [Sub=Port 00]

AltPortDualHPMapping  = 0x02020001
  → [HP R=Port 02] [HP L=Port 02] [Front=Port 00] [Sub=Port 01]
```

Our driver doesn't implement these mappings.

---

## 4. Hardware Settings (Default Volumes)

### 4.1 Speaker Volumes (Mute_0-5, Volume_0-5)

All channels unmuted. Default volume = `0xfffffbe6` = -1050 mB = **-10.5 dB**

### 4.2 Headphone Volumes (HPMute_0-5, HPVolume_0-5)

All channels unmuted. Default volume = `0xfffff682` = -2430 mB = **-24.3 dB**

(This matches our ES9038Q2M volume of 0x31 = -24.5 dB from the CA0113 boot sequence.)

---

## 5. Driver Settings

| Key | Value | Description |
|-----|-------|-------------|
| `MultichannelBasicRatesOnly` | `4` | Limit multi-channel to basic rates |
| `SpeakerConfigAttrib` | `0x4B` | Speaker config attributes (7.1?) |
| `PcHMicGain` | `0` | PC headset mic gain |
| `CTHDASVC_Delay` | `0x2710` (10000) | **10 second delay** before service starts |
| `MSSpeakerSync` | `0` | MS speaker sync disabled |

The **10 second delay** (`CTHDASVC_Delay`) is notable — Windows waits 10 seconds after boot before starting the Creative audio service. This gives the DSP and ACM time to initialize.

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

The pin configs for NID 0x0F are **identical** between AE-5 and AE-9 in the INF. Both use `0x01017114` (Line Out, not HP Out). Our driver uses different values for both.

---

## 7. Action Items

### High Priority
1. **Test with Windows pin configs for NID 0x0F** — change from `0x02214020` to `0x01017114`
2. **Investigate UseSPDIFDAC impact** — set SPDIF2OUT=1 at boot (in `ca0132_init_flags`)
3. **Add AltPortMultiChMapping/DualHPMapping** — implement in `select_out`

### Medium Priority
4. **ConfigEx values** — understand what ConfigEx does (probably mux routing in SoundCore3D)
5. **10-second delay** — consider adding a delay before DSP audio setup
6. **Compare all pin configs** with `ae9_pincfgs[]` in ca0132.c

### Low Priority
7. **Volume defaults** — ensure HP volume matches -24.3 dB
8. **HeadphoneAlwaysDual** — check if our driver uses dual HP mode

---

## References

- `oem19.inf` — Creative Sound Blaster driver package INF
- `ca0132.c` lines 1357-1380 — Current AE-9 pin configs
- `ae9_corb_boot_analysis.md` — CORB comparison document
- `DSP_ChipIO_Architecture.md` — Stream and routing reference

</details>
