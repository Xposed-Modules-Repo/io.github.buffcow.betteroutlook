# BetterOutlook

[English](https://github.com/Xposed-Modules-Repo/io.github.buffcow.betteroutlook/blob/main/README.md) · **简体中文**

> 让 Outlook 更好用。为 Android 版 Outlook 打造的轻量级 LSPosed 增强模块。

BetterOutlook 仅在 Outlook 主进程中运行，无需修改原版 APK。

## 安装与启用

1. 打开 [LSPosed 模块仓库的 BetterOutlook 发布页](https://github.com/Xposed-Modules-Repo/io.github.buffcow.betteroutlook/releases)，
   在 **Assets** 中下载并安装 `.apk` 文件。
2. 在 LSPosed 中启用 **BetterOutlook**，并在作用域中勾选 **Microsoft Outlook**（`com.microsoft.office.outlook`）。
3. 强行停止 Outlook 后重新打开。
4. 在 Outlook 中打开「设置 → 更多 → BetterOutlook」，按需配置模块。

本机所有账号共用模块设置。「修复邮件滚动」和「提前显示翻译栏」默认关闭。
如需恢复原有行为，在 LSPosed 中停用模块并重启 Outlook 即可。

## 功能

| 功能                      | 说明                                                           | 最低 Xposed API |
|---------------------------|----------------------------------------------------------------|:---------------:|
| **收件箱去广告**          | 拦截广告请求，移除收件箱中的广告和占位。                       |       101       |
| **一键全部已读**          | 点工具栏按钮并确认，即可将当前文件夹的所有邮件标为已读。       |       101       |
| **垃圾邮件未读数**        | 文件夹列表和收藏夹中的「垃圾邮件」只显示未读数。               |       101       |
| **多选时优先标为已读**    | 混选已读和未读邮件时，优先显示「标为已读」。                   |       101       |
| **修复邮件滚动**          | 让邮件头和翻译栏随正文滚动，修复部分长邮件无法惯性滚动的问题。 |       101       |
| **[邮件翻译](#邮件翻译)** | 在邮件内切换翻译引擎和目标语言，支持双语对照和译文缓存。       |       101       |
| **BetterOutlook 设置**    | 在 Outlook 设置中统一管理功能开关和翻译偏好。                  |       101       |

> **一键全部已读无法撤销。** 操作范围包括「重点」和「其他」两个标签页及尚未下载的邮件。在统一收件箱中，所有账号都会受到影响。

### 邮件翻译

打开「设置 → 更多 → BetterOutlook → 邮件翻译」，或在邮件翻译栏点「… → 翻译设置」。
点引擎名称可配置并测试连接，点右侧单选按钮可设为默认引擎。

- **微软翻译**（默认）和 **Google 翻译**无需密钥，使用的非公开接口可能限流或失效。
- **微软 Azure**、**AI 翻译**和 **DeepL 翻译**需要 API 密钥，测试连接和翻译邮件可能产生费用。

翻译服务商和自定义代理可读取待翻译的正文，请只翻译允许分享的内容。译文默认在本机加密保存，最长 7 天。
可在翻译设置中清空所有账号的缓存。

引擎配置、显示方式和自定义代理详见主项目的[邮件翻译指南](https://github.com/buffcow/BetterOutlook/blob/main/README.zh-CN.md#邮件翻译)。

## 兼容性

| 组件    | 要求                               |
|---------|------------------------------------|
| Android | 10（API 29）及以上                 |
| ABI     | 仅支持 `arm64-v8a`                 |
| LSPosed | 支持现代 Xposed API 101 及以上版本 |

当前适配基于 Outlook **5.2648.2**（版本代码 **82648023**）。Outlook 更新后，部分功能可能失效。
模块界面跟随 Outlook 的语言设置，在 Android 10 和 11 上可能使用系统语言。

### 更新模块

覆盖安装新版 APK 前，请关闭已打开的邮件和「一键全部已读」确认弹窗，退出 Outlook 和 BetterOutlook 设置页，并等待翻译请求结束。

- **Xposed API 101** — 每次更新模块后都需要重启 Outlook。
- **Xposed API 102 及以上版本** — 支持自动热重载。如果热重载未生效，或旧版模块不支持热重载，请重启一次 Outlook。

## 问题排查

如果 Outlook 设置中没有「BetterOutlook」，请检查 LSPosed 中的模块作用域并重启 Outlook。
如果收件箱仍然显示广告，请确认已开启「收件箱去广告」。开关在 Outlook 下次检查广告位或请求广告时生效。

在 LSPosed 日志中搜索 `BetterOutlook`。向[主项目反馈问题](https://github.com/buffcow/BetterOutlook/issues)时，
请附上 BetterOutlook 和 Outlook 的版本、出现问题的页面和相关日志。分享日志前请先移除个人信息。

## 源码与许可证

[BetterOutlook 源码](https://github.com/buffcow/BetterOutlook) · [Apache License 2.0](https://github.com/buffcow/BetterOutlook/blob/main/LICENSE)
