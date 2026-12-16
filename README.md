# 🌸 SukiSU-Nova Kernel + KPM — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Custom Linux 4.19.325 LTS kernel + **SukiSU-Nova v3.0.0** (with embedded **KPM**) for the **Infinix HOT 30i (X669C)**, built and tested on the stock Android 12 ROM.

## Device
- Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) — MediaTek Helio G37 (MT6765), arm64
- Tested firmware: stock Android 12 (`SP1A.210812.016/250122V1402`, XOS 12)
- Kernel base: Linux 4.19.325 LTS (CIP SLTS v4.19-st20)

## Downloads & Manager (Releases)
| File | Purpose |
|---|---|
| `AnyKernel3-X669C-SukiSU-Nova.zip` | Main flash via OrangeFox/TWRP (banner + device check + safe A/B slot handling) |
| `boot-X669C-SukiSU-Nova.img` | Fastboot flash to the active slot |
| `boot-X669C-SukiSU-Nova-OrangeFox.img` | Combo: this kernel (KPM/kpimg embedded) + OrangeFox ramdisk |
| `boot-X669C-SukiSU-Nova-TWRP.img` | Combo: this kernel (KPM/kpimg embedded) + TWRP ramdisk |
| `SukiSU-Nova-Manager.apk` | Matching Manager v3.0.0 |
| `X669C-SukiSU-Nova.config` | Exact kernel config of this build |

📱 Manager download (upstream, exact match): https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v3.0.0/SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk

## Features
- Built-in SukiSU-Nova v3.0.0 (syscall-table hook mode): supercall root, modules, umount, extension subsystem
- **KPM fully enabled**: ShirkNeko kpimg embedded in the Image (`patched=true`, ABI v2) — load `.kpm` modules from the Manager
- CPU spoofing, umount path management, dynamic managers, version overrides
- Full X669C hardware support: FT8057 display/touch, AW32257/bq24158 charger, RT1711H USB-PD, audio amp, fingerprint, internal WiFi
- `CONFIG_KALLSYMS_ALL=y` (required by the driver resolver)

## Changelog
- **v4.19.325-b117** — full SukiSU-Nova v3.0.0 port to 4.19.325 (22 CI runs, every 4.19 API gap patched)
- Syscall-table hook mode; dispatcher alive via `CONFIG_KALLSYMS_ALL=y`
- KPM enabled via embedded kpimg — Manager shows KPM Supported and `.kpm` modules load
- SELinux rules ported to the <5.11 in-place path; `selinux_hide` stubbed (known limitation)
- Device-verified: normal boot, Manager Working, working `su`

## Install
Flash `AnyKernel3-X669C-SukiSU-Nova.zip` in OrangeFox/TWRP, reboot to System, then open SukiSU-Nova Manager — status must show **Working** and KPM **Supported**.
Alternative: `fastboot flash boot_a boot-X669C-SukiSU-Nova.img` (adjust to your active slot).

## Known issues
- Tested only on the stock ROM.
- SuSFS is not supported yet (Manager shows Unsupported) — a separate port is planned.
- `selinux_hide` is stubbed on this kernel (needs 5.11+ structures); root/sepolicy work normally.

## Bug reports
Open an Issue with your firmware fingerprint, Manager version, reproduction steps, and a Manager bugreport if possible.

## Sources
- Kernel base: `anoraktrend/android_kernel_tcl_boratf` donor (`lineage-24.0`)
- Root driver: [SukiSU-Nova v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova) (syscall-table hook mode)
- KPM/kpimg: [ShirkNeko/SukiSU_KernelPatch_patch](https://github.com/ShirkNeko/SukiSU_KernelPatch_patch) @ `1c5b6089`
- X669C hardware patches + build system: `InnovaTexProject/kernel-x669c-4.19` (branch `b86-sukisu`)

⚠️ **Disclaimer:** Tested only on the stock ROM. Use at your own risk. **Developer: ItsFariz(InnovaTex)**
