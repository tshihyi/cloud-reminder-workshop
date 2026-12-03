# 主講人設定：LINE 官方帳號與 GitHub

## 一、LINE 官方帳號

全場分 4 組，每組一個官方帳號，通知只發給同組的人；另外留一個備課帳號給彩排用。總共 5 個帳號，每個都照下面的步驟建立。

| 控制面板「組別」 | 官方帳號名稱 | 誰加好友 | `lab-env` 的 secret |
|---|---|---|---|
| 備課 | 自訂 | 主講人、帶教顧問 | `LINE_CHANNEL_ACCESS_TOKEN` |
| 1 VIP 組 | 雲端小祕書-VIP組 | VIP 組組員 | `LINE_TOKEN_1` |
| 2 應援組 | 雲端小祕書-應援組 | 應援組組員 | `LINE_TOKEN_2` |
| 3 搖滾組 | 雲端小祕書-搖滾組 | 搖滾組組員 | `LINE_TOKEN_3` |
| 4 安可組 | 雲端小祕書-安可組 | 安可組組員 | `LINE_TOKEN_4` |

為什麼要分組：LINE 沒辦法用暱稱找到特定的人，通知是廣播給所有加入官方帳號的人，而免費方案每個帳號每月只有 200 則。三十多人共用一個帳號很快就用完。

1. 到 [LINE Official Account Manager](https://manager.line.biz/) 用個人 LINE 登入 → **建立** → 一般帳號（未認證，免費）。業種選「活動／活動(其他)」。
2. 建立後選「稍後進行認證」，不用申請認證帳號。
3. 帳號的 **設定 → Messaging API → 啟用 Messaging API**：
   - 第一次會要求登錄開發者資訊（姓名、聯絡信箱）。
   - 第一個帳號選「建立新的服務提供者」，名稱 `cloud-reminder-workshop`；之後的帳號選同一個服務提供者。
   - 隱私權政策、服務條款都是選填，可以留空。
4. 到 [LINE Developers Console](https://developers.line.biz/console/) → `cloud-reminder-workshop` → 這個 channel → **Messaging API** 分頁 → 最下方 **Channel access token (long-lived)** 按 **Issue**。
5. 在 Manager 的「增加好友」下載 QR code。4 組的 QR code 放進學員手冊和開場簡報，**不要放進這個 public repo**；備課帳號的 QR code 只給帶教顧問。

### 加好友歡迎訊息

Manager → **聊天室相關 → 加入好友的歡迎訊息**，換成下面這段。4 組帳號都要設定，第 2 步的組別換成各自那一組，下面以 VIP 組為例。歡迎訊息不算在每月額度裡。

```
歡迎加入雲端小祕書Workshop 🎤
「打造你的雲端小祕書：自動化入門-CI/CD 一鍵體驗」

三步驟開始體驗：
1️⃣ 點下方選單「開始體驗」
2️⃣ 填想追的演唱者、自己的 LINE 暱稱，組別選「1 VIP 組」，勾選「收 LINE 通知」
3️⃣ 按 Run workflow，約 1 分鐘後這裡會收到你的演唱會卡片

想知道背後怎麼運作？點「看說明」；平常用 Azure 的同事點「Azure 對照」。
```

同時到 **回應設定**，把「自動回應訊息」關掉，避免同事在聊天室打字時跳出制式回覆。

### 圖文選單

4 組帳號都要設定，內容相同。Manager → **圖文選單 → 建立**：

1. 版型選「大型」的**三格**（2500 × 843）。
2. 背景圖片上傳 [`docs/line/rich-menu.png`](line/rich-menu.png)。
3. 三個區塊的動作都選「連結」：

| 區塊 | 連結 |
|---|---|
| 開始體驗 | `https://github.com/tshihyi/cloud-reminder-workshop/actions/workflows/concert-news.yml` |
| 看說明 | `https://github.com/tshihyi/cloud-reminder-workshop#readme` |
| Azure 對照 | `https://github.com/tshihyi/cloud-reminder-workshop/blob/main/docs/azure-pipelines.md` |

4. 選單列顯示文字填「雲端小祕書」，預設**展開**。

點選單只是開網頁，不算訊息則數。

![圖文選單](line/rich-menu.png)

## 二、開場示範：各組一起倒數

開場加好友之後，主講人投影 Actions 頁面，用這組欄位執行：

| 欄位 | 填什麼 |
|---|---|
| 想追的演唱者 | `YOASOBI` |
| 自己的 LINE 暱稱 | `Ryan` |
| 收 LINE 通知 | ☑ |
| 組別 | 要示範的那一組 |
| 假設今天是 | `2027-01-08`（演出前一天） |
| 情境 | `正常` |

一次執行只發給所選的那一組。要讓全場手機都跳出 `D-1` 卡片，就依序選 1～4 組各執行一次，共 4 次。

邊跑邊講流程圖上每一格在做什麼，大約 1 分鐘後該組手機同時跳出 `D-1` 卡片。接著請大家點卡片上的「⚙️ 查看這次的 CI/CD 執行」，回到剛才那張流程圖，自然帶進第一次親手執行。

## 三、免費額度

免費方案**每個帳號**每月 200 則，**按收件人數計算**：廣播一次給 9 位好友＝9 則。

以人數最多的 9 人組估算：

| 項目 | 用量 |
|---|---|
| 9 人各通知一次 | 9 次 × 9 人＝81 則 |
| 開場示範一次 | 9 則 |
| 第 3 關警示示範一次 | 9 則 |
| 合計 | 99 則 |

- 同一個帳號能廣播的次數大約是 200 ÷ 好友數，9 人組約 22 次。開場要講清楚：收通知每人勾一次就好，三關練習時不用勾。
- 彩排預設選組別「備課」，只發給主講人和帶教顧問。
- 彩排要驗證 1～4 組時，已經加好友的學員也會收到，用量同樣算在該組帳號；每組驗證一次就好。
- alert 也看「收通知」勾選，沒勾就不發 LINE；有勾時發到所選的組別。第 3 關由主講人勾選示範一次就好。

## 四、GitHub 設定

| 位置 | 設定 | 目的 |
|---|---|---|
| Settings → Environments → `lab-env` | Environment secret `LINE_CHANNEL_ACCESS_TOKEN`、`LINE_TOKEN_1`～`LINE_TOKEN_4`，對應見第一節的表 | 只有 deploy、alert 拿得到 token |
| 同上 → Deployment branches | 只允許 `main` | 其他分支拿不到 token |
| Settings → Collaborators | 依報名表的 GitHub 帳號逐一邀請 | 才能按 Run workflow |
| Settings → Rules → Rulesets | 鎖住 `main`，只有自己能推送 | 學員只能執行，不能改程式 |

流水線依「組別」選 token。沒選組別，或該組的 secret 沒設定時，都會發到備課帳號，學員手機收不到，流程圖上卻是綠燈。

所以 secret 設好之後，彩排時備課和 1～4 組各執行一次「正常」情境並勾選收通知，確認每次都只有所選那一組的帳號收到。

## 五、課後

1. 移除所有 collaborator。
2. 5 個帳號都到 LINE Developers Console 重新 Issue token（舊的就失效），或直接刪掉 `lab-env` 的 5 個 secret。
3. 4 組帳號都在 Manager 重新產生 QR code（舊的失效），或停用官方帳號。

## 六、更新演唱會資料

上課前更新 `concerts/`，一場一個 json：

```json
{
  "artist": "YOASOBI",
  "venue": "臺北大巨蛋",
  "shows": ["2027-01-09 18:00", "2027-01-10 18:00"],
  "platform": "遠大售票",
  "sale_at": "2026-09-17 12:00",
  "url": null
}
```

- `shows` 可以只寫日期，或加上開演時間。
- `sale_at`、`platform`、`url` 不知道就填 `null`。
- 推上去之前先跑 `python3 -m unittest discover -s tests`，資料格式錯了測試會擋下來。
