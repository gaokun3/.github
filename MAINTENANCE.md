# Maintaining Gaokun3 Linux

**English** · [简体中文](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.zh-CN.md)

Identify the component that owns a change before selecting builds. Check the owning project's configuration and published assets for versions. Building packages, publishing them, deploying the update repository and releasing images are separate operations.

## Project ownership

| Change | Source | Downstream |
| --- | --- | --- |
| Kernel, drivers, DTS and defconfig | Reviewed commit in [linux](https://github.com/gaokun3/linux) | `KERNEL_COMMIT` in [platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) |
| Alternative kernel branches | [kernel](https://github.com/gaokun3/kernel) | Assess changes individually and port relevant work to the packaged baseline |
| Firmware and DSP data | [firmware](https://github.com/gaokun3/firmware) | Keep notices and checksums, update the firmware version and `FIRMWARE_COMMIT` |
| Audio, Bluetooth, board settings and UKI hooks | `board` and `uki` under [packages/platform](https://github.com/gaokun3/packages/tree/main/platform) | Independent gaokun3-support package |
| Camera and fingerprint drivers | [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) and [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | Userspace recipes in [packages](https://github.com/gaokun3/packages) |
| Camera selection and fingerprint service settings | [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) and [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | Sync the matching files under platform/board for the support package |
| Sensor data and rules | [files/gaokun3-sensors](https://github.com/gaokun3/packages/tree/main/files/gaokun3-sensors) | Standalone sensors-config release |
| APT, RPM and Pacman indexes and signatures | [repo](https://github.com/gaokun3/repo) | Platform updates for installed systems |
| Desktop lists, first boot, disk layout and images | [build](https://github.com/gaokun3/build) | New images, checksums and manifests |

[repo/releases.env](https://github.com/gaokun3/repo/blob/main/releases.env) selects online platform versions. [build/build.env](https://github.com/gaokun3/build/blob/main/build.env) selects the initial versions in new images. Update these independently. The root filesystem receives userspace packages and sensor configuration from their own releases.

## Kernel, firmware or board support

1. Update the source and `packages/platform/versions.env`. For a new build of the same kernel version, increase `KERNEL_REVISION`. Firmware and support have independent versions and revisions. Check that all three package managers recognize the new version as an upgrade.
2. Run [Build Gaokun3 platform packages](https://github.com/gaokun3/packages/actions/workflows/platform-packages.yml) manually. Select `kernel`, `firmware`, `support` or `data` (firmware and support) for a limited build. For complete validation choose `all` and enable `image_smoke`. One ARM64 kernel build supplies the image, modules, DTB and optional headers for DEB, RPM and Arch packages.
3. For full tests, pin `IMAGE_BUILDER_COMMIT` to a build checkout with matching kernel release, firmware version and support version. A test branch can carry new versions before release. CI sets the two source commits from `platform/versions.env` in its temporary checkout. `PLATFORM_PACKAGES_DIR` provides candidate artifacts while retaining source and version checks. Update release tags and hashes on build/main after publication.
4. Check installation, upgrade and removal on all four GNOME images. Each disposable image checks its signed online source and reinstalls the tracking package when versions match. Separate test packages exercise kernel and firmware upgrades, firmware downgrade, failed generation and index cleanup. Check that the previous UKI and modules survive and headers remain optional. Verify actual boot on hardware. Never publish test fixtures.
5. Once publication is approved, put the successful run ID, its exact packages commit and the selected components in [platform/release.env](https://github.com/gaokun3/packages/blob/main/platform/release.env). Merging this change into main triggers [publication](https://github.com/gaokun3/packages/actions/workflows/platform-release.yml). A manual run on main reads the same file. Promote only normal artifacts. A full validation run can supply a kernel-only release. Never replace existing tags.
6. Verify the new release's `manifest.json` SHA256 and package list. Select the new version for online updates, new images or both. Updating installed systems does not require rebuilding every image.

For a firmware update, maintain VERSION and run `sha256sum --strict -c SHA256SUMS` separately in `firmware/` and `companion/`. Inspect symlink targets and provenance. The next build uses `FIRMWARE_REPO` and `FIRMWARE_COMMIT` from packages. For source-only migrations, compare Git tree hashes. Retain historical source references for existing releases.

See the [platform package guide](https://github.com/gaokun3/packages/blob/main/platform/README.md).

## Userspace and sensors

- Check [packages.env](https://github.com/gaokun3/packages/blob/main/packages.env), `scripts/build-deb.sh`, `rpm/*.spec` and `arch/*/PKGBUILD` for source pins, versions, extraction paths and dependencies. Increment native package revisions. Test camera changes with PipeWire, libssc with iio-sensor-proxy and libfprint with the kernel and fprintd.
- The [userspace workflow](https://github.com/gaokun3/packages/actions/workflows/build-packages.yml) builds four artifacts on matching main pushes or manual runs with an empty `release_tag`. Supplying a new tag rebuilds and publishes the four archives. Use the published checksums in build.env and rebuild the root filesystem.
- For a sensor-only update, validate all three package formats first. Merging `files/gaokun3-sensors/VERSION` into main triggers the [sensor release](https://github.com/gaokun3/packages/actions/workflows/sensors-config.yml). Running it manually on main also attempts publication. Update the sensor version and three checksums in build.env. Ubuntu and Debian share the DEB.
- For kernel interface changes, test the new kernel with released clients first. Then test the new combination, rollback and on-device behavior. Retain compatibility while older clients remain in use. Board configuration changes alone follow the support package process.

## Update repository

1. In repo/releases.env change only the affected tags and manifest SHA256 values. The source currently supplies kernel, firmware and support packages, including optional headers.
2. The [repository workflow](https://github.com/gaokun3/repo/actions/workflows/publish.yml) checks candidate indexes with a disposable key on matching main pushes or manual runs with `publish` disabled. The separate `check.sh` step tests signatures and downloads on the live site. Before deployment this checks the previous site.
3. When authorized, deploy manually from main with `publish` enabled. Run again with `publish` disabled after deployment. Compare live versions and test upgrades on a disposable image. See the [repository guide](https://github.com/gaokun3/repo#readme).
4. Check file ownership, boot layout and migration requirements on legacy images. Mount `/boot/efi` and keep a working previous kernel, matching modules, UKI and local boot arguments. Use full upgrades on Arch.

## Images

Update the relevant sources, versions, tags and checksums in build.env. CI and local builds share the `platform`, `rootfs` and `image` stages of build.sh. Platform releases are pinned. Distribution packages continue to follow their upstream sources.

| [Manual build](https://github.com/gaokun3/build/actions/workflows/build-image.yml) | desktop = gnome or kde | desktop = all |
| --- | --- | --- |
| One distribution | 1 image, Ubuntu GNOME by default | 2 images |
| distro = all | 4 images | 8 images |

Matching pushes to main build eight images. Root README edits alone do not trigger a build. The local CLI accepts one distribution and desktop per image.

- Keep `publish_release` disabled for routine checks. Verify the compressed image, SHA256, manifest and stream integrity for each combination. The package upgrade tests and the image matrix cover different operations.
- On hardware test boot and fallback, suspend and resume, touch, pen, both USB-C ports, audio, Wi-Fi, Bluetooth, cameras, fingerprint, sensors, video acceleration and first login.
- Manual publication rebuilds and uploads each result as it finishes and can replace same-name assets. Use a fresh tag. A complete eight-image release has 24 files. Check for partial uploads if any job fails.
