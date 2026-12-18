# A field guide to lossless HDMI audio on onn 4K

This guide covers the [TrueHD and DTS-HD MA Magisk module, v2.6.0](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/releases/tag/v2.6.0). It explains how a compressed track gets from a file to HDMI, which parts of that journey the module changes, and how to tell what actually left the box.

**Start with the Android device code.** Run `adb shell getprop ro.product.device`. The same release ZIP installs two different implementations. The module ID `onn-truehd-sna` is shared by both.

| Question | 2024 onn 4K Pro · SNA | onn 4K Streaming Box · YOC |
| --- | --- | --- |
| Which firmware? | Google TV 14, `URO4.260304.092`, build `16202347` | Same build number, distinct device fingerprint and policy |
| What changes on boot? | Two runtime properties, an audio policy overlay, and patched copies of two vendor audio libraries | The two properties, an audio policy overlay, and a one-time request for Bypass |
| What must HDMI advertise before the overlay loads? | At least one of PCM, MAT, or DTS-HD | **Both** MAT and DTS-HD |
| How does TrueHD get through? | Native Automatic can select the existing TrueHD passthrough path on a capable connection | The release relies on the stock transport in Bypass. Results depend on how the stream arrives |
| What happens to raw DTS-HD? | A packetizer can preserve the HD extensions in Automatic or Bypass | The release exposes a direct profile. Raw playback can still fall back to the DTS core |
| Is a separate Bypass module required? | No | No. The release includes its own YOC startup helper |

## Where to start

- **Setting up a device** · Check [Installation and rollback](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Installation-and-rollback), then choose a policy in [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM).
- **Troubleshooting a track** · Follow [HDMI signal path](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/HDMI-signal-path) and use [Diagnostics](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Diagnostics) to compare what was requested with what reached HDMI.
- **Reading the code** · Start with [Firmware and boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Firmware-and-boot). Follow the Dolby and DTS paths separately before rebuilding the package.

## Three questions that explain most results

1. **What did the source supply?** A file can contain lossless audio while the player sends decoded PCM, a compatibility track, raw compressed frames, or an already packaged HDMI stream. Each takes a different path.
2. **What did Android offer?** The connected HDMI device reports capabilities. Android combines those with its audio policy and your surround settings to decide which output profiles a player can open.
3. **What left the box?** An open DTS-HD track proves the request reached Android. A downstream format indication and a channel check tell you what survived routing and packaging. For example, the core of a DTS-HD MA track can still produce clear surround sound after its lossless extension has been discarded.

The module enables specific paths through the existing firmware. It cannot add codec support to an HDMI destination, reconstruct missing audio data, or force a player to request passthrough. Decoded multichannel PCM can be a valid result when preserving a compressed bitstream is unnecessary or impossible.

## Guide to the chapters

| Chapter | What you can do |
| --- | --- |
| [Installation and rollback](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Installation-and-rollback) | Check firmware, verify the ZIP, upgrade, and return to stock audio. |
| [HDMI signal path](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/HDMI-signal-path) | Trace a lossless track from the file to HDMI and distinguish three kinds of audio output. |
| [Firmware and boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Firmware-and-boot) | Follow the installer, properties, bind mounts, service restart, and failure recovery. |
| [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM) | Understand Auto, Manual, Bypass, format switches, and multichannel PCM fallback. |
| [TrueHD and MAT](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/TrueHD-and-MAT) | See how SNA uses the vendor TrueHD path and where YOC differs. |
| [DTS-HD packetization](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/DTS-HD-packetization) | Follow the core and extensions into an IEC 61937 burst and identify fallback cases. |
| [Diagnostics](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Diagnostics) | Use read-only checks to locate the first point where playback diverges from the expected path. |
| [Build and verification](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Build-and-verification) | Build the ZIP, verify file identities, and check changes against the release. |
| [YOC development](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/YOC-development) | Compare the separate, unreleased YOC implementation with v2.6.0. |

## Terms used in the guide

| Term | Meaning here |
| --- | --- |
| Sink | The destination whose capabilities the onn reads through HDMI |
| EDID | Extended Display Identification Data, including the destination's audio descriptors |
| HAL | Hardware abstraction layer, the vendor software that connects Android audio services to device outputs |
| PCM or LPCM | Decoded audio samples. Channel count, sample rate, and bit depth describe the stream |
| Bitstream | Compressed audio preserved for decoding at the destination |
| Packetizer | Code that puts compressed frames into the timed transport packets expected by the next stage |
| IEC 61937 | A family of burst formats for carrying compressed audio over a digital link |
| MAT | Dolby Metadata-enhanced Audio Transmission, the transport associated with TrueHD on this path |
| DTS-HD MA | DTS-HD Master Audio, the lossless DTS format discussed in the guide |

## Scope and provenance

The [release source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0) is the reference for this guide. The separate [YOC development tree](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/570a321e93ef147480d1a50a43224e4df4683765/yoc) contains experimental code outside the release ZIP. A feature described there does not establish support in v2.6.0.

[kushmint/ONN4k-Lossless-Audio](https://github.com/kushmint/ONN4k-Lossless-Audio) provided the starting point for this work.
