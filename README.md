# Heckeroid OS — Floral Kernel (`kernel/google/msm-4.14`)

Linux `4.14` (`msm-4.14`) kernel source for the **Google Pixel 4 (`flame`) / Pixel 4 XL (`coral`)** on **Heckeroid OS** (LineageOS `lineage-24.0` / Android 17).

| Field | Value |
| :--- | :--- |
| **Devices** | Google Pixel 4 (`flame`) / Pixel 4 XL (`coral`) |
| **Kernel Version** | Linux `msm-4.14` |
| **Upstream Base** | [`LineageOS/android_kernel_google_msm-4.14`](https://github.com/LineageOS/android_kernel_google_msm-4.14) (`lineage-24.0`) |
| **Branch** | `lineage-24.0` |
| **Checkout Path** | `kernel/google/msm-4.14` |

---

## Current Status

This branch currently tracks clean upstream **`LineageOS/android_kernel_google_msm-4.14` (`lineage-24.0`)**.

- [`its-hecker/KernelSU-Next`](https://github.com/its-hecker/KernelSU-Next) (`cnb_latest_stable`) is synced into `kernel/google/msm-4.14/KernelSU-Next` by [`Heckeroid-OS-Coral-Local-Manifest`](https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest).
- **Pending (if desired):** `KernelSU-Next` kernel hooks and `selinux_hecker_task_prctl` (`0x484b4350`) / root-privacy patches from `its-hecker/heckeros-floral-kernel` have not yet been cherry-picked into this tree.

---

## Upstream Linux Kernel Documentation

The original upstream kernel `README` file is preserved unchanged and points to [`Documentation/admin-guide/README.rst`](Documentation/admin-guide/README.rst). See [`Documentation/process/changes.rst`](Documentation/process/changes.rst) for kernel build requirements.

---

## Sync & Build

Synced automatically via [`Heckeroid-OS-Coral-Local-Manifest`](https://github.com/its-hecker/Heckeroid-OS-Coral-Local-Manifest). See [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) for full ROM sync and build instructions.

---

## Related Repositories

- [`Heckeroid-OS`](https://github.com/its-hecker/Heckeroid-OS) — Hub README, suite app, and product configuration
- [`Heckeroid-Coral-DT`](https://github.com/its-hecker/Heckeroid-Coral-DT) — Pixel 4 XL device tree
- [`Heckeroid-Coral-Vendor`](https://github.com/its-hecker/Heckeroid-Coral-Vendor) — Proprietary vendor blobs
- [`KernelSU-Next`](https://github.com/its-hecker/KernelSU-Next) — KernelSU-Next sources (`cnb_latest_stable`)
