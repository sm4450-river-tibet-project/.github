# SM4450 River Tibet Project

Custom Android 17 (LineageOS 24) bring-up for Qualcomm **SM4450** — Redmi 12 5G,
marketed codename `sky`, board codename `ravelin`, retail model `23076RA4BR`.

## What this is

A from-scratch device bring-up built on Qualcomm CLO sources and the Android
Common Kernel. **No code is taken from third-party device trees.** Every file is
provenance-labelled, and the authored delta is kept deliberately small — deletion
is preferred over addition.

## Repositories

| repo | purpose | branch |
|---|---|---|
| [`android_device_xiaomi_sky`](https://github.com/sm4450-river-tibet-project/android_device_xiaomi_sky) | device tree — product makefiles, BoardConfig, fstab | `lineage-24.0` |
| [`android_device_xiaomi_sm4450-common`](https://github.com/sm4450-river-tibet-project/android_device_xiaomi_sm4450-common) | shared SM4450 board config, kernel wiring, sepolicy, vintf | `lineage-24.0` |
| [`android_kernel_xiaomi_sm4450`](https://github.com/sm4450-river-tibet-project/android_kernel_xiaomi_sm4450) | Linux 6.12 kernel — GKI base + vendor overlay | `lineage-24.0` |
| [`android_kernel_xiaomi_sm4450-devicetrees`](https://github.com/sm4450-river-tibet-project/android_kernel_xiaomi_sm4450-devicetrees) | board DTS and DTBOs | `lineage-24.0` |
| [`android_kernel_xiaomi_sm4450-modules`](https://github.com/sm4450-river-tibet-project/android_kernel_xiaomi_sm4450-modules) | out-of-tree vendor modules | `lineage-24.0` |

The repo layout, branch naming and `lineage.dependencies` wiring follow the
[LineageOS device submission charter](https://wiki.lineageos.org/submitting_device).

## Codename mapping

| name | where it appears |
|---|---|
| `sky` | marketed codename, LineageOS repo names, `PRODUCT_DEVICE` |
| `ravelin` | board / kernel SKU — `config ARCH_RAVELIN`, DTS, `PRODUCT_BOARD` |
| `parrot` | 6.6-era platform name; renamed `ravelin` in 6.12 |
| `23076RA4BR` | retail model number |

## Upstreams

| component | ref |
|---|---|
| ACK base | `aosp-new/android16-6.12-2026-06` |
| vendor kernel | CLO `kernel.lnx.6.12.r70-rel` |
| vendor devicetree | CLO `kernel.lnx.6.12.r1-rel` |
| platform reference | CLO `parrot66` @ `qcom-devices.lnx.15.0.r4-rel` |
| toolchain | clang `r536225` (19.0.1) |

## Provenance tiers

Every file is classified; nothing is unlabelled.

- **L0** — verbatim vendor/ACK source, hash compared
- **L1** — emitted by an in-tree generator, reproducible by re-running it
- **L2** — derived from firmware or devicetree
- **L3** — authored glue, counted and listed

See `PROVENANCE.md` in the kernel repo for the full ledger.

## Status

Kernel compiles for SM4450 (`Image` 43.7 MB, `6.12.122-android16-7-maybe-dirty-4k`,
1027 modules). Device tree structure is validated. **Not booting yet** — blob
extraction, sepolicy and the VINTF manifest are outstanding.

Known gaps are tracked honestly rather than papered over; a build that reports
success without producing the expected artifact is treated as a failure.

## Credits

- **[Venkat3620](https://github.com/Venkat3620)** — Created the 6.6 port and inspired this project.
- **[TopexGuy](https://github.com/TopexGuy)** — Maintains the 6.6 port.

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
