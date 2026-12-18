# What changes in the firmware and when

The release uses **systemless overlays**. Magisk stores generated files under `/data/adb/modules/onn-truehd-sna/`. At boot, the module makes selected firmware paths resolve to those files using bind mounts. The original partition contents remain in place. A process opening a mounted path sees the replacement, while a process that already mapped the original library can keep using the old code until it restarts.

## File and process map

| Installed component | Where its effect is visible | Device |
| --- | --- | --- |
| `module.prop` | Magisk's module list and version tracking | Both |
| `policy.sh` | Shared device checks, policy generation, and the SNA Dolby PCM setting | Both |
| `post-fs-data.sh` | Two volatile vendor properties during early startup | Both |
| `service.sh` | Late activation, an audio restart, verification, and recovery | Both |
| `audio_policy_configuration.xml` | Mounted at `/oem/etc/audio_policy_configuration.xml`, also reached through `/odm/etc/audio_policy_configuration.xml` | Both |
| `audio.primary.amlogic.so` | Mounted at `/vendor/lib/hw/audio.primary.amlogic.so` | SNA |
| `libamladecs.so` | Mounted at `/vendor/lib/libamladecs.so` | SNA |
| `manual.dex` | A one-shot Android audio policy refresh when Android is in Manual | SNA |
| `setparam.dex` | A one-shot request for the vendor Bypass mode, subject to Android's surround setting | YOC |

The ZIP contains shell scripts, helpers, and patch data. The installer builds the replacement policy and, on SNA, the two replacement libraries on the device. The release does not distribute complete vendor libraries. It does not flash a boot image, replace a settings APK, modify a player, install a codec service, or require Zygisk.

## Stage 1 · Installation on the running system

[customize.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/customize.sh) checks root, Magisk boot mode, product identity, both fingerprints, and the policy path. It keeps the helper appropriate to the device and discards the other. On SNA it checks the 32-bit vendor HAL and decoder against exact SHA-256 values before constructing the replacements.

A recognized live upgrade has two requirements. The bytes must match a known version, and the mounted file's filesystem device number and inode must match an expected module file. This prevents the installer from treating an unrelated overlay as its own. A known earlier intermediate can be advanced through the remaining patch stages. A current overlay can be copied directly.

The generated policy must match the expected final digest. The installer sets the policy to mode `0644` with SELinux type `vendor_configs_file` and the generated SNA libraries to `0644` with type `vendor_file`. These labels allow the existing audio services to read the replacements. A new device-wide SELinux rule is unnecessary.

## Stage 2 · Early boot

[post-fs-data.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/post-fs-data.sh) verifies the device, firmware, and stock policy digest before setting two properties with `resetprop -n`. This changes the running property values without firing normal property triggers.

| Property | Value | Purpose |
| --- | --- | --- |
| `ro.vendor.platform.is.aml_truehd_passthrough` | `true` | Makes the vendor TrueHD passthrough facility available to the audio stack |
| `ro.vendor.platform.is.forceddp` | `false` | Removes the vendor's forced Dolby Digital Plus preference. The chosen route can still produce DD+ |

These settings apply before the late HDMI checks. Seeing both values proves only that the properties have those values. It does not prove that a policy or library is mounted. They can remain set for this boot if the later service skips activation.

## Stage 3 · Wait for a usable route

[service.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/service.sh) enters the global mount namespace with `su -M` so the platform audio services can see the bind mounts. It checks the identities of the stock and replacement policies, waits for `sys.boot_completed=1`, and on SNA verifies both pairs of library hashes.

The service then checks readiness every three seconds while the module remains enabled.

| Condition | SNA | YOC in v2.6.0 |
| --- | --- | --- |
| Parsed HDMI capabilities | A line beginning with `PCM,`, `MAT,`, or `DTS-HD,` | A `MAT,` line and a `DTS-HD,` line |
| Playback | A nonempty media-session dump with no reported `PLAYING` session | Same |
| Module state | No `disable` or `remove` marker | Same |

There is no fixed timeout for this readiness loop. An inactive HDMI connection, a continually playing session, or a YOC capability mismatch can delay activation indefinitely. A paused session is distinct from one marked as playing. The check relies on Android's media-session report and cannot detect every possible source of audio.

## Stage 4 · Mount and restart

The service checks the stock policy digest again to detect a competing overlay during the wait. It records the current `audioserver` process ID, labels and mounts the XML, then mounts the SNA decoder and HAL in that order. YOC skips both library mounts.

It asks Android init to restart `audioserver`. A successful request begins up to 15 checks spaced one second apart. Each check looks for a changed process ID and a registered `media.audio_policy` service.

- **SNA** also checks the mapped paths and inodes in the vendor audio process, `android.hardware.audio.service-droidlogic`. It then applies the Dolby PCM channel setting when eligible and runs the delayed Manual refresh. The refresh has its own six-second delay. The entire initialization can therefore take longer than 15 seconds.
- **YOC** checks Android's surround policy. When the policy is `1` (Never), it skips Bypass. Otherwise it sends `hdmi_format=6` and checks that `digital_output_format` reports `bypass`. A failed confirmation can be retried during initialization. After success the helper exits.

The module has no ongoing codec watcher or recurring mode correction after successful initialization. A later change to YOC's output mode can remain in effect. The optional Audio Bypass project has a separate lifecycle.

## Failure behavior

| Failure point | Result for this boot |
| --- | --- |
| Firmware, policy, or library check fails before mounting | The late service exits. Early properties may already be set |
| The policy mount fails | The service records the error and stops before replacing libraries |
| The decoder or HAL mount fails | The service detaches the earlier mounts from this attempt |
| The audio restart or required post-restart checks fail | The service detaches its overlays and requests another audio restart against the stock files |
| The SNA Dolby channel setting or Manual refresh fails | The service logs a warning and keeps the verified native overlays active |

A rollback of the file mounts does not undo early-boot properties. Disable the module and reboot for a clean baseline. The startup script writes status messages to Android's log under `onn-truehd-sna`. It does not maintain a rolling file of audio frames or playback history.

**Related reading** · [Installation and rollback](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Installation-and-rollback) · [Early boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/post-fs-data.sh) · [Activation and recovery](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/service.sh) · [Shared checks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
