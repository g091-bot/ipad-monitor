# 過埤國小 iPad 電量監控站

改作自阿凱老師的 [ipad-battery-monitor](https://github.com/cagoooo/ipad-battery-monitor)，MIT 授權，保留原 `LICENSE`。本站為公開去識別化版本，不是校內登入系統。

## 第一次部署：只發布模擬資料

1. 維持原 workflow 停用，將本更新檔覆蓋到原路徑（請勿加入帳密、真實資料或私人清單）。
2. 確認所有 Git 提交及檔案沒有敏感資料，並經校方核准公開設備狀態後，Settings → General → Danger Zone → Change repository visibility → Public。
3. Settings → Pages → Source 選 GitHub Actions。Actions → iPad 電量監控（模擬／正式）→ Enable workflow。
4. Run workflow：`mode=demo`，`initialize_history` 不勾選，執行。模擬模式不讀 Jamf、不讀上一輪資料，網站上有明顯模擬標示。
5. 查看 https://g091-bot.github.io/ipad-monitor/ 。正常應有九組、251 個模擬格號。模擬資料不可作為巡檢依據。

## 正式資料（待校方／主管機關授權）

必須使用獲准的唯讀、僅限本校的 Jamf 存取權限。由 Jamf 管理人員確認專用設備群組的 ID，群組只含本校預計公開的設備；切勿使用全教育局群組或高權限共用帳號。

Settings → Secrets and variables → Actions → Repository secrets 設定：
- `JAMF_GROUP_ID`：經核准的本校行動裝置群組 ID（數字），使用 API groupId 篩選。
- `JAMF_URL`：核准的 HTTPS Jamf 主機網址。
- `JAMF_CLIENT_ID`、`JAMF_CLIENT_SECRET`：唯讀 API 用戶端；若管理者核准專用唯讀帳號使用 token API，則改用 `JAMF_USER`、`JAMF_PASSWORD`。二選一，不得將憑證寫入程式碼或聊天室。

先確認群組成員、設備實際名稱及公開範圍，確認無誤後才在 Repository variables 新增 `JAMF_LIVE_APPROVED=true`。首次正式 Run workflow 選 `live` 並勾 `initialize_history`，會從模擬或 404 初始化；正式歷史已存在時不會清空。後續正式執行不必勾選。每 6 小時 GitHub 排程備援，Google Apps Script 每 30 分鐘觸發另需設定，排程不保證準時。`gas/Code.gs` 已改成本專案及 live 模式，尚未建立觸發器。

公開 data.json 只含固定車號、格號、電量、回報／連線時間、衍生警示、歷史與統計；不含原始名稱、使用者、Jamf ID、機型、後台網址。未辨識、重複格號或不符機型不公開。歷史以車號與格號為鍵，若更換實體平板，同格號歷史可能延續。公開不等同匿名或校內限定：設備狀態也屬校務資訊，須取得核准。

分組：A～F 各31、QEC-A/B 各30、特教5，總計251。接受 A01、A-01、A_01 等完整編號，QEC-A01 等同理。特教暫支援特01、特教01、SPECIAL-01 等無姓名格式；未核對實際命名，故正式模式可能少於251。裝置名稱與使用者代號若相互衝突不發布。數量不足顯示待核對，而非假設設備遺失。

此版本不發送 MDM 更新命令、不啟用 Google Chat 通知。只讀取 Jamf 最近一次回報的電量。已檢查勾選仍是各瀏覽器本機狀態，不會同步其他老師。

## 離線測試

`python scripts/test_public_data.py`

`python scripts/fetch_jamf.py --demo --out site/data.json`

`python -m http.server 8000 --directory site` 後開啟 http://localhost:8000 。`site/data.json` 是生成檔，不應提交到 Git。測試不連接真實 Jamf。
