# 📱 Alva 英文跟讀練功總書櫃 (V2.0) — 萬用模版架構與建置規格書 (Master Template & Bookshelf Guide)

> **用途說明**：本文件定義了「Alva 專屬 iPhone 互動式英文學習總書櫃 Web App (`index.html`)」的完整架構、11 大主題書櫃清單、RC4 密碼保護機制、YouTube 原片原音同步、常駐麥克風高靈敏度跟讀評分、以及內嵌微軟正黑體之雙語 PDF 自動產生與線上閱讀器規格。未來當您想新增**工作會議／簡報專案、BBC 職場英語系列、BBC News Podcast 或新書章節**時，只需將本 `.md` 檔提供給 AI 作為依據，即可一鍵擴充書櫃並同步產出雙語 PDF 講義。

---

## 1. 目前書櫃收錄之 27 大 Topic 總覽 (`BOOK_CATALOG` & `PDF_Topics/`)

目前總書櫃（`D:\antigravity\index.html` 與 `D:\antigravity\iPhone_All_In_One\index.html`）共收錄 **27 部完整雙語教材**，每部教材皆已同步匯出為獨立的**內嵌微軟正黑體（Microsoft JhengHei）高解析雙語 PDF 講義**（存放於 `PDF_Topics/`）：

| # | Topic ID | 書櫃主題名稱 | 章節/集數 | 總句數 | 音源模式 | 對應雙語 PDF 檔案 (`PDF_Topics/`) |
| :-: | :--- | :--- | :-: | :-: | :--- | :--- |
| **01** | `youth_crush` | **🌸 年少的喜歡 — 華語短劇道地日常口語英文精選 (EP 01–13 全集)** | 13 集 | 2,162 句 | 🎬 原片畫面直達 + 🤖 英文逐字框選 TTS (`EuCHlDsucpk`) | `27_Drama_Youth_Crush_Spoken_English.pdf` (101頁) |
| **02** | `us_sitcom_7day_verbs` | **🎬 美劇七天核心動詞實戰 — 每天同片精練 Get / Take / Make / Put / Go / Come / Run** | 7 天 | 140 句 | 🎬 YouTube 原音同步 | `26_US_Sitcom_7Day_Core_Verbs.pdf` |
| **03** | `sell_myself` | **🏆 Sell Myself — 內部 1-on-1、升遷能見度與跨國簡報實戰包** | 6 大模組 | 60 句 | 🤖 TTS 逐句發音 | `25_Sell_Myself_Executive_Presence.pdf` |
| **04** | `speak_any_topic` | **🧠 不卡詞、不中翻英：聊遍任何主題的英文口說思維 (English Audiobook Mind)** | 10 章 | 547 句 | 🎬 YouTube 原音同步 | `24_Speak_About_Any_Topic_Audiobook.pdf` |
| **05** | `data_analytics_course` | **📊 資料分析實戰英語課程 — SQL 查詢、樞紐分析、臨時報表與 Power BI 儀表板** | 7 章 | 198 句 | 🎬 YouTube 原音同步 | `23_Data_Analytics_Course.pdf` |
| **06** | `cyber_issues` | **🛡️ Cyber Issues 資安與 AI 網路攻防實戰 — 銀行當機詐騙 & BBC PHP 漏洞專題** | 6 章 (2部片) | 87 句 | 🎬 YouTube 原音同步 | `22_Cyber_Issues.pdf` |
| **07** | `australia_news` | **🦘 澳洲新聞實戰 — A Current Affair 深度時事訪談 (EP 01 澳洲資安風暴)** | 5 章 | 62 句 | 🎬 YouTube 原音同步 | `21_Australia_News.pdf` |
| **08** | `fun_tv_english` | **😂 Learn English With Fun TV — 爆笑生活喜劇與日常口說全攻略 (7部精選)** | 15 章 | 966 句 | 🎬 7 部 YouTube 原音同步 | `20_LearnEnglishWithFunTV_7EP.pdf` |
| **09** | `home_english` | **🏠 居家英語全攻略 — 房間家具、廚房廚具與日常物品實戰 (Vanessa × BBC × 空間分區)** | 21 章 (7部片) | 837 句 | 🎬 7 部 YouTube 原音同步 | `19_Home_English_Vanessa_BBC_Rooms.pdf` |
| **02** | `let_them_theory` | **🕊️ The Let Them Theory — 隨他去理論：應對難搞的人、拿回平靜與力量 (Mel Robbins)** | 10 大章節 | 504 句 | 🎬 YouTube 原音同步 (`brVzDv0Ze-o`) | `18_Let_Them_Theory_Mel_Robbins.pdf` (64頁) |
| **02** | `travel_series` | **✈️ 旅遊英語 — 出國必備實戰聽說練功房 (EP 01: 7 大機場廣播全攻略)** | 7 大情境 | 42 句 | 🎬 YouTube 原音同步 (`_seBP8O4P10`) | `17_Travel_Series_Airport_Announcements.pdf` |
| **04** | `music_series` | **🎵 音樂系列 — 英文經典金曲跟唱練功房 (EP 01–06 精選全收錄)** | 6 首歌 (24段) | 217 句 | 🎬 6 首 YouTube 原音同步 | `16_Music_Series_EP01-06.pdf` |
| **02** | `cpr_report` | **📊 報告 — CPR 自動化改善計畫簡報 (V3 + Doc1 精簡版 + Doc2 完整詳解版)** | 33 章簡報 | 422 句 | 🤖 TTS 逐句發音 | `15_Work_Report_CPR_Automation_Improvement_Plan.pdf` (17頁) |
| **02** | `meeting_1117` | **💼 工作專案 — Meetings with Kevin (12/9 1-on-1 + 11/17 Weekly)** | 14 大議程 | 108 句 | 🤖 TTS 逐句發音 | `10_Work_Project_1117_Meeting_with_Kevin.pdf` |
| **03** | `selftalk` | **🗣️ The Power of Self-Talk — 自我對話的力量 (What to Say When You Talk to Yourself)** | 10 章有聲書 | 1,214 句 | 🎬 YouTube 原音同步 (`DhYKhMedjwo`) | `14_Growth_Listen_Power_of_Self_Talk.pdf` (58頁) |
| **04** | `bbc_australia` | **🦘 BBC World Questions — 澳洲面臨的關鍵議題與未來挑戰** | 5 段辯論 | 391 句 | 🎬 YouTube 原音同步 (`4znUSGQYfMs`) | `12_BBC_World_Questions_Australia_Key_Issues.pdf` (22頁) |
| **05** | `fluency_brain` | **🧠 Fluency English — 如何讓大腦愛上學英文！8 大策略與 7 天重啟挑戰** | 10 章策略 | 451 句 | 🎬 YouTube 原音同步 (`Ls67SAZ-NBA`) | `13_Fluency_English_Make_Your_Brain_Love_English.pdf` (23頁) |
| **06** | `bbc_ms_outage` | **🌐 BBC Global News — 微軟全球大當機原因與數位韌性省思** | 6 段時間軸 | 95 句 | 🎬 YouTube 原音同步 (`xQATVpjETBA`) | `11_BBC_News_Microsoft_Outage_Digital_Resilience.pdf` (7頁) |
| **07** | `office_english` | **🎙️ BBC 職場英語：English for Work — Office English (EP 01–10 全集)** | 10 集 | 719 句 | 🎬 10 集 YouTube 原音同步 | `01_BBC_Office_English_EP01-10.pdf` (54頁) |
| **08** | `eaw` | **🏢 BBC 職場英文：English at Work (00–66 全集完整收錄)** | 67 集 | 2,898 句 | 🎬 67 集 YouTube 影片 + 逐句 TTS | `02_BBC_English_at_Work_EP00-66.pdf` (165頁) |
| **09** | `cpr_video` | **💼 工作專案：CPR Video — 自動化轉型簡報配音** | 2 章 | 14 句 | 🤖 TTS 逐句與整段配音 | `03_CPR_Video_Automation_Presentation.pdf` (1頁) |
| **10** | `sae` | **📖 Same as Ever — 致富心態作者 Morgan Housel 新作** | 5 章 | 365 句 | 🤖 TTS 逐句發音 | `04_Same_as_Ever_Morgan_Housel.pdf` (30頁) |
| **11** | `bbc` | **🎙️ BBC Global Story — 美中關稅貿易戰** | 6 段時間軸 | 170 句 | 🎬 YouTube 原音同步 (`AoZ79U1j5r0`) | `05_BBC_Global_Story_US_China_Trade_War.pdf` (10頁) |
| **12** | `bbc_energy` | **⚡ BBC News Special — 全球能源價格飆漲真相** | 6 段時間軸 | 219 句 | 🎬 YouTube 原音同步 (`80TDM9Sm2Q0`) | `06_BBC_News_Energy_Prices_Skyrocketing.pdf` (13頁) |
| **13** | `bbc_nvidia` | **🖥️ BBC Newscast — 輝達黃仁勳疑似中國間諜緋聞調查** | 6 段時間軸 | 255 句 | 🎬 YouTube 原音同步 (`VxHoGpTX72A`) | `07_BBC_Newscast_Nvidia_Jensen_Huang.pdf` (16頁) |
| **14** | `bbc_apocalypse` | **🛡️ BBC News — 世界正在為末日做準備嗎？(末日準備者)** | 6 段時間軸 | 240 句 | 🎬 YouTube 原音同步 (`VwKP42CB3Sw`) | `08_BBC_News_Preparing_for_Apocalypse.pdf` (14頁) |
| **15** | `bbc_stockpile` | **🥫 BBC News — 為何英國政府呼籲民眾囤積物資？** | 5 段時間軸 | 93 句 | 🎬 YouTube 原音同步 (`MaIFGhaKF_s`) | `09_BBC_News_UK_Stockpile.pdf` (6頁) |

---

## 2. 模版核心設計哲學與 V2.0 重點架構 (Core Architecture)

1. **🔒 全書櫃密碼加密保護（Encrypted Vault）**：
   - 所有書櫃目錄與工作專案內容（如 `11/17 Meeting`、`CPR Video` 等內部縮寫與業務資訊）均透過 RC4-drop1024 加密為 `window.ENCRYPTED_VAULT_B64`，原始 HTML 中不留任何明文，安全上傳至公開 GitHub Pages。
   - 預設解鎖密碼為 **`LinLin12`**（不分大小寫），支援勾選「在此手機／電腦記住密碼」自動解鎖，以及頂部導覽列一鍵 **「🔒 鎖定」**。
2. **🎬 YouTube 單集精準連動與真人原音同步（YouTube Episode Sync）**：
   - 支援單部影片與多集播放清單（如 *Office English* 01–10、*English at Work* 00–66）。
   - 只要該集或該句來自 YouTube 影片，點擊**頂部導覽列「原片」**、**左側章節進度列旁「本集 YouTube」**或**右側播放器上方紅色 YouTube 圖示**，都會直接開啟**當前集數的專屬 YouTube 網址**（並自動帶入 `&list=` 播放清單與 `&t=` 該句秒數）。
3. **📱 多集數智慧導覽列（防水平破版設計）**：
   - 當單一主題超過 6 個章節／集數時，自動顯示 **`[ ◀ 上一集 ]` + 下拉快速跳集選單 `<select>` + `[ 下一集 ▶ ]`**，並將下方按鈕改為緊湊型數字徽章網格（`00`、`01`...`66`），在手機與電腦螢幕上皆保持完美單欄／雙欄寬度，絕不產生水平捲軸。
4. **🎙️ 常駐麥克風與工作專有名詞高容錯語音評分（Persistent Mic & Acronym Engine）**：
   - 支援 **「🟢 常駐麥克風」**：在 `file://` 或 `https://` 下只需授權一次麥克風，切換上／下一句或點擊「🔊 朗讀」時僅暫停計分而不中斷底層收音連線，完全避免瀏覽器重複彈出權限詢問視窗。
   - 內建 `maxAlternatives = 5` 多候選字詞池與專屬工作縮寫同義詞庫（`ACRONYM_SYNONYMS`：支援 `RVC`、`CPR`、`QN`、`CDRD`、`FY26`、`FY27`、`AMT`、`AMAT`、`RPC`、`B2W`、`R-parts`、`5401`、`SO`、`PR`、`ZRA1`、`ZRA4`、`SAP`、`ICPO`、`GR`、`ZVAOMBBREP`、`SA`、`6K`、`CTM`、`IR`、`RDD`、`FSO`、`ESR`、`1:1`、`Hsinchu`、`Kavalan` 等），開口跟讀即時紅綠燈標示並自動記錄掌握進度。
5. **📄 內建雙語 PDF 講義閱讀器與實體 PDF 產生器（`#view-pdf` & `generate_topic_pdfs.py`）**：
   - **網頁內建閱讀器（4 大主分頁之一 `📄 PDF 雙語講義`）**：
     - **模式 A（`📖 內建雙語講義`）**：免外部檔案，直接以 A4 講義排版呈現任一 Topic 的完整中英雙語內容，**點擊任一英文句子即可直接朗讀發音**，並支援切換 Topic、章節篩選、中／英／雙語切換、關鍵字搜尋與 `🖨️ 列印 PDF`。
     - **模式 B（`📑 原生 PDF 檔案預覽 / 下載`）**：直接嵌入預覽或下載 `PDF_Topics/*.pdf`。
   - **無亂碼內嵌字型 PDF 產生器（`generate_topic_pdfs.py`）**：
     - 自動擷取 Windows 系統 `C:\Windows\Fonts\msjh.ttc`（微軟正黑體）並進行 TrueType 子集化（Subsetting），以 `/FontFile2` + `/Identity-H` + `/CIDToGIDMap /Identity` + `/ToUnicode` 直接內嵌至每一份 PDF 中，確保在 Edge、Chrome、Adobe Reader、iPhone 與 iPad 上 100% 正常顯示繁體中文且可複製搜尋。

---

## 3. 標準功能規格清單 (Standard Feature Specification)

### 3.1 六大主分頁 (6 Main View Tabs)
1. **`📖 課文跟讀` (`#view-practice`)**：左側章節與句子清單 + 右側 YouTube/TTS 同步播放器、4 種練習模式（`📖 雙語精讀` / `🎧 盲聽訓練` / `🧠 遮中練讀` / `✏️ 挖空測驗`）、點字即查字典、句型解析與跟讀評分。
2. **`📅 學習計畫` (`#view-plan`)**：專屬 30–60 分鐘雙核心（50% 職場會議簡報 ＋ 50% 生活作息／旅遊口說）每日打卡清單、專注倒數計時器、里程碑倒數、一鍵跳轉書櫃與 1,000 句型分類，以及 **45 組「場景反射訓練」互動卡**（訓練「看到場景 → 腦中自動浮現英文會話」）。
3. **`🧩 常見 1000 句型` (`#view-patterns`)**：生活 × 職場 12 大分類共 **1,000 組常見句型**，自動串聯全站 19 部書櫃的 **5,327 句真實雙語例句**（99.3% 具 2 句以上實戰例句），支援關鍵字搜尋、領域／分類篩選、隨機抽 10 句練功、掌握進度追蹤、關鍵句型高亮、TTS 發音與「🎯 去這句跟讀」一鍵跳轉。
4. **`📄 PDF 雙語講義` (`#view-pdf`)**：一鍵切換 19 大 Topic 雙語講義、點句發音、中英顯示切換、搜尋、列印與下載實體 PDF。
5. **`⭐ 生字閃卡` (`#view-vocab`)**：互動翻面閃卡（Flashcards）與生字本管理。
6. **`🔖 佳句收藏` (`#view-bookmarks`)**：集中複習所有打星號收藏的重點句子。

### 3.2 語料庫標準資料結構 (`bookData` Schema)

```javascript
{
  "chapter_key_1": {
    "title": "1. 章節或集數名稱 (共 X 句)",
    "videoId": "xQATVpjETBA",        // (選填) 該章節對應之 YouTube Video ID
    "sentences": [
      {
        "id": 1101,                  // 唯一數字編號
        "page": "00:11",             // 時間軸、講者或頁碼標籤 (如 "00:11", "EP 01 · 00:05", "3. CPR Change")
        "startAt": 11.6,             // (選填) YouTube 句子開始秒數
        "endAt": 18.72,              // (選填) YouTube 句子結束秒數
        "videoId": "xQATVpjETBA",    // (選填) 單句對應之 YouTube Video ID
        "eng": "完整英文原句，100% 忠於原文。",
        "chi": "精準、自然流暢的繁體中文翻譯。",
        "grammar": "🎙️ 配音／會議語調指導，或核心句型結構與聽力連讀解析。",
        "words": {
          "clarify": "v. 釐清、確認 (/ˈkler.ə.faɪ/)"
        }
      }
    ]
  }
}
```

---

## 4. 專案核心檔案與自動化建置腳本清單

| 檔案路徑 | 用途說明 |
| :--- | :--- |
| **`D:\antigravity\index.html`** | **主書櫃加密版單一整合檔**（可直接上傳至 GitHub Pages 或於電腦／手機開啟，密碼：`LinLin12`） |
| **`D:\antigravity\iPhone_All_In_One\index.html`** | iPhone 專屬整合版（與主書櫃同步更新） |
| **`D:\antigravity\BBC\index.html`** | 核心 UI 與互動邏輯模版母檔 |
| **`D:\antigravity\PDF_Topics\*.pdf`** | **11 份 Topic 專屬雙語 PDF 檔案**（皆已內嵌微軟正黑體子集字型） |
| **`scratch\build_super_index.py`** | 讀取 11 部教材 JSON/JS 與 `BBC\index.html` 模版，打包並加密輸出至 `D:\antigravity\index.html` |
| **`scratch\generate_topic_pdfs.py`** | 將 11 部教材自動排版並內嵌微軟正黑體匯出為 `D:\antigravity\PDF_Topics\*.pdf` |

---

## 5. 🌐 GitHub Pages 上傳與更新步驟

1. 在瀏覽器打開您的 GitHub 儲存庫：`https://github.com/alva74-lang/Alva_Learning_Eng_App`
2. 確認右上角已登入 **`alva74-lang`** 帳號（若顯示 `Sign in` 請先登入，否則會顯示 `Uploads are disabled`）。
3. 點擊 **`Add file` ➔ `Upload files`**，將最新的 **`D:\antigravity\index.html`**（以及選用的 `PDF_Topics` 資料夾）拖曳至網頁中。
4. 點擊底部綠色 **`Commit changes`**，等待約 1 分鐘後重新整理您的 GitHub Pages 網址即可在 iPhone 與電腦同步使用最新版本！
