# Windows vs Linux Init Comparison — AE-9

**Last updated:** 29 mars 2026 (session après-midi)

---

## ChipIO Params

| Param | Name | Windows | Linux | Status |
|-------|------|---------|-------|--------|
| 0x17 | ASI | 0x08 → 0x0F | 0x07 → 0x0F | ✅ final match |
| 0x0D | DAC2PORT | 0xA1 | 0xA1 (written) | ✅ |
| 0x7D | PARAM_7D | 0x15 | 0x15 | ✅ |
| 0x90 | I2S_CH1 | 0x14 | 0x14 | ✅ |
| 0x91 | I2S_CH2 | 0x14 | 0x14 | ✅ |
| 0xFC | PIPELINE | 0x07 | 0x07 | ✅ |
| 0x24 | SPK_ROUTE | 0x08 | 0x08 | ✅ |
| 0x18 | STREAM_ID | 0x14 | 0x14 | ✅ |
| 0x1C | STREAM_CTRL | 1 → 0 | 1 → 0 | ✅ |
| 0x1B | CHANNELS | 2 | 2 | ✅ |
| **0x1D** | **PARAM_1D** | **0xD0 → 0 (stream 0x05), 3 (select_out)** | **0xD0 → 0 (added 29 mars)** | ⚠️ val=3 not sent |
| **0x1E** | **CPSR** | **0x09 → 0x0B** | **0x09 → 0x0B (added 29 mars)** | ✅ |

---

## HCI Memory Writes

| Address | Windows | Linux | Status |
|---------|---------|-------|--------|
| 0x189000 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189004 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189008 | 0x0001F100 | 0x0001F100 | ✅ |
| 0x189024 | 0x00008005 | 0x00008005 | ✅ |
| 0x189028 | 0x0002000F | 0x0002000F | ✅ |

---

## Router Writes (chipio_write)

| Address | Windows | Linux | Status |
|---------|---------|-------|--------|
| **0x190060** | **0x40000001** | **0x40000001** | ✅ corrected 29 mars |
| **0x190064** | **0x41010001** | **0x41010001** | ✅ corrected 29 mars |
| **0x19042C** | **0x00010000** | **0x00010000** | ✅ corrected 29 mars |
| **0x18b008** | **0x00f00000** | **0x00f00000** | ✅ corrected 29 mars |

---

## SCP DSP Commands (NID 0x16)

| SCP Command | Windows (source) | Linux | Status |
|-------------|---------|-------|--------|
| dspio(0x96, 0x74, ZERO) | Every cycle | Boot + pcm_prepare | ✅ |
| dspio(0x96, 0x75, ZERO) | Boot | Boot | ✅ |
| dspio(0x96, 0x3E, ZERO) | Boot | Boot | ✅ |
| dspio(0x96, 0x42-0x4C, ZERO) | Switch | Boot | ✅ |
| dspio(0x96, 0x62-0x6C, ZERO) | Boot + switch | Boot | ✅ |
| dspio(0x96, 0x2A, ZERO) | Boot | Boot | ✅ |
| dspio(0x80, 0x08, EIGHT) | Boot | Boot | ✅ |
| dspio(0x80, 0x04, ONE→EIGHT) | select_out | select_out | ✅ |
| dspio(0x8F, 0x01, ZERO) | Boot | Boot | ✅ |
| dspio(0x32, 0x03, vol) | Boot | Boot | ✅ |
| dspio(0x32, 0x04, vol) | Boot | Boot | ✅ |
| dspio(0x32, 0x02, ZERO) | Boot | Boot | ✅ |
| dspio(0x37, 0x08, ONE) | Boot | Boot | ✅ |
| dspio(0x37, 0x06, FLOAT_THREE) | corb_t6 pre-play | Boot (added 29 mars) | ✅ |
| dspio(0x37, 0x02, FLOAT_ZERO) | corb_t6 pre-play | Boot (added 29 mars) | ✅ |
| dspio(0x37, 0x04, FLOAT_THREE) | corb_t6 pre-play | Boot (added 29 mars) | ✅ |
| **dspio(0x80, 0x00, FLOAT_THREE)** | **corb_windows_boot** | **MISSING** | ❌ |
| **dspio(0x80, 0x7b, FLOAT_ZERO/ONE)** | **corb_windows_boot** | **MISSING** | ❌ |
| **dspio(0x95, 0x00/0x08/0x14/0x26/0x58, ZERO)** | **corb_windows_boot** | **MISSING** | ❌ |
| **dspio(0x47, 0x00, ZERO)** | **corb_windows_boot** | **MISSING** | ❌ |

---

## DSP DMA Registers

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| CHNLSTART (0x110FF0) | 0x00000007 | 0x00000007 | ✅ |
| **ACTIVE (0x110FFC)** | **0x00000007 (firmware)** | **0x00000000 (forced to 7)** | ❌ |
| **ch0 (HDA→DSP)** | **advances** | **advances** | ✅ |
| **ch1 (DSP→DAC)** | **advances** | **FROZEN 0x00010001** | ❌ |
| **ch2 (DSP→I2S)** | **advances** | **FROZEN 0x00010001** | ❌ |

---

## BAR2 / I2S Registers

| Register | Windows | Linux | Status |
|----------|---------|-------|--------|
| 0x01C | 0x00880480 | 0x00880480 | ✅ |
| **0xC0C** | **0x83 (RUN bit set by DSP)** | **0x03 (no RUN bit)** | ❌ DSP refuses |

---

## Remaining Differences (priorité)

| Item | Windows | Linux | Priorité |
|------|---------|-------|----------|
| **dspio(0x80, 0x00, FLOAT_THREE)** | **Sent at boot** | **Never sent** | **HAUTE** |
| **Module 0x95 reqs** | **Sent at boot** | **Never sent** | **MOYENNE** |
| **dspio(0x80, 0x7b)** | **Sent** | **Never sent** | **MOYENNE** |
| **dspio(0x47, 0x00)** | **Sent** | **Never sent** | **BASSE** |
| DSP DMA ACTIVE | Firmware sets 7 | Forced from driver | ROOT CAUSE |
| 0xC0C RUN bit | DSP sets 0x83 | DSP refuses | SYMPTOM |
| PARAM_1D=3 in select_out | Sent before ASI=0x0f | Not sent | BASSE |
