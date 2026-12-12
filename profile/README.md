# Gaokun3

**English** · [简体中文](https://github.com/gaokun3/.github/blob/main/profile/README.zh-CN.md)

Native Linux support for the Huawei MateBook E Go 2023 (Gaokun3 / Qualcomm SC8280XP).

Supporting Ubuntu, Debian, Fedora and Arch Linux ARM with GNOME and KDE Plasma.

## Main projects

| Project | Description |
|---|---|
| [linux](https://github.com/gaokun3/linux) | Linux kernel and device support |
| [firmware](https://github.com/gaokun3/firmware) | Device firmware, provenance and DSP companion data |
| [packages](https://github.com/gaokun3/packages) | Native kernel, firmware, board support and userspace packages |
| [repo](https://github.com/gaokun3/repo) | APT, RPM and Pacman package repositories |
| [build](https://github.com/gaokun3/build) | Linux desktop image builder |

## Hardware support

| Project | Description |
|---|---|
| [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) | Camera support with Qualcomm hardware ISP |
| [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) | Camera pipeline configuration |
| [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | Goodix fingerprint sensor support |
| [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | Fingerprint service configuration |

## Downloads

- [Linux desktop images](https://github.com/gaokun3/build/releases)
- [Native packages](https://github.com/gaokun3/packages/releases)

## Maintenance

See the [maintenance guide](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.md) for repository ownership, build order, upgrade tests and release checks. The [signed package repository](https://github.com/gaokun3/repo#readme) supplies the kernel, firmware, board support, `gaokun3-userspace` and sensor configuration to new images and installed systems. Check image compatibility before enabling it on an existing installation.
