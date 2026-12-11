# 遊戲探索館（離線可攜版）

- 版本：2026-12-11
- 內容：五款遊戲＋一款對照版，4 個入口
- 全部單一 HTML、無外部請求、無 analytics、無 cookie

## 檔案與 SHA-256
見 `manifest.json`（逐檔 bytes 與 SHA-256）。

## 離線啟動
1. 解壓 `geociv-hall.zip`
2. 直接用瀏覽器開 `index.html`（雙擊即可，不需要伺服器）
3. 手機：把整個資料夾放到手機或雲端硬碟，用瀏覽器開 index.html；也可以只開單一遊戲檔

## 隱私
- 離線開啟：頁面不發出任何連線。
- 若由主機提供：主機／CDN 會保留一般連線日誌（IP、瀏覽器識別、時間）用於安全與流量。
- 三款原型只存在頁面記憶，重新整理即消失；按 Export 才下載 JSON 到你的裝置。
- 幾何文明把進度寫在瀏覽器 localStorage，只留在你的裝置。

## 自願回饋（不聲稱已收集）
本包沒有接收端點，任何回饋都不會自動送出。玩家可以：
1. 按 `Export anonymous feedback` → 得到 `game-feedback.json`，自己決定要不要給我們。
2. 按 `Copy a short summary` → 複製一段文字摘要，貼到 LINE 或 Email。
3. 直接把 JSON 傳到我們的 LINE 官方帳號（由玩家自己傳）。

我們收到之前，不存在任何「已收集」的資料。

## 檔案清單
- index.html：入口頁
- geociv-v3.html：幾何文明 v3.1（含空間法則與拆除）
- geociv-r48.html：v2 對照版
- tide.html：旱季·五分田
- play.html：魔法茶館／口袋城市／大宇宙 三款原型＋離線回饋
- manifest.json／files.json：SHA 清單
- hall-single.html：單檔版（四頁用 data URI 內嵌，一次開一個檔）
- geociv-hall.zip：整包
