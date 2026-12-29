# Audio playback

Status: draft, 2026-11, updated 2026-12

Playback is split between the two cores. The **playback engine** (overlay 33, with its file side in overlay 34)
runs on core A as a background service, so music continues while other screens are open. For each track it opens the
file, picks a codec from the extension and the content, loads a small **front-end** overlay on core A and the matching
**codec module** on core B, and starts core B. Core B decodes block by block into its own RAM; core A copies each block
into one of two 36 KiB ping-pong buffers, widens it to 24-in-32-bit, applies EQ and fades, and sends it with DMA to
**I2S1** and the **CS43198** DAC. In V1.7.8 the whole chain is torn down and rebuilt at every track boundary, with a fixed
80 ms wait and a deliberate 250 ms fade-out at the end of each track, so it has **no gapless playback**. **V1.8.3 adds
gapless playback for FLAC → FLAC with the same format** and keeps the old path for everything else
([Gapless playback (V1.8.3)](#gapless-playback-v183)). DSD files are converted to 44.1 kHz PCM on core B. All facts are
from V1.7.8 [AP30] unless tagged otherwise.

## Contents

- [The pipeline](#the-pipeline)
- [Player commands](#player-commands)
- [Codec selection](#codec-selection)
- [Starting a track](#starting-a-track)
- [The front-end interface](#the-front-end-interface)
- [Steady state: one block of look-ahead](#steady-state-one-block-of-look-ahead)
- [Track change and the gap](#track-change-and-the-gap)
- [Gapless playback (V1.8.3)](#gapless-playback-v183)
- [Fades, mute and pop avoidance](#fades-mute-and-pop-avoidance)
- [Volume](#volume)
- [Gain and DAC filters](#gain-and-dac-filters)
- [Equaliser and custom EQ](#equaliser-and-custom-eq)
- [Sample-rate switching](#sample-rate-switching)
- [DSD](#dsd)
- [CPU clock during playback](#cpu-clock-during-playback)
- [Play order, resume, errors](#play-order-resume-errors)
- [Album art that shows](#album-art-that-shows)
- [Headphone jacks](#headphone-jacks)
- [Differences between releases](#differences-between-releases)
- [Open questions](#open-questions)
- [Sources](#sources)

## The pipeline

```mermaid
sequenceDiagram
    participant B as core B (codec module 71-80)
    participant A as core A (front-end)
    Note over B: decode 1 block → packed 16/24-bit PCM in HIGHRAM1
    B->>A: "decoded" (B→A ch1, 5)
    Note over A: front-end "get buffer"
    A->>B: "decode" (A→B ch1, 4): send DECODE, the next block starts
    Note over A: DMA mem-to-mem: core-B RAM → one of two 36 KiB<br/>ping-pong buffers (0x030361bc / 0x0303f1bc)
    B->>A: needs file data: read / seek (B→A ch2)
    Note over A: mailbox IRQ 11: file system reads<br/>straight into core-B RAM
    A-->>B: core A writes straight into core-B RAM
```

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart LR
    PS["PendSV audio service (deferred interrupt)<br/>widen to 24-in-32 · EQ (optional) · fade<br/>left-justify (shift left by 8)"] --> DMA["DMAC1 channel 5"] --> FIFO["I2S1 TX FIFO"] --> DAC["CS43198"] --> AMP["RT6863"] --> J["jacks"]
    DMA -->|"one transfer per block; its done-IRQ<br/>re-arms with the next block and requests PendSV"| PS
```

[AP30, analysis of firmware V1.7.8.] The mailbox protocol is in [core_b_codecs.md](core_b_codecs.md); the hardware
(I2S, DAC, amplifier) in [../hardware/audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md) and
[../hardware/audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md).

Output format to I2S1: stereo, 32-bit slots, 64 bit clocks per frame, 24 significant bits left-justified, I2S
(Philips) format, the SoC is clock master. 16-bit sources are shifted up; 32-bit sources lose their low 8 bits [AP30].
The audio clock comes from the internal ACODEC's PLL, not from the system PLL, so CPU clock changes do not disturb
the audio clock [AP30].

## Player commands

The UI drives the engine through one command entry (a thunk at overlay 33, 0x0308bf84) with a command number and an
argument [AP30]:

| Command | Action |
|---|---|
| 0xe5 | start |
| 0xe6 | pause |
| 0xe7 | resume |
| 0xe8 | stop |
| 0xe9 | restart the output |
| 0xea | stop and save the resume position |
| 0xf2 | fast forward |
| 0xf3 | rewind (position − step) |
| 0xf4 | seek |
| 0xf5 / 0xf6 / 0xf7 | A-B repeat: set A / set B / off (the A key on the now-playing screen, per reviews [WEB]) |
| 0xf8 | apply volume |
| 0xfa | apply sound settings and EQ level |
| 0x106 | refresh the time display |
| 0x109 | change track |

The player itself is a service-list node (0x030361a4) with init / service / deinit callbacks [AP30].

## Codec selection

Overlay 34 decides the codec from the file name and the first bytes of the file [AP30]:

| Codec id | Format | Extensions | Core-A front-end | Core-B module |
|---|---|---|---|---|
| 0 | MPEG audio layer I/II/III | MP1, MP2, MP3 | 41 | 71 |
| 1 | WMA | WMA | 42 | 72 |
| 2 | AAC (in MP4 / M4A / 3GP, or ADTS) | AAC, M4A, MP4, 3GP | 50 | 73 |
| 3 | WAV (PCM, MS/IMA ADPCM) | WAV | 51 | 74 |
| 4 | Ogg Vorbis | OGG | 52 | 75 |
| 5 | Monkey's Audio | APE | 55 | 78 |
| 6 | FLAC | FLA(C) | 53 | 76 |
| 7 | ALAC (in MP4 / M4A) | M4A, MP4 | 54 | 77 |
| 8 | DSDIFF | DFF | 56 | 79 |
| 9 | DSF | DSF | 57 | 80 |

- The extension filter is a list of **3-letter** extensions: `MP1 MP2 MP3 WMA WAV APE FLA AAC M4A OGG MP4 3GP DFF DSF`
  [AP30]. `.flac` files therefore match by their first three letters [?].
- The MP4 family is sniffed: an M4A/MP4 file is sent to the AAC or the ALAC module depending on its content [AP30].
  A routine in section 0 identifies the container from the first 512 bytes [AP30].
- MP4 files (AAC, ALAC) are opened **three times** (sample table, chunk offsets, data); DSD files get one extra
  handle [AP30].
- Formats not in the list (Opus, WavPack, AIFF, MQA…) are not played. No release of the AP30 or of the Echo Mini added
  a codec module [AP30, EM].

## Starting a track

In order, for a start from the UI or after a track change [AP30]:

1. Load overlay 34, register the PendSV audio service, open the file, choose the codec, open the extra handles.
2. Read the tags (title, artist, album, genre, year) with a second open of the file (WMA tags come from an overlay).
3. Load the codec's front-end overlay (window 0x0308ffbc).
4. Power core B's domain (first track only), load the core-B module from flash, start core B and wait for its
   "ready" message, send the file descriptor ([core_b_codecs.md](core_b_codecs.md#starting-and-stopping-core-b)).
5. OPEN: core B parses the headers, pulling data through the file service. The reply carries the first decoded
   block. An OPEN failure posts message 0x4f ("codec open error").
6. Seek to the start position if resuming.
7. Select the CPU clock profile from codec, sample rate, bit rate and channels.
8. Set the DAC sample rate (I2C), load the EQ (overlay 36 and coefficient tables) if EQ is on, set the volume.
9. Copy and widen the first block (the first output buffer is zero-filled), re-initialise I2S1 (pins, clocks, PLL if
   the rate family changed, FIFO clear).
10. Start the DMA, **wait a fixed 80 ms**, then enable I2S transmit.
11. About 0.5 s later the player service unmutes (see [Fades, mute and pop avoidance](#fades-mute-and-pop-avoidance)).

The very first track after the player starts also initialises the DAC (its 19-step register sequence, with an 80 ms
wait) and runs I2S1 at 48 kHz for 100 ms before stopping and resetting it, a clock warm-up for the DAC [?]. The DAC
then stays powered and configured across tracks [AP30]. Register sequence:
[../hardware/audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md).

## The front-end interface

Each front-end overlay (about 1 KiB) is one dispatcher that the engine calls through a table at 0x030481c0, indexed
by codec id. The command numbers are the SDK's codec sub-function numbers [AP30]:

| Cmd | Meaning | Mailbox traffic |
|---|---|---|
| 0, 1, 2 | name / artist / title (WMA only) | |
| 3 | bit rate | (from the info struct) |
| 4 | sample rate | |
| 5 | channels | |
| 6 | total length | |
| 7 | current time | |
| 8 | open the decoder | A→B ch1 OPEN, wait for "opened" or "failed" |
| 10 | get buffer: take the ready block, request the next one, DMA-copy the block into a ping-pong buffer | A→B ch1 DECODE |
| 0xc | decode | A→B ch1 DECODE |
| 0xe | seek (milliseconds) | A→B ch1 SEEK |
| 0xf | close | A→B ch1 CLOSE |
| 0x11 | bits per sample | |

The values come from a copy of core B's info struct at 0x03048ad8 ([core_b_codecs.md](core_b_codecs.md#info-struct)).

## Steady state: one block of look-ahead

- When core B reports a decoded block, the front-end copies it out with a DMAC1 memory-to-memory transfer (the CPU
  sleeps with WFI until it is done), alternates between the two buffers and **immediately** asks core B for the next
  block [AP30].
- If core B is not ready yet, the front-end reports "pending" and the previous block stays in flight; at the end of
  the stream it reports "end" [AP30].
- **Look-ahead is one block.** A block is whatever the decoder produces: 1152 frames for MP3, 1024 for AAC, 4096 for
  WAV, up to the FLAC block size; at most 4608 stereo frames of 32-bit samples fit a 36 KiB buffer, i.e. about
  104 ms at 44.1 kHz or 24 ms at 192 kHz [AP30, arithmetic; block sizes partly EM].
- File data: core B reads its compressed input through the mailbox in buffer-sized chunks (8-36 KiB depending on the
  codec) and waits **synchronously** for each refill; core A serves the read inside the mailbox interrupt
  [AP30]. Sizes per codec: [core_b_codecs.md](core_b_codecs.md#the-core-b-runtime).

## Track change and the gap

What happens at a natural end of track, with estimated times. Estimates are from the code and typical storage
speeds, not measured [AP30 + estimate]:

| # | Step | Estimated time |
|---|---|---|
| 0 | Remaining time < ~300 ms → **250 ms fade-out** (fs/4 samples) on core A, later blocks zeroed | audible dip, ~250 ms |
| 1 | Core B reports end; the PendSV service zeroes the block, marks output stopped and posts "track end", handled by the player service in the **main loop** | 0-20 ms (one loop pass) |
| 2 | Wait for the in-flight DMA block to finish | ≤ 1 block, usually already drained |
| 3 | I2S transmit off; a soft reset that hits **I2S0** instead of I2S1 (I2S1 is reset later by the start path); effect clock profile left | < 1 ms |
| 4 | Load overlay 34; CLOSE to core B; **stop core B** (stop request + wait, core B into reset, its clock gated; for MP3 the accelerators too); close the file handles; unregister PendSV | 1-3 ms |
| 5 | Pick the next file by play mode (folder walk / library index / shuffle) | 1-50 ms (directory size, card) |
| 6 | Load overlay 34 again, register PendSV, **open the file**, codec from extension + content, extra handles | 2-20 ms |
| 7 | **Re-read the tags** with a second open (not for WMA) | 2-30 ms |
| 8 | **Load the front-end and the core-B module from flash** (23-91 KB code + 9-54 KB data), start core B (fixed 5 ms wait + "ready"), send the descriptor | 8-20 ms |
| 9 | OPEN: header parse through the file service; first block | 5-40 ms |
| 10 | Seek, clock profile, DAC rate (3 I2C writes), EQ reload if on, volume (2 I2C writes) | 2-10 ms |
| 11 | First block copied and widened, I2S1 re-initialised (PLL only if the rate family changed: +5 ms) | 0.5-6 ms |
| 12 | DMA started, **fixed 80 ms wait**, I2S transmit enabled | **80 ms** |
| 13 | UI notified (now-playing screen, cover art decoded in the main loop) | in parallel |

**Estimated silence: about 100-280 ms, typically 130-180 ms** for FLAC or MP3 on internal storage, on top of the 250 ms
fade of the previous track's tail [AP30 + estimate]. User next / previous runs the same path, with an extra fade-out of
the current track. Reviewers confirm there is no gapless playback [WEB, see
[../community/user_feedback.md](../community/user_feedback.md)].

What dominates is design, not storage speed: the fixed 80 ms wait, the full stop and reload of core B and its
module for every track, and the end-of-track fade (which alone makes a continuous album audibly broken). File lookup,
open and the duplicate tag read add perhaps 5-80 ms; they dominate only with very large folders or slow cards
[AP30 + estimate]. The storage side: [storage_and_filesystems.md](storage_and_filesystems.md#playback-io).

Gapless playback on the same SoC has been shown by an open firmware for the Echo Mini (continuous DMA ring, next track
announced to core B ahead of time, encoder-delay trimming) [EM]; see
[../related/community_projects.md](../related/community_projects.md).

## Gapless playback (V1.8.3)

V1.8.3 (`HIFIYF23.IMG`) adds true, sample-accurate gapless playback, but only in one case: **from one FLAC file to the
next, when both have the same sample rate, bit depth and channel count** [AP30 V1.8.3, code; confirmed on a device
2026-11-25]. It is always on; there is no setting and no new menu text. Every other transition still takes the path
described above, with its gap and its end-of-track fade.

**How it works** [AP30 V1.8.3]. About 128 KiB before the system core has finished reading the current file, the player
looks up the next file. If it qualifies, it opens it, skips its FLAC header and metadata, and from then on serves
core B one long **virtual file**: the rest of the current file followed by the audio frames of the next one. Through a
small shared block it tells core B to raise its end-of-file and total-sample limits. The FLAC decoder therefore never
sees a track end: it decodes the first frame of the next track right after the last frame of the current one, into
the same buffers and the same running DMA / I2S stream. Nothing is closed, reloaded or re-initialised at the boundary,
and the end-of-track fade is skipped. FLAC needs no encoder-delay trimming, and none is done.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart TD
    A["FLAC track A playing"] --> W{"about 128 KiB of A left to read:<br/>next file qualifies?"}
    W -->|"no"| OLD["old path at the end of A:<br/>fade-out, stop, reload, 80 ms wait"]
    W -->|"yes"| SPL["open B, skip its header;<br/>core B reads A + B as one stream"]
    SPL --> META["title, tags and track time switch to B<br/>(when core B has read a little of B)"]
    META --> B["FLAC track B plays with no gap"]
```

**When it applies** [AP30 V1.8.3, code; device results marked]:

| Situation | Gapless? |
|---|---|
| FLAC → FLAC, same rate, bit depth and channels, sequential play | **yes** (device: 16/44.1 and 24/96) |
| FLAC → FLAC with a different rate, bit depth or channel count | no (device: 44.1 → 48 kHz, 16 → 24 bit, stereo → mono) |
| Any other format, or FLAC ↔ another format | no (device: MP3 320, WAV); the other nine decoder modules are unchanged |
| Folder repeat, last → first track | yes (device: gapless on every loop) |
| Repeat all | yes within the list; the list spans all folders, so the wrap may go to a file in another format [device] |
| Shuffle, repeat one | no |
| CUE-sheet tracks | no |
| Next FLAC file starts with an ID3v2 tag, or its total length is unknown | no (it still plays, with a gap) |
| Seek / fast-forward in the last ~128 KiB of a track | that transition falls back to the normal gap |
| Hi-res (24/96, 24/192) | allowed; the 128 KiB window is only ~0.15-0.4 s of audio there, so a busy moment could miss it and fall back to a gap [?] |
| Internal storage vs microSD, file browser vs library | same rules; the next file must be on the same disk |

**Side effects and possible bugs** (code reading, not yet checked on a device) [AP30 V1.8.3]:

* The title, tags and track time switch to the next track a little **before** it is heard (when core B has read a few
  KiB into it), estimated 0.1-0.5 s early, and the new track's clock starts slightly ahead [?].
* After a seek or fast-forward inside a track that was entered gaplessly, the elapsed time can show 0:00 or a value
  one previous-track-length too small (also the saved resume point and A-B points); it corrects itself at the next
  gapless transition.
* A seek in the last second of such a track could make it end early [?].
* The next file is looked up with the audio interrupts briefly held off, so a very slow directory walk could cause a
  dropout about 1 s before the end of a FLAC track [?].

Details and status: [known_bugs.md](known_bugs.md#playback-engine-eq-and-now-playing-screen). The old path, including
the ~250 ms fade over the end of every non-gapless track, is unchanged in V1.8.3 [AP30].

## Fades, mute and pop avoidance

| Event | What the firmware does |
|---|---|
| Start of playback | GPIO2_1 (mute line) stays high from the previous stop; DAC volume set; DMA started; 80 ms wait; I2S transmit on. About **0.5 s after the start** the player service drives GPIO0_12 low, waits 10 ms, unmutes GPIO2_1 (low) and drives GPIO2_14 low (once per start) |
| Resume / restart (not a natural boundary) | the first 3 PCM blocks are zeroed, then the volume is applied and a **fade-in of fs/32 samples (~31 ms)** runs on core A |
| User stop / pause / seek | fade-out of fs/32 samples, wait for it (at most fs ms), GPIO2_1 high (stop only), wait for the DMA (20 s timeout), I2S transmit off |
| Natural end of track | when less than ~300 ms remain, a **fade-out of fs/4 samples (250 ms)** starts and later blocks are zeroed; applied to every track end |
| Player exit | GPIO1_4 low, GPIO2_1 high, DAC power-down sequence, GPIO2_14 high, GPIO2_2 low |

[AP30.] The fade code is a small fade library in overlay 33 (linear gain ramp). The DAC's own soft ramp and
auto-mute are also enabled [AP30 + DS]. The pin roles (mute, amplifier enable, source switch) are inferred from the
code only [?]; see [../hardware/board_ap30.md](../hardware/board_ap30.md).

## Volume

- User volume 0-100 (configuration block +0x12, default 30), set with the volume wheel [AP30].
- The DAC's digital volume is used (0.5 dB steps, code 0xff = mute). Mapping: v = volume × 6 / 5;
  v = 0 → both channels muted and GPIO2_1 high; v = 1-4 → codes 200 / 177 / 157 / 137 (−100 … −68.5 dB);
  v ≥ 5 → code 122 − v, so **volume 100 = −1 dB** and one user step = 0.6 dB [AP30].
- **With a Bluetooth receiver connected** the attenuation is reduced by 15 / 10 / 5 codes (up to 7.5 dB louder) for
  codes ≥ 71 / 41-70 / 21-40 [AP30]. This fits the Bluetooth chip sampling the analog output [?]; see
  [bluetooth.md](bluetooth.md).
- Two further curves exist behind flags that are never set (dead code) [AP30].
- Any non-zero volume while the player runs clears the mute line [AP30].

## Gain and DAC filters

Both are DAC register settings written by the firmware [AP30 + DS]:

| Setting (config offset) | Values | DAC effect |
|---|---|---|
| Gain (+0x2e7) | high | output full scale 1.73 V + 1 dB = **2 Vrms** |
| | low | writes an output-level code the data sheet marks as **reserved** (the documented low option would be 1.41 V) [?] |
| Filter (+0x2e6) | 0 | fast roll-off, low latency |
| | 1 | fast roll-off, phase-compensated |
| | 2 | slow roll-off, low latency |
| | 3 | slow roll-off, phase-compensated |
| | 4 | NOS (non-oversampling) emulation |

The high-pass filter is on in all five. The data sheet asks for a calibration sequence around NOS changes and for the
headphone amp to be powered down while the output level changes; the firmware does neither [AP30 + DS]. Register
values: [../hardware/audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md).

## Equaliser and custom EQ

- The EQ is a software filter on core A, in the PendSV service, working on the 24-in-32-bit samples. Code: overlay 36
  (filter bank and 10 biquads with 64-bit accumulators, pre-gain), coefficient tables in overlay 35 (read in place by
  sample-rate class) [AP30]. It is a Rockchip library, byte-identical to the SDK's [AP30 + WEB ReChord].
- Presets, in the firmware's numbering: 0 normal (off), 1 bass, 2 heavy, 3 pop, 4 jazz, 5 unique, 6 user (custom),
  7 classic, 8 rock [AP30]. A preset sets up a 21-entry filter bank; the pre-gain step is chosen from preset and
  volume [AP30].
- **Custom EQ**: a 5-band user curve edited in the settings (overlay 32) [AP30]. Its UI: [ui_and_settings.md](ui_and_settings.md).
  The labels on the screen are wrong [AP30, code; measured in emulation with V1.8.3]:

  | Label | 60 | 300 | 1K | 3K | 6K |
  |---|---|---|---|---|---|
  | Real centre at 44.1 kHz | 100 Hz | 315 Hz | 1000 Hz | 3150 Hz | 10000 Hz |

  The seven slider positions are −10, −6, −3, 0, +3, +6 and +10 dB, not even steps between −6 and +6 dB.
  Custom lowers the level by 12 dB to leave room for the boosts, also with all sliders in the middle.
- **Other sample rates**: files from 32 to 176.4 kHz use the 44.1 kHz filters, so every band shifts with the rate (100 Hz acts
  at 218 Hz in a 96 kHz file) [AP30, code].
- **V1.7.8 and V1.8.3 skip the EQ entirely** when the sample rate is 192 kHz, the codec is DSD, or the stream is 24-bit or more;
  the factory 5.0.0 gated it only on the preset [AP30, code]. So presets and Custom EQ do nothing for these files, without a
  notice; in emulation the output is identical bit for bit. Probably a CPU-budget fix for stutter [?].
- EQ adds its own clock profiles (frequency modules 0x17-0x19) while active [AP30].
- Known defects in the preset gain table and the "all-zero user EQ" check: [known_bugs.md](known_bugs.md).

## Sample-rate switching

The rate changes only at a track start (the chain is rebuilt anyway) [AP30]:

1. The DAC's serial-port rate register is written over I2C (codes for 32 k, 44.1 k, 48 k, 88.2 k, 96 k, 176.4 k,
   192 k; 11.025 / 22.05 k are sent as 44.1 k, 12 / 24 k as 48 k, 8 / 16 / 32 / 64 / 128 k as 32 k). The data sheet
   lists only 32-384 kHz, so rates below 32 kHz and 64 / 128 kHz are outside the DAC's documented range [AP30 + DS].
2. The ACODEC PLL is reprogrammed **only if the rate family or multiple changed** (44.1 k family, 48 k family,
   8/16/32 k family; 5 entries each), with a 5 ms lock wait [AP30].
3. The CRU divider and the I2S clock register are rewritten while I2S1 is held in reset [AP30].

The PLL tables are identical to the Echo Mini's, where some entries (11.025 / 22.05 kHz, 64 kHz, 176.4 kHz) were
measured off-frequency or not locking [EM]. On the AP30, a test image using the same settings measured 44.1, 48,
88.2, 96 and 192 kHz exact and **176.4 kHz 0.68 % fast** (about 12 cents sharp) [AP30, device test with a custom
image, one unit, 2026-11-30]; stock playback at 176.4 kHz is very likely sharp by the same amount. 11.025 / 22.05,
64 and 128 kHz are untested [?].
The clock table: [../hardware/soc_peripherals.md](../hardware/soc_peripherals.md).

## DSD

- DSF and DSDIFF files are decoded by core-B modules 80 and 79, which **convert every DSD rate to 44.1 kHz PCM**
  (FIR-based converter; a gain in dB is turned into a linear factor with the C library's `pow`) [AP30]. There is no
  DoP and no native DSD output, although the CS43198 supports both [AP30 + DS].
- V1.7.8 refuses DSF above about DSD256 (more than 22.58 Mbit/s); the DSDIFF module has no such check. The factory
  5.0.0 opened DSD up to about DSD512 [AP30, version comparison].
- The now-playing screen shows any DSD rate other than DSD64/128/256 as "DSD64" [AP30]; see [known_bugs.md](known_bugs.md).
- The EQ is skipped for DSD in V1.7.8 and V1.8.3 (above).

## CPU clock during playback

The player enters a "frequency module" chosen from codec, sample rate, bit rate and channels (ids 5-0x16, core B at
300-480 MHz); EQ adds 0x17-0x19 [AP30]. Core B's RAM needs the multi-cycle setting at these speeds, which the clock code
sets [AP30]. The policy: [power_management.md](power_management.md).

## Play order, resume, errors

- **Next file**: from the library record (a direct location) in library modes, or by walking folders to "the N-th
  matching file" in folder modes, which is slower in large folders [AP30].
- **Shuffle** picks the next file from the tick counter modulo the file count, which can produce an invalid index
  and repeats; see [known_bugs.md](known_bugs.md) [AP30].
- **Resume**: command 0xea and the player's exit store the file and position in the configuration block; the next
  start seeks back [AP30].
- **Errors**: if decoding ends before half of the track's length, the track is counted as an error and skipped;
  otherwise it is a normal end [AP30]. An OPEN failure (unsupported channels, rate or a parse error) also skips.
- **Lyrics**: the now-playing screen (overlay 27) reads a `.lrc` file next to the song (`[mm:ss` time tags, GBK or
  Unicode) [AP30].
- **Cover art**: decoded by the image service (overlay 18) from ID3v2 PIC/APIC, APE, FLAC/OGG picture blocks, ASF and
  MP4 `covr`; JPEG (baseline only) and BMP [AP30]. Size limits and how to fix a cover that stays blank:
  [Album art that shows](#album-art-that-shows).
- **microSD removed while playing from it**: the stop path switches to the internal disk and posts a "disk changed"
  message [AP30].

## Album art that shows

An embedded cover appears on the now-playing screen only if it meets **all three** conditions; otherwise the player
shows its default artwork, without a message [AP30, V1.7.8 code; same result with V1.8.3, inferred from emulation]:

| Condition | Limit | If not |
|---|---|---|
| Width and height | at most **600 pixels each** (600 × 1000 fails too) | default artwork |
| Size of the embedded picture | at most **256 KiB** (262,144 bytes) | default artwork |
| JPEG type | **baseline**; there is no progressive decoder | default artwork |

**To fix blank covers:** resize the embedded pictures to 500 × 500 and save them as baseline (not progressive) JPEG
with a tag editor. One owner's 1000 × 1000 covers were all blank on a stock player and all showed after resizing to
500 × 500 [device report, one unit, 2026-12-22].

## Headphone jacks

The firmware polls GPIO2_8 and GPIO0_13 on every main-loop pass and keeps one state: "both low" or "not both low".
When that state changes and holds for 0.5 s it sends message 0x25, and a playing player pauses on it. It does not tell
the 3.5 mm and 4.4 mm jacks apart, and the DAC's own headphone detect is disabled [AP30].

**On the AP30 this pause never fires** [AP30, code; consistent with the measured levels; not tested on the device].
Measured on one unit: GPIO0_13 = 3.5 mm detect (0 empty, 1 plugged), and GPIO2_8 reads 1 with no plug, with a
3.5 mm plug and with a 4.4 mm plug. With GPIO2_8 always 1 the state is always "not both low", so pulling either plug
changes nothing. The logic fits the Echo Mini's wiring (GPIO2_8 = 4.4 mm, GPIO0_13 = 3.5 mm [EM]), where it
evidently came from. One message is sent about 0.5 s after boot (the tracked state starts as "unknown"); the player
clears it before playback starts, so it has no visible effect [AP30]. See
[known_bugs.md](known_bugs.md#playback-engine-eq-and-now-playing-screen).

## Differences between releases

| Item | 0.0.0 (YF26) | 5.0.0 (YF05, factory) | V1.7.8 (YF18) | V1.8.3 (YF23) |
|---|---|---|---|---|
| Core-B modules | the newer generation (Echo Mini V3.8.0 builds) for MP3, WMA, OGG, FLAC, ALAC, APE; older AAC, WAV | as 0.0.0, plus newer DSDIFF and DSF | **back to the older generation** for MP3, WMA, AAC, OGG, FLAC, DSDIFF, DSF; WAV, ALAC, APE match no Echo Mini build | as V1.7.8, except a **rewritten FLAC module** (and FLAC front end) |
| EQ gating | | preset only | skipped at 192 kHz, DSD, ≥ 24-bit | |
| Open limits | | APE above 96 kHz and DSD above ~DSD512 accepted | refused | |
| Gapless | no | no | no | **FLAC → FLAC, same format** |

[AP30 + EM, byte comparison of the codec modules.] Hidizs' V1.7.8 changelog says "playback stutter fixed"; rolling
back the core-B decoders and the new limits are plausible ways that fix was made [?]. Module lineage:
[core_b_codecs.md](core_b_codecs.md#module-lineage-across-releases).

## Open questions

Measurement procedures for the board-level checks ([Test equipment](../testing/README.md)): [pitch per sample rate](../testing/audio_recording.md#pitch-per-sample-rate), [gaps at track changes](../testing/audio_recording.md#gaps-at-track-changes), [output level](../testing/audio_recording.md#output-level).

- The real gap per format on a device (record the output across an album; split fixed costs from storage costs).
- V1.8.3: the early title switch, the elapsed time after a seek in a gaplessly entered track, and the end-of-track fade
  on MP3 (device checks) [?].
- Whether a natural track start after a boundary gets a fade-in (the fade-flag reset path is unclear) [?].
- Pin role of GPIO2_14 [?] (GPIO2_1 = mute, GPIO2_2 = DAC power, GPIO1_4 = amplifier enable, GPIO0_12 = source
  switch: measured, [../hardware/audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md)).
- What output level the "low" gain setting really gives (reserved code) [?].
- Do 11.025 / 22.05 / 64 / 128 kHz play at the right speed on the AP30? [?] (176.4 kHz: 0.68 % fast, measured.)
- How the 4.4 mm plug is detected, if at all: no input tested reacts to it (3.5 mm = GPIO0_13, measured) [?].

## Sources

- [AP30] analysis of firmware V1.7.8 (playback engine overlays 33-36, front-ends 41-57, codec modules 71-80, PendSV
  service), compared with 5.0.0 and 0.0.0.
- [DS] Cirrus Logic CS43198 data sheet DS1156F2
  ([statics.cirrus.com](https://statics.cirrus.com/pubs/proDatasheet/CS43198_DS1156F2.pdf)).
- [TRM] Rockchip RKNanoD TRM V1.0 (I2S, ACODEC PLL, DMAC).
- [EM] [berettavexee/echo-mini-newfw](https://github.com/berettavexee/echo-mini-newfw) `ETUDE.md` (PLL measurements,
  block sizes, gapless on the Echo Mini); official Echo Mini images (module comparison).
- [WEB] [brnomt/ReChord](https://github.com/brnomt/ReChord) (SDK EQ and fade libraries).
- [WEB] reviews (A-B repeat on A, no gapless), collected in [../community/user_feedback.md](../community/user_feedback.md).
