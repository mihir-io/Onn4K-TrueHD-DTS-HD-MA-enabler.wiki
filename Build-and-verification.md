# Building and verifying v2.6.0

This chapter covers the [released source tree](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0) at commit `157c65212d0dec5748cec3008a891895b6063d1c`. The project is distributed under the [MIT license](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/LICENSE). The scripts generate modified copies of device-specific firmware files locally.

There are three separate tasks a maintainer may want to perform. **Package the release** to produce an installable ZIP. **Reproduce the generated files** to check that the installed policy and libraries have the expected contents. **Rebuild the native payloads** when changing the code that implements the patches.

## Package the release

Use a POSIX shell, JDK 11 or later, `zip`, and Android SDK Build Tools 34.0.0. The script looks for the SDK in `ANDROID_HOME`, then `ANDROID_SDK_ROOT`, then `$HOME/Android/Sdk`. It expects `build-tools/34.0.0/d8` inside that directory.

```sh
git clone --branch v2.6.0 --single-branch https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler.git
cd Onn4K-TrueHD-DTS-HD-MA-enabler
sh build.sh
unzip -l build/onn-truehd-dtshd-v2.6.0.zip
```

[build.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/build.sh) copies `module/` into a temporary package directory, compiles `SetParam.java` and `ManualFormats.java` with the Java 8 target, and invokes D8 separately for each class with minimum API 26. The resulting `setparam.dex` and `manual.dex` are included alongside the installer and scripts. Device selection takes place at installation.

The regular build requires no device dump or ARM compiler. It packages the **existing** deltas in the shell scripts. Editing a C or assembly file and running `build.sh` alone leaves the packaged native changes untouched. The published archive digest is in [Installation and rollback](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Installation-and-rollback). Rebuilding with different ZIP timestamps can change that digest without changing the generated firmware files.

## Verify generated contents

Use verified local copies from the exact firmware. Keep them and generated libraries outside version control. A mounted overlay can make a normal firmware path return a previously patched file. Check the digest before treating any input as stock.

| v2.6.0 component | SHA-256 |
| --- | --- |
| SNA stock policy | `c76a0156c8f0fe518dc40f6faf949ae1c96774a24fcf43dbd181871ddb2ef295` |
| SNA generated policy | `3e50378e48e15afee3597f498f0f3f9744561219add48ba55fabdc964cdcff52` |
| SNA stock HAL | `478ae2a86d1a224f4ae3652f72fd3f0fc15ac6b1a62f8ea32c63e79114e7b44d` |
| SNA TrueHD-only intermediate HAL | `1a2102a3ec9fa92895341b5e2631c6698568bb34a0f0b3a225da1621e531699b` |
| SNA final HAL | `175f0d7c681af551f138f1f24bd3264a361809d987b8bb6854e87bf459890ad7` |
| SNA stock decoder | `ef4e85b35e7f52c087ac44dbe4efab93ccb1d8041a8408c9f46bd38248faac6b` |
| SNA final decoder | `a707a556a77839874aea7d7f2361e8404e31d8a54f90fcd7ad42dbffcfe9316c` |
| YOC stock policy | `a51d17beacf9ba7b6606d0a1ea6765b1b3c43aa3e22fe1056e09eb86c4b50619` |
| YOC generated policy | `8fddafd8ed13be743cd23735d776cee761cf5b910a99591f4fe5b45619e52b15` |

On the running device, enter `adb shell` followed by `su`. These commands hash the lossless module's own files even if another module has subsequently added an overlay.

```sh
M=/data/adb/modules/onn-truehd-sna
sha256sum "$M/audio_policy_configuration.xml"
if [ "$(getprop ro.product.device)" = SNA ]; then
    sha256sum "$M/audio.primary.amlogic.so" "$M/libamladecs.so"
fi
```

A digest identifies the bytes on disk. To verify which files are active in a running process, use [Diagnostics](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Diagnostics).

## Run the offline checks

Run from the release repository root. Supply a private directory containing `audio_policy_configuration.xml`, `audio.primary.amlogic.so`, and `libamladecs.so` from stock SNA.

```sh
sh tests/sna.sh /path/to/stock-sna
sh tests/manual_formats.sh
```

| Check | Coverage |
| --- | --- |
| [SNA generation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/tests/sna.sh) | Verifies stock inputs, generated hashes, surround entries, absence of fixed DTS-HD declarations, and the Dolby PCM property conditions |
| Optional earlier fixtures | `legacy.xml`, `v241.xml`, `v241.so`, `v250.xml`, and `v250.so` exercise the corresponding upgrade paths when present |
| [Manual startup](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/tests/manual_formats.sh) | Exercises 36 combinations of Android force-use state, vendor preference, and saved formats against a simulated audio service |
| [ARM emulation](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/tests/hdmi_formats.py) | Exercises 128 capability and format combinations, 216 packetizer-selection cases, and 648 PCM routing cases against the linked HAL payload |

The SNA fixture test uses a temporary directory. The Java test simulates Android's audio API. The ARM test checks conditional branches and state changes before the original vendor callbacks. These checks cannot establish that an HDMI destination decodes a stream.

## Rebuild native payloads

Use the [native build instructions](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/README.md) for the exact compiler and linker commands. The documented toolchain uses Zig 0.15.2 with Python, Capstone, Keystone, and pyelftools. Unicorn is used for the emulation check.

1. Generate the verified TrueHD-only intermediate using `patch_jarvis_hal` from [native_auto.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/native_auto.sh). Use a private working directory with the intermediate named `audio.primary.amlogic.auto-truehd.so` and the stock decoder named `libamladecs.so`.
2. Compile [dts_hd.c](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/dts_hd.c), the [decoder hooks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/decoder_hooks.S), and the [HAL hooks](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/hal_hooks.S) for 32-bit Thumb. The linker script places the HAL payload at `0x127200` and the decoder payload at `0x14200` for these firmware images.
3. Run [build_dts_patch.py](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/src/dts_hd/build_dts_patch.py) against the prepared inputs. It checks the input hashes, expected instructions, and load-segment layout before adding the payloads. Compare the generated `audio.primary.amlogic.dts-hd.so` and `libamladecs.dts-hd.so` with the final SNA digests above.
4. From `src/dts_hd` run `python ../../tests/hdmi_formats.py hal_payload.elf`. Check the compiled code as well as the final binary identities.
5. When changing native behavior, regenerate and review the corresponding data in [dts_hd.sh](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/dts_hd.sh). Recheck fresh installs and recognized upgrade inputs. The HAL stages move from the TrueHD intermediate through the v2.4.1 packetizer, v2.5.0 HDMI capability changes, and v2.6.0 PCM changes. Each transition checks its input and output.

A new firmware port requires independent verification of the policy, architecture, library layouts, call sites, and structure fields. A different digest signals that the old assumptions need review.

## What counts as a successful change?

Keep a record of **binary identity**, **route selection**, and **decoded output** as separate results. A generated hash verifies reproducibility. A visible profile verifies eligibility. An active carrier verifies transport. Audibility, channel mapping, decoding, and timing still require playback checks.

For an SNA regression pass, vary the HDMI capability set, Manual selection, and actual output mode independently. Include an empty Manual list, None, core-only DTS, HD enabled, unavailable formats, ordinary stereo, multichannel PCM, a fresh boot, a route change, and a seek. An earlier version's successful result is useful history. Recheck the relevant path after changing the binary.

**Related reading** · [Firmware and boot](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Firmware-and-boot) · [Format selection and PCM](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Format-selection-and-PCM) · [Policy digests](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/policy.sh) · [Library deltas](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/blob/v2.6.0/module/dts_hd.sh)

---

[Field guide](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/wiki/Home) · [Module source](https://github.com/mihir-io/Onn4K-TrueHD-DTS-HD-MA-enabler/tree/v2.6.0)
