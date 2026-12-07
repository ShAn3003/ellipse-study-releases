<div align="center">

<a href="https://20033003.xyz/ellipse-study/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="76" alt="Ellipse Study">
  </picture>
</a>

<h1>Ellipse Study</h1>

<p><strong>把注意力，留给论文本身。</strong></p>
<p>为 Zotero 设计的个人阅读工作区<br>让论文、译文和思考留在同一个地方。</p>

<p>
  <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ShAn3003/ellipse-study-releases?style=flat-square&amp;label=release&amp;color=2a72de" alt="Latest release"></a>
  <a href="docs/INSTALL.md"><img src="https://img.shields.io/badge/Zotero-9%20%7C%2010-4a4741?style=flat-square" alt="Zotero 9 and 10"></a>
  <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><img src="https://img.shields.io/badge/status-preview-bc924c?style=flat-square" alt="Preview"></a>
</p>

<p>
  <a href="https://20033003.xyz/ellipse-study/"><strong>官网与体验</strong></a> ·
  <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><strong>下载插件</strong></a> ·
  <a href="#quick-start">快速开始</a> ·
  <a href="#documentation">文档</a> ·
  <a href="https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose">反馈</a>
</p>

<p><strong>简体中文</strong> | <a href="README_en.md">English</a></p>

</div>

<p align="center"><a href="https://20033003.xyz/ellipse-study/"><img src="assets/social-card.png" width="100%" alt="Ellipse Study 暖纸阅读工作区"></a></p>
<p align="center"><sub>界面示意 · 演示文库</sub></p>

**Ellipse Study** 将垂直标签、阅读主题、划词翻译、阅读记录与可选 Insight 放进同一个 Zotero 工作区。从打开论文，到读懂一个问题，让阅读顺着思路继续。

> **0.12.29 预览版已发布。** 统一设置、Insight 和概览等界面的边界与间距，改进窄窗口布局，并支持从本机 Codex 获取和选择可用模型。[查看发行说明 →](https://github.com/ShAn3003/ellipse-study-releases/releases/tag/v0.12.29)

<p align="center"><a href="#features">功能一览</a> · <a href="#reading-flow">阅读演示</a> · <a href="#quick-start">安装与连接</a> · <a href="#updates">更新渠道</a> · <a href="#documentation">文档导航</a> · <a href="#faq">常见问题</a></p>

---

<a id="features"></a>
## 功能一览

| | 阅读体验 | 提供什么 |
| :--- | :--- | :--- |
| **01** | **文献常驻** | 左侧垂直标签、分组、置顶与拖动排序，方便在多篇论文之间对照。 |
| **02** | **选中即译** | Zotero 原生选文弹层中的中、英、日译文；默认翻译无需用户填写密钥。 |
| **03** | **按自己的习惯读** | 原始、暖纸、夜间主题与专注模式，调整阅读界面的明暗与布局。 |
| **04** | **留下阅读痕迹** | 按 PDF 页码展示有效停留时间，回看时间花在哪里。 |
| **05** | **带着问题继续** | 可选 Insight，连接自己的模型 API、Pi Agent 或本机 Codex。 |
| **06** | **跨设备接续** | 可选 Sync，范围与可读记录的边界见[数据说明](docs/PRIVACY.md)。 |

标签、主题、阅读记录和默认划词翻译可以独立使用。Insight 需要配置模型服务；阅读时长表示有效停留，不代表完成率或理解程度。

<a id="reading-flow"></a>
## 一次连续的阅读

**打开论文 → 选中一句话 → 带着问题继续问。**

论文留在左侧，译文就地显示。需要解释时，再打开右侧 Insight，让当前论文和选文成为提问的上下文。

![Insight 阅读助手示意](assets/insight.png)

<details>
<summary><strong>展开查看：阅读工作区与划词翻译</strong></summary>

### 阅读工作区

![阅读工作区示意](assets/workspace.png)

### 划词翻译

![划词翻译示意](assets/translation.png)

</details>

<a id="quick-start"></a>
## 快速开始

### 1. 安装插件

1. 从 [GitHub Releases](https://github.com/ShAn3003/ellipse-study-releases/releases/latest) 或[官网](https://20033003.xyz/ellipse-study/)下载 `.xpi` 安装包。
2. 在 Zotero 打开 **工具 → 插件**，点击齿轮菜单中的 **从文件安装插件**。
3. 选择 XPI，打开一篇 PDF，即可开始使用阅读工作区。

当前版本为 **0.12.29 预览版**，安装声明为 **Zotero 9.0–10.0.x**。首次使用可先在测试文库确认自己的阅读流程。[完整安装说明 →](docs/INSTALL.md)

### 2. 按需连接 Insight

| 接入方式 | 准备什么 | 从哪里开始 |
| :--- | :--- | :--- |
| **模型 API** | 服务地址、可用模型 ID 与自己的 API Key | 连接设置 → API Key |
| **本机 Codex** | 已安装并配置好的 Codex CLI | 连接设置 → 本机 Codex App Server |
| **Pi Agent** | Node.js 22.19+ 与对应服务配置 | 连接设置 → Pi Agent |

打开论文后，通过阅读助手入口或 `Ctrl/Cmd+Shift+L` 打开 Insight。[API、Codex 与 Pi 分步连接指南 →](docs/INSIGHT.md)

<a id="updates"></a>
## 安装一次，继续更新

| 渠道 | 用途 |
| :--- | :--- |
| **Zotero 自动更新** | 已安装的插件继续检查[同一个 HTTPS 更新清单](https://20033003.xyz/ellipse-study/updates.json)。 |
| **GitHub Releases** | 获取[最新安装包与 SHA-256](https://github.com/ShAn3003/ellipse-study-releases/releases/latest)，也可手动安装升级。 |
| **官网** | 浏览[阅读体验、安装和数据说明](https://20033003.xyz/ellipse-study/)。 |
| **中文插件商店** | [收录申请已提交，等待审核](https://github.com/zotero-chinese/zotero-plugins/issues/444)。 |

官网与 GitHub 提供同一份 XPI。更新沿用插件 ID `ellipse-study@ellipse.local`，安装包附校验文件，旧版文件保留。

<a id="documentation"></a>
## 文档导航

| 想了解什么 | 文档 |
| :--- | :--- |
| 安装、升级与校验安装包 | [安装与更新](docs/INSTALL.md) |
| 模型 API、Codex、Pi 怎么连接 | [Insight 连接指南](docs/INSIGHT.md) |
| 论文文本、密钥与会话怎样保存和发送 | [使用与数据说明](docs/PRIVACY.md) |
| 插件费用、服务费用与源码许可状态 | [费用与许可](docs/PRICING-AND-LICENSE.md) |
| 当前版本改了什么 | [0.12.29 发行说明](release-notes/v0.12.29.md) |
| 反馈问题或提出建议 | [问题反馈与使用建议](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose) |

<a id="faq"></a>
## 常见问题

<details>
<summary><strong>必须配置 AI 才能用吗？</strong></summary>

无需配置模型即可使用标签、阅读主题、阅读记录与默认划词翻译。Insight 为可选功能。

默认翻译使用有道网页服务，可能限流或变化。

</details>

<details>
<summary><strong>插件免费吗？源码公开吗？</strong></summary>

当前插件没有收费入口、额外付费功能或插件内用量收费。外部模型服务按供应商套餐或 API 规则另行计费。

此仓库用于公开发行、文档与反馈。完整源代码仓库未公开，当前未声明插件本体的开源许可证；第三方依赖的许可证随安装包保留。[费用与许可 →](docs/PRICING-AND-LICENSE.md)

</details>

<details>
<summary><strong>论文内容会发送到哪里？</strong></summary>

划词翻译向翻译服务发送选文；Insight 向所选模型服务发送问题、相关论文文本与对话。本机启动 Codex 或 Pi 不等于离线推理。

Sync 为可选功能。启用后，设置、普通 API / 翻译密钥、会话与阅读记录会以可读记录进入 Zotero 同步，不是端到端加密。[完整数据说明 →](docs/PRIVACY.md)

</details>

<details>
<summary><strong>支持哪些 Zotero 版本？</strong></summary>

安装声明为 Zotero 9.0–10.0.x。当前为预览版，兼容范围声明与自动化检查不等于全部系统的实机验收。反馈时请附插件版本、Zotero 版本、系统与复现步骤。

</details>

## 反馈与参与

欢迎[报告问题或提出建议](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose)，也可以描述最常打断阅读的一个步骤。问题模板已准备好，截图和日志请去掉密钥、私人文献与个人信息。

---

<div align="center"><p><strong>为下一次认真阅读。</strong></p><p><a href="https://20033003.xyz/ellipse-study/">Ellipse Study</a> · 独立插件，与 Zotero 官方无隶属关系。</p></div>
