<h1 align="center">Freefall · 中文汉化版</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/macOS-14%2B-black?logo=apple" alt="macOS 14 或更高版本">
  <img src="https://img.shields.io/badge/upstream-v0.3.0-lightgrey" alt="上游版本 v0.3.0">
</p>

<p align="center"><b>开源版屏幕语音助手——说出想法，它来点击。</b></p>

这是 [Freefall](https://github.com/walidboulanouar/freefall) v0.3.0 的**非官方中文汉化版**，将 macOS 应用界面、引导流程、设置项、诊断信息以及大脑端用户提示翻译为简体中文。功能与上游版本完全一致，未修改任何产品逻辑。

原版英文说明见 [README.en.md](README.en.md)。

## 汉化内容

- **应用界面**：命令框、7 个设置分页（通用 / 语音 / 模型 / 安全 / 快捷键 / 隐私 / 关于）、引导流程、历史窗口、诊断报告、权限与错误提示。
- **状态与提示**：状态标签、实时模式说明、快捷键冲突提示、模型与大脑启动错误说明。
- **大脑端消息**：任务失败 / 超时 / 停止、命令被拒绝、操作锁冲突等面向用户的提示。

为保证协议兼容，客户端与大脑之间的内部状态标签、模型名、服务商名、API 密钥名、快捷键键名等保持原文。

## 安装

### 方式一：下载 Release 包（推荐）

1. 从本仓库的 [Releases](../../releases) 下载 `Freefall-zh-v0.3.0-arm64.zip` 并解压。
2. 将 `Freefall.app` 移动到 `/Applications`。
3. 首次打开时如提示「无法验证开发者」，在终端执行：

   ```bash
   xattr -cr /Applications/Freefall.app
   ```

4. 打开应用，按提示授予**屏幕录制**、**辅助功能**、**麦克风**权限。汉化版重新签名后权限需重新授予一次，这是 macOS 的正常行为。

> 需要 Apple silicon Mac 与 macOS 14 或更高版本。Intel Mac 不受上游支持。

### 方式二：从源码构建

```bash
git clone <你的仓库地址> && cd freefall-zh
make app
open app/build/Freefall.app
```

`make app` 会创建 Python 虚拟环境并构建 `Freefall.app`。本地构建为 ad-hoc 签名，频繁重建时建议用 `make app-stable` 保持权限授权。

## 使用

- 打开应用后，点击菜单栏图标或按 `⇧⌘空格` 打开命令框。
- 按住 `⌥⇧空格` 说话，或在命令框中直接输入请求。
- 模型、语音和安全设置均在「设置」中配置；即时指令无需模型。

完整功能说明与常见问题见 [README.en.md](README.en.md)。

## 许可证与致谢

- 本项目沿用上游的 [MIT 许可证](LICENSE)，版权归 Freefall contributors 所有。
- 汉化内容由本仓库维护，**与上游作者无关**，并非官方版本。
- 原项目：[github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)。

## 目录结构

```
.
├── app/                  Swift 应用源码（已汉化）
├── src/freefall/         Python 大脑源码（已汉化）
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
└── CHANGELOG.md          汉化变更记录
```
