# OpenWrt Firmware AutoBuild / AutoUpdate

[简体中文](README.md)

A GitHub Actions toolkit for compiling device-specific OpenWrt firmware. This repository retains the build framework from [Hyy2001X/AutoBuild-Actions](https://github.com/Hyy2001X/AutoBuild-Actions), device-specific configuration, package customization and firmware-side update utilities.

- The original project's tested architecture was x86_64. The checked-in workflow currently targets `d-team_newifi-d2`; neither is evidence of current testing for every device.
- Source trees listed by the original project: [coolsnowwolf/lede](https://github.com/coolsnowwolf/lede), [immortalwrt/immortalwrt](https://github.com/immortalwrt/immortalwrt) and [openwrt/openwrt](https://github.com/openwrt/openwrt). The current workflow defaults to LEDE master.

## Layout

| Path | Purpose |
| --- | --- |
| [.github/workflows/](.github/workflows/) | Triggers, target, source tree and artifact configuration |
| [Configs/](Configs/) | Shared and device-specific OpenWrt configurations |
| [CustomPackages/](CustomPackages/) | Additional package lists |
| [CustomFiles/](CustomFiles/) | Firmware files and patches |
| [Scripts/](Scripts/) | Build customization, helpers, updater and toolbox |

## Build in your own GitHub repository

1. Fork this repository and enable its Actions workflows. Review their required permissions; grant only what the build and release need. If a separate [GitHub token](https://github.com/settings/tokens/new) is necessary, use least privilege and repository Secrets. Do not commit credentials or print them in logs.
2. Identify the exact target profile from a valid OpenWrt `.config` for your hardware, and follow the naming convention under [Configs/](Configs/).
3. Review `TARGET_PROFILE`, `DEFAULT_SOURCE` and upload settings in the [device workflow](.github/workflows/AutoBuild-d-team_newifi-d2.yml).
4. Customize [AutoBuild_DiyScript.sh](Scripts/AutoBuild_DiyScript.sh) and the appropriate [CustomPackages/](CustomPackages/) list. Avoid editing shared build functions if you intend to keep syncing upstream.
5. Select the device workflow in **Actions**, choose **Run workflow**, and inspect its logs and artifacts. A scheduled trigger is currently configured for Fridays at 08:00 UTC; push and Star triggers are commented out.

The target can be identified through `CONFIG_TARGET...DEVICE...` or `TARGET_PROFILE` in the original configuration (without the `DEVICE_` prefix). Manual dispatch includes an optional IP override. Consult the actual workflow rather than obsolete line numbers. The original [cron reference](https://www.runoob.com/w3cnote/linux-crontab-tasks.html) is available in Chinese.

## Customization options

The `Diy_Core()` options in [AutoBuild_DiyScript.sh](Scripts/AutoBuild_DiyScript.sh) include:

| Variable | Purpose |
| --- | --- |
| Author | Author name; inferred if left empty |
| Default_TARGET_PROFILE | Firmware target device |
| Short_Firmware_Date | Short or timestamped firmware date |
| Default_LAN_IP | Default LAN IP; manual dispatch can override it |
| INCLUDE_AutoBuild_Features | Include AutoBuild tools and update functionality |
| INCLUDE_DRM_I915 | Intel graphics driver option |
| INCLUDE_Argon | Argon LuCI theme and controller |
| INCLUDE_Obsolete_PKG_Compatible | Experimental compatibility for older OpenWrt 19.07/21.02 |

The original project also provides `AddPackage git`, `AddPackage svn` and `Copy` helpers. Check the current scripts for their arguments.

## Firmware-side tools

When `INCLUDE_AutoBuild_Features` is enabled, the original scripts provide the AutoUpdate utility and firmware toolbox. See [AutoUpdate.sh](Scripts/AutoUpdate.sh) and [AutoBuild_Tools.sh](Scripts/AutoBuild_Tools.sh); the original project documents the `autoupdate` and `tools` terminal entry points. Older mirrors may no longer work. Check the exact firmware target, verify a trusted image and back up the router configuration before updating. Do not rely on unverified mirrors or select options that erase configuration without a backup.

## First use: from device configuration to an artifact

Use this repository to define a repeatable CI build for a compatible OpenWrt router you administer, not as a universal image download.

1. Identify the device in the relevant OpenWrt build tree. Check whether [Configs/d-team_newifi-d2](Configs/d-team_newifi-d2) actually matches your hardware; otherwise prepare a separate configuration.
2. Inspect the target, source branch and artifact toggles in the [checked-in workflow](.github/workflows/AutoBuild-d-team_newifi-d2.yml). Do not enable automatic releases or flash a device just to check configuration.
3. In your own GitHub fork, select Actions → the device workflow → Run workflow. A successful build should finish configuration and compilation and expose an artifact if its upload option is enabled.

If there is no artifact, inspect the upload settings and script outcome. If a package is missing, compare its availability with the selected source branch and profile. A failed CI build does not imply a problem with firmware already installed on a router.

## Status

This is an older build configuration with third-party scripts. A firmware build, flash and release have not been rerun during this documentation review. Compatibility with current sources, hosting, runners and hardware is not guaranteed. Flash firmware only on hardware you own or are authorized to administer.

## Credits and license

- [Hyy2001X/AutoBuild-Actions](https://github.com/Hyy2001X/AutoBuild-Actions)
- [Lean's LEDE](https://github.com/coolsnowwolf/lede)
- [P3TERX Actions-OpenWrt](https://github.com/P3TERX/Actions-OpenWrt) and [blog](https://p3terx.com/archives/build-openwrt-with-github-actions.html)
- [ImmortalWrt](https://github.com/immortalwrt)
- [eSir workflow template](https://github.com/esirplayground/AutoBuild-OpenWrt/blob/master/.github/workflows/Build_OP_x86_64.yml)
- Testing and suggestions: [CurssedCoffin](https://github.com/CurssedCoffin), [Licsber](https://github.com/Licsber), [sirliu](https://github.com/sirliu), [teasiu](https://github.com/teasiu)

[MIT License](LICENSE). The original attribution remains in the license.

