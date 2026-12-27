# OpenWrt 固件自动构建 / AutoUpdate

[English](README.en.md)

基于 GitHub Actions 自动编译指定路由器 OpenWrt 固件的脚本集合。本仓库保留 [Hyy2001X/AutoBuild-Actions](https://github.com/Hyy2001X/AutoBuild-Actions) 的构建框架，以及设备配置、第三方软件包与固件端更新工具。

- 原项目记录的测试架构：x86_64；当前工作流配置的目标设备：`d-team_newifi-d2`。两者不是当前所有设备都经过测试的保证。
- 原项目支持的源码仓库：[coolsnowwolf/lede](https://github.com/coolsnowwolf/lede)、[immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt)、[openwrt/openwrt](https://github.com/openwrt/openwrt)。当前工作流默认使用 LEDE 的 master 分支。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| [.github/workflows/](.github/workflows/) | 构建触发条件、设备、源码与产物配置 |
| [Configs/](Configs/) | 公共配置和具体设备的 OpenWrt 配置 |
| [CustomPackages/](CustomPackages/) | 第三方软件包清单 |
| [CustomFiles/](CustomFiles/) | 固件附加文件和补丁 |
| [Scripts/](Scripts/) | 自定义构建、编译辅助、更新和工具箱脚本 |

## 在自己的 GitHub 仓库中构建

1. Fork 本仓库，按 GitHub Actions 的设置启用工作流。审查工作流所需的权限，仅授予构建与发布必要的权限；若确需自行创建 [GitHub Token](https://github.com/settings/tokens/new)，请使用最小权限并通过仓库 Secrets 管理，不要将凭据写入代码或日志。
2. 从目标设备的有效 OpenWrt `.config` 中确认设备标识，按 [Configs/](Configs/) 的现有命名方式保存配置。配置应匹配实际硬件型号。
3. 在 [设备构建工作流](.github/workflows/AutoBuild-d-team_newifi-d2.yml) 中核对 `TARGET_PROFILE`、`DEFAULT_SOURCE` 和产物上传选项。
4. 编辑 [AutoBuild_DiyScript.sh](Scripts/AutoBuild_DiyScript.sh) 与设备对应的 [CustomPackages/](CustomPackages/) 清单。需要继续同步上游时，尽量不要直接改构建公共函数。
5. 在 GitHub 的 **Actions** 中选择对应设备工作流，点击 **Run workflow**，查看日志与构建产物。当前配置还启用了计划触发（每周五 08:00 UTC）；push 和 Star 触发在仓库当前配置中处于注释状态。

设备标识在原有配置中可通过 `CONFIG_TARGET...DEVICE...` 或 `TARGET_PROFILE` 查找（名称不带 `DEVICE_` 前缀）。手动触发的 IP 输入可覆盖默认 LAN IP；具体以工作流为准。可参考原项目的 [cron 说明](https://www.runoob.com/w3cnote/linux-crontab-tasks.html)，不要盲目沿用旧版行号。

## 固件定制

[AutoBuild_DiyScript.sh](Scripts/AutoBuild_DiyScript.sh) 中 `Diy_Core()` 的变量：

| 变量 | 含义 |
| --- | --- |
| Author | 作者名，留空时由脚本获取 |
| Default_TARGET_PROFILE | 固件目标设备标识 |
| Short_Firmware_Date | 短日期或包含时分的日期格式 |
| Default_LAN_IP | 默认 LAN IP（可由手动输入覆盖） |
| INCLUDE_AutoBuild_Features | 是否加入 AutoBuild 工具与更新功能 |
| INCLUDE_DRM_I915 | Intel 图形驱动选项 |
| INCLUDE_Argon | Argon LuCI 主题及控制器 |
| INCLUDE_Obsolete_PKG_Compatible | 针对旧版 OpenWrt 19.07/21.02 的实验兼容选项 |

原项目还提供 `AddPackage git`、`AddPackage svn` 和 `Copy` 辅助函数，用于添加软件包或复制附加文件；参数以当前脚本实现为准。

## 固件端工具

启用 `INCLUDE_AutoBuild_Features` 后，原有脚本提供 AutoUpdate（检查和更新固件）及 AutoBuild Tools（定制固件工具箱）。源码在 [AutoUpdate.sh](Scripts/AutoUpdate.sh) 和 [AutoBuild_Tools.sh](Scripts/AutoBuild_Tools.sh)。原项目还记录了终端中的 `autoupdate`、`tools` 入口，部分镜像加速功能可能已经失效。更新前务必确认设备和固件型号、校验来自可信来源的镜像、备份配置；不建议依赖未经验证的更新镜像或直接使用会清除配置的选项。

## 首次使用：从配置到产物

适用场景：为自己管理的兼容 OpenWrt 路由器建立可重复的 CI 固件构建过程，而不是从这里直接下载适合任意机型的固件。

1. 在目标设备或上游 OpenWrt 构建工程确认设备标识，再检查 [Configs/d-team_newifi-d2](Configs/d-team_newifi-d2) 是否确实与你的硬件对应；不匹配则为自己的型号准备新配置。
2. 审阅 [本仓库工作流](.github/workflows/AutoBuild-d-team_newifi-d2.yml) 中的设备、源码分支及产物选项。仅想验证配置时，不要开启自动发行或刷写。
3. 在自己的 GitHub 副本选择 Actions → 对应工作流 → Run workflow。本次构建的成功标准是日志显示配置与编译流程完成，并在启用相应上传选项时出现构建产物。

如无产物，先确认上传开关和脚本退出状态；如提示软件包不存在，检查源码分支与设备清单是否兼容。构建失败并不意味着路由器固件有问题。

## 当前状态

仓库包含旧版 OpenWrt 构建配置和第三方脚本。未重新运行固件编译、设备刷写或发布；不能保证当前外部仓库、旧运行器和镜像服务仍兼容。固件刷写只应在自己的设备上进行。

## 鸣谢与许可

- [Hyy2001X/AutoBuild-Actions](https://github.com/Hyy2001X/AutoBuild-Actions)
- [Lean's LEDE](https://github.com/coolsnowwolf/lede)
- [P3TERX Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) 与 [博客教程](https://p3terx.com/archives/build-openwrt-with-github-actions.html)
- [ImmortalWrt](https://github.com/immortalwrt)
- [eSir 工作流模板](https://github.com/esirplayground/AutoBuild-OpenWrt/blob/master/.github/workflows/Build_OP_x86_64.yml)
- 测试与建议：[CurssedCoffin](https://github.com/CurssedCoffin)、[Licsber](https://github.com/Licsber)、[sirliu](https://github.com/sirliu)、[teasiu](https://github.com/teasiu)

[MIT License](LICENSE)，保留上游原始版权声明。

