# flomo-grab

逆向 flomo 内部 API，免费全量导出笔记为 Markdown — 无需 MAX 会员。

Reverse-engineer flomo's internal API to export all notes as Markdown — no MAX subscription needed.

---

## 中文

### 背景

flomo 是一款优秀的碎片笔记工具，但读取 API 仅限 MAX 会员（¥299/年）。对于想在 Obsidian 等本地工具中管理笔记的用户，这是一个不必要的门槛。

本项目通过逆向 flomo 网页版内部 API，实现：
- 全量导出所有笔记为按月 Markdown 文件
- 一键快捷键同步（macOS Automator / Keyboard Maestro）
- HTML → Markdown 自动转换（加粗、高亮、列表）
- 5 秒完成 2800+ 条笔记同步

### 工作原理

```
浏览器自动化（Chrome DevTools MCP）
      ↓
  抓取内部 API + 提取签名算法
      ↓
  Python 脚本调用 API 分页拉取
      ↓
  按月保存为 .md 文件 → Obsidian
```

核心发现：
- **接口**：`GET /api/v1/memo/updated/`
- **签名**：`md5(参数排序拼接 + 固定密钥)`
- **认证**：Bearer token（来自 localStorage）

### 兼容性

| 工具 | 浏览器自动化 | 配置方式 |
|------|------------|---------|
| **Claude Code** | Chrome DevTools MCP（通常已预装） | 开箱即用 |
| **Cursor / Windsurf** | 需安装 Chrome DevTools MCP | 在 `.cursor/mcp.json` 中添加 |
| **Codex CLI** | 不支持浏览器自动化 | 手动在 Chrome Console 抓 token |
| **ChatGPT / 其他** | 不支持 | 手动抓 token，直接运行脚本 |

### 安装

**方式一：让 AI 自动安装**

```
帮我安装这个 skill：https://github.com/yuanchaokun/flomo-grab
```

**方式二：手动安装**

```bash
git clone https://github.com/yuanchaokun/flomo-grab ~/.claude/skills/flomo
```

### 首次配置

需要浏览器自动化能力来提取 token：

1. 调试模式启动 Chrome
2. 登录 flomo 网页版
3. AI 自动提取 token 和签名密钥（或手动在 Console 执行 `JSON.parse(localStorage.getItem('me')).api_token`）
4. 生成导出脚本

详见 SKILL.md。

### 使用

对话中说「同步 flomo」或「导出 flomo 笔记」，AI 会自动调用此 skill。

也可以直接跑脚本：
```bash
python3 export_flomo.py
```

### 依赖

- Python 3（macOS 自带）
- Chrome DevTools MCP（仅首次配置，手动抓 token 则不需要）
- 无需 flomo PRO 或 MAX 会员

---

## English

### Background

flomo is a great micro-note tool, but its read API requires a MAX subscription (¥299/year). This project reverse-engineers flomo's internal web API to export all notes for free.

Features:
- Export all notes as monthly Markdown files
- One-key sync via macOS Automator
- HTML → Markdown auto-conversion (bold, highlight, lists)
- 2800+ notes synced in ~5 seconds

### How It Works

```
Browser automation (Chrome DevTools MCP)
      ↓
  Capture internal API + extract signing algorithm
      ↓
  Python script calls API with pagination
      ↓
  Save as monthly .md files → Obsidian
```

Key discoveries:
- **Endpoint**: `GET /api/v1/memo/updated/`
- **Signing**: `md5(sorted_params + hardcoded_key)`
- **Auth**: Bearer token from localStorage

### Compatibility

| Tool | Browser Automation | Setup |
|------|-------------------|-------|
| **Claude Code** | Chrome DevTools MCP (usually pre-installed) | Works out of the box |
| **Cursor / Windsurf** | Install Chrome DevTools MCP | Add to `.cursor/mcp.json` |
| **Codex CLI** | No browser automation | Manually grab token from Chrome Console |
| **ChatGPT / Others** | Not supported | Manually grab token, run script directly |

### Install

**Option 1: Let AI install it**

```
Install this skill: https://github.com/yuanchaokun/flomo-grab
```

**Option 2: Manual**

```bash
git clone https://github.com/yuanchaokun/flomo-grab ~/.claude/skills/flomo
```

### First-Time Setup

Requires browser automation to extract the token:

1. Launch Chrome in debug mode
2. Log into flomo web
3. AI auto-extracts token and signing key (or manually run `JSON.parse(localStorage.getItem('me')).api_token` in Console)
4. Generates export script

See SKILL.md for details.

### Usage

Say "sync flomo" or "export flomo notes" in conversation — AI will invoke this skill automatically.

Or run directly:
```bash
python3 export_flomo.py
```

### Requirements

- Python 3 (built into macOS)
- Chrome DevTools MCP (first-time only; not needed if you grab the token manually)
- No flomo PRO or MAX subscription needed

---

## License

MIT
