# Windows Playback CORB Cycle — Decoded 26 mars 2026

Source: corb_during_play_26mars.txt (QEMU CORB dump during YouTube Direct Mode playback)

## Cycle Overview

Windows repeats this cycle at every audio period (~every 2-10ms).
The CORB is a 256-entry circular buffer, so one dump captures ~3 full cycles.

## One Full Cycle (annotated)

### Part A: Start stream 0x14

```
PARAM_EX_ID    = 0xfc             → param 0xFC = 0x07 (unknown trigger)
PARAM_EX_VAL   = 0x07
CONN_RATE      = 0x00             → chipio_set_conn_rate (rate select?)
STATUS         = 0x00             → chipio_send status check

CHIPIO_WR sid  = 0x14             → stream ID = 0x14 (NOT 0x05!)
PARAM_SET sctl = 1                → stream 0x14 START
STATUS         = 0x00

CHIPIO_WR 0x17 = 0x0f             → ASI = 0x0f (Direct Mode)
CHIPIO_WR 0x17 = 0x0b             → connection rate 48kHz? (overwrites 0x17)
STATUS         = 0x00

CHIPIO_WR sid  = 0x14
PARAM_SET sch  = 2                → stream 0x14 channels = 2
```

### Part B: NID 0x02 start + ChipIO memory writes

```
NID 0x02 SET_STREAM_FORMAT = 0x0031   → 48kHz/32bit/stereo
NID 0x02 SET_STREAM_TAG    = 1, ch=0  → tag 1

PARAM_EX_ID 0x7D = 0x15          → param 0x7D = 0x15 (stream config)
CONN_RATE    = 0x00

chipio_write(0x190060, 0x00014000)  → router entry
chipio_write(0x190064, 0x00014101)  → router entry

PARAM_EX_ID 0x90 = 0x14          → param 0x90 = 0x14 (I2S path)
PARAM_EX_ID 0x91 = 0x14          → param 0x91 = 0x14 (I2S path ch2)

chipio_write(0x19042c, 0x00000001) → stream interrupt?

PARAM_EX_ID 0xFC = 0x07          → param 0xFC trigger again
```

### Part C: SCP unmute + tag stop

```
CHIPIO_WR sid  = 0x14
PARAM_SET sctl = 1                → stream 0x14 START (again)
CHIPIO_WR 0x17 = 0x0f            → ASI = 0x0f

SCP module=0x96 param=0x74       → SPEAKER_TUNING output enable = FLOAT_ZERO
  data_lo = 0x0000
  data_hi = 0x0000
SCP EXECUTE

NID 0x02 SET_STREAM_TAG = 0, ch=0 → STOP stream (tag=0!)
```

### Part D: Stream 0x14 stop + reconfigure

```
PARAM_EX_ID 0xFC = 0x07
CHIPIO_WR sid  = 0x14
PARAM_SET sctl = 0                → stream 0x14 STOP

SCP module=0x96 param=0x74       → output enable again
  data = FLOAT_ZERO

chipio_write(0x18b008, 0x000000f0) → *** THE WRITE WE REMOVED ***

PARAM_EX_ID 0x24 = 0x08          → param 0x24 = 0x08 (unknown)
CONN_RATE = 0x00
```

### Part E: Reconfigure stream 0x05

```
PARAM_SET sid  = 5                → NOW sid = 0x05 (HDA→DSP)
CHIPIO_WR scp  = 0x43            → source = 0x43
CHIPIO_WR dcp  = 0xd0            → dest = 0xd0
PARAM_SET sch  = 2               → channels = 2

CHIPIO_WR 0x1d = 0xd0            → ??? unknown param
CHIPIO_WR cpsr = 0x09            → connection rate = 96kHz?

CHIPIO_WR sid  = 0x14            → back to sid 0x14
CHIPIO_WR scp  = 0x43
PARAM_SET dcp  = 0               → dest = 0x00 (??)
PARAM_SET 0x1d = 0               → clear

CHIPIO_WR cpsr = 0x0b            → connection rate = 48kHz
CHIPIO_WR sid  = 0x14
PARAM_SET sch  = 2               → channels = 2

→ CYCLE RESTARTS (NID 0x02 SET_STREAM_FORMAT = 0x0031)