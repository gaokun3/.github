# Gaokun3

[English](https://github.com/gaokun3/.github/blob/main/profile/README.md) · **简体中文**

华为 MateBook E Go 2023（高锟 3，Qualcomm SC8280XP）的原生 Linux 支持。

支持 Ubuntu、Debian、Fedora 和 Arch Linux ARM，提供 GNOME 与 KDE Plasma 两种桌面。

## 主要项目

| 项目 | 用途 |
| --- | --- |
| [linux](https://github.com/gaokun3/linux) | Linux 内核与设备支持 |
| [firmware](https://github.com/gaokun3/firmware/blob/main/README.zh-CN.md) | 固件快照、来源说明与 DSP 配套数据 |
| [packages](https://github.com/gaokun3/packages/blob/main/README.zh-CN.md) | 内核、固件、板级支持和用户态原生软件包 |
| [repo](https://github.com/gaokun3/repo/blob/main/README.zh-CN.md) | APT、RPM 与 Pacman 签名软件源 |
| [build](https://github.com/gaokun3/build/blob/main/README.zh-CN.md) | Linux 桌面镜像构建 |

## 硬件支持

| 项目 | 用途 |
| --- | --- |
| [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) | 高通硬件 ISP 相机管线 |
| [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) | 相机管线选择 |
| [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | 汇顶指纹传感器支持 |
| [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | 指纹服务配置 |

## 下载

- [Linux 桌面镜像](https://github.com/gaokun3/build/releases)
- [原生软件包](https://github.com/gaokun3/packages/releases)

## 维护

[维护指南](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.zh-CN.md)介绍了各仓库分工、构建顺序、升级测试和发布检查。[签名软件源](https://github.com/gaokun3/repo/blob/main/README.zh-CN.md)为新镜像和已安装系统提供内核、固件、板级支持、`gaokun3-userspace` 及传感器配置。旧系统启用软件源前，请先确认镜像兼容性。
