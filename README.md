# OAuth Callback (static)

Static HTTPS landing for Meta Threads OAuth.

## Meta Console — 三個欄位全部填同一個 URL

| 欄位 | 值 |
|------|-----|
| 重新導向回調網址 (Redirect Callback) | `https://joegolflui.github.io/oauth-callback/` |
| 解除安裝回呼網址 (Deauthorize) | `https://joegolflui.github.io/oauth-callback/` |
| 刪除回呼網址 (Data Deletion) | `https://joegolflui.github.io/oauth-callback/` |

> ⚠️ 只填 Redirect 會 **無法儲存**。Meta 要求三個一齊填。

App Domains: `joegolflui.github.io`
