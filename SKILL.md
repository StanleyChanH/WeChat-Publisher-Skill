---
name: wechat-publisher
description: 微信公众号发布工具 — This skill should be used whenever the user mentions 微信公众号 (WeChat Official Account) in the context of publishing, posting, or sharing content. Trigger phrases include 发到公众号, 发布到微信公众号, 微信公众号文章, post to WeChat. Accepts any source format (text, markdown, structured content) and converts it to beautifully formatted HTML for pasting into the WeChat Official Account editor. Handles the full workflow from HTML generation to rich-text clipboard copy via browser automation.
default_theme: classic-purple
---

# 微信公众号发布工具

## Overview

Convert any content into beautifully formatted HTML optimized for the WeChat Official Account (微信公众号) editor, then copy the rendered rich text to the clipboard for the user to paste into the editor. The workflow handles all WeChat-specific formatting quirks automatically.

## Workflow

### Step 1: Generate WeChat-Compatible HTML

Write the HTML to `/tmp/wechat-article.html`. The file MUST follow these critical rules:

#### Document Structure (REQUIRED)

Always wrap content in a full HTML document with explicit white background to override Chrome dark mode:

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<title>微信公众号文章预览</title>
<style>
  html, body { background: #fff !important; color: #333; }
  body { max-width: 680px; margin: 0 auto; padding: 20px 16px; }
</style>
</head>
<body>
<div id="article-content">
  <!-- article HTML here -->
</div>
</body>
</html>
```

#### Critical Formatting Rules

1. **ALL styles must be inline.** WeChat strips `<style>` blocks and external CSS. Every element needs `style="..."` attributes.

2. **NEVER use `<br/>` for line breaks between paragraphs or list items.** WeChat editor strips `<br/>` tags. Use separate `<p>` tags for each line instead.

   ```html
   <!-- WRONG — will collapse into one line in WeChat -->
   <p>Step 1: Do this<br/>Step 2: Do that<br/>Step 3: Done</p>

   <!-- CORRECT — each step gets its own <p> tag -->
   <p style="...">Step 1: Do this</p>
   <p style="...">Step 2: Do that</p>
   <p style="...">Step 3: Done</p>
   ```

3. **Use `<section>` for colored blocks**, not `<div>`. WeChat handles `<section>` better.

4. **Code blocks**: Use dark background `<section>` with `<p>` tags per line, monospace font:
   ```html
   <section style="background:#1e1e2e;border-radius:8px;padding:16px 20px;margin:16px 0;">
   <p style="font-size:13px;color:#cdd6f4;margin:0;line-height:2;font-family:Menlo,Monaco,Consolas,monospace;">code line 1</p>
   <p style="font-size:13px;color:#cdd6f4;margin:0;line-height:2;font-family:Menlo,Monaco,Consolas,monospace;">code line 2</p>
   </section>
   ```

5. **Use `&nbsp;` for indentation** in code blocks (not spaces or tabs).

6. **Numbered circle badges** for step lists:
   ```html
   <span style="display:inline-block;width:24px;height:24px;background:#7c3aed;color:#fff;border-radius:50%;text-align:center;line-height:24px;font-size:12px;font-weight:bold;margin-right:8px;">1</span>
   ```

7. **Tables**: Use inline styles on every `<th>`, `<td>`, `<tr>`. WeChat strips class-based styling.

8. **Section headings with left border**:
   ```html
   <section style="border-left:4px solid #7c3aed;padding-left:12px;margin:30px 0 20px;">
   <h2 style="font-size:18px;font-weight:bold;color:#1a1a1a;margin:0;line-height:1.6;">标题</h2>
   </section>
   ```

9. **Warning/info boxes**: Use colored `<section>` with border:
   ```html
   <!-- Warning (red) -->
   <section style="background:#fef2f2;border:1px solid #fecaca;border-radius:8px;padding:14px 18px;margin:16px 0;">
   <p style="font-size:14px;color:#991b1b;margin:0;line-height:2;">...</p>
   </section>

   <!-- Info (orange) -->
   <section style="background:#fff7ed;border:1px solid #fed7aa;border-radius:8px;padding:14px 18px;margin:16px 0;">
   <p style="font-size:14px;color:#9a3412;margin:0;line-height:2;">...</p>
   </section>

   <!-- Highlight (purple) -->
   <section style="background:#f3f0ff;border-radius:8px;padding:16px 20px;margin:16px 0;">
   <p style="font-size:15px;color:#5b21b6;margin:0;line-height:2;">...</p>
   </section>
   ```

10. **Inline code**: `<code style="background:#f3f0ff;color:#7c3aed;padding:2px 6px;border-radius:3px;font-size:13px;">code</code>`

11. **Body text standard**: `font-size:15px;color:#333;line-height:2;margin:10px 0;`

12. **Bullet lists**: Use `·` character with left margin, each item in its own `<p>`:
    ```html
    <p style="font-size:15px;color:#333;line-height:2;margin:4px 0 4px 10px;">· Item one</p>
    <p style="font-size:15px;color:#333;line-height:2;margin:4px 0 4px 10px;">· Item two</p>
    ```

### Step 2: Serve the HTML via Local HTTP Server

**NEVER use `pbcopy`** — it corrupts Chinese characters due to encoding issues.

**NEVER use `file://` URLs** — Chrome blocks them in extension-managed tabs.

Start a Python HTTP server from `/tmp`:

```bash
cd /tmp && python3 -m http.server <PORT> &
```

If the default port is in use, try another port. Verify serving works:

```bash
curl -s http://localhost:<PORT>/wechat-article.html | head -5
```

### Step 3: Copy Rich Text via Browser

1. **Get browser tab context** using `tabs_context_mcp`
2. **Navigate** to `http://localhost:<PORT>/wechat-article.html`
3. **Verify page loaded** using `read_page` (content should be visible in accessibility tree even if screenshot appears dark due to Chrome dark mode)
4. **Click page body** to focus: `left_click` at center of page
5. **Select all**: `key` → `Ctrl+A` (Windows) or `Cmd+A` (macOS)
6. **Copy**: `key` → `Ctrl+C` (Windows) or `Cmd+C` (macOS)

This copies the rendered HTML as rich text (text/html MIME type) to the system clipboard.

**IMPORTANT**: Do NOT attempt these clipboard methods — they all fail:
- `pbcopy` — corrupts Chinese encoding
- `navigator.clipboard.write()` via JS injection — fails due to permission restrictions
- `document.execCommand('copy')` via JS injection — fails without user gesture context
- Only keyboard shortcuts (Ctrl+A/Ctrl+C or Cmd+A/Cmd+C) work reliably through browser automation

### Step 4: Instruct User to Paste

Tell the user:
1. Switch to the WeChat Official Account editor tab
2. Click into the article body area
3. Ctrl+A (Windows) or Cmd+A (macOS) to select any existing content, then Delete
4. Ctrl+V (Windows) or Cmd+V (macOS) to paste the rich text

Note: The paste may include the page's non-article elements. Remind the user to delete any extra text at the beginning/end.

### Step 5: Cleanup

Kill the HTTP server after the user confirms success:

```bash
kill $(lsof -t -i :<PORT>) 2>/dev/null
```

## Theme System

### Available Themes

| Theme | Primary Color | Best For |
|-------|---------------|----------|
| `classic-purple` | `#7c3aed` | 科技/创意类内容 |
| `business-blue` | `#2563eb` | 企业/商业类内容 |
| `fresh-green` | `#059669` | 教育/生活类内容 |

### Theme Selection Logic

**Priority:**
1. User specifies theme in request → Use specified theme
2. No specification → Use `default_theme` from config
3. No config → Use `classic-purple` (fallback)

**Trigger phrases:**
- "用商务蓝主题发布" / "用蓝色主题" → `business-blue`
- "用清新绿主题发布" / "用绿色主题" → `fresh-green`
- "用经典紫主题发布" / "用紫色主题" / 无指定 → `classic-purple`

### Theme Color Palettes

#### Classic Purple (default)

| Element | Color |
|---------|-------|
| Primary accent | `#7c3aed` |
| Primary dark | `#5b21b6` |
| Highlight bg | `#f3f0ff` |
| Table header bg | `#7c3aed` |
| Table alt row | `#faf8ff` |
| Table border | `#e9e3f5` |

#### Business Blue

| Element | Color |
|---------|-------|
| Primary accent | `#2563eb` |
| Primary dark | `#1d4ed8` |
| Highlight bg | `#eff6ff` |
| Table header bg | `#2563eb` |
| Table alt row | `#f8fafc` |
| Table border | `#dbeafe` |

#### Fresh Green

| Element | Color |
|---------|-------|
| Primary accent | `#059669` |
| Primary dark | `#047857` |
| Highlight bg | `#ecfdf5` |
| Table header bg | `#059669` |
| Table alt row | `#f6fdf9` |
| Table border | `#d1fae5` |

#### Shared Colors (all themes)

| Element | Color |
|---------|-------|
| Body text | `#333` |
| Subtitle/meta | `#888` |
| Code bg (dark) | `#1e1e2e` |
| Code text | `#cdd6f4` |
| Code comment | `#6c7086` |
| Warning bg | `#fef2f2` |
| Warning text | `#991b1b` |
| Info bg | `#fff7ed` |
| Info text | `#9a3412` |

## Design System (Classic Purple Theme)

The colors below are for the default `classic-purple` theme. For other themes, see the Theme System section above.

Default color palette (can be customized per article):

| Element | Color |
|---------|-------|
| Primary accent | `#7c3aed` (purple) |
| Primary dark | `#5b21b6` |
| Body text | `#333` |
| Subtitle/meta | `#888` |
| Code bg (dark) | `#1e1e2e` |
| Code text | `#cdd6f4` |
| Code comment | `#6c7086` |
| Highlight bg | `#f3f0ff` |
| Warning bg | `#fef2f2` |
| Warning text | `#991b1b` |
| Info bg | `#fff7ed` |
| Info text | `#9a3412` |
| Table header bg | `#7c3aed` |
| Table alt row | `#faf8ff` |
| Table border | `#e9e3f5` |
