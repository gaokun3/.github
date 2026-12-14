# Gaokun3 Linux 维护指南

[English](https://github.com/gaokun3/.github/blob/main/MAINTENANCE.md) · **简体中文**

先确定变更归属，再选择构建和发布范围。当前版本以各仓库的配置文件和已发布资产为准。构建、发布软件包、部署软件源、发布镜像是四个独立动作。

## 代码与产物归属

| 改动 | 维护位置 | 下游 |
| --- | --- | --- |
| 内核、驱动、DTS、defconfig | [linux](https://github.com/gaokun3/linux) 的已审核提交 | [platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) 的 KERNEL_COMMIT |
| 其他内核分支 | [kernel](https://github.com/gaokun3/kernel) | 逐项评估并移植到当前内核基线，检查实际打包提交 |
| 固件与配套数据 | [firmware](https://github.com/gaokun3/firmware/blob/main/README.zh-CN.md) | 保留来源、授权说明和校验清单，更新固件版本与 FIRMWARE_COMMIT |
| 板级配置、音频、蓝牙、UKI 钩子 | [packages/platform](https://github.com/gaokun3/packages/tree/main/platform) 的 board 和 uki | 独立的 gaokun3-support 包 |
| 可选 EL2/KVM 引导资产 | [packages/platform/el2](https://github.com/gaokun3/packages/tree/main/platform/el2) 与 [versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) 固定源 | 随 `support-v…` 发布的可选 `gaokun3-el2` 包 |
| 可选 Visor 图形引导器 | [Visor-BootManager](https://github.com/gaokun3/Visor-BootManager) 与 [versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) 固定源 | 随 `support-v…` 发布的可选 `gaokun3-visor` 包 |
| 相机、指纹 | [libcamera-gaokun](https://github.com/gaokun3/libcamera-gaokun)、[libfprint-gaokun](https://github.com/gaokun3/libfprint-gaokun) | [packages](https://github.com/gaokun3/packages) 的用户态配方 |
| 相机管线、指纹服务配置 | [libcamera-gaokun-config](https://github.com/gaokun3/libcamera-gaokun-config)、[fprintd-gaokun-config](https://github.com/gaokun3/fprintd-gaokun-config) | 与 platform/board 内相应文件核对并同步，由 support 随镜像安装 |
| 传感器板级数据与规则 | [files/gaokun3-sensors](https://github.com/gaokun3/packages/tree/main/files/gaokun3-sensors) | 独立的 sensors-config Release |
| APT、RPM、Pacman 签名与索引 | [repo](https://github.com/gaokun3/repo) | 新装与升级共用的平台、传感器与用户态软件源 |
| 桌面包单、首次启动、分区、镜像 | [build 的 main 分支](https://github.com/gaokun3/build) | 新镜像、校验文件和清单 |

[repo/releases.env](https://github.com/gaokun3/repo/blob/main/releases.env) 统一选择新镜像和已安装系统使用的软件包。[build/build.env](https://github.com/gaokun3/build/blob/main/build.env) 管理引导源、启动参数和信任配置。常规软件包更新在部署并验证软件源后即可完成。需要让新安装直接包含更新时再构建镜像。

## 更新内核、固件或 support

1. 在来源仓库完成变更。更新 packages 的 platform/versions.env。相同内核版本重新发包要递增 KERNEL_REVISION。固件和 support 分别管理版本和修订号。检查三种包管理器都将新版识别为升级。
2. 手动运行 [Build Gaokun3 platform packages](https://github.com/gaokun3/packages/actions/workflows/platform-packages.yml)。只构建改动的组件可选 kernel、firmware、support 或 data（固件和 support）。完整升级测试需选 all 并开启 image_smoke。ARM64 内核构建一次，复用同一份 Image、模块、DTB 和可选头文件，生成 DEB、RPM、Arch 包。
3. 将 `IMAGE_BUILDER_COMMIT` 指向已审核的镜像脚本。CI 只在临时工作区去掉线上内核跟踪包，先装签名源中的用户态组件，再由 `platform/ci-install.py` 校验和安装本次平台候选包。正式构建脚本无需为测试调整。
4. 检查四个发行版的最小化验证镜像安装、升级和卸载结果。从线上签名源重装用户态元包、传感器配置和关键库。跟踪包版本一致时会从线上重装。用独立测试包验证内核和固件升级、固件回退、失败保护、索引清理，以及可选包 `gaokun3-el2` 的安装、双 UKI 升级与零残留卸载，和可选包 `gaokun3-visor` 的安装、EL2 驱动联动与恢复 `systemd-boot`。检查旧 UKI 和模块仍在，默认未安装头文件、`gaokun3-el2` 与 `gaokun3-visor`。能否实际启动需真机验证。测试专用版本不能发布。
5. 获得发布授权后，把成功运行的 ID、对应的 packages 完整提交 SHA 和本次要发布的组件写入 [platform/release.env](https://github.com/gaokun3/packages/blob/main/platform/release.env)。合入 main 会触发[平台发布](https://github.com/gaokun3/packages/actions/workflows/platform-release.yml)。也可在 main 手动运行，执行前核实该文件。只复用正常产物。即使测试选了 all，也可以只发布 kernel。已有标签不可覆盖。
6. 从新 Release 核对 manifest.json 的 SHA256 和包清单。按下文更新签名源。仅为已有系统提供升级时无需重建镜像。

固件更新时，在 firmware 仓库更新 VERSION，并在 firmware/ 与 companion/ 中分别执行 `sha256sum --strict -c SHA256SUMS`，检查符号链接和来源。packages 的 FIRMWARE_REPO 和 FIRMWARE_COMMIT 决定下一次构建输入。仅迁移仓库时可用 Git 目录树哈希确认快照相同。历史 Release 仍保留当时的来源提交，无需改写发布记录。

详见[平台包构建与升级](https://github.com/gaokun3/packages/blob/main/platform/README.zh-CN.md)。

## 更新用户态或传感器配置

- 检查 [packages.env](https://github.com/gaokun3/packages/blob/main/packages.env)、scripts/build-deb.sh、rpm/*.spec 和 arch/*/PKGBUILD 中的源、版本、解压目录与依赖。按发行版提升包修订号。相机要联测 PipeWire 插件，传感器要联测 libssc 与 iio-sensor-proxy，指纹要联测内核接口和 fprintd。
- [用户态工作流](https://github.com/gaokun3/packages/actions/workflows/build-packages.yml) 对匹配路径的 main 推送只构建四个发行版。手动运行时留空 release_tag 也只构建。确认发布时填写新标签，该次运行重新构建并发布四个 tar 包。更新 `repo/releases.env` 中的四个标签和归档 SHA256。
- 只改传感器数据时先验证三种包。修改 files/gaokun3-sensors/VERSION 并合入 main 会触发[独立发布](https://github.com/gaokun3/packages/actions/workflows/sensors-config.yml)，在 main 手动运行也会尝试发布。更新 `repo/releases.env` 中的传感器标签与三份校验值，Ubuntu 和 Debian 共用 DEB。
- 包集合变动时修改 [userspace.json](https://github.com/gaokun3/packages/blob/main/userspace.json)，递增 `gaokun3-userspace` 版本，在 `repo/releases.env` 固定配方提交和 SHA256。元包依赖 `gaokun3-sensors-config`。Ubuntu 和 Debian 的用户态索引各自独立。
- 跨内核接口升级时，先验证新内核兼容已发布的用户态，再验证新组合、回滚组合和设备功能。旧客户端仍在使用时保留兼容路径。配置文件单独变化走 support 流程。

## 部署软件源

1. 在 `repo/releases.env` 只更新受影响的输入。核对平台清单、用户态归档、传感器包及配方的哈希和四个发行版的元包依赖。
2. [软件源工作流](https://github.com/gaokun3/repo/actions/workflows/publish.yml) 在 main 匹配路径推送或手动关闭 publish 时，用临时密钥验证候选站点。check.sh 另行访问线上站点，检查签名和下载。部署前它看到的是旧站点。
3. 确认发布后在 main 手动开启 publish。部署完成后关闭 publish 再跑一次，核对线上候选版本与预期，并用一次性镜像验证升级。签名和客户端配置见 [repo README](https://github.com/gaokun3/repo/blob/main/README.zh-CN.md)。
4. 旧版镜像可能使用直接复制的内核和固件。先确认文件归属、引导布局和迁移路径。升级前挂载 /boot/efi，保留可启动的旧内核、配套模块、UKI 和本机启动参数。检查旧镜像的 APT 锁包、Fedora 排除项和 Arch 忽略列表，保留用户策略。Arch 使用完整系统升级。

## 构建与验收镜像

CI 和本地依次执行 `build.sh rootfs` 和 `build.sh image`。各发行版用自己的 `packages/<distro>/common.txt` 管理两个桌面共用的软件，用 `packages/<distro>/<desktop>.txt` 管理桌面专用软件。项目包放在单独的注释下方，与发行版包之间空一行。面向全部镜像的调整要同步修改[四个发行版清单](https://github.com/gaokun3/build/tree/main/packages)。签名源提供 `gaokun3-userspace` 和对应的内核跟踪包。用 `*.packages.txt` 核实实际安装版本。

| [手动构建](https://github.com/gaokun3/build/actions/workflows/build-image.yml) | desktop 选 gnome 或 kde | desktop 选 all |
| --- | --- | --- |
| distro 选一个发行版 | 1 张，默认 Ubuntu GNOME | 2 张 |
| distro 选 all | 4 张 | 8 张 |

main 上匹配工作流路径的推送会构建八张，单独修改根目录 README 不会触发。all 只用于工作流选择。本地 CLI 每次指定一个发行版和一个桌面。

- 日常验证关闭 publish_release。检查每个组合的压缩镜像、SHA256、manifest 和解压完整性。CI 的包升级测试与八镜像构建覆盖范围不同。
- 真机验证启动和回退、待机恢复、触控和笔、两个 USB-C 口、音频、Wi-Fi、蓝牙、摄像头、指纹、传感器、视频加速及首次登录。
- 当前手动发布会重新构建，并由各任务独立上传，可覆盖同名资产。使用新标签，核对实际发布版本。完整八镜像应有八组共 32 个文件。部分任务失败时检查已公开的资产。
