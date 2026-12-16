# 🌸 SukiSU-Nova Kernel — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Custom kernel Linux 4.19.325 LTS + **SukiSU-Nova v3.0.0** (termasuk **KPM** dengan kpimg KernelPatch) untuk **Infinix HOT 30i (X669C)**.
> Dibangun dan diuji di ROM stok Android 12.

---

## 🇮🇩 Bahasa Indonesia

### 📱 Perangkat yang didukung
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Firmware yang diuji | ROM stok Android 12 (`SP1A.210812.016/250122V1402`, XOS 12) |
| Kernel base | Linux 4.19.325 LTS (CIP SLTS v4.19-st20) |

### 📥 Unduhan (tab Releases)
| File | Fungsi |
|---|---|
| `AnyKernel3-X669C-SukiSU-Nova.zip` | **Flash utama**: installer AK3 via OrangeFox/TWRP (banner + device check + slot A/B aman) |
| `boot-X669C-SukiSU-Nova.img` | Boot image untuk fastboot flash ke slot aktif |
| `boot-X669C-SukiSU-Nova-OrangeFox.img` | Kombinasi: kernel ini (sudah termasuk KPM/kpimg) + ramdisk OrangeFox R12.0 |
| `boot-X669C-SukiSU-Nova-TWRP.img` | Kombinasi: kernel ini (sudah termasuk KPM/kpimg) + ramdisk TWRP 12.1 |
| `X669C-SukiSU-Nova.config` | Config kernel persis build ini |

### 📱 Manager yang cocok
Kernel ini butuh **SukiSU-Nova Manager v3.0.0** yang cocok persis dengan drivernya:
👉 [Download SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v3.0.0/SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk)
Manager KernelSU lama/KSUNext tidak kompatibel dengan protokol supercall v3.

### ✨ Fitur
- SukiSU-Nova v3.0.0 built-in: root via supercall, module system, umount, extension subsystem
- **KPM aktif penuh**: kpimg dari fork ShirkNeko/SukiSU_KernelPatch_patch sudah tertanam di Image (`patched=true`, ABI v2) — load module `.kpm` dari Manager
- CPU identity spoofing, umount path management, dynamic managers, version overrides
- Driver hardware lengkap X669C: display FT8057, sentuh, charger AW32257/bq24158, USB-PD RT1711H, audio amp, fingerprint, WiFi internal
- `CONFIG_KALLSYMS_ALL=y` (dibutuhkan resolver driver untuk menemukan `sys_call_table`)
- Installer AK3 dengan device check X669C + deteksi slot A/B aktif

### ⚠️ Status pengujian & bug yang diketahui
- **Diuji hanya di ROM stok Android 12.** Di custom ROM/GKI lain belum diuji.
- **SuSFS belum didukung kernel ini** (Manager menampilkan Unsupported) — porting SusFS direncanakan sebagai build terpisah.
- Fitur `selinux_hide` di-stub di kernel ini karena bergantung pada struktur `selinux_policy` (kernel 5.11+); root dan sepolicy tetap berfungsi penuh.
- Module kamera RAW membutuhkan langkah bind-mount metastore tambahan — di luar cakupan kernel ini.
- Boot image kombinasi memakai ramdisk recovery asli; repo recovery mandiri tetap memakai stok kernel di dalamnya.

### 🔧 Cara flash
1. Download ZIP AK3 dari tab Releases, taruh di HP.
2. Boot ke OrangeFox/TWRP, install ZIP tersebut. Installer akan mencetak slot aktif dan menolak bila target partisi tidak cocok.
3. Reboot System, lalu buka SukiSU-Nova Manager — status harus **Working**, dan KPM harus terbaca **Supported** di halaman Extension features.
Alternatif: `fastboot flash boot_a boot-X669C-SukiSU-Nova.img` (sesuaikan slot aktif `_a`/`_b`).

### 🐞 Lapor bug
Buka **Issues** di repo ini. Sertakan: fingerprint firmware, versi Manager, langkah reproduksi, dan bugreport dari Manager bila bisa.

### 📚 Sumber kode
- Kernel base: donor `anoraktrend/android_kernel_tcl_boratf` branch `lineage-24.0`
- Root driver: [SukiSU-Nova v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova) (mode syscall-table hook)
- KPM/kpimg: fork [ShirkNeko/SukiSU_KernelPatch_patch](https://github.com/ShirkNeko/SukiSU_KernelPatch_patch) commit `1c5b6089`
- Semua patch hardware X669C + build system: repo `InnovaTexProject/kernel-x669c-4.19` branch `b86-sukisu`

---

## 🇬🇧 English

### 📱 Supported device
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Tested firmware | Stock Android 12 ROM (`SP1A.210812.016/250122V1402`, XOS 12) |
| Kernel base | Linux 4.19.325 LTS (CIP SLTS v4.19-st20) |

### 📥 Downloads (Releases tab)
| File | Purpose |
|---|---|
| `AnyKernel3-X669C-SukiSU-Nova.zip` | **Main flash**: AK3 installer via OrangeFox/TWRP (banner + device check + safe A/B slot handling) |
| `boot-X669C-SukiSU-Nova.img` | Boot image for fastboot flashing to the active slot |
| `boot-X669C-SukiSU-Nova-OrangeFox.img` | Combo: this kernel (KPM/kpimg included) + OrangeFox R12.0 ramdisk |
| `boot-X669C-SukiSU-Nova-TWRP.img` | Combo: this kernel (KPM/kpimg included) + TWRP 12.1 ramdisk |
| `X669C-SukiSU-Nova.config` | Exact kernel config of this build |

### 📱 Matching Manager
This kernel needs the exact matching **SukiSU-Nova Manager v3.0.0**:
👉 [Download SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk](https://github.com/SukiSU-Nova/SukiSU-Nova/releases/download/v3.0.0/SukiSU_Nova_v3.0.0_35000-arm64-v8a-release.apk)
Legacy KernelSU/KSUNext managers are not compatible with the v3 supercall protocol.

### ✨ Features
- Built-in SukiSU-Nova v3.0.0: supercall root, module system, umount, extension subsystem
- **Full KPM support**: kpimg from the ShirkNeko/SukiSU_KernelPatch_patch fork is embedded in the Image (`patched=true`, ABI v2) — load `.kpm` modules from the Manager
- CPU identity spoofing, umount path management, dynamic managers, version overrides
- Full X669C hardware support: FT8057 display, touch, AW32257/bq24158 charger, RT1711H USB-PD, audio amp, fingerprint, internal WiFi
- `CONFIG_KALLSYMS_ALL=y` (needed by the driver resolver to find `sys_call_table`)
- AK3 installer with X669C device check + active A/B slot detection

### ⚠️ Test status & known bugs
- **Tested only on the stock Android 12 ROM.** Not tested on other custom ROMs/GKIs.
- **SuSFS is not supported by this kernel yet** (Manager shows Unsupported) — a SusFS port is planned as a separate build.
- The `selinux_hide` feature is stubbed on this kernel because it depends on the `selinux_policy` structure (kernel 5.11+); root and sepolicy still work fully.
- The RAW camera module needs an extra metastore bind-mount step — outside this kernel's scope.
- Combo boot images reuse the original recovery ramdisks; standalone recovery repos keep the stock kernel inside recovery.

### 🔧 Flashing
1. Download the AK3 ZIP from the Releases tab and put it on the phone.
2. Boot into OrangeFox/TWRP and install the ZIP. The installer prints the active slot and refuses mismatched targets.
3. Reboot to System, then open SukiSU-Nova Manager — status must show **Working**, and KPM must read **Supported** on the Extension features page.
Alternative: `fastboot flash boot_a boot-X669C-SukiSU-Nova.img` (adjust to your active slot `_a`/`_b`).

### 📚 Sources
- Kernel base: `anoraktrend/android_kernel_tcl_boratf` donor, branch `lineage-24.0`
- Root driver: [SukiSU-Nova v3.0.0](https://github.com/SukiSU-Nova/SukiSU-Nova) (syscall-table hook mode)
- KPM/kpimg: [ShirkNeko/SukiSU_KernelPatch_patch](https://github.com/ShirkNeko/SukiSU_KernelPatch_patch) fork commit `1c5b6089`
- All X669C hardware patches + build system: repo `InnovaTexProject/kernel-x669c-4.19` branch `b86-sukisu`

### 📝 Changelog
- **v4.19.325-b117**: porting penuh SukiSU-Nova v3.0.0 ke 4.19.325; syscall-table hook + `KALLSYMS_ALL`; KPM aktif via kpimg tertanam (`patched=true`); SELinux in-place <5.11; terverifikasi Manager Working + `su` jalan.

---

⚠️ **Disclaimer:** Hanya diuji di ROM stok. Gunakan dengan risiko sendiri. **Developer: ItsFariz(InnovaTex)**
