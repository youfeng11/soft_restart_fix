# Soft Reboot PID Fix

[![KernelSU](https://img.shields.io/badge/KernelSU-Module-brightgreen.svg)](https://kernelsu.org/)
[![Build and Release](https://github.com/youfeng11/soft_restart_fix/actions/workflows/build.yml/badge.svg)](https://github.com/youfeng11/soft_restart_fix/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**Language:** English | [简体中文](README.md#简体中文)

A PID wraparound module for Android KernelSU. Before a soft reboot it tries to bring the PIDs allocated afterwards down to a lower range. The core is written in Rust and supports ARM64, ARM32, x86_64 and x86.

## Installation

1. Download `soft_restart_fix.zip` from [Releases](https://github.com/youfeng11/soft_restart_fix/releases).
2. In KernelSU Manager, open the Modules page and install it from local storage.
3. If the manager asks for a reboot, reboot the device first, then use KernelSU's soft reboot feature.
4. After the soft reboot, check the module description and the log.

Requires a KernelSU build that supports the `emulated-soft-reboot.sh` hook. Running `setprop ctl.restart zygote` directly does not invoke this module.

## Checking the result

| Status | Meaning |
| --- | --- |
| `[⚠️ Inactive / 未生效]` | No execution result has been written yet |
| `[✅ Active / 已生效]` | The current PID is already low, or the fast path detected a wraparound |
| `[✅ Active (Fallback) / 已生效 (备用方案)]` | The fallback path detected a PID drop |
| `[❌ Error / 错误]` | The wraparound failed |
| `[❌ Error: Module Files Missing / 错误，模块文件缺失]` | The executable core was not found |

The status reflects the most recent run only. It does not guarantee the final PID of critical processes or the detection result of any specific app. The log is located at:

```text
/data/adb/modules/soft_restart_fix/pid_wrap.log
```

## How it works

The module first shrinks `pid_max` temporarily and triggers PID wraparound by creating child processes that exit immediately, then restores the original value. If the fast path is unavailable, it falls back to looping child processes until the wraparound happens naturally. The tool skips the operation entirely when its own PID is below `1280`.

## Logging and localization

The module description, the installer log and `pid_wrap.log` are bilingual with English first, and the status tag carries both languages.

## Building from source

Install a Rust toolchain (with rustup) and the Android NDK, then run the following in the project directory.

**Windows (PowerShell 5.1 or later):**

```powershell
.\build.ps1

# Or pass the NDK path explicitly
.\build.ps1 -NdkPath "D:\SDK\ndk\26.1.10909125"
```

**Linux / macOS (Bash plus Python 3 or `zip`):**

```bash
./build.sh

# Or pass the NDK path explicitly
./build.sh /path/to/android-ndk
```

The scripts compile all four architectures and produce `soft_restart_fix.zip` in the project root. CI uses Ubuntu and NDK r26b.

## License

This project is licensed under the [Apache License 2.0](LICENSE).
