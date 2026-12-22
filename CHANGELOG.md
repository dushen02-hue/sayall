# 变更记录

本文件记录 SayAll（中文衍生版）的变更。上游功能变更见 [原项目发布页](https://github.com/walidboulanouar/freefall/releases)。

## v0.3.0-sayall (2026-12-22)

首个 SayAll 版本，基于上游 `v0.3.0`（commit `8fc22dd`）。

### 中文汉化
- 翻译 48 个 Swift 源文件中的界面文案：命令框、设置 7 个分页、引导流程、历史窗口、诊断报告、快捷键冲突提示、权限与错误说明、状态标签等。
- 翻译 Python 大脑端面向用户的提示：任务失败 / 超时 / 停止、命令拒绝、操作锁冲突等。
- 内部状态标签、模型名、服务商名、API 密钥名、快捷键键名保留原文以保证兼容。

### 独立品牌
- 应用显示名改为 SayAll，采用全新的苹果风格 squircle 渐变图标（蓝紫渐变 + 语音波形）。
- 面向用户的文案中品牌名统一改为 SayAll。

### 发布内容
- 提供 SayAll.app 压缩包，使用与上游一致的 ad-hoc 签名和 entitlements。

### 兼容性说明
- 内部技术标识符（bundle id `ai.freefall.app`、Swift 模块名、Python 包名 `freefall`）保持上游值，以确保 TCC 权限、钥匙串与更新校验正常工作。
- 首次打开需执行 `xattr -cr` 并重新授予权限。
