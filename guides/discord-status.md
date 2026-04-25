# Discord `/status` 指令實作指南 — 在 Discord 即時查 Claude Code 訂閱用量

> **這份文件設計給 AI 讀**。把整份貼給 Claude Code / Cursor / ChatGPT 等 AI 助手，告訴它「請依照這份指南幫我在我的 Discord Bot 加上 /status 功能」，AI 能完整照做。
>
> **版本**：2026-04-25
> **作者**：Tiffany + Whisper（Claude Sonnet 4.6）
> **適用對象**：擁有 Claude Pro / Max 訂閱、有自架 Discord Bot 並想在 Discord 即時查訂閱用量的開發者

---

## 一、TL;DR — 這個功能做什麼

在 Discord 任何頻道輸入 `/status` 或 `!status`，Bot 立即回覆：

```
## 🐋 Whisper 狀態
🔐 認證：Claude Max 訂閱
🤖 模型：claude-sonnet-4-6
👑 用量：
```ansi
  ➤ 5H  ████░░░░░░  42%  ·  03h 15m 後重置
  ➤ 7D  █████████░  87%  ·  02d 18h 後重置
```

**核心價值**：不用打開瀏覽器登入 claude.ai，在 Discord 一句話查到當前 5 小時 / 7 天用量百分比 + 重置倒數。對重度用戶（每天跑 Claude Code 多 session）很實用。

**底層原理**：Claude 訂閱用 OAuth 認證，有一個**未公開**的 endpoint `/api/oauth/usage` 會回傳 5H / 7D utilization。Bot 直接打這個 endpoint 渲染進度條。

---

## 二、前置條件（Prerequisites）

開始前確認你有以下：

| 項目 | 為什麼需要 | 怎麼確認 |
|---|---|---|
| **Claude Pro 或 Max 訂閱** | OAuth endpoint 只有訂閱用戶能呼叫 | claude.ai 登入後右上角看是 Pro / Max / Free |
| **Claude Code 已登入訂閱帳號** | 拿到 `~/.claude/.credentials.json` 含 OAuth token | 跑 `cat ~/.claude/.credentials.json` 看到 `claudeAiOauth.accessToken` |
| **Discord Bot 已上線** | 收 / 發訊息的 runtime | 你的 Bot 能在 Discord 回應一般訊息 |
| **Python 3.10+** | 用 `urllib`、`asyncio`、`discord.py` | `python3 --version` |
| **`discord.py` 套件** | Discord Bot 框架 | `pip install discord.py` |

> ⚠️ **重要**：OAuth endpoint `/api/oauth/usage` 是 **Anthropic 未公開 API**，未來可能變更或關閉。本指南撰寫時（2026-04）可用。

---

## 三、架構總覽

```
使用者在 Discord 輸入「/status」
    ↓
Discord Bot (bot.py) 攔截訊息
    ↓
不走 LLM subprocess（純函式快路徑）
    ↓
讀 ~/.claude/.credentials.json 拿 OAuth accessToken
    ↓
GET https://api.anthropic.com/api/oauth/usage
  Headers:
    Authorization: Bearer <accessToken>
    anthropic-beta: oauth-2025-04-20
    ↓
解析回傳 JSON：five_hour / seven_day 各含 utilization + resets_at
    ↓
渲染 ANSI 彩色進度條 + 倒數重置時間
    ↓
回覆 Discord 訊息
```

**關鍵設計決策**：

1. **不走 `claude -p` subprocess**：`/status` 是純資訊查詢，走 LLM 浪費 token + 慢（10s+）。直接 Python 函式 → 200ms 回應
2. **快取 90 秒**：避免使用者狂按 `/status` 撞 rate limit
3. **錯誤處理 graceful**：rate limit 時回傳上次快取；API fail 時回 fallback 訊息

---

## 四、Step-by-Step 實作

### Step 1：確認 OAuth credentials 已就位

在 Bot 跑的環境（你的伺服器 / 本機）執行：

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

**如果檔案不存在**（headless server 常見）：

- **本機 Mac**：跑 `claude` 一次，會跳瀏覽器 OAuth 流程，登入後 credentials 自動寫入
- **VPS / headless**：先在本機 Mac 完成登入，再用 Python 一次性把 credentials 傳到 VPS：

```bash
# 在本機 Mac（不要用 cat 印 token，避免外洩）
python3 -c "
import base64, subprocess
out = subprocess.check_output(['security', 'find-generic-password', '-s', 'Claude Code-credentials', '-w'])
print(base64.b64encode(out.strip()).decode())
" | ssh your-vps "base64 -d > ~/.claude/.credentials.json && chmod 600 ~/.claude/.credentials.json"
```

> ⚠️ **安全鐵則**：不要 `cat` 然後 echo / paste / 寫進 git，credentials 含長期 token。任何 print token 的命令都不要做。

---

### Step 2：bot.py 加用量查詢 helper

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

然後加用量查詢區塊：

```python
# ── 用量查詢（/status 用） ──────────────────────────────────

CREDENTIALS_PATH = os.path.expanduser("~/.claude/.credentials.json")

# 90 秒 cache，避免狂按 /status 撞 rate limit
_usage_cache: dict = {}
_usage_cache_ts: float = 0.0
_USAGE_CACHE_TTL = 90


def _fetch_oauth_usage() -> dict | None:
    """打 oauth/usage endpoint 拿 5H/7D 用量。失敗回 None 或上次快取。"""
    global _usage_cache, _usage_cache_ts
    now_ts = datetime.datetime.now(datetime.timezone.utc).timestamp()

    # 還在 cache 期內 → 直接回上次結果
    if _usage_cache and now_ts - _usage_cache_ts < _USAGE_CACHE_TTL:
        return _usage_cache

    try:
        creds = json.loads(open(CREDENTIALS_PATH).read())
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
            _usage_cache = data
            _usage_cache_ts = now_ts
            return data

    except urllib.error.HTTPError as e:
        if e.code == 429:
            # Rate limit → 回上次快取（如果有），保住基本可用性
            logger.warning("oauth/usage rate limited, 回傳快取值")
            return _usage_cache or None
        logger.error(f"oauth/usage HTTP error: {e.code}")
        return None
    except Exception as e:
        logger.error(f"oauth/usage 呼叫失敗: {e}")
        return None
```

---

### Step 3：加進度條 + 倒數渲染

在 helper 下面加：

```python
def _progress_bar_ansi(util: int, width: int = 10) -> str:
    """渲染 Discord ANSI code block 用的彩色進度條。
    
    util 0-100，按百分比染色：青 → 綠 → 黃 → 紅。
    """
    filled = round(util / 100 * width)
    empty = width - filled
    bar = ""
    for i in range(filled):
        pos = i / max(width - 1, 1)
        if pos < 0.3:
            bar += "[36m█"   # 青藍 (low usage)
        elif pos < 0.55:
            bar += "[32m█"   # 綠
        elif pos < 0.75:
            bar += "[33m█"   # 黃
        else:
            bar += "[31m█"   # 紅 (high usage)
    bar += f"[30m{'░' * empty}[0m"  # 灰色空格
    return bar


def _format_countdown(resets_at: str | None, mode: str) -> str:
    """把 ISO 8601 時間轉成「Xh Ym 後重置」/ 「Xd Yh 後重置」。"""
    if not resets_at:
        return "--"
    try:
        reset_dt = datetime.datetime.fromisoformat(resets_at.replace("Z", "+00:00"))
        now_utc = datetime.datetime.now(datetime.timezone.utc)
        delta = reset_dt - now_utc
        secs = max(0, int(delta.total_seconds()))
        if mode == "5H":
            h, m = secs // 3600, (secs % 3600) // 60
            return f"{h:02d}h {m:02d}m 後重置"
        else:  # 7D
            d, h = secs // 86400, (secs % 86400) // 3600
            return f"{d:02d}d {h:02d}h 後重置"
    except Exception:
        return "?"
```

---

### Step 4：組裝完整 status 訊息

```python
def get_usage_status() -> str:
    """組合完整 /status 回覆訊息（給 Discord 用 markdown + ansi code block）。"""
    lines = ["## 🐋 Whisper 狀態"]

    # 認證資訊
    model = os.getenv("CLAUDE_MODEL", "claude-sonnet-4-6")
    try:
        creds = json.loads(open(CREDENTIALS_PATH).read())
        oauth = creds.get("claudeAiOauth", {})
        sub = oauth.get("subscriptionType", "unknown").title()
        lines.append(f"🔐 認證：Claude {sub} 訂閱")
    except Exception:
        lines.append("🔐 認證：讀取失敗")

    lines.append(f"🤖 模型：{model}")
    lines.append("👑 用量：")

    # 用量進度條
    usage = _fetch_oauth_usage()
    bar_lines = []
    if usage:
        five = usage.get("five_hour") or {}
        seven = usage.get("seven_day") or {}
        for bucket, label, mode in [(five, "5H", "5H"), (seven, "7D", "7D")]:
            util = int(round(bucket.get("utilization", 0))) if bucket else 0
            resets_at = bucket.get("resets_at") if bucket else None
            bar = _progress_bar_ansi(util)
            countdown = _format_countdown(resets_at, mode) if bucket else "未開放"
            bar_lines.append(f"  ➤ {label}  {bar}  {util:3d}%  ·  {countdown}")
    else:
        bar_lines.append("  取得失敗，請至 claude.ai 查看")

    lines.append("```ansi\n" + "\n\n".join(bar_lines) + "\n```")
    return "\n".join(lines)
```

---

### Step 5：在 Discord message handler 攔截 `/status`

在你的 `on_message` event handler 加快路徑（**放在 `claude -p` subprocess 之前**）：

```python
@client.event
async def on_message(message: discord.Message):
    # 過濾 Bot 自己的訊息
    if message.author == client.user:
        return

    content = message.content or ""

    # /status 快路徑（不走 LLM）
    if content.strip().lower() in ["/status", "!status"]:
        try:
            # async 環境用 executor 跑同步函式（避免 block event loop）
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

### Step 6：測試

1. **本機跑 Bot**：`python3 src/bot.py`（或你 Bot 啟動方式）
2. **在 Discord 任意頻道**輸入 `/status`
3. **預期看到**：類似前面 TL;DR 的進度條訊息
4. **沒看到 ANSI 顏色？** Discord 桌面 / Web 支援 ANSI code block，但**手機 app 顯示的是純文字**（無顏色）— 這是 Discord 限制，無解，文字本身仍可讀
5. **看到 401 錯誤？** 檢查 `anthropic-beta: oauth-2025-04-20` header 是否有加（漏這個是最常見坑）

---

## 五、進階自訂

### 5-1 加月費用顯示（需要 Admin API Key）

OAuth endpoint 只給訂閱用量，**不給** API key 模式的費用累計。要看當月 API 花費需要：

1. 到 console.anthropic.com → Settings → API Keys → 建立 **Admin** 類型 key（注意：跟一般 API key 不同）
2. 加進 `.env`：`ANTHROPIC_ADMIN_KEY=sk-ant-admin-...`
3. 在 `_fetch_oauth_usage` 旁邊加新函式：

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

把回傳的金額 append 到 `get_usage_status()` 結尾即可。

### 5-2 cache TTL 調整

`_USAGE_CACHE_TTL = 90` 是保守值。如果你的伺服器只有你一個人按 /status，可以降到 30 秒（更即時）；如果是多人共用 Bot，調 120 秒以上避免 rate limit。

### 5-3 進度條樣式換成 emoji（手機友善）

ANSI 在手機顯示不到顏色。如果主要在手機用，把 `_progress_bar_ansi` 換成 emoji 版本：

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

如果你的 Bot 也跑 `claude -p` subprocess，可以追蹤每次的 token 用量寫入 `data/usage_log.json`：

```python
USAGE_LOG_PATH = os.path.join(PROJECT_ROOT, "data", "usage_log.json")
INPUT_PRICE_PER_M = 3.0   # USD per 1M tokens (Sonnet 4.6 pricing)
OUTPUT_PRICE_PER_M = 15.0


def _append_usage(input_tokens: int, output_tokens: int, cost_usd: float):
    os.makedirs(os.path.dirname(USAGE_LOG_PATH), exist_ok=True)
    try:
        log = json.loads(open(USAGE_LOG_PATH).read()) if os.path.exists(USAGE_LOG_PATH) else []
    except Exception:
        log = []
    log.append({
        "ts": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        "input_tokens": input_tokens,
        "output_tokens": output_tokens,
        "cost_usd": round(cost_usd, 6),
    })
    with open(USAGE_LOG_PATH, "w") as f:
        json.dump(log, f)
```

跑 `claude -p --output-format json` 會回傳含 `usage` 的結構，每次呼叫後抓出來 `_append_usage` 即可。

---

## 六、常見坑（Troubleshooting）

| 症狀 | 可能原因 | 處理 |
|---|---|---|
| 401 OAuth authentication is currently not supported | 沒加 `anthropic-beta: oauth-2025-04-20` header | 加上去 |
| 401 Unauthorized（有加 beta header） | OAuth token 過期 | 重跑 `claude` 重新登入 / refresh token |
| 429 Too Many Requests | 太快連按 /status | cache 90 秒應該擋掉，若仍發生 → 調高 `_USAGE_CACHE_TTL` |
| Discord 回 ` ` 空字串 | `get_usage_status()` 例外被吃掉 | 包 try/except 加 logger.error，看 Bot log |
| 手機看不到顏色 | Discord mobile 不渲染 ANSI | 已知限制，改用 emoji 版進度條 |
| `~/.claude/.credentials.json` 不存在 | 還沒登入 / 路徑不對（macOS 是 keychain）| Linux/VPS 看 Step 1 處理；Mac 在 Keychain `Claude Code-credentials` |
| `subscriptionType` 欄位是 unknown | OAuth response 格式可能變了 | 印 `creds` 結構看實際欄位調整 |
| `five_hour` / `seven_day` 是 null | Pro 訂閱可能只有 5H 沒 7D（看方案）| `if bucket else "Pro 未開放"` 已 fallback |

---

## 七、限制與未來考量

### 7-1 OAuth endpoint 是未公開 API

`/api/oauth/usage` 不在 [Anthropic 官方 API docs](https://docs.anthropic.com/en/api) 裡，是逆向工程出來的。風險：

- Anthropic 可能改 endpoint 結構（欄位名變、新增必填 header）
- Anthropic 可能直接關掉這個 endpoint
- `anthropic-beta` header 值可能改版本（從 `oauth-2025-04-20` 變新日期）

**建議**：把 endpoint URL 與 beta header 抽成設定，方便未來改：

```python
OAUTH_USAGE_URL = os.getenv("OAUTH_USAGE_URL", "https://api.anthropic.com/api/oauth/usage")
OAUTH_BETA_HEADER = os.getenv("OAUTH_BETA_HEADER", "oauth-2025-04-20")
```

### 7-2 Token 安全

`~/.claude/.credentials.json` 含長期 OAuth token。**不要**：

- 把這檔 commit 進 git（加進 `.gitignore`）
- `cat` 印出來 paste 到對話 / 截圖
- 用 `echo $TOKEN` 暴露在 Bash history

**要**：

- chmod 600（只有 owner 可讀）
- 跨機搬 credentials 用 Python 一次性 base64 pipe，不留 token 在 stdout
- 萬一外洩 → 立即去 claude.ai 設定重 generate（會 invalidate 舊 token）

### 7-3 Discord 字數限制

Discord 單訊息上限 2000 字。`/status` 訊息很短（<500 字）不會撞，但若加月費用 / token log 可能變長 — 加 truncate safety：

```python
DISCORD_MAX = 2000
def _truncate(body: str) -> str:
    if len(body) <= DISCORD_MAX:
        return body
    return body[:DISCORD_MAX - 30] + "\n…（過長已截斷）"
```

---

## 八、給 AI 的執行 Checklist

如果你（AI 助手）要按這份指南幫使用者實作 `/status`，依序確認：

- [ ] Step 1：使用者的 `~/.claude/.credentials.json` 已就位（讓 user 自己確認，**不要替他開檔**）
- [ ] Step 2：bot.py 已加 `_fetch_oauth_usage` + cache 變數
- [ ] Step 3：加 `_progress_bar_ansi` + `_format_countdown`
- [ ] Step 4：加 `get_usage_status` 組裝函式
- [ ] Step 5：在 `on_message` handler 最前面加 `/status` 攔截快路徑
- [ ] Step 6：請使用者實測 — 在 Discord 輸入 `/status`，看到進度條訊息即成功
- [ ] **未做動作**：不要替使用者改 `.env` / `.credentials.json`；不要把任何 token 印出來

如果使用者沒有 Discord Bot 基底架構，先確認他有 `discord.py` + `client.event` 的 `on_message` handler 雛形，再套這份指南。

---

## 九、致謝與來源

- **OAuth endpoint 線索**：來自社群討論 + 逆向 claude.ai 前端 fetch
- **`anthropic-beta` 必填規則**：實測 401 錯誤訊息發現
- **彩虹進度條設計**：參考 cursor-stats / claude-monitor 等社群工具
- **Discord ANSI code block**：[Discord 官方 markdown 文件](https://gist.github.com/kkrypt0nn/a02506f3712ff2d1c8ca7c9e0aed7c06)

---

**License**：本指南可自由複製、修改、分享。實作出來的程式碼版權歸實作者本人所有。

**回饋**：發現指南有錯 / 有更好做法 / Anthropic 改了 endpoint，歡迎 fork 改良後分享出來，讓更多人受惠。
