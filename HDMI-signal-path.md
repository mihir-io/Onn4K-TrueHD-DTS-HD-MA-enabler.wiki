# Following a lossless track to HDMI

A 7.1 DTS-HD MA track can produce a 7.1 PCM signal, a DTS-HD MA bitstream, or just the compatible DTS core. All three can begin with the same file. To explain the result, separate **what is in the file**, **what the player supplies to Android**, and **what the HDMI transmitter sends**.

## Where each decision happens

```text
HDMI capability report ──┐
                         ├──► available Android output profiles
Surround settings ───────┘                  │
                                            ▼
Selected audio track ──► player ──► Android AudioTrack
                                            │
                                  audio policy and AudioFlinger
                                            │
                                  Amlogic audio HAL and libraries
                                            │
                                      HDMI transmitter
```

**HDMI capabilities.** The destination describes its accepted audio formats in EDID, the display identification data read over HDMI. The onn firmware exposes a parsed view in `/sys/class/amhdmitx/amhdmitx0/aud_cap`. Each row describes one capability. Eight channels in the PCM row say nothing by themselves about DTS-HD or Dolby TrueHD support. The firmware uses the MAT descriptor when evaluating the Dolby lossless route.

**Android audio policy.** A profile describes a format, sample rates, and channel layouts that an output can open. Audio policy combines declared ports and routes with information supplied by the hardware abstraction layer (HAL). On SNA the module relies on dynamic HDMI profiles to reflect the connection. Android's surround settings can further restrict what a player sees.

**Player and AudioTrack.** The player selects a track and decides whether to decode, request compressed output, or prepare the HDMI packets itself. AudioTrack is the Android interface it uses to submit audio. Once the player decodes a track, the original compressed frames are absent from that output.

**AudioFlinger and the HAL.** Android's audio service opens an output and feeds buffers to the vendor implementation. The HAL chooses a route, decides whether processing is needed, and configures the writer that feeds HDMI. The module changes a small set of these decisions on SNA. The released YOC implementation works through policy, runtime properties, and a Bypass request.

## Identify the input to the HAL

| What the player supplies | Typical Android evidence | Who packages or processes it? |
| --- | --- | --- |
| Decoded samples | `PCM_16_BIT`, a sample rate such as 48 kHz, and a channel mask | The player has decoded the track. The HAL can route PCM or apply processing according to its mode |
| Raw compressed frames | `DTS_HD` or `DOLBY_TRUEHD` on a direct output | The device must turn these frames into the appropriate HDMI transport. This is where the SNA lossless changes matter most |
| Packaged compressed audio | `IEC61937`, sometimes with an eight-channel 192 kHz carrier | The player has prepared bursts. The HAL must still recognize their contents and select a compatible HDMI writer |

Here **raw** means compressed codec frames without the HDMI transport wrapper. It does not mean decoded PCM. **Direct** identifies an Android output path. The eventual HDMI format still depends on what the HAL does with the submitted buffers.

## Why the numbers can look contradictory

Consider a 48 kHz DTS-HD MA track. When sent as a high-bitrate IEC 61937 stream, Android can show 192 kHz and eight channels. These numbers describe the **carrier** that moves compressed bytes. They do not imply that the original recording was resampled to 192 kHz or that the source contains exactly eight speakers' worth of audio.

The opposite can also happen. A decoder can maintain a small stereo PCM timing buffer while a separate buffer carries the full compressed stream. A stereo entry in one internal buffer is weak evidence about the HDMI result. Check the active writer and the arriving format.

| Observation | What it establishes | What remains unknown |
| --- | --- | --- |
| The file lists TrueHD or DTS-HD MA | The selected track can contain that codec | Whether the player supplied it unchanged |
| The codec appears in the surround menu | Android has a control for that format | Whether the current HDMI connection supports it |
| A direct DTS-HD track opens | Android accepted the request | Whether the HD extension reached HDMI |
| An IEC 61937 output runs at 192 kHz | A high-rate carrier is active | Which payload is in the carrier |
| HDMI carries eight-channel PCM | The output is decoded audio with eight channel positions | The source codec, source precision, or whether every channel contains distinct program material |
| The destination identifies DTS-HD MA | Its decoder recognized the MA stream | Whether channel mapping, continuity, and synchronization are correct |

## Choose a goal before changing settings

For **bitstream preservation**, select the intended track, enable passthrough in the player, and confirm that the destination reports the compressed format. For **multichannel playback**, decoded PCM may already meet the goal. Check channel placement, sample rate, and any changes in bit depth or mixing before making claims about exact sample preservation.

If the player supplies only the DTS core, the HD extension is already gone. If the player supplies PCM, there is no original DTS-HD or TrueHD bitstream left to wrap. A module operating further down the path cannot reverse either decision.

**Source references** · [Policy generation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh) · [HAL routing conditions](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/hal_hooks.S) · [Raw versus IEC input](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/dts_hd.c)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
