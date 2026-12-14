# FL Composer · 全民编曲

> 把一句话的灵感，写成可编辑的 FL Studio 原生工程。Windows 桌面编曲工作台，离线优先。

![License](https://img.shields.io/badge/license-Proprietary-b3123f)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-181517)
![Version](https://img.shields.io/badge/version-6.10-b3123f)
![Source](https://img.shields.io/badge/source-Closed-6a6166)

**官方网站**：<https://1752370874-blip.github.io/FLComposer/>

![FL Composer 整曲工作室](https://1752370874-blip.github.io/FLComposer/assets/hero.webp)

## 下载

最新版本：**[v6.10](https://github.com/1752370874-blip/FLComposer/releases/tag/v6.10)**（2026-12-15）

| 文件 | 大小 | 说明 | 下载 |
| --- | --- | --- | --- |
| `FLComposer-6.10.exe` | 180.2 MB | Windows x64 单文件绿色版 | [下载](https://github.com/1752370874-blip/FLComposer/releases/download/v6.10/FLComposer-6.10.exe) |
| `SHA256SUMS-6.10.txt` | < 1 KB | 校验值 | [下载](https://github.com/1752370874-blip/FLComposer/releases/download/v6.10/SHA256SUMS-6.10.txt) |

SHA-256（`FLComposer-6.10.exe`）：

```text
C9F739A6FD92EB19C77624A2DC3A1B2FE4564F68A2B97A2323A4F1E943E23198
```

全部版本：[Releases](https://github.com/1752370874-blip/FLComposer/releases)

## 它能做什么

FL Composer 是一款面向 Windows 的编曲工作台。用一句自然语言描述情绪、曲风与画面，它在本地生成段落、和弦、分轨与混音架构，最终落成可以直接继续编辑的原生 `.flp` 工程。

- **整曲工作室**：输入一句话（可指定调式、BPM、简谱或和弦进行），生成带段落、和弦时间线与整曲能量弧线的整曲蓝图；支持整曲 / 本段试听、重摇本段、能量加减与锁定主旋律。
- **33 种曲风**：电音 EDM 20 种、流行 4 种、国风 3 种、二次元 ACG 3 种、纯音乐 3 种，从 Melodic Dubstep、Future Bass 到国风古韵与 Lo-Fi。
- **专业编制与混音**：支持 22 轨轻量、52 轨专业大编制与 100 轨旗舰编制；分轨汇入子总线，配备共享 Send、底鼓侧链避让与母带总链。
- **分段精修**：按小节调整速度、密度、律动与尾段力度；每个声部可换音色、调八度、调力度、独奏或静音；支持钢琴窗脚本桥接（FL Studio 21.1+）。
- **参考与学习**：内置 37 个参考工程的编排统计，可分析本地 FLP；从曲风参考、试听反馈与已导出工程中沉淀编曲技巧。
- **可选 AI 编曲总监**：默认完全离线；需要时可接入本机 Ollama（Qwen3-8B + Qwen3.5-4B 双模型协同）或兼容 API，参与动机、和声与情绪弧线规划。
- **原生 FL 集成**：审核音轨、乐器与音符数后，一次确认写入并打开 FL Studio；生成独立可编辑的 Pattern 与 Playlist 编排。

## 运行要求

- **系统**：Windows 10 / 11 x64
- **FL Studio**：21.0.3 及以上支持整段 FLP 写入；21.1 及以上支持钢琴窗脚本桥接
- **网络**：默认全程离线生成，无需联网或 API Key；可选 AI 功能需自备本机 Ollama 或兼容 API

## 关于本仓库

本仓库（`main` 分支）是**闭源（专有）软件的发布与说明页**，仅保留：

- 本说明（`README.md`）
- 许可协议（`LICENSE`）

**软件源代码不在本仓库或任何公开渠道提供。** 官方网站页面托管于本仓库的 `gh-pages` 分支（仅含页面与界面截图，不含软件源代码）。从本仓库 Releases 下载的二进制文件仅授予「安装与使用」的权利，不授予复制、修改、反编译、再分发或商业使用的权利，详见 [LICENSE](LICENSE)。

## 许可

专有软件许可协议（EULA）：仅许可**免费下载与使用**；禁止复制、修改、反编译、再分发及商业使用；使用本软件生成的音乐工程与音频内容归使用者自行支配。完整条款见 [LICENSE](LICENSE)。

## 第三方组件

- **Qt / PyQt6**：界面库，PyQt6 采用 GPL v3 / 商业双重许可，Qt 组件遵循各自许可；相关组件的使用与分发以其各自许可为准。
- **音色采样**：部分 WAV 采样来自 Versilian Community Sample Library（VCSL）与 VSCO 2 Community Edition，按 CC0 1.0 公共领域贡献发布。
- **FL Studio**：Image-Line 的产品与商标，本软件与 Image-Line 无关联；FL Studio 的使用受其自身许可约束。
- **可选模型服务**：Ollama、DeepSeek、OpenAI 等由使用者自行配置，相关服务受其各自条款约束。

---

© 2026 1752370874-blip（岁月在天河）。保留所有权利。 FL Composer 为闭源专有软件，本站点仅用于软件发布与说明。
