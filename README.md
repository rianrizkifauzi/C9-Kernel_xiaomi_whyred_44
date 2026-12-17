# C9 Kernel Builder · Xiaomi Whyred (4.4)

[![Build C9 Kernel KSUN](https://github.com/rianrizkifauzi/C9-Kernel_xiaomi_whyred_44/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/rianrizkifauzi/C9-Kernel_xiaomi_whyred_44/actions/workflows/build.yml)

Automated GitHub Actions builder untuk **C9 Custom Kernel** — Linux 4.4.x untuk **Xiaomi Whyred** (Redmi Note 5 Pro / SDM636) dengan KernelSU-Next `legacy` terbaru (kompatibel dengan **KernelSU-Next Manager v3.4.2+ / latest**).

> **Releases:** [C9-Kernel_releases](https://github.com/rianrizkifauzi/C9-Kernel_releases)
> **Changelog:** [CHANGELOG.md](CHANGELOG.md)

---

## Specs

| Field | Value |
|---|---|
| Codename | `Genesis` |
| Version | `R2.0` |
| Device | Xiaomi Whyred (Redmi Note 5 Pro) |
| SoC | Qualcomm SDM636 |
| Kernel | Linux 4.4.302 (CIP-LTS) |
| Base source | [user-why-red/android_kernel_xiaomi_sdm660_44](https://github.com/user-why-red/android_kernel_xiaomi_sdm660_44) `android-4.4-stable` |
| Toolchain | [Proton Clang](https://github.com/kdrag0n/proton-clang) + GNU ld |
| Root | [KernelSU-Next/KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) (`legacy` branch) |
| KSU_VERSION | Auto (`30000 + commits + 289`, min floor `33355` for v3.4.2+) |
| UAPI | Native UAPI v6 (`GET_INFO` + `GET_INFO_LEGACY` fallback) |
| Hooks | Minimal syscall hooks by [backslashxx / JackA1ltman](assets/syscall_hook_patches.sh) |

---

## Hook & Compat Integration

- **Minimal syscall hooks** (`assets/syscall_hook_patches.sh`): `fs/exec.c`, `fs/open.c`, `fs/read_write.c`, `fs/stat.c`, `kernel/reboot.c`, `drivers/input/input.c`, `security/selinux/hooks.c`, `security/selinux/ss/services.c`, dan `include/linux/seccomp.h` (`filter_count`).
- **`path_umount` backport** (`fs/namespace.c` + `fs/internal.h`) diinjeksi sebelum kompilasi.
- **4.4 Compatibility layer**: `compiler_types.h -> compiler.h`, `ksu_compat_poll.h`, `sched/* -> linux/sched.h`, `ksu_compat44.h` (`ALIGN_DOWN`, `in_compat_syscall`, `array_size`, `struct_size`, `__nocfi`), `asm/set_memory.h` stub, SELinux compat (`selinux_kernel_status_page()` / `selinux_initialized`), dan `selinux_hide` stub untuk kernel `< 4.19`.
- **Boot-time SELinux rules**: NetworkStack, WiFi/Camera HAL, dan Zygisk Next sepolicy diinjeksi ke `apply_kernelsu_rules_fn`.

---

## Trigger build

### From GitHub UI

1. Buka tab **[Actions](../../actions/workflows/build.yml)**
2. Klik **Run workflow**
3. Default sudah siap untuk whyred + KernelSU-Next Manager latest — tinggal klik **Run workflow**
4. Tunggu ~10–12 menit
5. Download flashable `.zip` dari job artifact (`C9-Kernel-whyred-KSUN-<run_number>`)

### Customize build

| Input | Default | Description |
|---|---|---|
| `kernel_repo` | `user-why-red/android_kernel_xiaomi_sdm660_44` | Source kernel repo |
| `kernel_branch` | `android-4.4-stable` | Branch name |
| `kernel_commit` | `e0183e3c` | Pin commit (atau `head` untuk latest) |
| `defconfig` | `auto` | Defconfig (autodetect whyred) |
| `ksun_repo` | `KernelSU-Next/KernelSU-Next` | KSU implementation |
| `ksun_branch` | `legacy` | KSU branch |
| `hook_strategy` | `backslashxx` | Hook injection method |
| `include_fbe_ksud` | `false` | Optional `/system/bin/ksud` + `ksud.rc` FBE fix |
| `enable_susfs` | `false` | Enable SUSFS patches |
| `kernel_codename` | `Genesis` | San-style codename branding |
| `kernel_relver` | `R2.0` | San-style release version |

---

## Credits

- **San-Kernel** ([user-why-red](https://github.com/user-why-red)) — base kernel source
- **KernelSU-Next** ([upstream](https://github.com/KernelSU-Next/KernelSU-Next))
- **backslashxx & JackA1ltman** — minimal syscall hooks & `path_umount` backport
- **Dr-TSNG / 5ec1cff** ([ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext))
- **kdrag0n** ([proton-clang](https://github.com/kdrag0n/proton-clang))
- **AnyKernel3** ([osm0sis](https://github.com/osm0sis/AnyKernel3))

Built by **JorianPonomaref**.
