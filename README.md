# LineageOS 17.1 for HP Pro/Elite X3 (Butler)
Based on stock 7.1.2 (falkon/raptor) and 8.1.0 (raptor)

Builds are in [Releases](https://github.com/abobij/android_device_hp_butler/releases).
Source was split from the old monorepo (`hp-x3-bringup` branch) into separate `lineage-17.1` repos:

* Manifest: https://github.com/abobij/android_local_manifests
* Device: [raptor](https://github.com/abobij/android_device_hp_raptor), [falkon](https://github.com/abobij/android_device_hp_falkon), [msm8996-common](https://github.com/abobij/android_device_hp_msm8996-common)
* Vendor & kernel: [proprietary_vendor_hp](https://github.com/abobij/proprietary_vendor_hp), [android_kernel_hp_msm8996](https://github.com/abobij/android_kernel_hp_msm8996) (`lineage-17.1`; use `lineage-17.1-bakasu` with `--recurse-submodules` to build with BakaSU)
* Platform forks: [frameworks/av](https://github.com/abobij/android_frameworks_av), [frameworks/base](https://github.com/abobij/android_frameworks_base), [frameworks/native](https://github.com/abobij/android_frameworks_native), [hardware/interfaces](https://github.com/abobij/android_hardware_interfaces), [display](https://github.com/abobij/android_hardware_qcom_display), [Settings](https://github.com/abobij/android_packages_apps_Settings)

## Supported devices

* **falkon** - HP Elite x3 (Retail, [converted to android 7.1.2](https://xdaforums.com/t/guide-how-to-install-android-to-hp-elite-x3.4565837/))
* **raptor** - HP Pro x3 (Prototype, unreleased, ABU variant)

## Status

|      Feature      | raptor | falkon |                                      Note                                       |
| :---------------: | :----: | :----: | :-----------------------------------------------------------------------------: |
|       Boot        |   ✅    |   ✅    |                          Boots with display and touch.                          |
|      Wifi/BT      |   ✅    |   ✅    |                                                                                 |
|       Audio       |   ✅    |   ✅    | Main speaker, bottom mic, 3.5mm jack, A2DP; `falkon` media & call audio verified, stereo L/R balance pending retest |
|        RIL        |   ✅    |   ✅    | `raptor`: Dual-SIM registration & SMS verified (calls/data untested)<br>`falkon`: voice calls verified (data/SMS untested) |
|     Keystore      |   ✅    |   ✅    |                                                                                 |
|    Encryption     |   ✅    |   ❓    |                                       FBE                                       |
|      USB ADB      |   ✅    |   ✅    |                                                                                 |
|      USB OTG      |   ✅    |   ✅    |                                                                                 |
|      USB MTP      |   ✅    |   ✅    |                                                                                 |
|   Camera/Torch    |   ✅    |   ✅    |                                                                                 |
|  HW Video Codecs  |   ✅    |   ❓    |                          Qualcomm AVC encode verified                           |
|        GPU        |   ✅    |   ✅    |                        Vulkan 1.0 only. 1.1 is unstable.                        |
|    Fingerprint    |   ✅    |   ⚠️   |           `raptor` verified; `falkon` legacy HAL still fails to open            |
|  IR Front Camera  |  N/A   |   ⚠️   |                           `falkon` only. Not planned.                           |
| SELinux Enforcing |   ✅    |   ⚠️   |                 `falkon` is set to permissive in config for now                 |
|      Sensors      |   ✅    |   ❓    |            42 SLPI sensors & auto-rotate on raptor; falkon untested             |
|       GNSS        |   ✅    |   ❓    |            Multi-constellation 3D fix on `raptor`; `falkon` untested            |
|        NFC        |   ⚠️   |   ⚠️   |                   `raptor` lacks support for NFC apparently.                    |
|      microSD      |   ✅    |   ❓    |                                                                                 |
|      Haptics      |   ✅    |   ✅    |                                 `vibrator@1.3`                                  |
| Notification LED  |   ✅    |   ✅    |                                                                                 |
|    DP Alt-mode    |   ❓    |   ❓    |                  Desktop mode port WIP, DP Alt-mode untested.                   |
| Wireless Charging |  N/A   |   ❓    |                             `falkon` only. Untested                             |
|     Charging      |   ✅    |   ❓    | `raptor` PD3.0 5V is stable; 9V is disabled for now.<br>Offline charging works. |

## TODO

* Verify ~~cameras~~, codecs, stereo, sensors, GNSS, microSD, and offline charging on `falkon`.
* ~~Validate USB-A/QC, USB-C 9V, and offline charging below full.~~
* Fix `falkon` fingerprint and bring up NFC.
* ~~Investigate GPU hangs when they recur and observe SLPI recovery on a natural watchdog.~~
* ~~Fix SELinux and FDE.~~

Thanks to [Computershik73](https://github.com/Computershik73) for testing `falkon`, and **ReAct17e** for testing and fixing `falkon` voice-call audio (`Earpiece` policy, `QcRilAm` bridge, and `ACDB` calibration).

`falkon` stereo routing is based on the EliteStereo module by Computershik and DeadlyKPSS.

`falkon` voice-call audio and `ACDB` calibration (`Global` / `Handset`) are based on testing and manual calibration fixes by ReAct17e.
