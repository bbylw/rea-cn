<div align="center">

<img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/rea-logo.png" alt="REA：逆向一切 标志" width="200">

# REA：逆向一切

**看到喜欢的功能，弄清它的工作原理，深入到二进制层面。**

向你的编程智能体询问某个应用、游戏或网站。REA 让它深入内部查看，<br />
解释功能如何运作、展示证据，并为你的项目实现一个类似的版本。

[![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=flat-square&logo=github)](https://github.com/morluto/rea/stargazers)
[![Monthly npm downloads](https://img.shields.io/npm/dm/rea-agents?style=flat-square&label=npm%20downloads)](https://www.npmjs.com/package/rea-agents)
[![MIT license](https://img.shields.io/badge/license-MIT-f4c430?style=flat-square)](https://raw.githubusercontent.com/morluto/rea/main/LICENSE)
[![skills.sh](https://skills.sh/b/morluto/rea?style=flat-square)](https://skills.sh/morluto/rea/reverse-engineer-anything)

<sub>[English](https://github.com/morluto/rea/blob/main/README.md) · **简体中文** · [繁體中文](https://github.com/morluto/rea/blob/main/docs/readme/README_zh-TW.md) · [日本語](https://github.com/morluto/rea/blob/main/docs/readme/README_ja.md) · [한국어](https://github.com/morluto/rea/blob/main/docs/readme/README_ko.md) · [Türkçe](https://github.com/morluto/rea/blob/main/docs/readme/README_tr.md) · [Русский](https://github.com/morluto/rea/blob/main/docs/readme/README_ru.md) · [Tiếng Việt](https://github.com/morluto/rea/blob/main/docs/readme/README_vi.md) · [ไทย](https://github.com/morluto/rea/blob/main/docs/readme/README_th.md) · [Deutsch](https://github.com/morluto/rea/blob/main/docs/readme/README_de.md) · [Español](https://github.com/morluto/rea/blob/main/docs/readme/README_es.md) · [Français](https://github.com/morluto/rea/blob/main/docs/readme/README_fr.md) · [Українська](https://github.com/morluto/rea/blob/main/docs/readme/README_uk.md) · [Polski](https://github.com/morluto/rea/blob/main/docs/readme/README_pl.md) · [Português (Brasil)](https://github.com/morluto/rea/blob/main/docs/readme/README_pt-BR.md) · [العربية](https://github.com/morluto/rea/blob/main/docs/readme/README_ar.md) · [فارسی](https://github.com/morluto/rea/blob/main/docs/readme/README_fa.md) · [Bahasa Indonesia](https://github.com/morluto/rea/blob/main/docs/readme/README_id.md) · [Italiano](https://github.com/morluto/rea/blob/main/docs/readme/README_it.md) · [Ελληνικά](https://github.com/morluto/rea/blob/main/docs/readme/README_el.md) · [മലയാളം](https://github.com/morluto/rea/blob/main/docs/readme/README_ml.md) · [Roman Urdu](https://github.com/morluto/rea/blob/main/docs/readme/README_ur-Latn.md) · [Română](https://github.com/morluto/rea/blob/main/docs/readme/README_ro.md) · [Български](https://github.com/morluto/rea/blob/main/docs/readme/README_bg.md) · [हिन्दी](https://github.com/morluto/rea/blob/main/docs/readme/README_hi.md) · [Nederlands](https://github.com/morluto/rea/blob/main/docs/readme/README_nl.md) · [বাংলা](https://github.com/morluto/rea/blob/main/docs/readme/README_bn.md)</sub>

<a href="https://rea.tools/zh-CN/get-started/"><img alt="开始使用" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="https://discord.gg/GkcryMnJDM"><img alt="加入我们的 Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a> <a href="https://x.com/intent/follow?screen_name=reatools"><img alt="在 X 上关注 REA" src="https://img.shields.io/badge/Follow%20us%20on%20X-000000?style=for-the-badge&logo=x&logoColor=white" height="40"></a>

<br />

<img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/hero.jpg" alt="你的编程智能体询问 REA：/usr/bin/true 是做什么的。REA 在 Hopper 中打开它，找到位于 0x100000368 的入口点，并展示两条指令：mov w0, #0x0 和 ret。程序报告成功并退出。" width="1000" />

<sub>REA 为智能体在 Hopper 中打开一个真实程序。答案附带了背后的指令。</sub>

</div>

## REA 能做什么

在某个应用里看到想加入自己产品的功能？让你的智能体用 REA 去调查。即使没有源代码，它也能检查这个应用、解释功能如何运作、展示证据，并为你的项目实现一个类似的版本。

REA 把你的智能体连接到分析工具，用来检查原生二进制文件、JavaScript 和 Electron 应用、.NET 程序集以及网站。你也可以在终端里使用同样的工具。分析在你自己的电脑上运行，结果会附上支撑每个结论的证据和局限。

## 快速开始

**[按照 rea.tools 上的设置指南操作](https://rea.tools/zh-CN/get-started/)**。它会针对你的电脑和智能体逐步讲解，并提供一段可以直接粘贴的提示词，让智能体替你完成 REA 的设置。

从没用过 AI 编程助手？先看[新手指南](https://rea.tools/zh-CN/guides/new-to-ai-agents/)。第一次听说逆向工程？读读[什么是逆向工程](https://rea.tools/zh-CN/guides/what-is-reverse-engineering/)。

安装好 [Node.js](https://rea.tools/zh-CN/get-started/#install-node) 后，在你打算分析的项目之外的一个可信文件夹中运行：

```bash
npx rea-agents setup
```

选择你的智能体，批准设置计划，然后重启智能体。设置流程会先备份你现有的配置。原生分析可以使用你已有的 Hopper、Ghidra、IDA 或 Kuna；设置流程也可以在征得你同意后为你安装 Hopper。然后试试[你的第一次调查](https://rea.tools/zh-CN/first-investigation/)。

以后要更新时，再次运行 `npx rea-agents@latest setup`，或者直接让智能体帮你更新 REA。请只从本仓库、[rea.tools](https://rea.tools/zh-CN/) 或 [rea-agents npm 包](https://www.npmjs.com/package/rea-agents)获取 REA。

设置流程支持[这些智能体](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md#supported-agents)；其他支持本地 MCP 服务的智能体可以使用[手动注册](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md#mcp-registry)。[安装指南](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md)还介绍了更新和故障排查。

## 案例展示

每个示例都从向智能体提出的一个问题开始。阅读案例，看看 REA 返回了哪些证据，以及结果是如何验证的。

### 恐龙游戏：改变它的运行速度

<a href="https://rea.tools/zh-CN/examples/dino-lab/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/dino.jpg" alt="重建的恐龙游戏正在跳跃，旁边有速度滑块，以及智能体的回答：速度从 6 开始，只要低于 13，每次更新增加 0.001。" width="800" /></a>

找到让游戏加速的规则，然后带着速度滑块把它重建出来。
[试玩重建的游戏](https://rea.tools/zh-CN/examples/dino-lab/)

### Notion：追踪一次复制，从页面到剪贴板

<a href="https://rea.tools/zh-CN/showcase/notion/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/notion.jpg" alt="Notion 复制操作的路径：从页面经过 preload 和主进程到达 Electron 的剪贴板，由 notion:clipboard:write 通道连接。" width="800" /></a>

一步步追踪 Notion 桌面应用如何复制文本和 HTML，并给出每一步的代码。[阅读案例](https://rea.tools/zh-CN/showcase/notion/)

### Aegis：重建一个 Android 应用的登录验证码

<a href="https://rea.tools/zh-CN/showcase/aegis/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/aegis.jpg" alt="一个演示：把时钟时间转换为 30 秒的时间段和六位验证码，旁边是智能体的回答：应用把时间段编号与账户密钥混合计算。" width="800" /></a>

找出 Aegis 身份验证器如何生成六位登录验证码，然后用一个可以拨动的时钟重建这个计算。[阅读案例](https://rea.tools/zh-CN/showcase/aegis/)

### DX-Ball：还原游戏的声音左右定位

<a href="https://rea.tools/zh-CN/showcase/dx-ball/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/dx-ball.jpg" alt="DX-Ball 的声音定位计算：从位于 0x00406400 的函数到可维护的 C 代码，并用 3,205 个原始用例验证。" width="800" /></a>

还原砖块的位置如何决定你听到撞击声的方向，并用 3,205 个用例把重建的 C 代码与原版对照检查。
[阅读案例](https://rea.tools/zh-CN/showcase/dx-ball/) ·
[重建项目仓库](https://github.com/N0zoM1z0/dx-ball)

### CTF：破解一个 flag 校验程序

<a href="https://rea.tools/zh-CN/showcase/ctf/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/ctf.jpg" alt="flag 校验程序的其中一个掩码只选中一个位置，旁边是智能体的回答：26 个掩码给出 26 个方程，解出它们就得到 flag。" width="800" /></a>

找出 DownUnderCTF 中 masked squares 题目的校验逻辑，把它们转化为方程，并用原始程序确认 flag。
[阅读案例](https://rea.tools/zh-CN/showcase/ctf/)

### TH04：还原 DOS 游戏的环形弹幕

<a href="https://rea.tools/zh-CN/showcase/th04/"><img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/readme/th04.jpg" alt="两个各含 16 颗子弹的弹幕环，一个方向固定，一个瞄准玩家，子弹之间相隔 16 个角度单位。" width="800" /></a>

找出这款 PC-98 游戏如何排布一圈子弹，并让它瞄准玩家。
[阅读案例](https://rea.tools/zh-CN/showcase/th04/) ·
[重建项目仓库](https://github.com/N0zoM1z0/th04)

[查看全部案例](https://rea.tools/zh-CN/showcase/)

用 REA 分析过有趣的东西？欢迎通过 [issue](https://github.com/morluto/rea/issues) 或 [pull request](https://github.com/morluto/rea/pulls) 分享，说明目标、你的问题和你的发现。

## REA 的工作原理

1. **你提问**：向智能体询问你电脑上的某个应用、游戏或网站。
2. **REA 深入查看**：替智能体检查它，借助 Hopper、Ghidra 或 IDA 等工具，找到功能背后的代码。
3. **智能体阅读证据**：包括代码、它在哪里被使用，以及哪些地方仍然未知。它还可以继续向 REA 追问。
4. **智能体运用所学**：解释这个功能，或者为你的项目实现并测试一个类似的版本。

智能体通过 MCP 连接 REA，命令行工具也执行同样的步骤。

<a id="current-status"></a>

## 可以分析什么

REA 支持原生二进制文件、JavaScript 和 Electron 应用、网站、.NET 程序集、Android 应用、固件，以及录制下来的运行时和网络活动。见[支持的目标与运行要求](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md)和[指南](https://rea.tools/zh-CN/guides/)。

<a id="choosing-a-deep-analysis-provider"></a>

进行原生反编译时，请选择支持你的目标格式和操作系统的分析提供方。见[选择深度分析提供方](https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md#choosing-a-deep-analysis-provider)。已经在用 Ghidra 或 IDA？请看[让 AI 编程助手使用 Ghidra 或 IDA](https://rea.tools/zh-CN/guides/ghidra-ida-ai-agent/)。

## 其他内容

- **命令行工具。** 在终端中运行同样的分析，例如 `npx -y rea-agents@latest analyze-javascript-application /path/to/app --json`。见 [CLI 与 Evidence 指南](https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md)。
- **供智能体练习的环境。** 为录制的网页会话或 Linux 桌面应用构建一个本地副本，让智能体可以练习任务并检查结果。见[构建 RL 环境](https://rea.tools/zh-CN/guides/rl-environments/)。

## 常见问题

想知道是否需要 Hopper、你的应用会不会被上传，或者出问题时该怎么办？[常见问题](https://rea.tools/zh-CN/faq/)里有答案，也随时欢迎你在 [Discord](https://discord.gg/GkcryMnJDM) 上提问。

## 文档

可以先阅读网站上的[实操指南](https://rea.tools/zh-CN/guides/)。具体选项、前提条件和结果契约见：

- [安装与设置](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md)：智能体注册、提供方配置、更新和卸载。
- [就绪检查与故障排查](https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md#check-readiness-for-your-task)：诊断特定智能体或分析引擎。
- [CLI 与 Evidence](https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md)：命令、提供方选择、快照、导入/导出和退出状态。
- [MCP 契约](https://github.com/morluto/rea/blob/main/docs/reference/mcp-contracts.md)和[智能体提示词](https://github.com/morluto/rea/blob/main/docs/getting-started/mcp-prompts.md)：工具结果、会话和引导式调查。
- [工具目录](https://github.com/morluto/rea/blob/main/docs/reference/mcp-contracts.md#generated-catalog)：自动生成的工具、提供方和 CLI 命令清单。

请按照 [SECURITY.md](https://github.com/morluto/rea/blob/main/SECURITY.md) 报告漏洞。

## 社区

- **[Discord](https://discord.gg/GkcryMnJDM)**：提问，分享你正在调查的内容。
- **[X (@reatools)](https://x.com/reatools)**：版本发布和新案例。
- **[GitHub issues](https://github.com/morluto/rea/issues)**：报告错误，或请求新功能、新文件格式。

## 参与贡献

欢迎帮助改进 REA！你可以[提交 issue](https://github.com/morluto/rea/issues) 报告错误或建议功能，也可以[提交 pull request](https://github.com/morluto/rea/pulls) 改进代码或文档。开发设置和检查见 [CONTRIBUTING.md](https://github.com/morluto/rea/blob/main/CONTRIBUTING.md)，验证流程见[测试指南](https://github.com/morluto/rea/blob/main/docs/development/testing.md)。

感谢每一位使用 REA、报告错误、测试构建和贡献修复的朋友。

<a href="https://rea.tools/zh-CN/contributors/">
  <img src="https://raw.githubusercontent.com/morluto/rea/main/website/public/contributors/avatars.png" alt="REA 贡献者" />
</a>

<a href="https://www.star-history.com/?repos=morluto%2Frea&amp;type=date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date&amp;theme=dark&amp;legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
    <img alt="REA 的 GitHub Star 历史" src="https://api.star-history.com/chart?repos=morluto/rea&amp;type=date" />
  </picture>
</a>

## 免责声明

负责任使用的相关指引请见 [DISCLAIMER.md](https://github.com/morluto/rea/blob/main/DISCLAIMER.md)。

本项目对非法或未经授权使用的立场涵盖所有 REA 版本、分发渠道和运行平台；
每份副本仍适用其随附的许可。

REA 用于合法的研究、教育、互操作性、软件保存，以及分析你拥有或获准检查的软件。

## 许可证

[MIT](https://raw.githubusercontent.com/morluto/rea/main/LICENSE)

REA 自行编写的代码采用 MIT 许可；第三方内容保留各自的许可和著作权声明。
依赖清单、许可原文及外部工具条款见[第三方声明](https://github.com/morluto/rea/blob/main/THIRD_PARTY_NOTICES.md)。

**用户须自行合法取得商用工具及所需使用权**，包括 IDA Pro / Hex-Rays 反编译器、
Hopper 和 JEB，并遵守各自许可。REA 不提供工具许可、密钥或激活权利；试用版和
演示版也须遵守厂商对用户、功能、自动化及输出分享的限制。不得使用破解副本、
窃取或违规共用密钥，也不得绕过许可限制。本指引不变更 MIT 或第三方许可。
