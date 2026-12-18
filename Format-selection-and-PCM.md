# Format selection and multichannel PCM

**Android chooses which encoded formats to offer. The Amlogic HAL decides how to route an opened stream.** A player makes its own choice from the outputs available to it. These decisions can agree or diverge. This chapter describes v2.6.0, with SNA-specific behavior identified explicitly.

## How to read the three settings and the live HAL request

| Layer | Where to look | Values relevant here |
| --- | --- | --- |
| Android surround policy | `encoded_surround_output` in global settings | `0` Automatic, `1` Never, `3` Manual |
| Android saved format choices | `encoded_surround_output_enabled_formats` | Comma-separated Android encoding IDs. The saved list matters in Manual |
| Vendor menu preference on SNA | `db_id_droidlogic_audio_digital_mode` | `1` Automatic, `2` Manual, `3` Passthrough |
| Live HAL request | `hdmi_format` in audio parameters | `5` Auto, `6` Bypass, `7` apply the Manual format list |

The same number can have different meanings. A vendor preference of `3` is Passthrough. Android policy `3` is Manual. A HAL request of `7` can apply a list while the resulting playback route reports Auto. Inspect the relevant layer before interpreting a log.

### What the choices mean

- **Android Automatic** uses capability detection. A saved Manual list can still exist in the settings database.
- **Android Manual** lets you restrict the encoded formats offered for playback. On SNA, a checked format still needs a suitable HDMI capability. Enabling a format grants permission to use it. The choice does not require a player to convert other audio into that codec.
- **Android Never or None** asks Android to avoid encoded surround. On the supported SNA firmware this also removes direct multichannel PCM profiles. This module leaves that behavior in place.
- **Amlogic Auto** lets the HAL select an eligible output. SNA gains native lossless passthrough in this mode and a corrected multichannel PCM route.
- **Amlogic Bypass** favors forwarding the supplied audio. Decoded PCM can still arrive as PCM. Bypass cannot recreate the source bitstream once it has been decoded.

The lossless release does not add a Passthrough menu, save a sticky mode, or install a watchdog. The [separate Audio Bypass project](https://github.com/mihir-io/Onn4K-AudioBypass) owns those controls. The released YOC startup helper can request Bypass without adding a menu.

## How SNA filters HDMI capabilities

The XML adds DTS-HD and Dolby TrueHD to Android's surround format list. SNA removes legacy fixed DTS-HD declarations in the HDMI device port and direct mix profile when upgrading. This allows a supported-format label to follow a real connection change.

The HAL reads the HDMI descriptors and applies Manual restrictions. The code handles three details that matter when troubleshooting.

1. **DTS and DTS-HD are separate.** The filter can clear either descriptor if its format is absent from the saved selection. It never creates a missing descriptor. A DTS-only destination stays DTS-only even if DTS-HD was enabled on a previous connection.
2. **TrueHD and MAT share a capability check.** Android's TrueHD encoding ID is `14`. MAT is `19`. Either selection can retain an existing MAT descriptor. The stock Manual check recognized only `19`. A saved TrueHD selection could therefore lose the route it needed.
3. **Missing formats return no rates.** For unsupported DTS, DTS-HD, or MAT requests, the patched path returns an empty sample-rate list. Generic fallback rates could otherwise produce a direct profile even when the requested descriptor was missing.

On HDMI, the module also creates copies of the `ms12 direct`, `compress offload`, and `tunnel compress offload` ports without their fixed AC-3, E-AC-3, and E-AC-3 JOC declarations. The dynamic profiles can still expose those formats when enabled. The original ports continue serving non-HDMI routes. AC-4, AAC, and IEC profiles are preserved.

| Android ID | Format |
| --- | --- |
| `5` | AC-3 / Dolby Digital |
| `6` | E-AC-3 / Dolby Digital Plus |
| `7` | DTS |
| `8` | DTS-HD |
| `14` | Dolby TrueHD |
| `19` | Dolby MAT |

The saved list records preferences. Read `aud_cap` to see what the current connection supports. After switching HDMI destinations, allow the profiles to refresh and reopen the stream. An existing track can still hold a previous route.

## Why Manual with every switch off differs from None

When the goal is decoded surround on SNA, choose **Manual** and switch off the encoded formats. Leave a multichannel PCM route available and use a source that can supply decoded multichannel samples. A destination that advertises only stereo PCM still limits the route to stereo.

| Starting point | Likely result and reason |
| --- | --- |
| Manual, no codecs selected, decoded 5.1 PCM, HDMI accepts six channels | A direct 5.1 PCM route can operate in Auto and Bypass |
| None, same source | This firmware can remove the direct multichannel profile, leaving stereo |
| Manual, only AC-3 enabled, player supplies PCM | Auto can encode AC-3. Bypass can forward PCM. The switch alone does not command a transcode |
| Manual, DTS-HD off and DTS enabled, source contains a compatible core | Core DTS is available if the player and route support the fallback |
| Unsupported source format with no decoder available | A player can fail or produce silence. The module does not provide a universal decoder |

### The SNA PCM route

The Auto adjustment requires an HDMI-only route, PCM16 input and negotiated PCM16 output, more than two channels, and a negotiated channel limit at least as large as the stream. Three changes work together.

- `hal_pcm_route` selects the vendor multichannel renderer for eligible streams.
- `hal_pcm_writer` preserves the channel limit and avoids a parallel AC-3 request on the companion output.
- `hal_pcm_companion` keeps the local stereo output configured for two channels. Feeding it a multichannel layout can cause repeated open failures and invalid audio timestamps.

The comparisons are local to the routing code. They do not change the stored device mode or stream mode.

At startup, if the parsed HDMI PCM row advertises six, seven, or eight channels and no override exists, SNA sets `vendor.media.udc.output_ch=255`. On this firmware that value gives the **vendor Dolby decoder** a six-channel ceiling. It can affect other clients using that decoder. An application that decodes its own 7.1 PCM can still supply eight channels. Direct TrueHD is also outside that decoder limit. Reboot after moving between stereo and multichannel HDMI capabilities to reevaluate this one-time setting.

## How the Manual list survives the audio restart

After a successful native load, `ManualFormats` runs once if Android is in Manual. The service waits six seconds to let Android restore its policy, reads the saved list, and treats a missing list as empty. The helper checks Android's live force-use state as well.

For saved vendor modes Automatic or Manual it replays the list with `hal_param_digital_audio_subformat` and `hdmi_format=7`. It skips this mode request for Passthrough or an unrecognized preference. To invalidate stale profiles it checks the in-memory E-AC-3 flag, temporarily flips it, and restores the previous value in a `finally` block. The helper leaves the settings database untouched.

A later unconditional `hdmi_format=5` request can discard vendor Manual restrictions. The startup helper has already exited by then. Reapply the intended policy through the settings controls and reopen playback.

**Source references** · [Policy and PCM property](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh) · [Capability and PCM checks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/hal_hooks.S) · [Manual refresh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/ManualFormats.java) · [Firmware and boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Firmware-and-boot)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
