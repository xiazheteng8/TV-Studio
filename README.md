<div align="center">

# TV Studio

### 让电视管理，回到你的掌控之中。

面向 Android TV / Google TV 的桌面管理工作台<br>
连接设备、投屏遥控、安装应用、管理桌面与系统精简，在一个界面中完成。

![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-111827?style=flat-square&logo=apple&logoColor=white)
![Android TV](https://img.shields.io/badge/Android_TV-3DDC84?style=flat-square&logo=android&logoColor=white)
[![Release](https://img.shields.io/github/v/release/xiazheteng8/TV-Studio?style=flat-square&label=Release)](https://github.com/xiazheteng8/TV-Studio/releases)

**[下载 TV Studio](https://github.com/xiazheteng8/TV-Studio/releases) · [界面预览](#界面预览) · [快速上手](#快速上手) · [视频教程](#视频教程) · [反馈问题](https://github.com/xiazheteng8/TV-Studio/issues)**

</div>

---

## 从日常管理，到按需精简

**TV Studio｜瞎折腾 TV 助手** 将 ADB 连接、scrcpy 投屏、APK 安装、文件管理与应用精简整合为一套图形化工作流。日常装软件、在电脑上操作电视，或梳理预装应用，都可以从同一个工作台开始。

支持 **Windows、macOS Apple 芯片和 macOS Intel 芯片**。应用扫描、分类与 AI 分析帮助你理解设备，具体操作由你逐项复核后决定。

## 界面预览

**电视工作台 · 画面与控制集中呈现**

![TV Studio 电视工作台，包含投屏入口、截屏录屏与遥控面板](docs/images/workspace.jpg)

<details>
<summary><strong>查看 APK 安装界面</strong></summary>

核对软件名称、完整包名与版本信息，再选择安装。

![TV Studio APK 安装界面，展示软件名称、包名、版本与安装入口](docs/images/apk-install.jpg)

</details>

*以上为仓库附带 Windows 3.0.1 客户端的真实截图，拍摄时未连接电视；不同版本与平台的界面可能有所差异。3.2.0 功能以对应发布包为准。*

## 核心能力

| 能力 | 使用场景 |
| --- | --- |
| **灵活连接设备** | 支持有线、无线 IP 与无线调试配对码连接，保留连接记录，方便再次访问。 |
| **投屏与遥控** | 基于 [scrcpy](https://github.com/Genymobile/scrcpy) 查看电视画面，支持独立窗口、截屏、录屏，以及方向键、返回和音量控制。 |
| **APK 与文件管理** | 导入或拖入 APK，识别应用名称和包名；浏览设备文件，完成日常管理。 |
| **应用扫描与精简** | 快速扫描建立应用清单，深度扫描补全名称；按需停用、卸载或备份 APK。 |
| **桌面管理** | 安装第三方桌面，支持 Aerial 桌面适配，提供原厂桌面 APK 备份入口。 |
| **AI 辅助分析** | 支持 API、本地 AI Agent 与 AI 对话文件，通过导出、分析、导回的流程辅助复核应用。 |

## 下载与安装

前往 **[GitHub Releases](https://github.com/xiazheteng8/TV-Studio/releases)**，展开对应版本的 **Assets**，选择与你的电脑匹配的安装包。

以下为 **3.2.0** 的文件名：

| 平台 | 下载文件 | 安装方式 |
| --- | --- | --- |
| Windows | `TVStudio-3.2.0-Windows-Setup.exe` | 运行安装程序 |
| macOS · Apple 芯片 | `TVStudio-3.2.0-macOS-AppleSilicon.zip` | 解压后打开 TV Studio |
| macOS · Intel 芯片 | `TVStudio-3.2.0-macOS-Intel.zip` | 解压后打开 TV Studio |
| 源码包 | `TVStudio-3.2.0-Source.zip` | 用于查看与研究源码 |

首次使用前，请在电视上开启 ADB 调试，并留意电视端的授权提示。

### 3.2.0 更新亮点

- **扩展至 macOS**：分别提供 Apple 芯片与 Intel 芯片客户端。
- **完善应用分类与系统保护**：修复 Windows 自动分类，减少部分系统组件被误归为「深度精简」的情况。
- **常用软件卡片安装**：提供盒子伴侣、小白文件管理器、Aptoide TV、Emotn Store、FlClash、Hiddify 等应用的安装入口。
- **接口配置推荐**：安装页支持复制「我的电视零 / 影视仓」的点播与直播地址，并可在浏览器中打开更多配置。接口来自网络收集，可用性以实际测试为准。

## 快速上手

### 1. 打开电视调试功能

在电视的「设置 → 关于」中找到系统版本、版本号或产品型号，连续点击，直到出现开发者模式提示。随后回到设置，开启 **ADB 调试**或**无线调试**。菜单名称与点击次数因设备而异。

### 2. 选择连接方式

| 连接方式 | 操作要点 |
| --- | --- |
| 有线连接 | 连接设备后，在 TV Studio 中选择已识别的设备。 |
| 无线 IP | 确保电脑与电视网络互通，输入电视 IP 与 ADB 连接端口。 |
| 无线配对码 | 按电视显示的信息完成配对，再使用无线调试页面上的**连接端口**建立连接。配对端口与连接端口可能不同。 |

连接时，在电视上确认电脑的调试授权。设备显示已连接后，即可使用投屏、遥控、截屏、录屏、APK 安装或文件管理。

### 3. 按需整理电视应用

| 步骤 | 建议操作 |
| --- | --- |
| **扫描应用** | 快速扫描获取清单；需要识别应用名称时，再运行深度扫描。两次扫描更新同一份列表。 |
| **选装新桌面** | 可安装 Aerial 或其他桌面。设为默认后，先在电视上测试主页键是否正常。 |
| **复核并精简** | 按「普通精简」或「深度精简」筛选，也可参考 AI 分析。逐项核对用途，先少量停用并观察，再决定是否卸载。 |
| **处理原厂桌面（可选）** | 可备份 APK、卸载或跳过。卸载前，务必确认另一套可用桌面已设为默认；部分设备会限制此操作。 |

扫描、分析与精简任务运行时，仍可使用配对、投屏、截屏、录屏和文件浏览。切换设备前会先结束旧设备上的扫描或分析；已提交的停用、卸载操作会在原设备上完成。

## AI 辅助分析

除了在软件内配置 API 或本地 AI Agent，也可以通过文件与 AI 助手协作：

1. 在「AI 对话分析」中导出任务 JSON。
2. 将文件交给 AI 助手，请其按任务要求返回 JSON。
3. 将结果导回 TV Studio，在应用列表中逐项复核后再操作。

任务文件可能包含设备地址、包名与应用列表。发送给外部 AI 前，请先检查文件内容。

## 精简与恢复说明

> **扫描分类与 AI 建议均为辅助信息。** 不同品牌、型号、固件的系统依赖不同；错误停用或卸载系统组件，可能造成部分功能异常、黑屏或无法进入桌面。

- 保留系统底层、设置、输入法、USB、HDMI、Wi-Fi、遥控、开机引导与恢复等关键组件。被 TV Studio 识别为受保护的组件会拦截停用和卸载。
- 精简前备份重要数据，确认可以重新连接 ADB，并了解设备的恢复方式。**APK 备份仅保存安装包，不包含应用数据。**
- 对用途不确定的应用，先少量停用并观察。如需同时精简与安装软件，先完成精简，再执行安装。

<details>
<summary><strong>精简后出现异常，如何恢复？</strong></summary>

如果设备仍能连接 ADB，可先从恢复入口尝试撤销最近一次精简，或选择需要恢复的应用。恢复是否成功取决于设备与应用状态。

如果电视已无法进入桌面或连接 ADB，请按照对应品牌、型号的官方说明使用 Recovery。恢复出厂设置会清除设备上的数据与设置，应作为最后手段。

</details>

## 视频教程

- [3.2.0 版本教程](https://youtu.be/L17_W1zmLpc)
- [基础操作教程](https://youtu.be/TDOmv45A0f8)

## 反馈与支持

欢迎通过 [GitHub Issues](https://github.com/xiazheteng8/TV-Studio/issues) 报告问题。为了便于定位，请提供：

- TV Studio 版本与电脑操作系统；
- 电视品牌、型号及连接方式；
- 复现步骤、预期结果与实际现象。

分享日志或截图前，请移除设备地址、配对码与 API Key。

## 致谢与第三方组件

感谢 [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) 及其贡献者。TV Studio 的投屏与设备控制能力基于 scrcpy，相关许可请参阅 [scrcpy 项目仓库](https://github.com/Genymobile/scrcpy)。其他资源来源与组件说明见 [THIRD-PARTY.md](THIRD-PARTY.md)。

---

<div align="center">

**TV Studio · 瞎折腾 TV 助手**<br>
让每一次连接，都离理想的电视体验更近一步。

[下载体验](https://github.com/xiazheteng8/TV-Studio/releases) · [提交建议](https://github.com/xiazheteng8/TV-Studio/issues) · [关注项目](https://github.com/xiazheteng8/TV-Studio)

</div>
