---
name: flomo
description: 同步 flomo 笔记到本地 Obsidian。触发场景：用户提到 flomo 同步、导出 flomo、flomo 笔记、flomo export。
license: MIT
---

# flomo-grab — Reverse-Engineered flomo Export / 逆向 flomo 全量导出

## 中文

### 它解决什么问题

flomo 的读取 API 仅限 MAX 会员（299/年），普通用户无法通过 API 导出笔记。
本方案通过逆向 flomo 网页版内部 API，免费实现全量笔记导出为按月 Markdown 文件。

### 核心原理

1. **接口**：`GET https://flomoapp.com/api/v1/memo/updated/`，Bearer token 认证
2. **签名**：`sign = md5(sorted_query_params + "dbbc3dd73364b4084c3a69346e0ce2b2")`
3. **Token 来源**：flomo 网页版 `localStorage.getItem('me')` 中的 `api_token`
4. **分页**：每页约 200 条，循环带 `latest_updated_at` + `latest_slug` 直到空数组

### 逆向过程（首次配置）

需要浏览器自动化能力来抓取 token 和签名密钥。

**Claude Code 用户：** 需要 Chrome DevTools MCP（通常已预装）。

**Cursor / Windsurf 用户：** 需要安装 Chrome DevTools MCP Server：
```json
// .cursor/mcp.json 或对应配置文件
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "@anthropic/chrome-devtools-mcp"]
    }
  }
}
```

**Codex / 无浏览器自动化的工具：** 需要手动抓取 token。在 Chrome 开发者工具 Console 中执行：
```javascript
JSON.parse(localStorage.getItem('me')).api_token
```
然后将 token 填入脚本的 `TOKEN` 变量。签名密钥从 webpack source 中搜索 `dbbc3dd73364b4084c3a69346e0ce2b2`。

**通用步骤：**
1. 调试模式启动 Chrome：
   ```bash
   killall -9 "Google Chrome" 2>/dev/null; sleep 2
   /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-debug &
   ```
2. 在 Chrome 中登录 flomo 网页版（https://v.flomoapp.com）
3. 提取 token（自动或手动）
4. 将 token 写入导出脚本

### 执行流程（必须严格按顺序，一次完成）

**同步笔记：**
1. 运行 `python3 export_flomo.py`
2. 检查输出中的日期范围，确认 `latest` 日期 ≥ 今天所在月份
3. 如果日期范围不对，重跑一次
4. 输出统计摘要（总数、日期范围）

**用户要求总结/分析时：**
1. 先完成同步
2. 读取对应月份的 md 文件
3. 直接给出内容 — 同步 + 后续操作必须在一次交互中完成

### 已有脚本

| 文件 | 用途 |
|------|------|
| `export_flomo.py` | Python 导出脚本，全量拉取并按月保存为 md |
| `flomo-sync.sh` | Shell 包装脚本，完成后弹 macOS 系统通知 |

输出目录：`memos/flomo-YYYY-MM.md`

### 快捷键同步

通过 macOS Automator「快速操作」绑定快捷键，调用 `flomo-sync.sh`，一键同步。

### 写入 flomo

flomo POST API（无需会员）：
```bash
curl -X POST "https://flomoapp.com/iwh/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_SECRET/" \
  -H "Content-Type: application/json" \
  -d '{"content": "笔记内容 #标签"}'
```

### Token 过期处理

如果脚本报错 401，需重新登录 flomo 网页版提取新 token。

### 注意事项

- 签名密钥是 flomo 前端硬编码的，可能随版本更新变化
- 如果签名失败，需从 webpack chunks 重新提取新密钥
- 笔记 HTML 自动转为 Markdown（加粗、高亮、列表等）

---

## English

### What It Solves

flomo's read API is locked behind the MAX subscription (¥299/year). This skill reverse-engineers flomo's internal web API to export all notes as monthly Markdown files — for free.

### How It Works

1. **API**: `GET https://flomoapp.com/api/v1/memo/updated/` with Bearer token auth
2. **Signing**: `sign = md5(sorted_query_params + "dbbc3dd73364b4084c3a69346e0ce2b2")`
3. **Token source**: `localStorage.getItem('me').api_token` from flomo web app
4. **Pagination**: ~200 notes per page, loop with `latest_updated_at` + `latest_slug` until empty

### First-Time Setup

Requires browser automation to capture token and signing key.

**Claude Code users:** Chrome DevTools MCP (usually pre-installed).

**Cursor / Windsurf users:** Install Chrome DevTools MCP Server:
```json
// .cursor/mcp.json or equivalent
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "@anthropic/chrome-devtools-mcp"]
    }
  }
}
```

**Codex / tools without browser automation:** Manually grab the token. In Chrome DevTools Console:
```javascript
JSON.parse(localStorage.getItem('me')).api_token
```
Then paste the token into the script's `TOKEN` variable. Search webpack source for the signing key `dbbc3dd73364b4084c3a69346e0ce2b2`.

**General steps:**
1. Launch Chrome in debug mode:
   ```bash
   killall -9 "Google Chrome" 2>/dev/null; sleep 2
   /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-debug &
   ```
2. Log into flomo web (https://v.flomoapp.com)
3. Extract token (auto or manual)
4. Write token into the export script

### Execution (Must complete in one interaction)

**Sync notes:**
1. Run `python3 export_flomo.py`
2. Verify date range — `latest` should be ≥ current month
3. If not, re-run
4. Output stats (total, date range)

**When user asks for summary/analysis:**
1. Sync first → read md files → deliver results — all in one turn

### Writing to flomo

flomo POST API (no subscription needed):
```bash
curl -X POST "https://flomoapp.com/iwh/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_SECRET/" \
  -H "Content-Type: application/json" \
  -d '{"content": "Note content #tag"}'
```
