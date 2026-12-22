<h1 align="center">SayAll</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 or later">
  <img src="https://img.shields.io/badge/version-v2.1.0-lightgrey" alt="Version v2.1.0">
</p>

<p align="center"><b>开源语音屏幕助手——说出想法，它来点击。</b></p>

SayAll 是一个基于 [Freefall](https://github.com/walidboulanouar/freefall) v0.3.0 的**非官方中文衍生版**。它将 macOS 应用界面、引导流程、设置项、诊断信息，以及大脑端用户提示完整翻译为简体中文，并使用独立的品牌名与新图标。v2.0.0 在功能完全保留的前提下优化了启动与端到端任务链路性能；v2.1.0 同步了全套中文测试断言并补齐品牌一致性。

上游英文说明见 [README.en.md](README.en.md)。

## 主要特性

- **全中文界面**：命令框、7 个设置分页（通用 / 语音 / 模型 / 安全 / 快捷键 / 隐私 / 关于）、引导流程、历史窗口、诊断报告、权限与错误提示。
- **中文状态提示**：状态标签、实时模式说明、快捷键冲突提示、模型与大脑启动错误说明。
- **中文大脑消息**：任务失败 / 超时 / 停止、命令被拒绝、操作锁冲突等面向用户的提示。
- **独立品牌**：应用显示名为 SayAll，配有全新的苹果风格图标。
- **性能优化（v2.0）**：大脑冷启动就绪探测提速，决策轮次并行化 I/O 并消除冗余上下文构建；功能与 v0.3.0-sayall 完全一致。详见 [CHANGELOG.md](CHANGELOG.md)。

为保证协议兼容，客户端与大脑之间的内部状态标签、模型名、服务商名、API 密钥名、快捷键键名等保持原文；内部技术标识符（bundle id、模块名、Python 包名）也保持上游值，以确保权限授权、钥匙串与更新校验正常工作。

## 安装

### 方式一：下载 Release 包（推荐）

1. 从本仓库的 [Releases](../../releases) 下载 `SayAll-v2.1.0-arm64.zip` 并解压。
2. 将 `SayAll.app` 移动到 `/Applications`。
3. 首次打开时如提示「无法验证开发者」，在终端执行：

   ```bash
   xattr -cr /Applications/SayAll.app
   ```

4. 打开应用，按提示授予**屏幕录制**、**辅助功能**、**麦克风**权限。重新签名后权限需重新授予一次，这是 macOS 的正常行为。

> 需要 Apple silicon Mac 与 macOS 14 或更高版本。Intel Mac 不受上游支持。

### 方式二：从源码构建

```bash
git clone <你的仓库地址> && cd sayall
make app
open app/build/Freefall.app
```

`make app` 会创建 Python 虚拟环境并构建应用。本地构建为 ad-hoc 签名，频繁重建时建议用 `make app-stable` 保持权限授权。构建产物沿用上游的可执行文件名以兼容启动脚本，显示名为 SayAll。

## 使用

- 打开应用后，点击菜单栏图标或按 `⇧⌘空格` 打开命令框。
- 按住 `⌥⇧空格` 说话，或在命令框中直接输入请求。
- 模型、语音和安全设置均在「设置」中配置；即时指令无需模型。

完整功能说明与常见问题见 [README.en.md](README.en.md)。

## 许可证与致谢

- 本项目沿用上游的 [MIT 许可证](LICENSE)，版权归 Freefall contributors 所有。
- 本仓库为独立维护的汉化衍生版，**与上游作者无关**，并非官方版本。
- 原项目：[github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)。

## 目录结构

```
.
├── app/                  Swift 应用源码（已汉化并改为 SayAll 品牌）
├── src/freefall/         Python 大脑源码（已汉化并改为 SayAll 品牌）
├── clients/              macOS / Windows / Linux 客户端
├── protocol/             通信协议定义
├── scripts/              构建与检查脚本
├── tests/                测试
├── docs/                 文档
├── assets/               图标与素材
├── Makefile              构建入口
├── pyproject.toml        Python 项目配置
├── README.md             本说明（中文）
├── README.en.md          上游原版说明（英文）
└── CHANGELOG.md          变更记录
```
