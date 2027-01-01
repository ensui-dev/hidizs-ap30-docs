# Sound quality and loudness

Status: draft, 2027-01

The converter in the AP30 is better than any recording needs. What matters more in daily use is how loud it gets: with
sensitive in-ear headphones the top of the volume range can harm your hearing within seconds. The technical side is in
[CS43198](../hardware/audio_dac_cs43198.md) and [the output stage](../hardware/audio_amp_rt6863.md).

## How good is it?

| | Range between the loudest and the quietest sound |
|---|---|
| CD quality (16 bits) | 98 dB |
| The AP30's converter, by its data sheet | 130 dB typical (at least 124 dB), as good as about 21 bits |
| A 24-bit file, in theory | 146 dB |

So 24-bit files hold more than the converter can play, and a 32-bit file brings nothing extra. These figures are for the
converter chip alone. The amplifier behind it and the board add noise of their own. The maker names 122 dB for the 3.5 mm jack and 130 dB for the
balanced one [WEB]; we have not measured it.

The volume is set inside the converter, with more than 24 bits [AP30 + DS]. Turning it down in the player therefore costs no useful detail.

## How loud does it get?

The table is **calculated, not measured**. It uses the official firmware's volume curve [AP30], high gain (2 V at most), and a
steady full-scale tone. It assumes that the amplifier doesn't change the level, which is not known [?].

| Volume | Less sensitive in-ears (105 dB at 1 V) | Typical (115 dB at 1 V) | Very sensitive (125 dB at 1 V) |
|---|---|---|---|
| 30 (default) | 68 dB | 78 dB | 88 dB |
| 50 | 80 dB | 90 dB | 100 dB |
| 70 | 92 dB | 102 dB | 112 dB |
| 85 | 101 dB | 111 dB | 121 dB |
| 100 | 110 dB | 120 dB | 130 dB |

Real music is usually 10 to 20 dB quieter on average than a full-scale tone. The maker's own figure for the 3.5 mm jack
is 61 mW into 32 ohms [WEB]. That is 1.4 V, about 3 dB below the 2 V used here.

> **Louder over Bluetooth.** With a Bluetooth receiver connected, the official firmware plays **up to 7.5 dB louder at the same volume
> number** [AP30, code]. How loud it gets in the end depends on the receiver. Turn the volume down before you connect one.

### How long is that safe?

A common rule for workplaces (NIOSH) allows 8 hours a day at 85 dB. Every 3 dB more halves the time:

| Level | Time for a whole day's limit |
|---|---|
| 85 dB | 8 hours |
| 94 dB | 1 hour |
| 100 dB | 15 minutes |
| 110 dB | about 1.5 minutes |
| 120 dB | about 9 seconds |

**What to do:** turn the volume down before you plug in different headphones, and start low. In the official firmware one step of the volume is 0.6 dB
over most of the range [AP30]. Ten steps up are 6 dB, which leaves a quarter of the safe time.

## Why you may hear clicks

A click is a sudden jump in the signal. In sensitive in-ears even a jump of a ten-thousandth of a volt can be heard in a quiet room
(calculated: about 50 dB). Players avoid clicks by fading the sound in and out and by muting the amplifier while
something is switched. The official firmware V1.7.8 fades the end of every track for a quarter of a second. V1.8.3 does
the same, except between FLAC tracks that it plays without a gap [AP30].

## Sources

- Converter figures: Cirrus Logic CS43198 data sheet, see [CS43198](../hardware/audio_dac_cs43198.md).
- Volume curve, gain and fades: [Audio playback](../firmware/audio_playback.md#volume).
- Hearing: NIOSH, *Criteria for a Recommended Standard: Occupational Noise Exposure* (1998). It was made for noise at work,
  not for music, so treat it as a guide.
