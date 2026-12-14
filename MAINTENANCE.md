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
| Optional EL2/KVM boot assets | `el2` and pinned release URLs in [packages/platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) | Optional `gaokun3-el2` package published with `support-v…` |
| Optional Visor boot manager | [Visor-BootManager](https://github.com/gaokun3/Visor-BootManager) and pinned release URLs in [packages/platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) | Optional `gaokun3-visor` package published with `support-v…` |
| Camera and fingerprint drivers | [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun) and [libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | Userspace recipes in [packages](https://github.com/gaokun3/packages) |
| Camera selection and fingerprint service settings | [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config) and [fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | Sync the matching files under platform/board for the support package |
| Sensor data and rules | [files/gaokun3-sensors](https://github.com/gaokun3/packages/tree/main/files/gaokun3-sensors) | Standalone sensors-config release |
| APT, RPM and Pacman indexes and signatures | [repo](https://github.com/gaokun3/repo) | Signed platform, sensor and userspace packages for installs and updates |
| Desktop lists, first boot, disk layout and images | [build](https://github.com/gaokun3/build) | New images, checksums and manifests |

[repo/releases.env](https://github.com/gaokun3/repo/blob/main/releases.env) selects the signed packages used by both installed systems and new images. [build/build.env](https://github.com/gaokun3/build/blob/main/build.env) sets the bootstrap, boot and trust settings. A routine package update ends with a verified repository deployment. Build new images when a fresh installation should include the changes.

## Kernel, firmware or board support

1. Update the source and `packages/platform/versions.env`. For a new build of the same kernel version, increase `KERNEL_REVISION`. Firmware and support have independent versions and revisions. Check that all three package managers recognize the new version as an upgrade.
2. Run [Build Gaokun3 platform packages](https://github.com/gaokun3/packages/actions/workflows/platform-packages.yml) manually. Select `kernel`, `firmware`, `support` or `data` (firmware and support) for a limited build. For complete validation choose `all` and enable `image_smoke`. One ARM64 kernel build supplies the image, modules, DTB and optional headers for DEB, RPM and Arch packages.
3. Set `IMAGE_BUILDER_COMMIT` to a reviewed image builder. In the disposable checkout CI omits the public kernel tracking package, installs signed userspace and runs `platform/ci-install.py` to verify and install the local platform candidates. The production builder stays unchanged.
4. Check installation, upgrade and removal on all four minimal validation images. Each disposable image reinstalls userspace, sensor configuration and selected libraries from its signed source. It reinstalls the tracking package when versions match. Separate test packages exercise kernel and firmware upgrades, firmware downgrade, failed generation, index cleanup, optional `gaokun3-el2` installation, dual-UKI upgrade and zero-residue removal, and optional `gaokun3-visor` installation, EL2 driver coexistence and clean `systemd-boot` restoration. Check that the previous UKI and modules survive and headers, `gaokun3-el2` and `gaokun3-visor` remain optional. Verify actual boot on hardware. Never publish test fixtures.
5. Once publication is approved, put the successful run ID, its exact packages commit and the selected components in [platform/release.env](https://github.com/gaokun3/packages/blob/main/platform/release.env). Merging this change into main triggers [publication](https://github.com/gaokun3/packages/actions/workflows/platform-release.yml). A manual run on main reads the same file. Promote only normal artifacts. A full validation run can supply a kernel-only release. Never replace existing tags.
6. Verify the new release's `manifest.json` SHA256 and package list. Update the signed repository as described below. Updating installed systems does not require rebuilding every image.

For a firmware update, maintain VERSION and run `sha256sum --strict -c SHA256SUMS` separately in `firmware/` and `companion/`. Inspect symlink targets and provenance. The next build uses `FIRMWARE_REPO` and `FIRMWARE_COMMIT` from packages. For source-only migrations, compare Git tree hashes. Retain historical source references for existing releases.

See the [platform package guide](https://github.com/gaokun3/packages/blob/main/platform/README.md).

## Userspace and sensors

- Check [packages.env](https://github.com/gaokun3/packages/blob/main/packages.env), `scripts/build-deb.sh`, `rpm/*.spec` and `arch/*/PKGBUILD` for source pins, versions, extraction paths and dependencies. Increment native package revisions. Test camera changes with PipeWire, libssc with iio-sensor-proxy and libfprint with the kernel and fprintd.
- The [userspace workflow](https://github.com/gaokun3/packages/actions/workflows/build-packages.yml) builds four artifacts on matching main pushes or manual runs with an empty `release_tag`. Supplying a new tag rebuilds and publishes the four archives. Update the four archive hashes and tags in `repo/releases.env`.
- For a sensor-only update, validate all three package formats first. Merging `files/gaokun3-sensors/VERSION` into main triggers the [sensor release](https://github.com/gaokun3/packages/actions/workflows/sensors-config.yml). Running it manually on main also attempts publication. Update the sensor tags and three checksums in `repo/releases.env`. Ubuntu and Debian share the DEB.
- When the set of packages changes, update [userspace.json](https://github.com/gaokun3/packages/blob/main/userspace.json), increment the `gaokun3-userspace` version and pin the recipe commit and SHA256 in `repo/releases.env`. The metapackage includes `gaokun3-sensors-config`. Keep Ubuntu and Debian userspace indexes separate.
- For kernel interface changes, test the new kernel with released clients first. Then test the new combination, rollback and on-device behavior. Retain compatibility while older clients remain in use. Board configuration changes alone follow the support package process.

## Update repository

1. Change only the affected inputs in `repo/releases.env`. Verify the platform manifests, userspace archives, sensor packages and recipe against their hashes. Check the resulting metapackage dependencies for all four targets.
2. The [repository workflow](https://github.com/gaokun3/repo/actions/workflows/publish.yml) checks candidate indexes with a disposable key on matching main pushes or manual runs with `publish` disabled. The separate `check.sh` step tests signatures and downloads on the live site. Before deployment this checks the previous site.
3. When authorized, deploy manually from main with `publish` enabled. Run again with `publish` disabled after deployment. Compare live versions and test upgrades on a disposable image. See the [repository guide](https://github.com/gaokun3/repo#readme).
4. Check file ownership, boot layout and migration requirements on legacy images. Mount `/boot/efi` and keep a working previous kernel, matching modules, UKI and local boot arguments. Inspect old APT holds, Fedora excludes and Arch ignored packages before adopting the new configuration. Preserve user choices. Use full upgrades on Arch.

## Images

CI and local builds run `build.sh rootfs` and `build.sh image`. Keep each distribution's shared packages in `packages/<distro>/common.txt` and desktop-specific packages in `packages/<distro>/<desktop>.txt`. Group Gaokun3 packages under a comment and separate them from distribution packages with a blank line. To change all images, edit the four [distribution lists](https://github.com/gaokun3/build/tree/main/packages). The signed source resolves `gaokun3-userspace` and the distro's kernel tracking package. Check `*.packages.txt` for the versions actually installed.

| [Manual build](https://github.com/gaokun3/build/actions/workflows/build-image.yml) | desktop = gnome or kde | desktop = all |
| --- | --- | --- |
| One distribution | 1 image, Ubuntu GNOME by default | 2 images |
| distro = all | 4 images | 8 images |

Matching pushes to main build eight images. Root README edits alone do not trigger a build. The local CLI accepts one distribution and desktop per image.

- Keep `publish_release` disabled for routine checks. Verify the compressed image, SHA256, manifest and stream integrity for each combination. The package upgrade tests and the image matrix cover different operations.
- On hardware test boot and fallback, suspend and resume, touch, pen, both USB-C ports, audio, Wi-Fi, Bluetooth, cameras, fingerprint, sensors, video acceleration and first login.
- Manual publication rebuilds and uploads each result as it finishes and can replace same-name assets. Use a fresh tag. A complete eight-image release has 32 files. Check for partial uploads if any job fails.
