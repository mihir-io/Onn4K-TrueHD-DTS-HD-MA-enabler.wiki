# YOC development · Native Automatic and MAT framing

> **Unreleased engineering notes.** This page describes `v2.6.1-yoc.3` in the [YOC development snapshot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/570a321e93ef147480d1a50a43224e4df4683765/yoc). The YOC column in the [device comparison](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki) describes the combined v2.6.0 ZIP. Installing that ZIP does not install the implementation below.

The development build targets only the onn 4K Streaming Box with device code `YOC`, product `onn_4k_gtv`, SoC `AMLS905Y4`, and the verified Android 14 `URO4.260304.092` build `16202347`. Its code lives in `yoc/` on the testing branch. The repository root retains the release implementation.

## How the two YOC implementations differ

| Component | v2.6.0 release | v2.6.1-yoc.3 development |
| --- | --- | --- |
| Module ID | `onn-truehd-sna` | Same ID for in-place replacement |
| Policy activation | Requires both MAT and DTS-HD descriptors | Accepts PCM, MAT, or DTS-HD at startup. Individual stream checks still apply |
| HDMI profiles | Fixed DTS-HD direct profile and HDMI encoded format list | Dynamic profiles, actual descriptors, and Manual restrictions |
| Native audio libraries | Stock | YOC-specific HAL and decoder overlays |
| TrueHD | Stock path with a startup Bypass request | Native Automatic plus MAT framing for a qualified direct 48 kHz raw stream |
| Raw DTS-HD | Stock handling can preserve only the core | Conditional type IV packetization in Auto or Bypass |
| Helper | `setparam.dex` requests Bypass | `manual.dex` refreshes Android's Manual profiles. The package rejects a bundled `setparam.dex` |
| Startup log tag | `onn-truehd-sna` | `onn-truehd-yoc` |

The separate Audio Bypass project owns its menu, preference enforcement, and optional watchdog. The YOC development lossless module can run in native Automatic on its own. Both builds share an ID, so installing one replaces the other. They cannot run side by side.

## Why the TrueHD implementation differs from SNA

SNA can use the firmware's existing MS12 passthrough routine after a change in eligibility. On YOC, admitting raw TrueHD to the direct route still leaves the problem of assembling a properly paced HDMI stream. A route can accept a format yet fail to deliver complete bursts at the expected times.

The [YOC MAT implementation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/mat/yoc_mat.c) runs inside the decoder overlay. It checks the stream formats, rate, input type, output capacities, and pointers. The new path is restricted to the supported raw **48 kHz** case. Other rates and ineligible inputs continue to the original firmware callback. Already packaged streams do not need the new assembler.

### How a MAT burst is assembled

1. **Collect an access unit.** A decoder write may contain part of a header, part of a compressed unit, or several units. The implementation accumulates bytes until it can read a complete header and a valid length. It accepts units from 10 through 8,190 bytes and retains unfinished input between calls.
2. **Find a trustworthy starting point.** After losing synchronization, it looks for the TrueHD major sync sequence `F8 72 6F BA` in the header and verifies the rate field. A write boundary alone cannot establish synchronization.
3. **Place data on the input clock.** Each unit supplies a 16-bit timestamp. The difference from the previous timestamp is computed modulo 65,536. One 48 kHz input tick advances the carrier position by 64 bytes.
4. **Preserve MAT boundaries.** The assembler reserves the preamble, middle marker, and end region, packs the audio in transport word order, and handles a unit that spans two bursts. Unused positions remain padded.
5. **Return a complete period.** One 61,440-byte burst represents 20 ms at 192 kHz with eight 16-bit slots. The code supplies the two expected IEC buffers and a 3,840-byte silent stereo timing buffer representing the same 20 ms at 48 kHz. It reports how many input bytes it consumed so the caller can continue with any remainder.

### Why variable timing matters

A fixed spacing assumption can appear correct on a short synthetic stream and fail when the input clock varies. The assembler uses timestamp deltas and retains the **start position** of an access unit that crosses a burst boundary. Advancing from the end of the previous copy instead would shift subsequent units.

The code validates retained state on each write. It checks its marker, pending byte counts, alignment, cursor range, and synchronization state. An implausibly large timestamp jump drops synchronization so that a seek cannot generate a long sequence of empty bursts. A later valid major sync can establish a fresh starting point. This is a transport timing repair. It applies no fixed lip-sync offset.

## What is shared with SNA

The [YOC DTS-HD C implementation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/src/dts_hd/dts_hd.c) and the [released SNA implementation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/dts_hd.c) contain the same source. The firmware-specific libraries, binary deltas, and expected digests differ. The framing logic described in [DTS-HD packetization](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/DTS-HD-packetization) can be reused. Generated SNA libraries are specific to SNA.

The development policy removes the fixed YOC HD declarations. It creates HDMI-specific copies of the two YOC compressed offload ports and filters their fixed Dolby profiles. The layout differs from SNA's three-port change. The one-time Manual refresh and conditional Dolby PCM channel setting follow the same principles described in [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM).

## Verification boundary

Development checks covered the decoder transformations, complete reference bursts, variable timestamp spacing, resynchronization, invalid saved state, original decoder paths, and the HDMI routing conditions. Initial playback checks reached TrueHD and DTS-HD MA in Automatic and Bypass. They do not establish every fallback combination.

Before treating this port as release-equivalent, repeat independent and combined module boots, upgrades, removal, HDMI capability changes, Manual versus None, disabled-codec fallbacks, PCM channel routing, seek recovery, and service restart recovery. Check transport lock and end-to-end synchronization separately.

For source review, start with the [YOC installer](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/module/customize.sh), [startup service](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/module/service.sh), [policy generator](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/module/policy.sh), and [MAT verification tools](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/570a321e93ef147480d1a50a43224e4df4683765/yoc/mat). The [YOC packager](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/build.py) runs from the `yoc/` tree with `python build.py --d8-jar /path/to/r8.jar`. It builds only the development package. Use [Build and verification](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Build-and-verification) for the public release.

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
