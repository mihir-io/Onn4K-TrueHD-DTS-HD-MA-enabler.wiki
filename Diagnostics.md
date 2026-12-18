# Diagnosing a missing format, silence, or unexpected PCM

Find the first place where the expected format disappears. Start with the device at rest, then open a fresh stream and compare the active output. Changing several settings at once makes it difficult to tell which layer mattered.

The commands below **read state**. They do not restart services, modify settings, or clear logs. Run `adb shell` from the host first, then enter the commands in that Android shell. Use `su` only for the checks marked as requiring root. Run `exit` to leave the root shell. If collecting logs for a report, remove personal file paths, titles, addresses, and device identifiers before sharing them.

## 1. Did this boot reach the activation step?

```sh
getprop ro.product.device
getprop ro.build.fingerprint
getprop ro.vendor.build.fingerprint
getprop sys.boot_completed
getprop ro.vendor.platform.is.aml_truehd_passthrough
getprop ro.vendor.platform.is.forceddp
logcat -d -s onn-truehd-sna:I
```

Compare the identity with [Installation and rollback](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Installation-and-rollback). Expect `1` for boot completion and normally `true` and `false` for the two properties. The **release log tag is shared** by both devices.

| Message or observation | Interpretation |
| --- | --- |
| `Native Auto HAL, DTS-HD packetizer, and HDMI audio policy loaded for SNA` | The startup service verified the SNA native mappings. Check adjacent warnings for optional refresh failures |
| `HDMI audio policy mounted and BYPASS restored for YOC` | The YOC startup step succeeded. The same message is possible when Never caused the helper to skip Bypass. Check the live route |
| `Skipping audio changes` or `Skipping native Auto` | A required identity or content check failed. Compare the firmware and active overlays |
| `Unable to mount` or `Audio initialization failed` | Inspect which mount or service check failed. The service attempts to unwind its changes |
| No recent matching message | Startup may still be waiting, the module may be disabled, or the log buffer may have rotated. Check the files and active mounts |

Use these checks **as root** to distinguish an installed module from a loaded one.

```sh
M=/data/adb/modules/onn-truehd-sna
cat "$M/module.prop"
ls -la "$M" | grep -E 'disable|remove|\.dex|\.so|\.xml'
pid=$(pidof audioserver)
if [ -n "$pid" ]; then
    grep -E 'audio_policy_configuration.xml|audio.primary.amlogic.so|libamladecs.so' /proc/"$pid"/mountinfo
fi
```

The `disable` and `remove` markers concern module state. A generated file in the module directory proves it exists on disk. A matching entry in the audio server's mount namespace shows which path the service can open. Expect the XML on both devices and the two library overlays only on SNA in the release.

For **SNA**, stay in the same root shell so that `$M` still points to the module directory. Inspect the running vendor process. Compare each library's inode from `stat` with field five of its mapping. Multiple lines can represent different segments of one library.

```sh
stat -c '%i %n' "$M/audio.primary.amlogic.so" "$M/libamladecs.so"
pid=$(pidof android.hardware.audio.service-droidlogic)
if [ -n "$pid" ]; then
    grep -E '/vendor/lib/(hw/audio.primary.amlogic|libamladecs)\.so' /proc/"$pid"/maps
fi
```

A compatible Audio Bypass module can mount its own derived HAL after the lossless service finishes. In that configuration, inspect the mount sources before treating a different active HAL inode or digest as an error. Compare the generated file in `$M` separately.

## 2. Is the HDMI connection ready?

Read the parsed HDMI capabilities **as root**.

```sh
cat /sys/class/amhdmitx/amhdmitx0/hpd_state
cat /sys/class/amhdmitx/amhdmitx0/aud_cap
dumpsys -t 3 media_session | grep 'PlaybackState {state=PLAYING'
```

Look for a connected HDMI state and current audio rows. Record the maximum channel count and rates in each relevant row. A `DTS,` row alone cannot establish DTS-HD. Look for `DTS-HD,` separately. TrueHD eligibility uses `MAT,` on this firmware.

If the module is still waiting, stop active playback long enough for initialization. In v2.6.0, YOC waits for **both** lossless descriptors. SNA needs any one of PCM, MAT, or DTS-HD to start. This startup threshold is separate from the capability checks for each individual stream.

## 3. Are Android's profiles consistent with the connection?

```sh
settings get global encoded_surround_output
settings get global encoded_surround_output_enabled_formats
settings get global db_id_droidlogic_audio_digital_mode
getprop vendor.media.udc.output_ch
dumpsys media.audio_policy | grep -iE 'HDMI|AUX_DIGITAL|DTS|TRUEHD|IEC61937|7POINT1|5POINT1'
```

Interpret the numbers using [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM). A saved list can include a codec unsupported on the current connection. A matching word in a policy dump can describe a declared port, an inactive route, or a different output. Inspect the surrounding HDMI port and profile in the full dump if the filtered lines are ambiguous.

On SNA, check `vendor.media.udc.output_ch` only when investigating a Dolby decode path. An empty result can be normal on a stereo connection. It does not limit the number of channels a player can decode for itself.

## 4. What is actually playing?

Start a fresh stream. Examine the active output while the position advances. Use the current playback time to distinguish this stream from earlier entries retained in logs.

```sh
dumpsys media.audio_flinger | grep -iE 'HAL format|Processing format|Frames written|Last write|Underruns|spdif_b format'
logcat -d -t 2000 -v time | grep -iE 'adev_open_output_stream|get_sink_format|hal_internal_format|digital_mode|hdmitx_audio_notify_callback' | tail -45
```

Read the input format, internal format, selected sink, and mode in sequence. AudioFlinger can list several outputs. Check which track is active and repeat the query a few seconds later. A growing frame count means audio is being submitted. It does not establish that the destination decoded it.

Where the firmware exposes these entries, read the HDMI transmitter **as root**.

```sh
cd /sys/class/amhdmitx/amhdmitx0
cat hdmitx_basic_config | grep -iE 'audio|samrate'
cat hdmitx_pkt_dump | grep -iE 'AUDI.channel_count|AUDI.sample_frequency|AUDI.channel_allocation'
```

The status can describe the carrier, retain an earlier idle configuration, or label an encoded stream with a generic type. A two-channel transport field alongside an eight-channel audio packet descriptor requires interpretation in context. Match it to the live HAL format and the destination's input decoder. A sound processing mode on the destination can differ from its reported input format.

## 5. Interpret the mismatch

| Symptom | First place to look | Useful next check |
| --- | --- | --- |
| The module is enabled but the menu is unchanged | Activation and readiness | Check the log, mounts, media sessions, and YOC's two-descriptor requirement |
| A saved DTS-HD switch is checked but the profile is absent | HDMI capabilities | Compare the current `DTS-HD,` row with the active profile. Reopen playback after a route change |
| A DTS-HD file arrives as DTS | Source and burst type | Check whether the player kept the extension, whether HD is enabled, and whether the stream is raw or already packed |
| TrueHD arrives as DD+ | Upstream conversion or vendor processing | Check whether the HAL received TrueHD, DD+, or PCM. The output alone cannot identify who performed the conversion |
| All encoded formats are off and PCM is stereo | Android policy and source channels | Distinguish None from an empty Manual list, then check PCM capability and decoder channel count |
| Playback stalls before an audio output opens | Player, decoder, or packetizer | Look for an output initialization error before attributing the problem to HDMI |
| Playback advances but audio is silent | Writer and destination | Check mute state, stream format, timing, and whether the destination locks to the payload. Reopen a fresh stream after changing modes |
| Playback starts correctly but fails after a seek | Transport synchronization | Compare a fresh start, a seek, and a stop followed by reopening. Record when the audio clock or frame counter stops advancing |

## A useful report

Record the device code, both fingerprints, module version, other audio overlays, relevant `aud_cap` rows, Android format choices, live HAL mode, source codec and channel count, actual Android input, and final HDMI format. Include whether playback began before initialization, followed a route change, or failed only after a seek. This is enough to separate most policy issues from transport issues without publishing an entire log.

**Related reading** · [HDMI signal path](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/HDMI-signal-path) · [Firmware and boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Firmware-and-boot) · [TrueHD and MAT](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/TrueHD-and-MAT) · [DTS-HD packetization](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/DTS-HD-packetization)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
