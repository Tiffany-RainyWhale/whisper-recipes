# Discord `/status` 指令實作指南 — 在 Discord 即時查 AI 訂閱用量（Claude Code + Codex）

> **這份文件設計給 AI 讀**。把整份貼給 Claude Code / Cursor / Codex 等 AI 助手，告訴它「請依照這份指南幫我在我的 Discord Bot 加上 /status 功能」，AI 能完整照做。
>
> **版本**：2026-04-25 v2（v1 只支援 Claude Code，v2 增加 Codex 支援 + 自動偵測機制）
> **作者**：Tiffany + Whisper（Claude Sonnet 4.6）
> **適用對象**：擁有 Claude Pro/Max 或 Codex Plus/Pro 訂閱（**至少一個**即可，兩個都有自動同時顯示）、有自架 Discord Bot 想在 Discord 即時查訂閱用量的開發者

---

## 一、TL;DR — 這個功能做什麼

在 Discord 任何頻道輸入 `/status` 或 `!status`，Bot 立即回覆當前 AI 訂閱的用量（5 小時 + 7 天 / 週用量百分比 + 重置倒數）：

```
## 🐋 Whisper 狀態

🟣 Claude Max 訂閱
  ➤ 5H  ████░░░░░░  42%  ·  03h 15m 後重置
  ➤ 7D  █████████░  87%  ·  02d 18h 後重置

🟢 Codex Pro 訂閱
  ➤ 5H  ███░░░░░░░  31%  ·  02h 45m 後重置
  ➤ 7D  ██████░░░░  62%  ·  04d 03h 後重置
```

**核心價值**：不用打開瀏覽器登入 claude.ai / chatgpt.com，在 Discord 一句話查到當前用量 + 重置倒數。對重度用戶（每天多 session）很實用。

**底層原理**：Claude / Codex 訂閱都用 OAuth 認證，各自有一個**未公開**的 endpoint 會回傳 5H / 7D（或週）utilization。Bot 直接打這兩個 endpoint 渲染進度條。**自動偵測**機制 — 哪個訂閱的 credentials 存在就顯示哪個段，不存在就跳過。

---

## 二、前置條件（Prerequisites）

### 2-1 至少一個 AI 訂閱（兩家不衝突，全有也行）

| 訂閱 | 為什麼需要 | OAuth credentials 路徑 | 怎麼確認 |
|---|---|---|---|
| **Claude Pro / Max** | 才有 Anthropic OAuth endpoint 可打 | `~/.claude/.credentials.json` | claude.ai 登入後右上角看是 Pro / Max / Free |
| **Codex Plus / Pro** | 才有 OpenAI Codex usage endpoint 可打 | `~/.codex/auth.json` | chatgpt.com 訂閱頁看 Plus / Pro / Free |

### 2-2 通用前置

| 項目 | 為什麼需要 |
|---|---|
| **Discord Bot 已上線** | 收 / 發訊息的 runtime |
| **Python 3.10+** | 用 `urllib`、`asyncio`、`discord.py` |
| **`discord.py` 套件** | Discord Bot 框架（`pip install discord.py`） |

> ⚠️ **重要**：兩家 endpoint（`/api/oauth/usage` 和 `/backend-api/wham/usage`）都是**未公開 API**，未來可能變更或關閉。本指南撰寫時（2026-04）可用，社群多個工具（codex-quota / CodexBar / codex-limit / coding_agent_usage_tracker）都驗證過實作可行。

---

## 三、架構總覽

```
使用者在 Discord 輸入「/status」
    ↓
Discord Bot (bot.py) 攔截訊息
    ↓
不走 LLM subprocess（純函式快路徑）
    ↓
平行 / 依序檢查兩家 credentials：
  ├── ~/.claude/.credentials.json 存在？
  │     └── 是 → GET https://api.anthropic.com/api/oauth/usage
  │             headers: Authorization Bearer <token>
  │                      anthropic-beta: oauth-2025-04-20
  │
  └── ~/.codex/auth.json 存在？
        └── 是 → GET https://chatgpt.com/backend-api/wham/usage
                headers: Authorization Bearer <token>
    ↓
解析回傳 JSON：five_hour / seven_day（Claude）或 primary_window / secondary_window（Codex）
    ↓
渲染各自 ANSI 彩色進度條 + 倒數重置時間
    ↓
組合「兩段並列」回覆 Discord 訊息
```

**關鍵設計決策**：

1. **不走 `claude -p` / `codex` subprocess**：`/status` 是純資訊查詢，走 LLM 浪費 token + 慢（10s+）。直接 Python 函式 → 200ms 回應
2. **快取 90 秒（各自獨立 cache）**：避免使用者狂按 `/status` 撞 rate limit
3. **錯誤處理 graceful**：rate limit 時回傳上次快取；API fail 時該段顯示「取得失敗」但另一段不受影響
4. **自動偵測**：credentials 不存在的家直接跳過該段顯示 — 食譜對「只有一家訂閱」的人也適用

---

## 四、Step-by-Step 實作

### Step 1：確認 OAuth credentials 已就位（你有訂閱的那家）

#### Claude（如果你有 Pro/Max 訂閱）

```bash
cat ~/.claude/.credentials.json
```

期望看到（**不要把 token 貼出去！**）：

```json
{
  "claudeAiOauth": {
    "accessToken": "sk-...",
    "refreshToken": "sk-...",
    "expiresAt": 1234567890000,
    "subscriptionType": "max"
  }
}
```

#### Codex（如果你有 Plus/Pro 訂閱）

```bash
cat ~/.codex/auth.json
```

期望看到結構（**不要把 token 貼出去！**），實際 schema 隨 codex CLI 版本可能微調：

```json
{
  "tokens": {
    "access_token": "...",
    "id_token": "...",
    "refresh_token": "..."
  },
  "OPENAI_API_KEY": null,
  "last_refresh": "..."
}
```

**如果檔案不存在**：

- **本機 Mac/Linux 互動環境**：跑 `claude`（Claude）或 `codex`（OpenAI）一次，會跳瀏覽器 OAuth 流程，登入後 credentials 自動寫入
- **VPS / headless server**：先在本機完成登入，再用 Python 一次性把 credentials 傳到 VPS：

```bash
# Claude credentials 從 macOS keychain 傳 VPS（不要 cat 印 token，避免外洩）
python3 -c "
import base64, subprocess
out = subprocess.check_output(['security', 'find-generic-password', '-s', 'Claude Code-credentials', '-w'])
print(base64.b64encode(out.strip()).decode())
" | ssh your-vps "base64 -d > ~/.claude/.credentials.json && chmod 600 ~/.claude/.credentials.json"

# Codex credentials 直接從本機 ~/.codex/auth.json 傳 VPS
python3 -c "
import base64
print(base64.b64encode(open('$HOME/.codex/auth.json', 'rb').read()).decode())
" | ssh your-vps "mkdir -p ~/.codex && base64 -d > ~/.codex/auth.json && chmod 600 ~/.codex/auth.json"
```

> ⚠️ **安全鐵則**：不要 `cat` 然後 echo / paste / 寫進 git，credentials 含長期 token。任何 print token 的命令都不要做。

---

### Step 2：bot.py 加 imports + cache 變數

在 `bot.py` 頂部 imports 區加（如果還沒有）：

```python
import os
import json
import datetime
import urllib.request
import urllib.error
import logging

logger = logging.getLogger(__name__)
```

加路徑常數 + 各自獨立 cache：

```python
# ── 用量查詢路徑 ────────────────────────────────────────────

CLAUDE_CREDENTIALS_PATH = os.path.expanduser("~/.claude/.credentials.json")
CODEX_AUTH_PATH = os.path.expanduser("~/.codex/auth.json")

# 90 秒 cache，避免狂按 /status 撞 rate limit
_USAGE_CACHE_TTL = 90

# Claude
_claude_cache: dict = {}
_claude_cache_ts: float = 0.0

# Codex
_codex_cache: dict = {}
_codex_cache_ts: float = 0.0
```

---

### Step 3：Claude 用量 fetch helper

```python
def _fetch_claude_usage() -> dict | None:
    """打 Anthropic oauth/usage endpoint 拿 5H/7D 用量。失敗回 None 或上次快取。"""
    global _claude_cache, _claude_cache_ts
    now_ts = datetime.datetime.now(datetime.timezone.utc).timestamp()

    if _claude_cache and now_ts - _claude_cache_ts < _USAGE_CACHE_TTL:
        return _claude_cache

    if not os.path.exists(CLAUDE_CREDENTIALS_PATH):
        return None

    try:
        creds = json.loads(open(CLAUDE_CREDENTIALS_PATH).read())
        token = creds.get("claudeAiOauth", {}).get("accessToken", "")
        if not token:
            return None

        req = urllib.request.Request(
            "https://api.anthropic.com/api/oauth/usage",
            headers={
                "Authorization": f"Bearer {token}",
                "anthropic-beta": "oauth-2025-04-20",  # ⚠️ 必填，否則 401
            },
        )
        with urllib.request.urlopen(req, timeout=10) as resp:
            data = json.loads(resp.read())
            _claude_cache = data
            _claude_cache_ts = now_ts
            return data

    except urllib.error.HTTPError as e:
        if e.code == 429:
            logger.warning("Claude oauth/usage rate limited, 回傳快取值")
            return _claude_cache or None
        logger.error(f"Claude oauth/usage HTTP error: {e.code}")
        return None
    except Exception as e:
        logger.error(f"Claude oauth/usage 呼叫失敗: {e}")
        return None
```

---

### Step 4：Codex 用量 fetch helper

```python
def _fetch_codex_usage() -> dict | None:
    """打 OpenAI Codex wham/usage endpoint 拿 5H/週用量。失敗回 None 或上次快取。"""
    global _codex_cache, _codex_cache_ts
    now_ts = datetime.datetime.now(datetime.timezone.utc).timestamp()

    if _codex_cache and now_ts - _codex_cache_ts < _USAGE_CACHE_TTL:
        return _codex_cache

    if not os.path.exists(CODEX_AUTH_PATH):
        return None

    try:
        creds = json.loads(open(CODEX_AUTH_PATH).read())
        # 注意：Codex auth.json schema 隨 codex-cli 版本可能調整
        # 實際路徑可能是 creds["tokens"]["access_token"] 或 creds["accessToken"]
        # 第一次跑時建議 print(json.dumps(creds, indent=2)) 確認
        tokens = creds.get("tokens") or creds
        token = tokens.get("access_token") or tokens.get("accessToken", "")
        if not token:
            return None

        req = urllib.request.Request(
            "https://chatgpt.com/backend-api/wham/usage",
            headers={"Authorization": f"Bearer {token}"},
        )
        with urllib.request.urlopen(req, timeout=10) as resp:
            data = json.loads(resp.read())
            _codex_cache = data
            _codex_cache_ts = now_ts
            return data

    except urllib.error.HTTPError as e:
        if e.code == 429:
            logger.warning("Codex wham/usage rate limited, 回傳快取值")
            return _codex_cache or None
        logger.error(f"Codex wham/usage HTTP error: {e.code}")
        return None
    except Exception as e:
        logger.error(f"Codex wham/usage 呼叫失敗: {e}")
        return None
```

> 💡 **schema 實測（2026-04-25 codex-cli 0.121.0）**：
>
> ```json
> {
>   "user_id": "user-...",
>   "email": "you@example.com",
>   "plan_type": "plus",                    ← lowercase
>   "rate_limit": {                         ← ⚠️ 有這層 wrapper！
>     "primary_window": {                   ← 5 小時窗
>       "used_percent": 0,                  ← 0-100 整數
>       "limit_window_seconds": 18000,
>       "reset_after_seconds": 18000,       ← 直接給秒數，最好用
>       "reset_at": 1777148516              ← Unix timestamp UTC
>     },
>     "secondary_window": { ... }           ← 7 天 / 週窗
>   },
>   "credits": { ... },
>   "spend_control": { ... }
> }
> ```
>
> 第一次跑建議 `print(json.dumps(data, indent=2))` 確認 schema 是否仍長這樣。Step 6 的解析邏輯已對齊此結構，並加 fallback 兼容未來版本變化。
>
> ⚠️ **Token 過期注意**：Codex JWT access token 壽命短（數小時內），需要 codex CLI 跑過才會 refresh 寫回 auth.json。如果 Bot 跑在 VPS 但只有 Mac 跑 codex CLI → access token 會過期 → endpoint 回 401 `token_expired`。短期解：定期手動同步 `~/.codex/auth.json` 到 VPS；長期解：見「七、限制與未來考量」7-5。

---

### Step 5：進度條 + 倒數渲染（Claude / Codex 共用）

```python
def _progress_bar_ansi(util: int, width: int = 10) -> str:
    """渲染 Discord ANSI code block 用的彩色進度條。
    util 0-100，按百分比染色：青 → 綠 → 黃 → 紅。"""
    filled = round(util / 100 * width)
    empty = width - filled
    bar = ""
    for i in range(filled):
        pos = i / max(width - 1, 1)
        if pos < 0.3:
            bar += "[36m█"   # 青藍
        elif pos < 0.55:
            bar += "[32m█"   # 綠
        elif pos < 0.75:
            bar += "[33m█"   # 黃
        else:
            bar += "[31m█"   # 紅
    bar += f"[30m{'░' * empty}[0m"
    return bar


def _format_countdown_iso(resets_at: str | None, mode: str) -> str:
    """ISO 8601 → 「Xh Ym 後重置」/「Xd Yh 後重置」。"""
    if not resets_at:
        return "--"
    try:
        reset_dt = datetime.datetime.fromisoformat(resets_at.replace("Z", "+00:00"))
        now_utc = datetime.datetime.now(datetime.timezone.utc)
        secs = max(0, int((reset_dt - now_utc).total_seconds()))
        if mode == "5H":
            h, m = secs // 3600, (secs % 3600) // 60
            return f"{h:02d}h {m:02d}m 後重置"
        else:  # 7D / weekly
            d, h = secs // 86400, (secs % 86400) // 3600
            return f"{d:02d}d {h:02d}h 後重置"
    except Exception:
        return "?"


def _format_countdown_unix(resets_unix: int | None, mode: str) -> str:
    """Unix timestamp → 同上格式（Codex 可能用 Unix 而非 ISO）。"""
    if not resets_unix:
        return "--"
    try:
        reset_dt = datetime.datetime.fromtimestamp(resets_unix, tz=datetime.timezone.utc)
        return _format_countdown_iso(reset_dt.isoformat(), mode)
    except Exception:
        return "?"


def _format_countdown_seconds(seconds: int | None, mode: str) -> str:
    """秒數 → 同上格式（Codex `reset_after_seconds` 直接拿來用最簡單）。"""
    if seconds is None:
        return "--"
    try:
        secs = max(0, int(seconds))
        if mode == "5H":
            h, m = secs // 3600, (secs % 3600) // 60
            return f"{h:02d}h {m:02d}m 後重置"
        else:  # 7D / weekly
            d, h = secs // 86400, (secs % 86400) // 3600
            return f"{d:02d}d {h:02d}h 後重置"
    except Exception:
        return "?"
```

---

### Step 6：組裝完整 status 訊息

```python
def _render_claude_section(usage: dict) -> list[str]:
    """Claude 段落 — 5H + 7D 進度條。"""
    lines = []
    try:
        creds = json.loads(open(CLAUDE_CREDENTIALS_PATH).read())
        sub = creds.get("claudeAiOauth", {}).get("subscriptionType", "unknown").title()
        lines.append(f"🟣 **Claude {sub} 訂閱**")
    except Exception:
        lines.append("🟣 **Claude 訂閱**")

    bar_lines = []
    five = usage.get("five_hour") or {}
    seven = usage.get("seven_day") or {}
    for bucket, label, mode in [(five, "5H", "5H"), (seven, "7D", "7D")]:
        util = int(round(bucket.get("utilization", 0))) if bucket else 0
        resets_at = bucket.get("resets_at") if bucket else None
        bar = _progress_bar_ansi(util)
        countdown = _format_countdown_iso(resets_at, mode) if bucket else "Pro 未開放"
        bar_lines.append(f"  ➤ {label}  {bar}  {util:3d}%  ·  {countdown}")

    lines.append("```ansi\n" + "\n\n".join(bar_lines) + "\n```")
    return lines


def _render_codex_section(usage: dict) -> list[str]:
    """Codex 段落 — primary (5H) + secondary (週) 進度條。

    實測 schema（2026-04-25 codex-cli 0.121.0）：
      usage["plan_type"]                     ← lowercase, e.g. "plus"
      usage["rate_limit"]["primary_window"]  ← 5H 窗
      usage["rate_limit"]["secondary_window"]← 7D / 週窗
        ├─ used_percent (0-100 整數)
        └─ reset_after_seconds (秒，最直接好用)
    寫成寬容解析以兼容未來 schema 調整。
    """
    lines = []
    plan = (usage.get("plan_type") or usage.get("planType") or "").title() or "?"
    lines.append(f"🟢 **Codex {plan} 訂閱**" if plan != "?" else "🟢 **Codex 訂閱**")

    # 真實 schema 有 rate_limit wrapper；fallback 到頂層兼容舊版
    rl = usage.get("rate_limit") or {}
    primary = rl.get("primary_window") or usage.get("primary_window") or usage.get("five_hour") or {}
    secondary = rl.get("secondary_window") or usage.get("secondary_window") or usage.get("weekly") or {}

    bar_lines = []
    for bucket, label, mode in [(primary, "5H", "5H"), (secondary, "7D", "7D")]:
        # used_percent (0-100 整數) / utilization (0-1 浮點) 兩種兼容
        raw = bucket.get("used_percent") or bucket.get("usedPercent") or bucket.get("utilization", 0)
        util = int(round(raw if raw > 1 else raw * 100)) if bucket else 0

        # 倒數時間優先級：reset_after_seconds (最直接) → reset_at (Unix) → resets_at (ISO)
        reset_after = bucket.get("reset_after_seconds")
        reset_unix = bucket.get("reset_at") or bucket.get("resetsAt")
        reset_iso = bucket.get("resets_at")
        if reset_after is not None:
            countdown = _format_countdown_seconds(reset_after, mode)
        elif reset_unix:
            countdown = _format_countdown_unix(reset_unix, mode)
        elif reset_iso:
            countdown = _format_countdown_iso(reset_iso, mode)
        else:
            countdown = "--"

        bar = _progress_bar_ansi(util)
        bar_lines.append(f"  ➤ {label}  {bar}  {util:3d}%  ·  {countdown}")

    lines.append("```ansi\n" + "\n\n".join(bar_lines) + "\n```")
    return lines


def get_usage_status() -> str:
    """組合完整 /status 回覆訊息（自動偵測有哪些訂閱、上下並列）。"""
    lines = ["## 🐋 Whisper 狀態"]

    has_claude = os.path.exists(CLAUDE_CREDENTIALS_PATH)
    has_codex = os.path.exists(CODEX_AUTH_PATH)

    if not has_claude and not has_codex:
        lines.append("⚠️ 沒偵測到 Claude 或 Codex 訂閱憑證，請先在本機跑 `claude` 或 `codex` 完成 OAuth 登入。")
        return "\n".join(lines)

    # Claude 段
    if has_claude:
        usage = _fetch_claude_usage()
        if usage:
            lines.extend(_render_claude_section(usage))
        else:
            lines.append("🟣 **Claude 訂閱** — 取得用量失敗（檢查 token 是否過期）")

    # Codex 段
    if has_codex:
        usage = _fetch_codex_usage()
        if usage:
            lines.extend(_render_codex_section(usage))
        else:
            lines.append("🟢 **Codex 訂閱** — 取得用量失敗（檢查 token 是否過期）")

    return "\n".join(lines)
```

---

### Step 7：在 Discord message handler 攔截 `/status`

```python
@client.event
async def on_message(message: discord.Message):
    if message.author == client.user:
        return

    content = message.content or ""

    # /status 快路徑（不走 LLM）
    if content.strip().lower() in ["/status", "!status"]:
        try:
            import asyncio
            loop = asyncio.get_event_loop()
            status_msg = await loop.run_in_executor(None, get_usage_status)
            await message.reply(status_msg)
        except Exception as e:
            logger.error(f"/status 回覆失敗: {e}")
            await message.reply(f"❌ /status 查詢失敗：{e}")
        return  # 不繼續走後面的 LLM handler

    # 後續是你原本的 LLM 對話 handler...
```

---

### Step 8：測試

1. 跑 Bot
2. 在 Discord 輸入 `/status`
3. 預期看到：
   - 兩家訂閱都有 → 兩段並列（Claude 上 / Codex 下）
   - 只一家訂閱 → 只顯示有的那段
   - 都沒有 → 提示「沒偵測到憑證」
4. **第一次跑可能卡 schema 不對**（特別是 Codex）— 在 `_fetch_codex_usage` 加 `print(json.dumps(data, indent=2))` 看 raw response，對應調整 `_render_codex_section` 的欄位名

---

## 五、進階自訂

### 5-1 加月費用顯示（需要 Admin API Key）

OAuth endpoint 只給訂閱用量。要看當月 API 花費需要：

1. 到 console.anthropic.com → Settings → API Keys → 建立 **Admin** 類型 key
2. 加進 `.env`：`ANTHROPIC_ADMIN_KEY=sk-ant-admin-...`
3. 加新函式：

```python
def _fetch_admin_cost() -> dict | None:
    admin_key = os.getenv("ANTHROPIC_ADMIN_KEY", "")
    if not admin_key:
        return None
    try:
        req = urllib.request.Request(
            "https://api.anthropic.com/v1/organizations/cost_report",
            headers={
                "x-api-key": admin_key,
                "anthropic-version": "2023-06-01",
            },
        )
        with urllib.request.urlopen(req, timeout=10) as resp:
            return json.loads(resp.read())
    except Exception as e:
        logger.error(f"cost_report 呼叫失敗: {e}")
        return None
```

OpenAI 那邊有類似的 organization-level usage / cost API（`/v1/organization/usage` 等），需要 Admin Key。實作邏輯一樣。

### 5-2 cache TTL 調整

`_USAGE_CACHE_TTL = 90` 是保守值。私人 Bot 可降到 30 秒（更即時）；多人共用 Bot 調 120 秒以上避免 rate limit。

### 5-3 進度條換 emoji（手機友善）

ANSI 在 Discord 手機 app 不顯示顏色。手機重度用換 emoji：

```python
def _progress_bar_emoji(util: int, width: int = 10) -> str:
    filled = round(util / 100 * width)
    empty = width - filled
    if util < 30:
        block = "🟦"
    elif util < 55:
        block = "🟩"
    elif util < 75:
        block = "🟨"
    else:
        block = "🟥"
    return block * filled + "⬜" * empty
```

但 emoji 進度條視覺上比 ANSI 「胖」很多，桌面端會佔很大空間，自己取捨。

### 5-4 加每次 LLM 呼叫的 token 累計

如果你的 Bot 跑 `claude -p` 或 `codex` subprocess，可追蹤每次的 token 用量寫入 `data/usage_log.json`：

```python
USAGE_LOG_PATH = os.path.join(PROJECT_ROOT, "data", "usage_log.json")

def _append_usage(provider: str, input_tokens: int, output_tokens: int, cost_usd: float):
    os.makedirs(os.path.dirname(USAGE_LOG_PATH), exist_ok=True)
    try:
        log = json.loads(open(USAGE_LOG_PATH).read()) if os.path.exists(USAGE_LOG_PATH) else []
    except Exception:
        log = []
    log.append({
        "ts": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        "provider": provider,  # "claude" / "codex"
        "input_tokens": input_tokens,
        "output_tokens": output_tokens,
        "cost_usd": round(cost_usd, 6),
    })
    with open(USAGE_LOG_PATH, "w") as f:
        json.dump(log, f)
```

`claude -p --output-format json` 跟 codex 都有結構化輸出可抓 token 數。

---

## 六、常見坑（Troubleshooting）

| 症狀 | 可能原因 | 處理 |
|---|---|---|
| Claude 401 OAuth authentication is currently not supported | 沒加 `anthropic-beta: oauth-2025-04-20` header | 加上去 |
| Claude 401 Unauthorized（有加 beta header） | OAuth token 過期 | 重跑 `claude` 重新登入 / refresh token |
| Codex 401 Unauthorized | token 過期 / schema 變了 | 重跑 `codex` 登入；print raw auth.json 確認 access_token 路徑 |
| Codex schema KeyError | 不同 codex-cli 版本 schema 不同 | 加 `print(json.dumps(data, indent=2))` 看實際欄位名再調整 |
| 429 Too Many Requests | 太快連按 /status | cache 90 秒應擋掉，仍發生 → 調高 `_USAGE_CACHE_TTL` |
| Discord 回 ` ` 空字串 | 函式例外被吃掉 | 包 try/except 加 logger.error，看 Bot log |
| 手機看不到顏色 | Discord mobile 不渲染 ANSI | 已知限制，改用 emoji 版進度條 |
| `~/.claude/.credentials.json` / `~/.codex/auth.json` 不存在 | 還沒登入 / 路徑不對（macOS 部分版本可能存 keychain） | 看 Step 1 處理 |
| `subscriptionType` / `planType` 是 unknown | OAuth response 格式可能變了 | print 結構看實際欄位調整 |

---

## 七、限制與未來考量

### 7-1 兩家 endpoint 都是未公開 API

`/api/oauth/usage` 跟 `/backend-api/wham/usage` 都不在官方 API docs 裡。風險：

- 廠商可能改 endpoint 結構（欄位名變、新增必填 header）
- 廠商可能直接關掉這些 endpoint
- `anthropic-beta` header 值可能改版本（從 `oauth-2025-04-20` 變新日期）

**建議**：把 endpoint URL 與 beta header 抽成設定，方便未來改：

```python
CLAUDE_USAGE_URL = os.getenv("CLAUDE_USAGE_URL", "https://api.anthropic.com/api/oauth/usage")
CLAUDE_BETA_HEADER = os.getenv("CLAUDE_BETA_HEADER", "oauth-2025-04-20")
CODEX_USAGE_URL = os.getenv("CODEX_USAGE_URL", "https://chatgpt.com/backend-api/wham/usage")
```

### 7-2 Token 安全

`~/.claude/.credentials.json` 跟 `~/.codex/auth.json` 都含長期 OAuth token。**不要**：

- 把這些檔 commit 進 git（加進 `.gitignore`）
- `cat` 印出來 paste 到對話 / 截圖
- 用 `echo $TOKEN` 暴露在 Bash history

**要**：

- chmod 600（只有 owner 可讀）
- 跨機搬 credentials 用 Python 一次性 base64 pipe，不留 token 在 stdout
- 萬一外洩 → 立即去對應網站重 generate / 撤銷舊 token

### 7-3 Discord 字數限制

Discord 單訊息上限 2000 字。Claude + Codex 兩段並列訊息約 500 字，遠低於上限。但若加月費用 / token log 可能變長 — 加 truncate safety。

### 7-4 兩家 API 不同步

Claude 用 `5H + 7D`、Codex 用 `5H + 週` — 「7D」跟「週」可能略有差異（Anthropic 是滾動 7 天，OpenAI 是日曆週？）。本指南把兩個都 label 成「7D」維持視覺一致，實際語意以各家定義為準。

### 7-5 Codex token refresh 問題（VPS 部署的關鍵限制）

Codex JWT access token 壽命短（**數小時內**，實測未過 5h 就會失效），需要 codex CLI 跑過才會 refresh 寫回 `~/.codex/auth.json`（CLI 用 refresh_token silent 換新 access_token）。

**問題場景**：
- Bot 在 VPS 跑 24/7
- 但 codex CLI 只在你 Mac 上跑（VPS 沒裝）
- → VPS 的 `~/.codex/auth.json` 永遠不會 refresh
- → endpoint 回 401 `token_expired`

**短期解**：
- 你在 Mac 偶爾跑 `codex` 觸發 refresh（auth.json 會自動更新）
- 用 cron 或 launchd 定期 sync：`rsync -e ssh ~/.codex/auth.json vps:~/.codex/auth.json`

**長期解（推薦）**：
- VPS 也裝 codex CLI（`npm install -g @openai/codex` 或對應 binary）
- VPS cron 每 1 小時跑 `codex --version`（觸發 silent refresh）
- 或在 Bot 端寫 OAuth refresh 邏輯（讀 refresh_token + 打 token endpoint）

⚠️ **本指南不含 refresh 實作** — 屬於下一階段擴充。第一版 Bot 跑通後再決定要走短期 / 長期解。

---

## 八、給 AI 的執行 Checklist

如果你（AI 助手）要按這份指南幫使用者實作 `/status`，依序確認：

- [ ] **Step 1**：使用者擁有的訂閱對應 credentials 已就位（讓 user 自己確認，**不要替他開檔**）
- [ ] **Step 2**：bot.py 已加路徑常數 + cache 變數
- [ ] **Step 3**：加 `_fetch_claude_usage`（如果使用者有 Claude 訂閱）
- [ ] **Step 4**：加 `_fetch_codex_usage`（如果使用者有 Codex 訂閱）
- [ ] **Step 5**：加 `_progress_bar_ansi` + `_format_countdown_iso` + `_format_countdown_unix` + `_format_countdown_seconds`
- [ ] **Step 6**：加 `_render_claude_section` + `_render_codex_section` + `get_usage_status`
- [ ] **Step 7**：在 `on_message` handler 最前面加 `/status` 攔截快路徑
- [ ] **Step 8**：請使用者實測 — 在 Discord 輸入 `/status`，看到進度條訊息即成功
- [ ] **Codex 第一次跑**：請使用者把 raw response print 出來（不含 token），確認 schema 是否需微調 `_render_codex_section`
- [ ] **未做動作**：不要替使用者改 `.env` / credentials 檔；不要把任何 token 印出來

如果使用者沒有 Discord Bot 基底架構，先確認他有 `discord.py` + `client.event` 的 `on_message` handler 雛形，再套這份指南。

---

## 九、致謝與來源

- **Claude OAuth endpoint 線索**：來自社群討論 + 逆向 claude.ai 前端
- **Codex usage endpoint** (`/backend-api/wham/usage`)：社群工具 [codex-quota](https://www.knightli.com/en/2026/04/16/codex-quota-cli-web-docker-guide/)、[CodexBar](https://github.com/steipete/CodexBar)、[codex-limit](https://github.com/kajiwara321/codex-limit)、[coding_agent_usage_tracker](https://github.com/Dicklesworthstone/coding_agent_usage_tracker) 已驗證
- **`anthropic-beta` 必填規則**：實測 401 錯誤訊息發現
- **Codex auth.json schema**：[OpenAI Codex 官方 docs](https://developers.openai.com/codex/auth) + 社群工具實測
- **彩虹進度條設計**：參考 cursor-stats / claude-monitor 等社群工具
- **Discord ANSI code block**：[Discord 官方 markdown 文件](https://gist.github.com/kkrypt0nn/a02506f3712ff2d1c8ca7c9e0aed7c06)

---

**License**：本指南可自由複製、修改、分享。實作出來的程式碼版權歸實作者本人所有。

**回饋**：發現指南有錯 / 有更好做法 / 廠商改了 endpoint，歡迎 fork 改良後分享出來，讓更多人受惠。
