# Gaokun3

**English** · [简体中文](https://github.com/gaokun3/.github/blob/main/profile/README.zh-CN.md)

Native Linux and macOS support for the Huawei MateBook E Go 2023 (Gaokun3 / Qualcomm SC8280XP).

Supporting Ubuntu, Debian, Fedora and Arch Linux ARM with GNOME and KDE Plasma, as well as experimental macOS (UniXNU).

## Main projects

| Project | Description |
|---|---|
| [linux](https://github.com/gaokun3/linux) | Linux kernel and device support |
| [firmware](https://github.com/gaokun3/firmware) | Device firmware, provenance and DSP companion data |
| [packages](https://github.com/gaokun3/packages) | Native kernel, firmware, board support and userspace packages |
| [repo](https://github.com/gaokun3/repo) | APT, RPM and Pacman package repositories |
| [build](https://github.com/gaokun3/build) | Linux desktop image builder |
| [macos](https://github.com/gaokun3/macos) | Experimental macOS (UniXNU) support |

## Hardware support

| Project | Description |
|---|---|
| [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) | Camera support with Qualcomm hardware ISP |
| [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) | Camera pipeline configuration |
| [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | Goodix and FocalTech fingerprint sensor support |
| [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | Fingerprint service configuration |
| [Visor-BootManager](https://github.com/gaokun3/Visor-BootManager) | Optional graphical UEFI boot manager (`gaokun3-visor`, `systemd-boot` remains default) |

## Downloads

- [Linux desktop images](https://github.com/gaokun3/build/releases)
- [Native packages](https://github.com/gaokun3/packages/releases)

## Related projects

- [gaokun3-dev](https://github.com/gaokun3-dev) — Native Android support for the Huawei MateBook E Go 2023 (Gaokun3).

## Build & Release Workflow

Installed systems and new images use the same signed repository. You can update packages without rebuilding an image.

```mermaid
flowchart TD
    K["`linux
Kernel · Drivers`"] --> P["`packages
Native builds`"]
    F["`firmware
Firmware · DSP`"] --> P
    U["`libcamera
Camera driver`"] --> P
    H["`libfprint
Fingerprint`"] --> P
    B["`Board support
Audio/IIO/UKI`"] --> P

    P --> R["`Releases
DEB/RPM/Arch`"]
    R --> S["`repo
Signed indexes`"]
    S --> O["`Installed OS
Online updates`"]
    S --> I["`build
Image builder`"]

    I --> A["`Ubuntu
APT · DEB`"]
    I --> D["`Debian
APT · DEB`"]
    I --> E["`Fedora
DNF · RPM`"]
    I --> L["`Arch Linux ARM
Pacman`"]
    A --> T["`Desktops
GNOME · KDE`"]
    D --> T
    E --> T
    L --> T
    T --> V["`Image release
8 ARM64 builds`"]
```

The full package upgrade test uses one minimal image per distribution. To build all eight desktop images, select `all` for both `distro` and `desktop` in the [image workflow](https://github.com/gaokun3/build/actions/workflows/build-image.yml). Enable `publish_release` to publish them.

## Maintenance

See the [maintenance guide](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.md) for repository ownership, build order, upgrade tests and release checks. The [signed package repository](https://github.com/gaokun3/repo#readme) supplies the kernel, firmware, board support, optional EL2/KVM boot (`gaokun3-el2`), optional Visor boot manager (`gaokun3-visor`), optional Plymouth splash theme (`gaokun3-plymouth-theme`), `gaokun3-userspace` and sensor configuration to new images and installed systems. Check image compatibility before enabling it on an existing installation.

## Contributing

Contributions are welcome across the organization—including kernel and driver work, packaging and distro maintenance, image builds, experimental macOS (UniXNU) support, hardware testing, and documentation. See the [contributing guide](https://github.com/gaokun3/.github/blob/main/CONTRIBUTING.md) for general guidelines.

- **One-off changes & bug reports**: Open an issue or pull request directly in the relevant repository.
- **Join as a maintainer**: If you would like to join the `gaokun3` organization and help maintain projects long-term, simply [open an issue here](https://github.com/gaokun3/.github/issues/new?title=Join%20Gaokun3) introducing yourself and the areas you are interested in.
