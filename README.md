<p align="center"><img src="assets/logo.svg" width="64" alt="Ellipse Study"></p>

# Ellipse Study

**把注意力，留给论文本身。**

为 Zotero 9 / 10 设计的个人阅读工作区。论文、译文和思考，留在同一个地方。

[官网与体验](https://20033003.xyz/ellipse-study/) · [下载预览版](https://github.com/ShAn3003/ellipse-study-releases/releases/latest) · [安装说明](docs/INSTALL.md) · [连接 Insight](docs/INSIGHT.md) · [反馈问题](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose)

![Ellipse Study 暖纸阅读工作区](assets/social-card.png)

## 从打开论文，到读懂一个问题

| 阅读中的一步 | Ellipse Study |
| --- | --- |
| 在多篇论文之间对照 | 垂直标签、分组、置顶与拖动排序 |
| 读到一句陌生表达 | Zotero 原生选文弹层中的中、英、日译文 |
| 让界面贴近阅读习惯 | 原始、暖纸、夜间主题和专注模式 |
| 回看时间花在哪里 | 按 PDF 页码展示有效停留时间 |
| 带着问题继续读 | 可选 Insight，连接 API、Pi Agent 或本机 Codex |
| 跨设备继续 | 可选 Zotero 同步，范围见数据说明 |

核心阅读无需模型账号。阅读时间表示停留，不代表理解程度或完成率。

![阅读界面示意](assets/workspace.png)

## 安装与更新

1. 在 [Releases](https://github.com/ShAn3003/ellipse-study-releases/releases/latest) 下载 `.xpi`。
2. 打开 Zotero「工具 → 插件」，通过齿轮菜单选择「从文件安装插件」。
3. 选择 XPI 后，打开一篇 PDF，按习惯调整阅读主题和布局。

当前版本：**0.12.29 预览版**。安装声明为 Zotero 9.0–10.0.x；首次使用可先在测试文库验证。

后续由 Zotero 插件更新机制检查 [HTTPS 更新清单](https://20033003.xyz/ellipse-study/updates.json)。也可手动安装新 XPI。官网和 GitHub 分发同一份安装包，发行页附 SHA-256。

## 费用、许可与数据

当前插件没有收费入口或额外付费功能。AI 服务由用户自行配置，供应商套餐或 API 费用另计。[费用与许可说明](docs/PRICING-AND-LICENSE.md)。

这是公开发行与反馈仓库。完整源代码仓库未公开，当前未声明开源许可证；安装包保留第三方依赖的许可证。

翻译会发送选文到翻译服务；Insight 会发送相关论文文本与对话到所选模型。启用 Sync 后，配置、普通 API / 翻译密钥及会话以可读记录进入 Zotero 同步。[完整数据说明](docs/PRIVACY.md)。

[反馈问题或建议](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose)。报告时请说明插件版本、Zotero 版本、系统与复现步骤。

Ellipse Study 是独立插件，与 Zotero 官方无隶属关系。
