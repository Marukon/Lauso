# LauSo

<p align="center">
  <img src="https://raw.githubusercontent.com/Marukon/Lauso/main/assets/icon.svg" width="96" height="96" alt="LauSo 应用图标" />
</p>

<p align="center">
  <b>ColorOS 系统桌面应用图标长按菜单标语与菜单管理模块</b><br>
  <sub>Custom long-press menu slogans &amp; appearance controls for ColorOS Launcher, powered by LSPosed.</sub>
</p>

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso/releases"><img src="https://img.shields.io/badge/Release-LSPosed%20Repo-blue?style=flat-square&logo=android" alt="Download Release" /></a>
  <a href="https://github.com/libxposed"><img src="https://img.shields.io/badge/LibXposed-API%20101--102-brightgreen?style=flat-square" alt="LibXposed API 101-102" /></a>
  <img src="https://img.shields.io/badge/ColorOS-16%20%2F%20Launcher%2017.6.5%2B-orange?style=flat-square" alt="ColorOS Compatibility" />
  <a href="https://github.com/TheKingBucket001/Lauso"><img src="https://img.shields.io/badge/Upstream-TheKingBucket001%2FLauso-6e7781?style=flat-square" alt="Upstream Repository" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-lightgrey?style=flat-square" alt="License" /></a>
</p>

---

> [!NOTE]
> **分支版本说明**：本项目是原仓库 [TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso) 的独立分支版本（Fork），包名为 `io.github.marukon.lauso`。由于原仓库仍基于 ColorOS 16 环境维护，本分支在保留原有兼容路径的基础上独立适配新版 ColorOS 系统桌面（`17.6.5+`）与暗黑模式。请勿在 LSPosed 中同时对 `com.android.launcher` 启用原版（`dev.bucket.launcherslogan`）与本分支模块。

### 🔗 快捷导航与入口

> 📥 **下载安装包（LSPosed 官方发布仓库）**  
> 所有正式版本与签名 APK 安装包均在此发布：  
> 👉 [前往 LSPosed 官方 Release 页面下载](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso/releases)

> 💬 **问题反馈与开发建议（源代码仓库）**  
> 遇到兼容性问题、功能建议或提交 PR（请勿将本分支问题反馈到原上游仓库）：  
> 👉 [前往源代码仓库提交 Issue](https://github.com/Marukon/Lauso/issues)

> 💻 **项目仓库**  
> 源代码仓库：[Marukon/Lauso](https://github.com/Marukon/Lauso)  
> 发布仓库：[Xposed-Modules-Repo/io.github.marukon.lauso](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso)  
> 原上游仓库：[TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso)

---

### 🌟 核心特性

- **按应用配置长按标语**：为任意应用设置主标语、可选副标语与点击气泡提示；点击标语后自然收起菜单。
- **新版系统桌面与暗黑模式适配**：兼容旧版 `OplusPopupContainerWithArrow` 与新版 ColorOS 系统桌面 `17.6.5+`（`COUIPopupListWindowContainer`），长按菜单标语文字、圆点标记、半透明毛玻璃面板与按压波纹均自动适配浅色/暗黑模式。
- **菜单外观定制**：提供半透明菜单、紧凑菜单、视觉舒适（紧凑模式下减少约 35% 底部空白）与关闭全屏背景模糊开关。
- **系统菜单项管理**：支持移除“更多”入口、隐藏应用快捷方式，以及按需隐藏隐私锁、关闭隐私锁、应用详情、分享、编辑、卸载与服务卡片等系统菜单项。
- **配置无损沿用**：沿用原有 `Settings.Global` 配置键，从原版切换至本分支时自动保留已设置的标语规则与偏好。

---

### 🖼️ 效果展示

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Marukon/Lauso/main/assets/showcase/long-press-layered.png" alt="LauSo 完整呈现效果：主标语、副标语与系统操作分区清晰显示" /></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/Marukon/Lauso/main/assets/showcase/long-press-concise.jpg" alt="LauSo 简洁呈现效果：主标语、副标语与系统操作紧凑清晰显示" /></td>
  </tr>
  <tr>
    <td align="center"><strong>完整呈现</strong><br />主标语、副标语与系统操作分区清晰显示。</td>
    <td align="center"><strong>简洁呈现</strong><br />在更轻巧的版面中保留核心信息与操作。</td>
  </tr>
</table>

---

### 📱 兼容性与运行环境

- **适用系统**：ColorOS 系统桌面（`com.android.launcher`，支持 ColorOS 16 及新版系统桌面 `17.6.5+`）
- **环境要求**：
  - Root 方案：KernelSU / APatch / Magisk（应用需 Root 权限读写系统桌面跨进程配置）
  - 框架版本：支持 LibXposed API 101+ 的 LSPosed

---

### 🚀 安装与使用

1. 前往 [LSPosed 官方 Releases 页面](https://github.com/Xposed-Modules-Repo/io.github.marukon.lauso/releases) 下载最新 `LauSo-v*.apk` 并安装。
2. 如设备此前安装了原版 `dev.bucket.launcherslogan`，请先在 LSPosed 中停用或卸载原版，避免重复 Hook 冲突。
3. 在 LSPosed 中启用本模块，作用域勾选 **系统桌面（`com.android.launcher`）**。
4. 重启系统桌面（或重启设备）后打开 **LauSo** 完成环境与 Root 检查。
5. 点击右下角添加应用规则，填写应用包名与主标语（副标语、点击气泡可选），返回桌面长按对应图标即可查看效果。

---

### 📄 开源协议

本项目基于原仓库 [TheKingBucket001/Lauso](https://github.com/TheKingBucket001/Lauso)（作者 Bucket）衍生，继续遵循 [GNU General Public License v3.0](LICENSE) 开源协议。
