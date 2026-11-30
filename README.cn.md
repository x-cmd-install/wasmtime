# wasmtime

[English version](./README.md)

A lightweight WebAssembly runtime that is fast, secure, and standards-compliant

[![x-cmd/install — wasmtime Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/wasmtime.svg?lang=zh)](https://x-cmd.com/install/wasmtime)

## 安装

```sh
x install wasmtime
```

## 代码洞察

合计: **803,330** 行代码（覆盖前 5 种语言、共 **5610** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Rust | 643,189 | 39,181 | 69,372 | 2153 |
| WebAssembly | 124,947 | 143,651 | 11,973 | 3223 |
| Toml | 11,090 | 433 | 1,921 | 109 |
| CppHeader | 6,063 | 2,498 | 1,699 | 64 |
| Cpp | 5,319 | 311 | 990 | 61 |

## OpenSSF Scorecard 评分

总评分: **7.2 / 10**

评分最低的几项:

- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **SAST** (0/10) — SAST tool is not run on all commits -- score normalized to 0

## 源代码

- **上游仓库**: <https://github.com/bytecodealliance/wasmtime>
- **官网**: <https://wasmtime.dev/>
- **许可证**: Apache-2.0

## 发布

- **最新版本**: `dev` (2026-11-20)
- **最近提交**: 2026-11-29
- **Release 含资产**: 39 个

## 流行度

- **Star**: 18,914 · **Fork**: 1,957 · **开放 issue**: 3,876 · **贡献者**: 796

## 累计统计

- **发布数**: 242 · **已合并 PR**: 10545 · **开放 PR**: 100 · **已关闭 issue**: 3098 · **开放 issue**: 778 · **提交数**: 17835

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-10-31 | 10 | 223 | 29 | 46 | 49 | 159 |
| last60d | 2026-10-01 | 25 | 650 | 48 | 155 | 71 | 519 |
| 90d | 2026-09-01 | 32 | 788 | 51 | 193 | 78 | 699 |
| last180d | 2026-06-03 | 55 | 1293 | 58 | 316 | 112 | 1136 |
| 360d | 2025-12-05 | 87 | 2314 | 70 | 546 | 172 | 2134 |
| last720d | 2024-12-10 | 99 | 4012 | 74 | 974 | 285 | 3655 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [isle-veri-cache.tar.gz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/isle-veri-cache.tar.gz) | 4.3 MiB | `native/unknown` |
| [wasi_snapshot_preview1.command.wasm](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasi_snapshot_preview1.command.wasm) | 50.6 KiB | `other` |
| [wasi_snapshot_preview1.proxy.wasm](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasi_snapshot_preview1.proxy.wasm) | 16.7 KiB | `other` |
| [wasi_snapshot_preview1.reactor.wasm](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasi_snapshot_preview1.reactor.wasm) | 50.4 KiB | `other` |
| [wasmtime-platform.h](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-platform.h) | 11.8 KiB | `other` |
| [wasmtime-v51.0.0-aarch64-android-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-android-c-api.tar.xz) | 12.2 MiB | `other` |
| [wasmtime-v51.0.0-aarch64-android.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-android.tar.xz) | 9.5 MiB | `other` |
| [wasmtime-v51.0.0-aarch64-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-linux-c-api.tar.xz) | 12.8 MiB | `native/linux/arm64` |
| [wasmtime-v51.0.0-aarch64-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-linux.tar.xz) | 10.6 MiB | `native/linux/arm64` |
| [wasmtime-v51.0.0-aarch64-macos-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-macos-c-api.tar.xz) | 11.6 MiB | `native/darwin/arm64` |
| [wasmtime-v51.0.0-aarch64-macos.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-macos.tar.xz) | 8.5 MiB | `native/darwin/arm64` |
| [wasmtime-v51.0.0-aarch64-musl-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-musl-c-api.tar.xz) | 12.5 MiB | `other` |
| [wasmtime-v51.0.0-aarch64-musl.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-musl.tar.xz) | 9.9 MiB | `other` |
| [wasmtime-v51.0.0-aarch64-windows-c-api.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-windows-c-api.zip) | 23.9 MiB | `native/win/arm64` |
| [wasmtime-v51.0.0-aarch64-windows.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-aarch64-windows.zip) | 11.0 MiB | `native/win/arm64` |
| [wasmtime-v51.0.0-armv7-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-armv7-linux-c-api.tar.xz) | 12.6 MiB | `native/linux/arm` |
| [wasmtime-v51.0.0-armv7-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-armv7-linux.tar.xz) | 9.9 MiB | `native/linux/arm` |
| [wasmtime-v51.0.0-i686-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-i686-linux-c-api.tar.xz) | 14.3 MiB | `native/linux/x86` |
| [wasmtime-v51.0.0-i686-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-i686-linux.tar.xz) | 10.9 MiB | `native/linux/x86` |
| [wasmtime-v51.0.0-i686-windows-c-api.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-i686-windows-c-api.zip) | 22.9 MiB | `native/win/x64` |
| [wasmtime-v51.0.0-i686-windows.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-i686-windows.zip) | 11.3 MiB | `native/win/x64` |
| [wasmtime-v51.0.0-riscv64gc-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-riscv64gc-linux-c-api.tar.xz) | 15.3 MiB | `native/linux/riscv64` |
| [wasmtime-v51.0.0-riscv64gc-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-riscv64gc-linux.tar.xz) | 11.2 MiB | `native/linux/riscv64` |
| [wasmtime-v51.0.0-s390x-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-s390x-linux-c-api.tar.xz) | 12.9 MiB | `other` |
| [wasmtime-v51.0.0-s390x-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-s390x-linux.tar.xz) | 10.1 MiB | `other` |
| [wasmtime-v51.0.0-src.tar.gz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-src.tar.gz) | 194.0 MiB | `native/unknown` |
| [wasmtime-v51.0.0-x86_64-android-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-android-c-api.tar.xz) | 14.0 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-android.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-android.tar.xz) | 10.3 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-linux-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-linux-c-api.tar.xz) | 15.2 MiB | `native/linux/x64` |
| [wasmtime-v51.0.0-x86_64-linux.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-linux.tar.xz) | 11.4 MiB | `native/linux/x64` |
| [wasmtime-v51.0.0-x86_64-macos-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-macos-c-api.tar.xz) | 13.4 MiB | `native/darwin/x64` |
| [wasmtime-v51.0.0-x86_64-macos.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-macos.tar.xz) | 9.7 MiB | `native/darwin/x64` |
| [wasmtime-v51.0.0-x86_64-mingw-c-api.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-mingw-c-api.zip) | 28.1 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-mingw.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-mingw.zip) | 19.9 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-musl-c-api.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-musl-c-api.tar.xz) | 14.5 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-musl.tar.xz](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-musl.tar.xz) | 11.0 MiB | `other` |
| [wasmtime-v51.0.0-x86_64-windows-c-api.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-windows-c-api.zip) | 25.9 MiB | `native/win/x64` |
| [wasmtime-v51.0.0-x86_64-windows.msi](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-windows.msi) | 12.5 MiB | `native/win/x64` |
| [wasmtime-v51.0.0-x86_64-windows.zip](https://github.com/bytecodealliance/wasmtime/releases/download/v51.0.0/wasmtime-v51.0.0-x86_64-windows.zip) | 12.0 MiB | `native/win/x64` |

## 发行版状态

在 [repology.org](https://repology.org/project/wasmtime) 上共有 **69** 个发行版报告此项目。**17** 个 ✅ 已是最新上游版本，**38** 个 ⚠️ 使用旧版本。

| 发行版 | 版本 | 状态 |
|--------|------|------|
| Debian unstable | `36.0.23` | ⚠️ outdated |
| Debian 13 | `26.0.1` | ⚠️ outdated |
| Ubuntu 26.04 LTS | `36.0.5` | ⚠️ outdated |
| Ubuntu 24.04 LTS | `16.0.0` | ⚠️ outdated |
| Arch | `51.0.0` | ✅ latest |
| Homebrew | `51.0.0` | ✅ latest |
| Nix unstable | `51.0.0` | ✅ latest |
| Void | `0.25.0` | ⚠️ outdated |
| Alpine edge | `50.0.1` | ⚠️ outdated |

## 改进这些数据

wasmtime 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `wasmtime` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/wasmtime.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261130.yml` · 2026-11-30T08:35:08Z._
