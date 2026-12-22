<div align="center">

<img src="assets/icon.svg" width="96" alt="LauSo 应用图标" />

# LauSo（ColorOS 17分支版）

**ColorOS Launcher 长按菜单标语模块（[TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso) 分支版本）**

[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.marukon.lauso?display_name=tag&label=release&color=brightgreen)](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso/releases/latest)
[![CI](https://github.com/Marukon/Lauso/actions/workflows/android.yml/badge.svg?branch=main)](https://github.com/Marukon/Lauso/actions/workflows/android.yml)
[![License](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](https://github.com/Marukon/Lauso/blob/main/LICENSE)
[![Upstream](https://img.shields.io/badge/upstream-TheKingBucket001%2FLauso-6e7781.svg)](https://github.com/TheKingBucket001/Lauso)
[![ColorOS](https://img.shields.io/badge/ColorOS-16%20%2F%20Launcher%2017.6.5%2B-1677FF.svg)](https://github.com/Marukon/Lauso)

</div>

---

> [!NOTE]
> **分支版本说明**：本项目是原仓库 [TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso) 的独立分支版本（Fork）。由于原仓库目前仍基于 ColorOS 16 环境维护，本分支在保留原有兼容能力的基础上独立适配新版系统桌面（`17.6.5+`）并持续演进。
>
> - **源代码仓库**：[Marukon/Lauso](https://github.com/Marukon/Lauso)（源码开发、Issue 反馈与 CI 构建）。
> - **发布仓库（LSPosed Repo）**：[Xposed-Modules-Repo/io.github.marukon.lauso](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso)（正式签名 APK 发布与下载）。
> - 本分支应用包名已更改为 `io.github.marukon.lauso`（原仓库包名为 `dev.bucket.launcherslogan`），与原版相互独立。
> - 配置存储沿用原有键名，从原版切换至本分支时可直接保留已配置的标语规则与偏好设置。
> - 请勿在 LSPosed 中同时对 `com.android.launcher` 启用原版与本分支模块，以免重复 Hook 冲突。

## 项目简介

LauSo 是为 ColorOS 系统桌面设计的 LSPosed 模块。它在应用图标长按菜单中加入可按应用配置的标语，并提供菜单外观与系统菜单项管理。

### 本分支相对原仓库的主要变化

- **独立包名**：将应用包名与模块组件迁移为 `io.github.marukon.lauso`。
- **适配新版系统桌面（`17.6.5+`）**：在保留旧版 `OplusPopupContainerWithArrow` 兼容路径的同时，新增对 `COUIPopupListWindowContainer` 及 COUI 列表弹窗体系的适配。
- **暗黑模式适配**：长按弹出菜单的标语主副文字、圆点标记、半透明毛玻璃面板与按压波纹均自动适配暗黑模式，并优先复用系统桌面 / COUI 现有主题资源。
- **系统菜单项增强**：新增“隐藏卸载”菜单项开关。
- **门禁体验优化**：支持在初始环境检查未通过时跳过门禁进入设置页查看详细状态。

## 效果展示

LauSo 让应用专属文字自然融入系统桌面的长按菜单：既能保留完整的信息层次，也能呈现简洁利落的操作面板。

<table>
  <tr>
    <td align="center" width="50%"><img src="assets/showcase/long-press-layered.png" alt="LauSo 完整呈现效果：主标语、副标语与系统操作分区清晰显示" /></td>
    <td align="center" width="50%"><img src="assets/showcase/long-press-concise.jpg" alt="LauSo 简洁呈现效果：主标语、副标语与系统操作紧凑清晰显示" /></td>
  </tr>
  <tr>
    <td align="center"><strong>完整呈现</strong><br />主标语、副标语与系统操作分区清晰显示。</td>
    <td align="center"><strong>简洁呈现</strong><br />在更轻巧的版面中保留核心信息与操作。</td>
  </tr>
</table>

## 安装与启用

1. 从 LSPosed 发布仓库 [Xposed-Modules-Repo/io.github.marukon.lauso Releases](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso/releases) 下载并安装 LauSo（包名 `io.github.marukon.lauso`）。
2. 如设备此前安装过原版 `dev.bucket.launcherslogan`，请先在 LSPosed 中停用或卸载原版，避免冲突。
3. 在 LSPosed 中启用本模块，作用域选择“系统桌面” `com.android.launcher`。
4. 重启系统桌面（或重启设备）后打开 LauSo，完成 Root 授权检查。
5. 点击添加，填写应用包名和主标语；副标语与点击气泡均为可选项。
6. 返回桌面，长按对应应用图标并重新打开菜单即可查看效果。

## 功能

- 按应用设置主标语、副标语和点击气泡。
- 点击标语后收起菜单；未填写点击气泡时不显示提示。
- 提供半透明菜单（自动适配浅色/暗黑模式）、紧凑菜单、视觉舒适和关闭全屏背景模糊选项。
- 视觉舒适仅在紧凑菜单开启时可用，只调整标语下方空白。
- 可移除“更多”入口、隐藏应用快捷方式，或按需隐藏隐私锁、关闭隐私锁、应用详情、分享、编辑、卸载和服务卡片等系统菜单项。

## 使用提示

- 保存规则或外观设置后，需要重新打开应用长按菜单才能看到变化。
- 删除规则后，对应应用会恢复原有的长按菜单。
- 模块未在 LSPosed 中加载或 Root 授权未通过时，应用会提示先完成环境检查，也可选择进入设置页查看状态。

## 致谢与问题反馈

- 原项目与原作者：[TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso)（Bucket）。
- 本分支相关问题请优先在本仓库反馈（请勿将本分支的改动问题提交到原仓库），并附上以下信息：
  - 本分支版本（Commit / 构建号）、Android 版本、ColorOS 版本与系统桌面版本。
  - LSPosed 版本，以及是否仅启用了本模块的 `com.android.launcher` 作用域。
  - 可复现步骤、相关设置与截图或日志。

## 许可证

本项目基于原仓库 [TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso) 衍生，继续采用 [GNU General Public License v3.0](https://github.com/Marukon/Lauso/blob/main/LICENSE)。
