<div align="center">

# WeChat Publisher Skill

**Claude Code Skill · The Ultimate WeChat Official Account Formatting Tool**

Convert any content into beautifully formatted articles with one click, automatically handling all the quirks of the WeChat editor.

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill--purple.svg)](https://docs.anthropic.com/en/docs/claude-code/skills)

English · [简体中文](README.md)

</div>

---

## ✨ Features

- 🎨 **Multiple Themes** — 3 preset themes with configurable default and runtime switching
- 🌙 **Code Highlighting** — Dark-themed code blocks with syntax highlighting colors
- 📊 **Beautiful Tables** — Alternating row colors for professional appearance
- 🏷️ **Step Badges** — Circular numbered badges for clear step indicators
- 📝 **List Support** — Perfect rendering of ordered and unordered lists
- 💬 **Callout Boxes** — Warning, info, and highlight boxes
- 🔤 **Inline Code** — Background-highlighted inline code styling
- 📐 **Section Headings** — Colored left border heading styles

## 🚀 Quick Start

### Installation

**Option 1: Global Installation**

```bash
# Clone the repository
git clone https://github.com/win4r/wechat-publisher.git

# Copy to Claude Code skills directory
cp wechat-publisher/SKILL.md ~/.claude/skills/wechat-publisher/SKILL.md
```

**Option 2: Project-Level Installation**

```bash
# From your project root
mkdir -p .claude/skills/wechat-publisher
cp path/to/wechat-publisher/SKILL.md .claude/skills/wechat-publisher/SKILL.md
```

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) with browser automation (Chrome MCP or similar)
- Python 3 (for local HTTP server)
- Chrome / Chromium-based browser

### Usage

Simply tell Claude Code to publish content to WeChat:

```
Publish the following content to WeChat Official Account with beautiful formatting.

[your content here]
```

Trigger phrases:
- 「发到公众号」
- 「发布到微信公众号」
- 「post to WeChat Official Account」

## 🎨 Theme Configuration

### Change Default Theme

Edit the frontmatter in `SKILL.md`:

```yaml
---
default_theme: business-blue  # Options: classic-purple, business-blue, fresh-green
---
```

### Runtime Theme Switching

```
用商务蓝主题发布到公众号 (Use business blue theme)
用绿色主题发布到微信公众号 (Use green theme)
```

### Available Themes

| Theme | Primary Color | Best For |
|-------|---------------|----------|
| Classic Purple | `#7c3aed` | Tech / Creative content |
| Business Blue | `#2563eb` | Business / Corporate content |
| Fresh Green | `#059669` | Education / Lifestyle content |

## 🔧 Technical Solutions

Why do you need this tool? The WeChat Official Account editor has many frustrating limitations:

| Problem | Failed Approach | Working Solution |
|---------|-----------------|------------------|
| Line breaks disappear | `<br/>` tags | Separate `<p>` tags per line |
| Chinese text corrupted | `pbcopy` | Browser keyboard shortcuts |
| Page won't load | `file://` URL | Python HTTP server |
| Screenshot all black | Default rendering | `background:#fff !important` |
| Copy fails silently | JS Clipboard API | Keyboard shortcuts only |
| Styles stripped | `<style>` block | All inline `style="..."` |
| Layout breaks | `<div>` wrappers | `<section>` elements |

## 📁 Project Structure

```
wechat-publisher/
├── SKILL.md              # Skill definition (core file for Claude Code)
├── README.md             # Chinese documentation
├── README.en.md          # English documentation
├── CLAUDE.md             # Claude Code project guide
└── docs/
    └── plans/            # Design documents
```

## 🤝 Contributing

Found a WeChat formatting quirk not covered? Please open an issue or PR!

## 📄 License

[MIT](LICENSE)

---

<div align="center">

If this project helps you, please give it a ⭐️ Star!

</div>
