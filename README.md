# Ptt Alertor

<img align="right" width="120" src="logo.jpg">

PTT 關鍵字通知 Telegram bot。自己架、分享給朋友用，不用寫程式。

> 只是要用朋友架好的 bot？打開朋友給的連結、按「開始」就好，不用看這份說明。

- 🔔 看板有新文章標題符合關鍵字就通知，支援「同時包含」「排除」「正規表示式」
- 💬 追蹤文章推文，有新推文就傳內容
- 👥 朋友傳訊息給 bot → 你按「允許」就能用
- 🖱️ Telegram 按鈕選單操作，網頁也能管理成員與關鍵字
- 📊 狀態頁、異常主動通知，壞了會知道

## 三步驟架設

**1. 安裝 Docker Desktop**

Windows 可以跳過：下一步的 `start.bat` 發現沒裝時，會問你要不要自動安裝。
macOS 到 [docker.com](https://www.docker.com/products/docker-desktop/) 下載安裝；Linux 安裝 Docker Engine 即可。

**2. 下載並啟動**

到 [Releases](https://github.com/JA1221/ptt-alertor/releases/latest) 下載最新版的 **Source code (zip)**，解壓縮後：

- Windows：雙擊 `start.bat`
- macOS / Linux：在資料夾開終端機執行 `./start.sh`

**3. 照網頁指示設定**

瀏覽器會自動打開 <http://localhost:9090>：

1. 在 Telegram 找 [@BotFather](https://t.me/BotFather)，傳 `/newbot` 建立 bot，把拿到的 token 貼到網頁
2. 點「在 Telegram 開啟」→ 按「開始」，你就是管理員了

完成！在 Telegram 按下方「➕ 新增」，選看板、輸入關鍵字試試看。

> 第一次執行 `start.bat` 時會問要不要開機自動執行，選 Y 就好。之後想取消：工作管理員 → 啟動應用程式 → 停用「Ptt Alertor」。macOS：Docker Desktop → Settings → General → 勾選「Start Docker Desktop when you sign in」。

## 架在 Synology NAS

NAS 整天開著，比放在電腦上穩。需要能裝 Container Manager 的 x86 或 ARM64 機型（例如 DS220+），DSM 7.2 以上。

1. 套件中心安裝 Container Manager
2. 在 `docker` 共用資料夾建立 `ptt-alertor` 資料夾，放入：
   - [`docker-compose.nas.yml`](docker-compose.nas.yml)，改名為 `docker-compose.yml`
   - `.env`：複製 `.env.example`，可以只填 `TELEGRAM_TOKEN`，全空也行（之後在網頁設定）
   - 一個空的 `data` 資料夾
3. Container Manager → 專案 → 新增，路徑選這個資料夾，使用現有的 `docker-compose.yml`
4. 打開 `http://NAS的IP:9090` 設定。從電腦搬過來的話：先在電腦備份，到 NAS 的狀態頁上傳還原，再執行電腦上的 `stop.bat`。同一個 bot 不能兩邊同時跑

和電腦版不同的地方：

- 狀態頁開放區網連線。狀態頁沒有密碼，**不要在路由器把 9090 轉發到外網**
- 資料存在資料夾裡的 `data`，可以用 Hyper Backup 備份
- 附 [Watchtower](https://github.com/nicholas-fedor/watchtower)：每天凌晨 4 點自動更新到最新的 1.x 版，只更新這個 bot，不會動到 NAS 上其他容器。想馬上更新：Container Manager → 映像 → `ghcr.io/ja1221/ptt-alertor` → 更新

**app 紀錄一直出現 `Redis Unreachable ... i/o timeout`、狀態頁打不開？** DSM 防火牆擋住了容器之間的連線。控制台 → 安全性 → 防火牆 → 編輯規則 → 新增：連接埠「全部」、來源 IP 選子網路 `172.16.0.0`／`255.240.0.0`（Docker 內部網路）、動作「允許」，把它移到拒絕規則之上後儲存，再重新啟動 app 容器。

## 分享給朋友

把 bot 連結 `https://t.me/你的bot帳號` 傳給朋友（狀態頁上也有）。朋友傳訊息給 bot 時，你會在 Telegram 收到「✅ 允許／❌ 拒絕」按鈕，狀態頁上也能按。

狀態頁 <http://localhost:9090> 可以直接：允許／拒絕申請、移除成員、切換註冊模式、幫任何成員新增或刪除關鍵字、下載備份與還原。

Telegram 裡也可以用指令：

| 管理員指令 | 說明 |
|---|---|
| `使用者` | 成員與待審核清單，可按鈕移除或核准 |
| `註冊 審核` | 陌生人要經過你同意（預設） |
| `註冊 開放` | 任何人都能直接使用 |
| `註冊 關閉` | 不接受新使用者 |

每人上限：20 個看板、每個看板 20 個關鍵字、50 篇推文追蹤。

## 使用方式

不用記指令，按下方鍵盤就好：

- **➕ 新增**：選看板（自己的看板和熱門看板）→ 輸入關鍵字，完成
- **📋 清單**：點看板 → 點關鍵字刪除、在該看板再新增，或「🧪 測試抓取」看最新文章有沒有命中
- **💬 推文清單**：追蹤中的文章，點按鈕停止追蹤
- 通知下方的按鈕：「⚙️ 管理關鍵字」調整太吵的關鍵字、推文通知的「🛑 停止追蹤」
- 直接傳一個詞（例如 `台積電`）→ 點看板就加好；傳 `stock 台積電` → 一鍵新增
- 直接貼上 PTT 或 pttweb 文章網址 → 一鍵追蹤推文

習慣打字也可以用指令：

| 指令 | 說明 |
|---|---|
| `新增 看板 關鍵字` | 例：`新增 gossiping,movie 金城武,結衣`（逗號分隔多個） |
| `刪除 看板 關鍵字` | 關鍵字填 `*` 刪除該看板全部 |
| 貼上文章網址 | 一鍵追蹤推文 |
| `推文清單`、`清理推文` | 管理追蹤中的文章 |
| `狀態` | PTT、看板、推文追蹤是否正常 |
| `測試 看板` | 立刻抓最新文章並用你的關鍵字比對（不影響通知） |

關鍵字進階：`台積電&法說`（同時包含）、`台積電&!公告`（排除公告）、`regexp:^\[新聞\]`（正規表示式）。

## 常見問題

**更新到最新版？** 再執行一次 `start.bat` / `start.sh`，會自動下載最新的 1.x 版（不會跨到可能不相容的 2.x）。目前版本顯示在狀態頁最下方，改了什麼看 [Releases](https://github.com/JA1221/ptt-alertor/releases)。

**備份與還原？** 狀態頁最下方可以下載備份、上傳還原。也可以雙擊 `backup.bat`（macOS / Linux：`./backup.sh`），資料會存到 `backups` 資料夾。還原時把備份檔拖曳到 `backup.bat` 上（`./backup.sh 備份檔`），還原前會先自動備份目前的資料。備份檔裡可能有 bot token，不要分享給別人。

**停止？** 執行 `stop.bat`，或 `docker compose stop`。資料會保留。

**資料存在哪？** Docker volume `ptt-alertor_redis-data`。`docker compose down -v` 會全部清除，換電腦或重灌前記得先備份。

**換 bot token？** 在 `.env` 設定 `TELEGRAM_TOKEN=新token` 後重新執行 start；或在 BotFather 撤銷舊 token，程式會自動回到設定頁。

**9090 port 被占用？** 建立 `.env` 寫入 `PORT=9091`，網址改成 <http://localhost:9091>。

**沒收到通知？**
1. 先確認 bot 有在跑：狀態頁打不開、bot 不回訊息，就是沒在跑。最常見的是電腦重開機後 Docker Desktop 沒有自動啟動，執行一次 `start.bat`，開機自動執行選 Y。停止期間的新文章不會補發
2. 傳「狀態」或看狀態頁，確認 PTT 和看板都正常
3. 「📋 清單」→ 點看板 →「🧪 測試抓取」，看最新文章有沒有命中你的關鍵字
4. 關鍵字比對的是**新文章的標題**（不分大小寫），舊文章和內文不會通知
5. 曾經封鎖 bot 的話，傳任何訊息給 bot 就會恢復通知

**出問題了？**
- 狀態頁 <http://localhost:9090> 會列出問題；看板連續失敗 10 分鐘或 PTT 連不上時，bot 會通知管理員
- 看紀錄：`docker compose logs -f app`

## 進階設定

複製 `.env.example` 為 `.env`，全部都可以不填：

| 變數 | 說明 |
|---|---|
| `TELEGRAM_TOKEN` | bot token，填了就不用在網頁設定 |
| `TELEGRAM_ADMIN_IDS` | 管理員 Telegram ID，逗號分隔，填了就不用在網頁認領 |
| `PORT` | 網頁 port，預設 9090 |
| `TZ` | 時區，預設 `Asia/Taipei` |

狀態頁只開放本機連線（NAS 版開放區網）。架在遠端伺服器時，用 SSH tunnel 開啟：`ssh -L 9090:localhost:9090 你的伺服器`。

## 開發

```sh
docker compose up -d --build          # 用本機程式碼建置並啟動
docker run --rm -v "$PWD:/src" -w /src golang:1.23 go test -race -short ./...
```

推送到 `master` 時，GitHub Actions 會跑測試並建置 amd64/arm64 映像檔到 `ghcr.io/<owner>/<repo>:latest`。推送 `v1.2.3` 這類 tag 會發布 `1.2.3`、`1.2`、`1` 版本，`docker-compose.yml` 使用 `1`。

```
main.go               設定、組裝、HTTP server、優雅關閉、healthcheck/backup/restore 子指令
config/               環境變數
backup/               全部資料匯出成 JSON 與還原
connections/          Redis 連線池
ptt/{http,rss,web}    PTT 抓取與解析
models/               文章、看板、關鍵字索引、訂閱、使用者、權限（Redis）
command/              指令、按鈕選單、對話狀態
notify/               訊息格式與 Notifier 介面
channels/telegram/    bot：依使用者分流、送出重試、封鎖偵測
health/               健康狀態、異常判斷、最近通知
jobs/                 看板檢查、推文追蹤、PTT/Redis 監控、異常通知
web/                  設定精靈、狀態頁（管理成員、關鍵字、備份）、/health
```

## Credits

改自 [Ptt-Alertor/ptt-alertor](https://github.com/Ptt-Alertor/ptt-alertor)（Apache-2.0）。

原專案感謝名單 — Real Life：Rose Li, Aries Huang, Scott Kao, Amy Li；Ptt：DMM, oas, bestpika, Zero0910, lucky0509, wbreeze, chang0206, lindo0130, hungys, gyman7788, tooilxui, myamyakoko, whkuo, papago89, timeline, Kamikiri；Facebook：Mr.clu, Woqeker
