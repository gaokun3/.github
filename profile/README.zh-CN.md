# Gaokun3

[English](https://github.com/gaokun3/.github/blob/main/profile/README.md) · **简体中文**

华为 MateBook E Go 2023（Gaokun3，Qualcomm SC8280XP）的原生 Linux 与 macOS 支持。

支持 Ubuntu、Debian、Fedora 和 Arch Linux ARM（GNOME 与 KDE Plasma 桌面），以及实验性 macOS（UniXNU）。

## 主要项目

| 项目 | 用途 |
| --- | --- |
| [linux](https://github.com/gaokun3/linux) | Linux 内核与设备支持 |
| [firmware](https://github.com/gaokun3/firmware/blob/main/README.zh-CN.md) | 固件快照、来源说明与 DSP 配套数据 |
| [packages](https://github.com/gaokun3/packages/blob/main/README.zh-CN.md) | 内核、固件、板级支持和用户态原生软件包 |
| [repo](https://github.com/gaokun3/repo/blob/main/README.zh-CN.md) | APT、RPM 与 Pacman 签名软件源 |
| [build](https://github.com/gaokun3/build/blob/main/README.zh-CN.md) | Linux 桌面镜像构建 |
| [macos](https://github.com/gaokun3/macos) | 实验性 macOS（UniXNU）支持 |

## 硬件支持

| 项目 | 用途 |
| --- | --- |
| [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) | 高通硬件 ISP 相机管线 |
| [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) | 相机管线选择 |
| [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | 汇顶与敦泰指纹传感器支持 |
| [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | 指纹服务配置 |
| [Visor-BootManager](https://github.com/gaokun3/Visor-BootManager) | 可选图形 UEFI 引导器（`gaokun3-visor`，默认仍为 `systemd-boot`） |

## 下载

- [Linux 桌面镜像](https://github.com/gaokun3/build/releases)
- [原生软件包](https://github.com/gaokun3/packages/releases)

## 相关项目

- [gaokun3-dev](https://github.com/gaokun3-dev) — 华为 MateBook E Go 2023（Gaokun3）原生 Android 支持项目。

## 构建与发布流程

已安装系统和新镜像共用同一个签名软件源。更新软件包时，无需重新构建镜像。

```mermaid
flowchart TD
    K["`linux
内核与设备驱动`"] --> P["`packages
构建原生软件包`"]
    F["`firmware
固件和 DSP`"] --> P
    U["`libcamera
相机驱动`"] --> P
    H["`libfprint
指纹识别`"] --> P
    B["`板级支持
音频/传感器/UKI`"] --> P

    P --> R["`软件包发布
DEB/RPM/Arch`"]
    R --> S["`repo
签名软件源`"]
    S --> O["`已安装系统
在线升级`"]
    S --> I["`build
构建系统镜像`"]

    I --> A["`Ubuntu
APT · DEB`"]
    I --> D["`Debian
APT · DEB`"]
    I --> E["`Fedora
DNF · RPM`"]
    I --> L["`Arch Linux ARM
Pacman`"]
    A --> T["`桌面环境
GNOME · KDE`"]
    D --> T
    E --> T
    L --> T
    T --> V["`镜像发布
ARM64 镜像 × 8`"]
```

完整升级测试使用 4 个最小化镜像，每个发行版一个。要构建全部 8 个桌面镜像，在[镜像工作流](https://github.com/gaokun3/build/actions/workflows/build-image.yml)中将 `distro` 和 `desktop` 均选为 `all`。需要发布时再勾选 `publish_release`。

## 维护

[维护指南](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.zh-CN.md)介绍了各仓库分工、构建顺序、升级测试和发布检查。[签名软件源](https://github.com/gaokun3/repo/blob/main/README.zh-CN.md)为新镜像和已安装系统提供内核、固件、板级支持、可选 EL2/KVM 引导（`gaokun3-el2`）、可选 Visor 图形引导器（`gaokun3-visor`）、可选 Plymouth 开关机动画（`gaokun3-plymouth-theme`）、`gaokun3-userspace` 及传感器配置。旧系统启用软件源前，请先确认镜像兼容性。

## 参与贡献

欢迎参与 Gaokun3 组织的开发与维护，包括内核与硬件驱动、软件包与多发行版维护、镜像与 CI、实验性 macOS（UniXNU）适配、实机测试以及文档完善。贡献规范可参考[贡献指南](https://github.com/gaokun3/.github/blob/main/CONTRIBUTING.zh-CN.md)。

- **提交改动或反馈问题**：直接在对应仓库提交 PR 或 Issue 即可。
- **加入组织共同维护**：如果你想加入 `gaokun3` 组织参与长期维护，只需要在[这里提一个 Issue](https://github.com/gaokun3/.github/issues/new?title=%E7%94%B3%E8%AF%B7%E5%8A%A0%E5%85%A5%20Gaokun3%20%E7%BB%84%E7%BB%87)，简单说明来意和感兴趣的方向即可。
