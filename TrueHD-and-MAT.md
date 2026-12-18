# Dolby TrueHD and MAT

**TrueHD describes the encoded audio. MAT describes the HDMI transport used on this path.** The two names occur at different layers of the same playback session. A player can report TrueHD while the firmware checks for MAT in the connected device's capabilities.

A successful lossless route keeps the original compressed audio intact until the destination decodes it. Decoding TrueHD to PCM is a separate valid playback path. Encoding that PCM as Dolby Digital or Dolby Digital Plus produces a different, lossy bitstream.

## What the release changes on both devices

Two early-boot properties enable the vendor TrueHD facility and remove forced DD+ output. The generated Android policy adds `AUDIO_FORMAT_DOLBY_TRUEHD` to the surround formats. These steps make the route selectable. Actual transport still depends on the input, the HDMI capabilities, and the vendor output mode.

The `MAT,` row in `aud_cap` is the relevant capability check for the lossless Dolby path here. A row for Dolby Digital Plus alone is insufficient. Android's TrueHD switch uses encoding ID `14` while the vendor MAT entry uses `19`. The SNA Manual filter accepts either as a reason to retain an existing MAT entry.

## SNA · Reuse the native TrueHD path in Auto

The SNA firmware already contains a routine for passing TrueHD through its Dolby MS12 audio path. The original mode decision could prevent Automatic from choosing that routine even with a suitable stream and HDMI connection. The module changes the decision in `is_ms12_passthrough`.

| Question at the decision point | Effect |
| --- | --- |
| Was the existing Bypass branch selected? | Keep its original behavior |
| Is the live mode Auto, value `5`? | Consider the additional TrueHD case |
| Does the input consist of raw TrueHD? | Only this input is eligible for the added case |
| Is the active output HDMI alone? | A combined or different route stays on the vendor decision path |
| Does the original sink check accept TrueHD or MAT? | If the other conditions also hold, use the existing passthrough routine |

When a condition fails, the firmware resumes its ordinary fallback logic. Depending on the input and the available decoders, the result might be PCM, conversion to another supported codec, or failure to play. The patch does not force an unsupported format across HDMI.

**What runs during playback?** The decision is in the patched native library. No external process has to notice that a TrueHD track started, switch the entire device to Bypass, and later switch it back. Automatic remains selected. The release uses the existing SNA MAT transport and adds no SNA TrueHD packetizer.

### Implementation detail for maintainers

The first SNA HAL transformation operates on the exact stock file identified by `HAL_STOCK_SHA`. It inserts a 4,096-byte page at file offset `0x11eaf0`. A 52-byte Thumb routine occupies the beginning of that page. The patch redirects the original comparison at `0xaf47e`, extends the executable segment, and adjusts later file offsets while retaining the original virtual addresses. The result must match `HAL_AUTO_SHA`.

That result is an **intermediate**. The installer adds the DTS-HD, capability, and PCM changes before mounting the final library. A final HAL digest different from the TrueHD-only intermediate is expected. These offsets describe one verified SNA firmware build and cannot be transferred to a different binary by model name.

## YOC · Released behavior

In v2.6.0 YOC uses the generated Android policy and the stock vendor libraries. The service waits for both MAT and DTS-HD, mounts the policy, restarts audio, and normally asks for Bypass. Android's Never setting skips that request.

The release can expose TrueHD even though some ways of submitting raw TrueHD remain unreliable on this path. A player that prepares its own HDMI transport and one that supplies unframed compressed data place different demands on the firmware. A visible TrueHD choice can therefore coexist with a stalled raw stream.

The [separate YOC development code](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/570a321e93ef147480d1a50a43224e4df4683765/yoc/mat/yoc_mat.c) contains a software MAT packetizer for a specific direct 48 kHz input path. The released ZIP does not contain that implementation. The SNA release uses its own vendor routine regardless of work in the YOC branch.

## Reading unexpected output

| Observation | What to check next |
| --- | --- |
| TrueHD is selected in the file, but DD+ arrives | Determine whether conversion occurred before playback, in a player, or after PCM reached the HAL. DD+ is a different encode and cannot serve as a transparent TrueHD wrapper |
| The Android output is PCM | Determine which component decoded the track and how many channels and bits it retained. The SNA raw TrueHD branch has no compressed input to forward |
| The input is already `IEC61937` | Check the carrier, live HAL interpretation, and arriving format. The additional raw TrueHD eligibility test does not package this input again |
| TrueHD disappears after switching HDMI paths | Check the new MAT capability and Manual selection, then reopen the stream. Reboot YOC to rerun its release startup checks |
| A lossless signal locks but lip sync is uncertain | Compare playback through a seek and a fresh start. A format indication cannot measure end-to-end audio and video timing |

**Source references** · [SNA TrueHD transformation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/native_auto.sh) · [Vendor properties](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/post-fs-data.sh) · [YOC startup request](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/service.sh) · [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
