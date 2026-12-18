# Installation and rollback

Use this procedure for the combined **v2.6.0** package. The installer selects the device path automatically. It expects a running, rooted Android system with Magisk. It rejects recovery installs. Magisk 30.7 was used during development.

## 1. Identify the firmware

Run the following commands from a computer with an authorized ADB connection. If more than one device is attached, add `-s SERIAL` immediately after `adb` in each command.

```sh
adb shell getprop ro.product.device
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell readlink -f /odm/etc/audio_policy_configuration.xml
```

| Property | 2024 onn 4K Pro | onn 4K Streaming Box |
| --- | --- | --- |
| Device | `SNA` | `YOC` |
| SoC property | `AMLS905X4` | `AMLS905Y4` |
| Android and vendor fingerprints must each equal | `onn/jarvis/SNA:14/URO4.260304.092/16202347:user/release-keys` | `onn/onn_4k_gtv/YOC:14/URO4.260304.092/16202347:user/release-keys` |
| Resolved policy file | `/oem/etc/audio_policy_configuration.xml` | `/oem/etc/audio_policy_configuration.xml` |

An identical build number can appear on both devices. The installer checks each full fingerprint, the SoC, and the resolved policy path. It also checks the actual file contents during installation. A shared product name or Android version is insufficient evidence of compatibility.

## 2. Choose and verify the package

Download [onn-truehd-dtshd-v2.6.0.zip](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/releases/download/v2.6.0/onn-truehd-dtshd-v2.6.0.zip) from the [release](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/releases/tag/v2.6.0). Select the Magisk ZIP among the release assets. GitHub's automatically generated source archives lack the assembled installer payload.

| Published asset | Value |
| --- | --- |
| Size | 14,656 bytes |
| SHA-256 | `cf4be5d5b842a9efeb0fc489823960274c9a24812494abced6015459bedab9df` |
| Module ID | `onn-truehd-sna` on either device |
| Module version code | `9` |

Use `sha256sum onn-truehd-dtshd-v2.6.0.zip` on Linux or `Get-FileHash .\onn-truehd-dtshd-v2.6.0.zip -Algorithm SHA256` in PowerShell. Compare the entire digest. A locally rebuilt archive can have different ZIP metadata.

## 3. Check for an existing overlay

- **First installation.** Leave other audio policy or HAL replacements disabled for the initial boot. This gives the installer the expected firmware files.
- **Existing combined module.** A recognized earlier version can be upgraded in place. The installer verifies both file contents and ownership of live overlays before reusing them.
- **Older split SNA installation.** The installer checks `LEGACY_ID` in [policy.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh) and disables the recognized companion in the installed or pending module directory. This prevents two services from mounting different policies and restarting audio independently. Leave the old companion disabled.
- **Separate Audio Bypass module on SNA.** If its HAL overlay is active, disable that module and reboot before updating the lossless module. Install the lossless module first and let it initialize. Re-enable a compatible Bypass version afterward if desired. An additional overlay can make a known HAL appear unfamiliar to the lossless installer.

If an expected hash or ownership check fails, identify the active overlay or firmware first. Editing the accepted hashes would leave the patch operating on an unknown file layout.

## 4. Install and let audio initialize

1. Transfer the unchanged ZIP to the device. One option is `adb push onn-truehd-dtshd-v2.6.0.zip /sdcard/Download/`.
2. Open **Magisk → Modules → Install from storage**, select the ZIP, and check the installation result.
3. Connect the intended HDMI path, make sure it is active, and reboot. Leave playback stopped until the module has initialized. The audio service restarts once during a successful activation.
4. Start with automatic surround selection. On SNA, use Manual if you want to limit individual codecs. Enable compressed HDMI output in the player if the aim is to preserve the original bitstream.
5. Open a fresh stream with a known audio track. Check the arriving **format** separately from the number of channels. An eight-channel PCM signal and a DTS-HD MA bitstream can both represent 7.1 audio.

**YOC has a stricter startup condition.** The release waits for both MAT and DTS-HD in the same HDMI capability report. Even a usable PCM or TrueHD-only connection can leave the policy waiting. SNA can initialize with a PCM descriptor alone.

## 5. Undo the installation

In **Magisk → Modules**, disable the module to retain it for another boot, or remove it to uninstall. Reboot in either case. If another module also alters audio, disable that one too when establishing a stock baseline.

The live bind mounts expire at reboot. With the module disabled, the original policy and libraries are visible again, the temporary properties are no longer applied, and YOC no longer receives the module's Bypass request. Your saved surround choices and player settings can remain in effect. Recheck them before drawing conclusions about stock behavior.

A firmware update can leave a module listed in Magisk even when its runtime checks skip activation. Repeat the identity checks before investigating a missing format after an update.

**Source references** · [Installer](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/customize.sh) · [Device checks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh) · [Version metadata](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/module.prop)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
