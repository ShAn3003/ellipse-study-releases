# 安装与更新

1. 在 [发行页](https://github.com/ShAn3003/ellipse-study-releases/releases/latest) 下载以 `.xpi` 结尾的安装包。
2. 在 Zotero 打开「工具 → 插件」。
3. 点击齿轮菜单中的「从文件安装插件」，选择下载的 XPI。
4. 打开 PDF，即可使用垂直标签、阅读主题、阅读记录与默认划词翻译。

Insight 是可选功能，需要在连接设置中配置模型 API、Pi Agent 或本机 Codex。默认翻译使用有道网页服务，可能限流或变化。

## 后续更新

插件 ID 为 `ellipse-study@ellipse.local`。安装包的更新地址为 `https://20033003.xyz/ellipse-study/updates.json`，由 Zotero 插件更新机制检查新版本。

也可以手动安装新 XPI，Zotero 会按同一个插件 ID 升级。升级前可先备份自己的 Zotero 数据。

## 下载完整性

发行页同时提供 `.sha256` 文件。macOS / Linux 可以运行 `shasum -a 256 文件名.xpi`，Windows PowerShell 可以运行 `Get-FileHash 文件名.xpi -Algorithm SHA256`，与发行页摘要比较。

## 兼容与预览状态

安装声明为 Zotero 9.0–10.0.x。自动化验证不能代替所有系统的实机测试。首次使用可先在测试文库验收阅读、标签和翻译。

遇到问题请到 [反馈入口](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose) 提供版本、系统与复现步骤。
