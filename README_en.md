<div align="center">

<a href="https://20033003.xyz/ellipse-study/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="76" alt="Ellipse Study">
  </picture>
</a>

<h1>Ellipse Study</h1>

<p><strong>Keep your attention on the paper.</strong></p>
<p>A personal reading workspace for Zotero.<br>Your papers, translations and questions, in the same place.</p>

<p>
  <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ShAn3003/ellipse-study-releases?style=flat-square&amp;label=release&amp;color=2a72de" alt="Latest release"></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/Zotero-9%20%7C%2010-4a4741?style=flat-square" alt="Zotero 9 and 10"></a>
  <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><img src="https://img.shields.io/badge/status-preview-bc924c?style=flat-square" alt="Preview"></a>
</p>

<p><a href="https://20033003.xyz/ellipse-study/"><strong>Website</strong></a> · <a href="https://github.com/ShAn3003/ellipse-study-releases/releases/latest"><strong>Download</strong></a> · <a href="#quick-start">Quick start</a> · <a href="#documentation">Documentation</a> · <a href="https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose">Feedback</a></p>
<p><a href="README.md">简体中文</a> | <strong>English</strong></p>

</div>

<p align="center"><a href="https://20033003.xyz/ellipse-study/"><img src="assets/social-card.png" width="100%" alt="Ellipse Study warm-paper reading workspace"></a></p>
<p align="center"><sub>Illustrative interface using a demonstration library.</sub></p>

**Ellipse Study** brings vertical paper tabs, reading themes, selection translation, reading activity and an optional Insight panel into one Zotero workspace.

> **Version 0.12.29 is available as a preview.** It refines spacing and controls across settings and reading panels, improves narrow-window layouts, and includes model discovery and selection for local Codex. [Release notes →](https://github.com/ShAn3003/ellipse-study-releases/releases/tag/v0.12.29)

<p align="center"><a href="#features">Features</a> · <a href="#reading-flow">Reading flow</a> · <a href="#quick-start">Quick start</a> · <a href="#updates">Updates</a> · <a href="#documentation">Documentation</a> · <a href="#faq">FAQ</a></p>

---

<a id="features"></a>
## Features

| | Reading experience | What it provides |
| :--- | :--- | :--- |
| **01** | **Keep papers in view** | Vertical tabs, groups, pinning and drag-to-reorder for comparing papers. |
| **02** | **Translate in place** | Chinese, English and Japanese translations inside Zotero's native selection popup. |
| **03** | **Read your way** | Original, warm-paper and night themes, plus focus mode. |
| **04** | **See where time went** | Per-page effective dwell time for PDF reading. |
| **05** | **Continue with a question** | Optional Insight, connected to your API provider, Pi Agent or local Codex. |
| **06** | **Continue across devices** | Optional Zotero-based Sync, with its scope documented explicitly. |

Core reading works without a model account. Reading time measures dwell time, rather than completion or understanding. The default translation endpoint requires no user-supplied key and may change or be rate-limited.

<a id="reading-flow"></a>
## One continuous reading flow

**Open a paper → select a sentence → continue with a question.**

Keep papers in the left sidebar, translate beside the selection, and open Insight when a question arises. The current paper and selection provide context.

![Insight interface illustration](assets/insight.png)

<details>
<summary><strong>Show reading and translation views</strong></summary>

### Reading workspace

![Reading workspace illustration](assets/workspace.png)

### Selection translation

![Selection translation illustration](assets/translation.png)

</details>

<a id="quick-start"></a>
## Quick start

### 1. Install the add-on

1. Download the `.xpi` from [Releases](https://github.com/ShAn3003/ellipse-study-releases/releases/latest) or the [website](https://20033003.xyz/ellipse-study/).
2. Open **Tools → Plugins** in Zotero. From the gear menu, choose **Install Add-on From File**.
3. Select the XPI and open a PDF to start reading.

The current release is **0.12.29 preview**, with a declared installation range of **Zotero 9.0–10.0.x**. Try your workflow in a test library first.

### 2. Connect Insight when needed

| Connection | What you need | Where to start |
| :--- | :--- | :--- |
| **Model API** | Provider endpoint, supported model ID and your API key | Connection settings → API Key |
| **Local Codex** | An installed and configured Codex CLI | Connection settings → Local Codex App Server |
| **Pi Agent** | Node.js 22.19+ and the matching provider configuration | Connection settings → Pi Agent |

Use the reading-assistant entry or `Ctrl/Cmd+Shift+L` to open Insight. The [detailed setup guide](docs/INSIGHT.md) is currently in Chinese.

<a id="updates"></a>
## Install once, keep updating

| Channel | Purpose |
| :--- | :--- |
| **Zotero automatic updates** | Existing installations continue checking the [same HTTPS update manifest](https://20033003.xyz/ellipse-study/updates.json). |
| **GitHub Releases** | Download the [latest XPI and SHA-256](https://github.com/ShAn3003/ellipse-study-releases/releases/latest), including manual upgrades. |
| **Website** | Explore the [reading experience and installation notes](https://20033003.xyz/ellipse-study/). |
| **Zotero Chinese store** | [Listing application submitted; review pending](https://github.com/zotero-chinese/zotero-plugins/issues/444). |

The website and GitHub distribute the same XPI. Updates retain add-on ID `ellipse-study@ellipse.local`; earlier versioned downloads remain available.

<a id="documentation"></a>
## Documentation

Detailed guides are currently in Chinese.

| Topic | Guide |
| :--- | :--- |
| Installation, updates and checksums | [Install and update](docs/INSTALL.md) |
| API, Codex and Pi connections | [Connect Insight](docs/INSIGHT.md) |
| Paper text, credentials and conversations | [Data boundaries](docs/PRIVACY.md) |
| Plugin pricing, service costs and source status | [Pricing and licensing](docs/PRICING-AND-LICENSE.md) |
| Current changes | [0.12.29 release notes](release-notes/v0.12.29.md) |
| Problems and suggestions | [Feedback](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose) |

<a id="faq"></a>
## FAQ

<details>
<summary><strong>Do I need AI to use it?</strong></summary>

Tabs, themes, reading activity and default selection translation work without a model connection. Insight is optional and requires your chosen model service.

</details>

<details>
<summary><strong>Is it free? Is the source open?</strong></summary>

The plugin currently has no paid features or usage-based charges. External model services may charge separately under your provider's plan or API pricing.

This repository hosts releases, documentation and feedback. The full source repository is private, and no open-source license has been declared for the add-on itself. Third-party dependency licenses remain included in the XPI.

</details>

<details>
<summary><strong>Where does my paper content go?</strong></summary>

Translation sends the selection to the chosen translation service. Insight sends the question, relevant paper text and conversation to the selected model service. A locally started Codex or Pi process does not imply offline inference.

Sync is optional. When enabled, settings, ordinary API and translation keys, conversations and reading activity enter Zotero sync as readable records, rather than end-to-end encrypted data. See [data boundaries](docs/PRIVACY.md).

</details>

<details>
<summary><strong>Which Zotero versions are supported?</strong></summary>

The declared installation range is Zotero 9.0–10.0.x. This is a preview: the range and automated checks do not establish full hands-on validation across every OS. Include the add-on version, Zotero version, OS and reproduction steps when reporting a problem.

</details>

## Feedback

[Report a problem or suggest an improvement](https://github.com/ShAn3003/ellipse-study-releases/issues/new/choose). Tell us which step interrupted your reading, and remove credentials or private library content from shared screenshots and logs.

---

<div align="center"><p><strong>For your next careful read.</strong></p><p><a href="https://20033003.xyz/ellipse-study/">Ellipse Study</a> is an independent add-on and is not affiliated with Zotero.</p></div>
