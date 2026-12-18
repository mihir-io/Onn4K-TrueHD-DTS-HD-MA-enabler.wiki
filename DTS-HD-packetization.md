# How the DTS-HD packetizer works

A DTS-HD MA access unit of the kind handled here contains a backward-compatible DTS core followed by one or more HD extensions. A device can recognize the core and produce clear surround sound while discarding the data needed for Master Audio. That explains how Android can accept a DTS-HD stream and the destination can still report ordinary DTS.

**v2.6.0 includes the custom packetizer on SNA.** The release keeps the stock YOC decoder. A separate YOC development build reuses the SNA packetizer.

## What the module supplies

| Part of the path | Implementation on SNA |
| --- | --- |
| Locate the boundaries of an incoming compressed access unit | Existing vendor frame parser |
| Decide whether this stream and route can carry HD | Module checks in the audio HAL |
| Validate the core and extensions, then construct an IEC 61937 type IV burst | Module code in the overlaid `libamladecs.so` |
| Label type IV bursts and choose the high-rate carrier | Module hooks in the decoder wrapper |
| Feed the digital output and drive HDMI | Vendor output path, with a module check for stale output handles |
| Handle other layouts and ordinary DTS | Original vendor callback when the custom routine declines the frame |

The packetizer deals in compressed bytes. It keeps the codec payload intact when the full frame fits. It does not decode it to PCM and encode it again.

## 1. Decide whether to use the packetizer

The [HAL gate](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/hal_hooks.S) runs at the decoder call sites under the existing per-stream lock. It enables the new path only when the relevant conditions agree.

- The stream and its internal format are raw DTS-HD, and the software DTS path is present.
- The current mode is Automatic (`5`) or Bypass (`6`).
- The active output mask is HDMI alone (`0x400`).
- The negotiated sink format and the digital writer format both indicate DTS-HD. The vendor calls the latter `optical_format` even on this HDMI path.
- Dual output is inactive.

The code records eligibility on that decoder instance. It reads the current mode without changing it. A separate decoder check rejects already packaged IEC input, empty input, or missing output buffers. This prevents a second layer of packaging when the sender has already built the bursts.

## 2. Validate one access unit

The [C routine](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/dts_hd.c) receives a frame from the stock parser and performs bounded checks before it writes output.

1. Require at least ten bytes, a 16-bit big-endian DTS core sync word `0x7FFE8001`, and the 48 kHz core rate code.
2. Read the core size and sample-block count from the header. The supported periods are 512 and 1,024 core samples. The core length must fit the supplied bytes.
3. Advance to the next four-byte boundary and require the HD extension sync word `0x64582025`.
4. Read the extension header and length fields in the indicated short or wide layout. Each header must fit inside its extension and each extension must fit inside the access unit. Continue through consecutive extensions.
5. Allow at most one trailing byte for the vendor wrapper's even-byte rounding. Reject unexplained extra data.

The **48 kHz restriction applies to the core**. It is separate from the rendered program rate and from the HDMI carrier rate. The validation checks structure, not the marketing name of the track.

## 3. Construct the transport burst

A high-bitrate carrier at 192,000 frames per second has four carrier frames for each 48 kHz core sample. Eight 16-bit slots occupy 16 bytes per carrier frame. Consequently the burst budget is `core_samples × 4 × 16` bytes.

| Core samples | Audio duration | Carrier frames | Burst size | Type IV subtype |
| --- | --- | --- | --- | --- |
| 512 | 10.667 ms | 2,048 | 32,768 bytes | 4 |
| 1,024 | 21.333 ms | 4,096 | 65,536 bytes | 5 |

The vendor IEC buffer holds 65,536 bytes. The packetizer writes the synchronization words `0xF872` and `0x4E1F`, the subtype and type code `0x11`, an aligned length, and the DTS-HD wrapper. The compressed payload begins at byte 20. Pairs of bytes are reordered for the transport word layout, an odd final byte is padded, and unused burst space is zero-filled. This produces the required duration even when adjacent compressed frames have different byte counts.

A second buffer contains silent stereo timing samples at 48 kHz, four bytes per core sample. The firmware expects this timing information alongside the IEC data. Its two-channel descriptor does not describe the program carried in the separate burst.

## 4. Select the correct writer

The stock wrapper can label the output as core DTS. The [decoder hooks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/decoder_hooks.S) check the sync preamble and type byte on the enabled path. A recognized type IV burst gets the DTS-HD format and eight-channel 192 kHz carrier descriptor. Ordinary DTS types I–III retain the stock two-channel 48 kHz transport descriptor.

The vendor can also reuse a digital output handle across a format transition. `hal_refresh_dts_handle` closes a mismatched handle on the relevant raw DTS-HD path so that the writer can reopen with the proper format. Otherwise, a correct new burst could encounter a writer still configured for the previous stream.

## Four different fallback cases

| Input or condition | What happens |
| --- | --- |
| DTS-HD is unavailable, disabled, or the route fails the eligibility checks | The custom path is inactive. A usable core, local decode, another source track, or a playback failure depends on the rest of the chain |
| An access unit has an unsupported layout, a missing extension, or invalid lengths | The custom routine returns zero. The dispatcher calls the original SoftDCA callback with the original input |
| A structurally valid HD payload is too large for the burst or its length field | The routine tries to send just the core **inside a type IV burst** to preserve carrier timing. If that also fails the bounds check, it declines the frame |
| The player supplied an IEC stream | The module skips raw repackaging. The player is responsible for retaining the HD extension in its own burst |

The third case is why a high-rate carrier alone is insufficient evidence of lossless content. Use the arriving decoder format as well.

## Other DTS family members

Core DTS, DTS-ES, and DTS 96/24 do not automatically become DTS-HD MA. A suitable DTS-HD High Resolution frame can use the same type IV transport without becoming Master Audio. An extension-only stream without the required core, including a coreless DTS Express layout, falls outside this routine. Playback then depends on the original path or a decoder upstream. There is no blanket promise of passthrough for every stream with a DTS label.

**Related reading** · [HDMI signal path](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/HDMI-signal-path) · [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM) · [Patch generator](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/build_dts_patch.py)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
