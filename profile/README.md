# Xiaomi River Open-source Project

LineageOS 24.0 device trees for the Xiaomi **SM4450** (`parrot`) platform.

`sky` and `river` are the same device but they have different hardware components — I only have the river 23076RA4BR device with a micro-soldered 8GB ram IC so I am only supporting 23076RA4BR.

## Target

| | |
|---|---|
| Platform | Qualcomm SM4450 (`parrot`) |
| Device | Xiaomi `sky` / `river` |
| ROM | LineageOS 24.0 |
| Android | 16 — `CP2A.260605.016` |
| Kernel | **6.12** GKI (`6.12.0-4k`, ACK base) |
| Bootloader | unlocked, A/B with dynamic partitions |
| Status | bring-up — recovery boots, adb + root working |

## Repositories

| Repo | Path in tree | What it is |
|---|---|---|
| [device_xiaomi_sky](https://github.com/sm4450-river-tibet-project/device_xiaomi_sky) | `device/xiaomi/sky` | Device tree, prebuilt stock DTB/DTBO |
| [device_xiaomi_sm4450-common](https://github.com/sm4450-river-tibet-project/device_xiaomi_sm4450-common) | `device/xiaomi/sm4450-common` | Shared platform config, VINTF, sepolicy |
| [vendor_xiaomi_sm4450-common](https://github.com/sm4450-river-tibet-project/vendor_xiaomi_sm4450-common) | `vendor/xiaomi/sm4450-common` | Extracted vendor blobs from stock firmware |
| [kernel_xiaomi_sky](https://github.com/sm4450-river-tibet-project/kernel_xiaomi_sky) | `kernel/xiaomi/sky` | 6.12 kernel tree |
| [kernel_xiaomi_sky-modules](https://github.com/sm4450-river-tibet-project/kernel_xiaomi_sky-modules) | `kernel/xiaomi/sky-modules` | Out-of-tree vendor modules (WLAN, dataipa, display, audio) |
| [kernel_xiaomi_sky-devicetrees](https://github.com/sm4450-river-tibet-project/kernel_xiaomi_sky-devicetrees) | `kernel/xiaomi/sky-devicetrees` | Device trees for the 6.12 kernel |
| [android_bootable_recovery](https://github.com/sm4450-river-tibet-project/android_bootable_recovery) | `bootable/recovery` | Recovery, forked from LineageOS with bring-up commits |

All repos track the `lineage-24.0` branch.

## Where the port stands

Working on hardware:

- Lineage recovery boots, hardware keys and menu navigation work
- adb enumeration, shell, and `su`
- Display initialises, no kernel panics on boot

Still open:

- The vendor blobs and kernel trees carry documented bring-up hacks — dead DT
  nodes, suppressed panics, hand-maintained module load lists. Each is labelled
  `HACK` in the relevant commit message so it can be found and replaced.
- Modem, camera, and sensors are not validated yet.

Nothing here is release-ready. Flashing these images on a device you rely on
will end badly.

## AI assistance

**Every commit authored by this project's maintainer is produced with AI
assistance**, and this is disclosed deliberately.

- The human maintainer drives the work: decides what to change, reviews every
  diff, flashes and tests every image on real hardware, and signs off each
  commit.
- An AI agent (Hermes) does the mechanical work: writing patches, squashing
  history, reading dmesg, and drafting commit messages.
- Upstream code imported here — the LineageOS trees, the ACK/CLO kernel, the
  Qualcomm techpack modules — keeps its original authorship and is not
  AI-authored.

This org exists to be transparent about that split. If you are reviewing or
cherry-picking anything from these repos, assume AI-assisted changes unless the
commit says otherwise.

## Legal

- Kernel: GPL-2.0 (`COPYING` in the kernel repos)
- Device trees and build config: Apache-2.0
- Vendor blobs: proprietary, extracted from the device's own stock firmware.
  They are published for interoperability with the hardware this project
  targets, not as a redistribution of Xiaomi's IP.

LineageOS is a registered trademark of the LineageOS Project. This org is not
affiliated with or endorsed by LineageOS or Xiaomi.
