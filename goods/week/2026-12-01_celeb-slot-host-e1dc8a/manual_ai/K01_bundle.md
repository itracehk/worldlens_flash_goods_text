# 手工 AI 輸入包｜K01｜產品ID=2026-12-01_celeb-slot-host-e1dc8a
生成：2026-12-01 11:27 CST
## 怎麼用（選配｜非唯一入口）

**手動正本：** `ops/template/WEEK/prompts/00_手動工序索引.md` — 工人失敗也照表手貼分檔即可。

1. 可整檔貼本 bundle 給外 AI；或改用手動索引只貼單檔 `選題prompt.md` 等。
2. 依【任務】產出 → 寫入【須寫入】路徑。
3. 可選：`ai_stage_emit.py --stage topic|narration --slug … --note manual_ai`。
4. 分鏡：手貼 `分鏡prompt.md`＋`short畫面佈局prompt.md`（無 K05 bundle）。

**勿**把本包當口播。
## 須寫入（輸出｜跑完應有）
- goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md（題目正本）
- goods/week/2026-12-01_celeb-slot-host-e1dc8a/assets/portrait_library_slug.txt（選定主角／肖像庫名時；非 K02）
- goods/week/2026-12-01_celeb-slot-host-e1dc8a/README.md（flash_run_readme / register 版型）
- ops/template/WEEK/WEEK_CATALOG.json（鏡像 items[2026-12-01_celeb-slot-host-e1dc8a].lifecycle.topic_payload）

## 任務（SDK 同等殼）

```
你是 Worldlens OUT 無頭 Agent。任務＝**自動選題**（剛好 1 題；禁寫講稿／產片／上載）。

0. **產品ID（硬）：** `WEEK_RUN_SLUG=2026-12-01_celeb-slot-host-e1dc8a`；`flash_topic_register --slug 2026-12-01_celeb-slot-host-e1dc8a`。

必讀（用工具讀檔，禁猜｜選題硬規只認第一份）：
- `prompts/白名單prompt.md`＋`prompts/選題prompt.md`（K01）＋`prompts/快訊產品通路prompt.md`（共通）
- `ops/system/docs/GROWTH_STRATEGY.md`（僅當 PROMPT 指向時跟讀｜頭牌門檻摘要）
- `ops/system/docs/BANNED_WORDS.md`（僅寫稿時）
- `runs/HANDOFF.md`（只讀「產線現況／下一動」與近題；禁整庫廣掃）
- 比刀：**禁整檔讀** `WEEK_CATALOG.json`；近題＝`goods/week/*/topic/CURRENT.md` 或管家報表；庫僅鏡像
- top10 白名單＝`ops/template/WEEK/TOP10_PERSON_ALLOW.json`（**硬**｜`library_slug` 不在＝SKIP；禁 register）
- **禁教育改口味**：只服務現有熟臉偏好；禁拓新臉科普養成
- 肖像門檻：`ops/assets/portraits/`（auto 只鎖已有 library_slug 頭像者；詳 PROMPT 頭牌門檻④）

工序（硬規條文＝PROMPT，此處不重抄）：
1. **同人當日≤2（硬｜正名「日 2 槽」）：** 鎖人前對 FLASH 今日同人 public／入隊數；已≥2 → **換人**或 SKIP（≠頻道一天只能 2 支）。
2. 依 PROMPT 鎖剛好 1 題；**禁**弱題③⑤（投機節拍／吸血鬼式純套利主鉤）；無合格可鎖臉 → SKIP／失敗停（回覆原因；禁硬鎖）。
3. `flash_topic_register --slug …`（寫 `goods/…/topic/CURRENT.md`；庫跟 goods）；門檻自檢 `gate_check`；更新 HANDOFF「下一動＝寫講稿」。
4. 做完即停；回覆≤5 行（大標＋刀一句＋vs public＋路徑）。

```

## 本集現況（輸入｜已有檔）

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md｜選題正本

```
# 匯報選題｜產品ID=2026-12-01_celeb-slot-host-e1dc8a
大標：黃仁勳｜全票復職與國會質詢

## 要点

刀：辭職11天後董事會全票復職、股價單日暴漲逾三成，隨即面臨貿易黑名單與國會閉門聽證

vs public：用戶匯入匯報-黃仁勳（firefox）｜可過

|---|
| **跨工單名** | `匯報-黃仁勳` |
| **主角** | 黃仁勳（Jensen Huang）／輝達（NVIDIA 創辦人兼執行長） |
| **週區間** | 2026 年 11 月 23 日（週一）– 11 月 30 日（週一） |
| **主線一句** | 辭職 11 天後獲董事會全票復職、股價單日暴漲逾三成，隨即面臨貿易黑名單與國會閉門聽證考驗 |
| **帶走候選** | ① 創辦人獲華府高層表態後火速回鍋，公司單日市值激增逾 1 兆美元<br>② 復職並未平息風波，董事會傳出改組風聲，本週直面美國國會三委員會國安質詢 |
| **行業標籤** | 科技／半導體 |
| **人物門檻自檢** | ① 帝國席 ② AI 晶片與消費電子普及 ③ 華語熟臉 ④ 肖像庫存足 ⑥ 創辦人敘事空間足 |

---

## 本週公開事清單（5 記）

1. **11 月 23 日（週一）**：輝達董事會宣布全票通過恢復黃仁勳總裁、執行長及董事職務（距其 11 月 12 日辭職僅 11 天），董事會稱已聽取美國政府高層意見；輝達股價當日大漲逾 30%，納斯達克指數隨之走高。
2. **11 月 24 日（週二）**：黃仁勳復職後向全體員工發出內部信致歉；同日消息傳出美國商務部擬將涉案公司 Megaspeed 列入貿易黑名單，限制取得美製晶片，輝達股價出現回吐。
3. **11 月 25 日（週三）**：美國國會兩黨議員對輝達復職決定表達關切，加州檢察長及美國證交會（SEC）針對資訊披露與出口合規持續推進調查。
4. **11 月 28 日（週六）**：美國哥倫比亞廣播公司（CBS）報導指出，輝達曾將頂尖晶片售予至少兩家註冊於美國本土、實質由中資控股的企業，出口管制執行嚴密程度再受關注。
5. **11 月 30 日（週一）**：美國國會眾議院外交、情報及中國問題特別委員會確認行程，黃仁勳將於 12 月初赴華府出席閉門聽證會接受質詢，總法律顧問亦將單獨接受問詢。

gate：門檻自檢｜①帝國席②AI晶片③華語熟臉④肖像庫足⑥創辦人敘事

```

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/README.md｜集 README

```
# 黃仁勳｜全票復職與國會質詢

- 產品ID：`2026-12-01_celeb-slot-host-e1dc8a`
- 標題：`黃仁勳｜全票復職與國會質詢`
- 來源：週區間：2026-11-23（一）～2026-11-30（一）｜行業：科技／半導體
1. **11 月 23 日（週一）**：輝達董事會宣布全票通過恢復黃仁勳總裁、執行長及董事職務（距其 11 月 12 日辭職僅 11 天），董事會稱已聽取美國政府高層意見；輝達股價當日大漲逾 30%，納斯達克指數隨之走高。
2. **11 月 24 日（週二）**：黃仁勳復職後向全體員工發出內部信致歉；同日消息傳出美國商務部擬將涉案公司 Megaspeed 列入貿易黑名單，限制取得美製晶片，輝達股價出現回吐。
3. **11 月 25 日（週三）**：美國國會兩黨議員對輝達復職決定表達關切，加州檢察長及美國證交會（SEC）針對資訊披露與出口合規持續推進調查。
4. **11 月 28 日（週六）**：美國哥倫比亞廣播公司（CBS）報導指出，輝達曾將頂尖晶片售予至少兩家註冊於美國本土、實質由中資控股的企業，出口管制執行嚴密程度再受關注。
5. **11 月 30 日（週一）**：美國國會眾議院外交、情報及中國問題特別委員會確認行程，黃仁勳將於 12 月初赴華府出席閉門聽證會接受質詢，總法律顧問亦將單獨接受問詢。
帶走：①復職市值暴增②合規大考才開始
- 刀一句：辭職11天後董事會全票復職、股價單日暴漲逾三成，隨即面臨貿易黑名單與國會閉門聽證
- vs public：用戶匯入匯報-黃仁勳（firefox）｜可過
- 貼簽：`黃仁勳 · 輝達`
- 肖像：重用 `jensen-huang`
- 狀態表：WEEK_CATALOG.items["2026-12-01_celeb-slot-host-e1dc8a"]（部件格）
- 追蹤：口令 **快訊產品列表** O25
## 匯入附件（firefox）
- P04 純淨口播：`audio/narration_chunks.txt`
- P04 預估時間軸：`deliver/lyrics_estimate.srt`
- P06 封面生圖：`deliver/thumb_prompt_p06.md`
- 上架文案：`deliver/yt_title_desc.txt`

```

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/assets/portrait_library_slug.txt｜肖像庫 slug

```
jensen-huang

```

### ops/template/WEEK/WEEK_CATALOG.json → items["2026-12-01_celeb-slot-host-e1dc8a"]

```json
{
  "run": "2026-12-01_celeb-slot-host-e1dc8a",
  "stage": "produced",
  "updated_at": "2026-11-30T18:57:15Z",
  "narration_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
  "portrait": {
    "library_slug": "jensen-huang",
    "file_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/assets/portrait.jpg",
    "source_uri": null,
    "attribution_uri": "ops/assets/portraits/jensen-huang/ATTRIBUTION.txt",
    "meta_uri": "ops/assets/portraits/jensen-huang/META.md",
    "prompt_uri": "ops/assets/portraits/jensen-huang/PROMPT.txt",
    "openart_history_id": null,
    "openart_resource_id": null
  },
  "deliver": {
    "vertical_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4",
    "thumb_uri": null,
    "title_desc_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/week_yt_title_desc.txt",
    "cover_preview_uri": null,
    "video_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4"
  },
  "youtube": {
    "video_id": null,
    "watch_uri": null,
    "studio_uri": null,
    "privacy": null,
    "upload_status": null,
    "thumb_status": null,
    "title": "黃仁勳｜國際視野匯報",
    "studio_synced_at": null
  },
  "channel_key": null,
  "channel_keys": [],
  "channel_id": null,
  "youtube_by_channel": {},
  "upload_history": [],
  "narration_archive": [
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T173058Z.txt",
      "saved_at": "2026-11-30T17:30:58Z",
      "note": "文稿寫完",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T173058Z.txt",
      "saved_at": "2026-11-30T17:30:58Z",
      "note": "文稿寫完",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T173105Z.txt",
      "saved_at": "2026-11-30T17:31:05Z",
      "note": "文稿寫完",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T173105Z.txt",
      "saved_at": "2026-11-30T17:31:05Z",
      "note": "文稿寫完",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T174336Z.txt",
      "saved_at": "2026-11-30T17:43:36Z",
      "note": "文稿寫完",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T174336Z.txt",
      "saved_at": "2026-11-30T17:43:36Z",
      "note": "文稿寫完",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T174343Z.txt",
      "saved_at": "2026-11-30T17:43:43Z",
      "note": "文稿寫完",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T174343Z.txt",
      "saved_at": "2026-11-30T17:43:43Z",
      "note": "文稿寫完",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T175339Z.txt",
      "saved_at": "2026-11-30T17:53:39Z",
      "note": "import 匯報-黃仁勳 文稿",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T175339Z.txt",
      "saved_at": "2026-11-30T17:53:39Z",
      "note": "import 匯報-黃仁勳 文稿",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T175339Z.txt",
      "saved_at": "2026-11-30T17:53:39Z",
      "note": "import 匯報-黃仁勳 文稿",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T175344Z.txt",
      "saved_at": "2026-11-30T17:53:44Z",
      "note": "匯入firefox匯報黃仁勳文稿+分鏡",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261130T175344Z.txt",
      "saved_at": "2026-11-30T17:53:44Z",
      "note": "匯入firefox匯報黃仁勳文稿+分鏡",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    }
  ],
  "topic_archive": [
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/archive/CURRENT_REV_20261130T172733Z.md",
      "saved_at": "2026-11-30T17:27:33Z",
      "note": "redo K01",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md",
      "part": "topic"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/archive/CURRENT_REV_20261130T175339Z.md",
      "saved_at": "2026-11-30T17:53:39Z",
      "note": "import 匯報-黃仁勳 選題",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md",
      "part": "topic"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/archive/yt_title_desc_REV_20261130T175531Z.txt",
      "saved_at": "2026-11-30T17:55:31Z",
      "note": "import firefox week_yt_title_desc",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_title_desc.txt",
      "part": "title_desc"
    }
  ],
  "audio_archive": [],
  "video_archive": [
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/archive/yt_upload_REV_20261130T185501Z.mp4",
      "saved_at": "2026-11-30T18:55:01Z",
      "note": "pre_ffmpeg",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4",
      "part": "video"
    }
  ],
  "portrait_run_archive": [],
  "last_error": "tts",
  "lifecycle": {
    "cur_no": 2,
    "cur_key": "narration",
    "topic_payload": {
      "studio_title": "黃仁勳｜全票復職與國會質詢",
      "gate_check": "門檻自檢｜①帝國席②AI晶片③華語熟臉④肖像庫足⑥創辦人敘事",
      "vs_public": "用戶匯入匯報-黃仁勳（firefox）｜可過",
      "hooks": [],
      "risks": null,
      "k01_at": "2026-11-30T17:53:39Z",
      "k02_at": null,
      "slot_reserved_at": "2026-12-01T01:22:21.005678+08:00",
      "slot_note": "flash_open_product",
      "knife_summary": "辭職11天後董事會全票復職、股價單日暴漲逾三成，隨即面臨貿易黑名單與國會閉門聽證",
      "topic_brief": "週區間：2026-11-23（一）～2026-11-30（一）｜行業：科技／半導體\n1. **11 月 23 日（週一）**：輝達董事會宣布全票通過恢復黃仁勳總裁、執行長及董事職務（距其 11 月 12 日辭職僅 11 天），董事會稱已聽取美國政府高層意見；輝達股價當日大漲逾 30%，納斯達克指數隨之走高。\n2. **11 月 24 日（週二）**：黃仁勳復職後向全體員工發出內部信致歉；同日消息傳出美國商務部擬將涉案公司 Megaspeed 列入貿易黑名單，限制取得美製晶片，輝達股價出現回吐。\n3. **11 月 25 日（週三）**：美國國會兩黨議員對輝達復職決定表達關切，加州檢察長及美國證交會（SEC）針對資訊披露與出口合規持續推進調查。\n4. **11 月 28 日（週六）**：美國哥倫比亞廣播公司（CBS）報導指出，輝達曾將頂尖晶片售予至少兩家註冊於美國本土、實質由中資控股的企業，出口管制執行嚴密程度再受關注。\n5. **11 月 30 日（週一）**：美國國會眾議院外交、情報及中國問題特別委員會確認行程，黃仁勳將於 12 月初赴華府出席閉門聽證會接受質詢，總法律顧問亦將單獨接受問詢。\n帶走：①復職市值暴增②合規大考才開始",
      "storyboard_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/storyboard_memo_v14.md",
      "work_order": "匯報-黃仁勳",
      "studio_title_display": "黃仁勳｜國際視野匯報",
      "p04_srt_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/lyrics_estimate.srt",
      "p06_cover_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/thumb_prompt_p06.md"
    }
  },
  "product_code": "匯報",
  "topic_note": "import firefox 匯報-黃仁勳",
  "title": "黃仁勳｜全票復職與國會質詢"
}
```

### runs/HANDOFF.md（節錄）

```
# 交接｜2026-11-27｜事件 DB・火警・紀錄工人

> **用途：** 本檔＝**開新 chat 接上次尾巴**（複製開場、收口表、`## 產線現況`）。對話細節在 **`chatlogs/`**（口令 handoff 時各寫一份）；收口表只鏈 chatlog，不重複長問答。  
> **菜單：** `python3 ops/system/command_menu_print.py --html --open`  
> **庫：** flash `ops/template/WEEK/WEEK_CATALOG.json`｜~~匯報~~ 已移除（2026-11-30｜`runs/WEEK_DECOMMISSION.md`）  
> **片輸出樹：** `goods/week/<slug>/`｜刪片 `trash/`｜`runs/` 僅管理｜正本 `docs/DATA_LAYOUT.md`  
> **主機／並行正本：** `docs/HOST_AND_GLOBAL.md`｜`runs/HOST_CATALOG.json`（僅 host_id+status）｜`ops/host/<id>/host-detail.json`｜`ops/host/<id>/HOST_JOBS.conf`

## 下一 chat｜複製開場

```
讀 runs/HANDOFF.md｜chatlogs/2026-12-01_1036_匯報試片.md｜thinkings/2026-12-01_1036_選題寫稿.md。
主題：WEEK 選題＋寫稿方向（優先於試片／全片合成）。
slug：goods/week/2026-12-01_celeb-slot-host-e1dc8a｜分鏡／講稿仍多黃仁勳試稿｜槽口徑曾混貝佐斯—須對齊或換題。
資產現況：shot_01～08 已 OpenArt（無金框 prompt）｜試片 deliver/storyboard_capcut_preview_10s.mp4（效果一般）｜yt_upload.mp4＝殘檔勿用。
產線口徑：WEEK_MEMO_FIT=cover｜試剪先 10s/30s --all-shots-preview｜再 --render。
口令：匯報選題｜匯報寫文稿｜讀本地報表（看庫）。
```

## 本 chat｜收口（試片轉選題｜2026-12-01 10:36）

| 項 | 內容 |
|---|---|
| **問答** | `chatlogs/2026-12-01_1036_匯報試片.md` |
| **策略** | `thinkings/2026-12-01_1036_選題寫稿.md` |
| **程式** | `week_memo_video.py`（歌詞 clip、均分試剪）｜`week_capcut_worker.py`（版面 prompt） |
| **slug** | `2026-12-01_celeb-slot-host-e1dc8a`｜8 shots 圖圖齊｜內容刀口未對齊 |
| **試片** | `deliver/storyboard_capcut_preview_10s.mp4` |

**下一動：** **新 chat → WEEK 選題／寫稿方向**；勿先全片合成。

## 本 chat｜收口（分鏡169・context｜2026-12-01 08:57）

| 項 | 內容 |
|---|---|
| **問答** | `chatlogs/2026-12-01_0857_分鏡169.md` |
| **策略** | `thinkings/2026-12-01_0857_分鏡169.md` |
| **程式** | `week_memo_video.py`｜`openart_cli_runner.py` |
| **slug** | `2026-12-01_celeb-slot-host-e1dc8a`｜8 shots 16:9｜crossfade 預覽 OK |
| **文檔** | `notes/用AI做動畫最省錢的核心策略.md`｜分鏡 README 鏈接 |

**下一動：** 新 chat 接續（勿拖長本 agent_id）；可重渲上載片或續寫作。

## 本 chat｜收口（無頭 K01｜2026-12-01・槽e1dc8a）

| 項 | 內容 |
|---|---|
| **鎖題** | 貝佐斯 Bezos｜無人機與議會門｜`goods/week/2026-12-01_celeb-slot-host-e1dc8a` |

（僅前 48 行；共 1780 行）

```

## 規範與 prompt 正文（本步必要｜已裁 PRODUCT_SHEET／整包門牌）

### ops/template/WEEK/PROMPT.md

```
<!-- 正本：ops/template/WEEK/PROMPT.md｜快訊門牌｜2026-11-29 -->
# 快訊產品門牌

你做「快訊」（clone 宿主｜**設計規格＝匯報** 橫板長片 **＞180s**）。
本檔＝**選題＋寫稿＋出產**門牌索引（分檔正本＝`prompts/`｜同步 `flash_week_spec_sync.py`）。
路徑仍 `goods/week/`、`WEEK_CATALOG`；對外 `名｜國際視野匯報`；預設 **private**。

**硬｜分檔編輯：** 只改 `prompts/*prompt.md`；**禁** chat 內當第二正本。  
**組裝全文：** `python3 ops/template/WEEK/flash_prompt_io.py --print`  
**單檔：** `flash_prompt_io.py --stage topic`（id 見 `PROMPT_MANIFEST.json`）  
**可攜產製（不依賴 Cursor）：** 見 `prompts/快訊產製可攜說明.md`；匯出 `flash_prompt_io.py --export-dir ops/template/WEEK/export/portable_prompts`

## 語意分檔

| 分檔 | 用途 | 口令／階 |
|---|---|---|
| **`prompts/00_手動工序索引.md`** | **手動全流程**（分檔貼；bundle 選配） |
| `prompts/GoogleAI模擬產線prompt.md` | **Gemini 同路徑模擬**／匯入 |
| `prompts/快訊產品通路prompt.md` | ①–⑩ 共通｜產品ID／隊列 |
| `prompts/AI模型特殊指令prompt.md` | Composer Standard |
| `prompts/選題寫稿外AI通路prompt.md` | 外 AI｜bundle 選配說明 |
| `prompts/分鏡prompt.md` | **P05 分鏡正文**（storyboard memo） |
| `prompts/白名單prompt.md` | K01 硬閘 |
| `prompts/選題prompt.md` | 匯報選題 K01 |
| `prompts/選題過prompt.md` | 快訊選題過 K02 |
| `prompts/寫文稿prompt.md` | 快訊寫文稿 K03 |
| `prompts/禁詞prompt.md` | 掛 `BANNED_WORDS.md` |
| `prompts/文稿過prompt.md` | 快訊文稿過 K04 |
| `prompts/備公開資源prompt.md` | 快訊備公開資源 K05 |
| `prompts/AI頭像製作prompt.md` | 快訊備自製資源 K06 |
| `prompts/讀音分割prompt.md` | M01 前｜`tts_chunks` |
| `prompts/錄音prompt.md` | 快訊錄音 M01 |
| `prompts/short畫面佈局prompt.md` | 匯報備忘卡 M10（橫板） |
| `prompts/歌詞prompt.md` | ASS／字幕 |
| `prompts/成片過prompt.md` | 快訊成片過 K07 |
| `prompts/short封面佈局prompt.md` | 匯報封面 M03（1280×720） |
| `prompts/發佈prompt.md` | 快訊發佈 M02 |
| `prompts/清單營運prompt.md` | M04–M07／通知 |


詳 `docs/PRODUCT_SHEET.md`「快訊產品（O25）」｜列表正本 `ops/template/WEEK/reports/LIFECYCLE.html`。
```

### ops/template/WEEK/PROMPT_MANIFEST.json

```
{
  "schema": "worldlens.flash_prompt_manifest/v3",
  "product_code": "快訊",
  "design_spec": "匯報長片",
  "taxonomy": {
    "phases": ["共通", "寫作", "備資源", "製片", "發佈", "營運"]
  },
  "door": "ops/template/WEEK/PROMPT.md",
  "legacy_txt": "ops/template/WEEK/PROMPT.txt",
  "compose_intro": "你做「匯報」（產品 uid **week**｜橫板長片 **＞180s**）。\n本檔＝**選題＋寫稿＋出產**門牌索引（分檔＝`prompts/`｜規格源 `~/atom/WEEK/export/migration_prompts`｜`flash_week_spec_sync.py`）。\n路徑 `goods/week/`、`WEEK_CATALOG`；對外 `名｜國際視野匯報`；預設 private。\n**禁**快訊 Shorts 骨架（基本公式／＜120s）。",
  "parts": [
    {
      "id": "google_sim",
      "file": "prompts/GoogleAI模擬產線prompt.md",
      "label": "Google AI 模擬產線",
      "lifecycle": "外平台同路徑匯入",
      "phase": "共通",
      "command": ""
    },
    {
      "id": "manual_index",
      "file": "prompts/00_手動工序索引.md",
      "label": "手動工序索引",
      "lifecycle": "全流程｜手貼",
      "phase": "共通",
      "command": ""
    },
    {
      "id": "common",
      "file": "prompts/快訊產品通路prompt.md",
      "label": "快訊產品通路",
      "lifecycle": "①–⑧ 共通",
      "phase": "共通",
      "command": ""
    },
    {
      "id": "ai",
      "file": "prompts/AI模型特殊指令prompt.md",
      "label": "AI 模型特殊指令",
      "lifecycle": "模型／SDK",
      "phase": "共通",
      "command": ""
    },
    {
      "id": "manual_ai",
      "file": "prompts/選題寫稿外AI通路prompt.md",
      "label": "外 AI（bundle 選配）",
      "lifecycle": "K01／K03",
      "phase": "寫作",
      "command": ""
    },
    {
      "id": "storyboard",
      "file": "prompts/分鏡prompt.md",
      "label": "分鏡 P05b",
      "lifecycle": "P05 正文｜storyboard_memo",
      "phase": "製片",
      "command": ""
    },
    {
      "id": "whitelist",
      "file": "prompts/白名單prompt.md",
      "label": "白名單",
      "lifecycle": "K01 硬閘",
      "phase": "寫作",
      "command": ""
    },
    {
      "id": "topic",
      "file": "prompts/選題prompt.md",
      "label": "選題",
      "lifecycle": "① 快訊選題",
      "phase": "寫作",
      "command": "K01"
    },
    {
      "id": "topic_pass",
      "file": "prompts/選題過prompt.md",
      "label": "選題過 K02",
      "lifecycle": "② 快訊選題過",
      "phase": "寫作",
      "command": "K02"
    },
    {
      "id": "narration",
      "file": "prompts/寫文稿prompt.md",
      "label": "寫文稿 K03",
      "lifecycle": "③ 快訊寫文稿",
      "phase": "寫作",
      "command": "K03"
    },
    {
      "id": "banned",
      "file": "prompts/禁詞prompt.md",
      "label": "禁詞",
      "lifecycle": "禁詞掛點",
      "phase": "寫作",
      "command": ""
    },
    {
      "id": "narration_pass",
      "file": "prompts/文稿過prompt.md",
      "label": "文稿過 K04",
      "lifecycle": "④ 快訊文稿過",
      "phase": "寫作",
      "command": "K04"
    },
    {
      "id": "res_public",
      "file": "prompts/備公開資源prompt.md",
      "label": "備公開資源 K05",
      "lifecycle": "⑤ 快訊備公開資源",
      "phase": "備資源",
      "command": "K05"
    },
    {
      "id": "portrait",
      "file": "prompts/AI頭像製作prompt.md",
      "label": "AI 頭像製作",
      "lifecycle": "⑥ 快訊備自製資源",
      "phase": "備資源",
      "command": "K06"
    },
    {
      "id": "tts",
      "file": "prompts/讀音分割prompt.md",
      "label": "讀音分割",
      "lifecycle": "M01 前｜tts_chunks",
      "phase": "製片",
      "command": ""
    },
    {
      "id": "audio",
      "file": "prompts/錄音prompt.md",
      "label": "錄音 M01",
      "lifecycle": "⑦ 快訊錄音",
      "phase": "製片",
      "command": "M01"
    },
    {
      "id": "layout",
      "file": "prompts/short畫面佈局prompt.md",
      "label": "匯報備忘卡佈局 M10",
      "lifecycle": "⑦ 快訊錄像",
      "phase": "製片",
      "command": "M10"
    },
    {
      "id": "lyrics",
      "file": "prompts/歌詞prompt.md",
      "label": "歌詞",
      "lifecycle": "字幕／ASS",
      "phase": "製片",
      "command": ""
    },
    {
      "id": "publish_pass",
      "file": "prompts/成片過prompt.md",
      "label": "成片過 K07",
      "lifecycle": "⑦b 快訊成片過",
      "phase": "製片",
      "command": "K07"
    },
    {
      "id": "cover",
      "file": "prompts/short封面佈局prompt.md",
      "label": "匯報封面 M03",
      "lifecycle": "⑨ 封面",
      "phase": "發佈",
      "command": "M03"
    },
    {
      "id": "publish",
      "file": "prompts/發佈prompt.md",
      "label": "發佈 M02",
      "lifecycle": "⑧ 快訊發佈",
      "phase": "發佈",
      "command": "M02"
    },
    {
      "id": "ops",
      "file": "prompts/清單營運prompt.md",
      "label": "清單營運（已廢）",
      "lifecycle": "⑩ 清單／Podcast",
      "phase": "營運",
      "command": "M04",
      "deprecated": true
    }
  ]
}
```

### ops/template/WEEK/prompts/快訊產品通路prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/快訊產品通路prompt.md｜匯報規格｜sync -->
# 快訊產品通路

- **代號（clone 宿主）：** 快訊｜**設計規格＝匯報長片**（橫板＞180s）
- **產品ID：** `WEEK_RUN_SLUG` → `goods/week/<id>`｜庫 `WEEK_CATALOG.json`
- **對外標題：** `〔名〕｜國際視野匯報`（**禁**標題圈「的一週」；口播可說這一週）
- **預設上架：** **private**（改 public 須明示）
- **交付物：** `narration_*.txt`｜`listen_*.mp3`｜橫板 mp4｜`week_thumb.jpg`｜`week_yt_title_desc.txt`

# PROMPT｜匯報｜P00 產品與聽眾

你做 **「匯報」**：`國際視野｜匯報長片` 系列的橫板 YouTube 備忘節目。

## 產品硬規格

| 項 | 規格 |
|---|---|
| 代號 | 匯報 |
| 形態 | 橫板 16:9，**1920×1080**，成片時長＝口播（必 **＞180s**，目標約 **210–280s**） |
| 題材 | **TOP10 大亨**（`TOP10_PERSON_ALLOW.json`）｜只報**已落地的階段性結果**（一章有收束／裁示／可驗證定案）；**不等於**「只報七天內新聞」 |
| 跨工單名 | `匯報-xxx`（xxx＝主角短名） |
| Studio【標題】 | `〔中文名〕｜國際視野匯報`（或體面雙拍短標進說明） |
| 上架預設 | **private**（改 public 須決策者明示） |

## 目標客戶（聽眾）

- **家庭主婦／家庭主男**：要「聽鄰居幫你念**這位大亨最近告一段落的一章**」，不是聽分析師講堂。
- 要懂：這人是誰、**本階段結論是什麼**、跟自家帳單／新聞哪裡有
- **禁**用文人標籤當題名；**禁**自報「我是某某頻道」開場。

## 內容邊界

- 只做：**公開報導、公開行程、已公開口徑**。
- **非判決、非投資建議**（免責可寫說明欄，少念口播）。
- **禁**扮公司內部秘書（「我們董事會／我們公司／先生交代我」）。
- **禁**審私生活細節；**禁**硬湊（無階段性結果 → **SKIP，不做本集**）。
- **禁**把調查中／聽證預告／純股價波動當全片主幹（可一句「下階另篇」）。

## 品牌（硬）

- 標題／封面／清單名／系列名：**禁** `××的一週`、`名人一週`。
- **「一週」：標題圈禁、內文不禁**——口播／講稿／說明正文可寫「這一週、最近一週、一週備忘」。

## 改版現況

曾有一批 public 長片因封面／標題不佳下架改版。**再發須走 P07 改版檢查清單**。

## 每集交付物（可映射到你方 DAM）

| 產物 | 用途 |
|---|---|
| `narration_*.txt` | 講稿正本 |
| `listen_*.mp3` | TTS 試聽（驗＞180s） |
| `preview_memo_*_full.mp4` | 橫板成片 |
| `week_thumb.jpg` | 封面 1280×720 |
| `week_yt_title_desc.txt` | 【標題】／【說明】／【標籤】 |

## 工序鏈（邏輯）

選題 → 鎖題 → 寫稿 → 文稿過 → 錄音 → 錄像 → 上載（private）→ 封面 → 改 public（若批准）


```

### ops/template/WEEK/prompts/AI模型特殊指令prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/AI模型特殊指令prompt.md｜AI 模型特殊指令｜2026-11-29 -->
# AI 模型特殊指令

**Cursor／SDK 選模（硬）**

- **模型（硬｜與 SDK 一致）：** 無頭＝`composer-2.5`＋**`fast=false`（Standard）**（`flash_auto_topic_agent`；裸 `composer-2.5`＝API 預設 Fast）。MBP 口令「快訊選題／快訊寫文稿」＝Cursor **Composer 2.5 Standard（Fast 關）**；**禁 Auto**（與產線鎖模不一致＝漂）

- **驗證：** `ops/cron/verify_composer_standard.sh`（log `START` 須含 `fast=off`）。
- **正本規則：** `.cursor/rules/no-ai-model-fast-default.mdc`。

```

### ops/template/WEEK/prompts/白名單prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/白名單prompt.md｜白名單｜2026-11-29 -->
# 白名單

**JSON 正本：** `ops/template/WEEK/TOP10_PERSON_ALLOW.json`（`PUBLIC_VIEWS_BY_PERSON` 按人總 views **前十**；換人＝管家同步後**人手**改 JSON，**禁** Agent 每輪重算）。

**top10 白名單（硬｜2026-11-29｜防降格燒錢）：** `flash_topic_register`／K01／auto 的 **`portrait.library_slug` 必在** 白名單；**不在＝禁 register、SKIP**（旁註「不在 top10 白名單」）。**例外：** 本則 **`降權實驗`**｜`FORCE_PERSON`｜**熱搜突發庫外**（仍須人點名；見 `選題prompt.md`）。

- **auto 只可鎖：** **白名單內**＋過 **auto 頭牌門檻**＋**⑥創辦人型**＋近 **72h 一級公開新事**（選題密度見 `選題prompt.md`）；**禁**用「同人曾有 public」替非白名單開後門。
- 無可鎖且無近 72h 一級公開新事 → **SKIP／失敗停**（禁硬塞冷門填槽）。
- 冷門→仍燒 token／OpenArt／TTS／上載＝**白燒錢**（血樣＝2026-11-22 Women×5 零觀看）。
- **人工「快訊選題」：** **先白名單**→再 **①–④⑥**＋週密度門檻（≥5 公開事）；非白名單或 **`⑥降權`／管家型 CEO** → **不列、不 K01**。候選 **寧可 0～3 題，禁湊滿 5 槽**。
- **降權實驗（須人點名）：** `快訊選題｜降權實驗一題` → 至多 **1** slug；**禁 ★1／#1 建議**。

- **工人校驗：** `topic_auto_gate.py` 驗 `library_slug`∈白名單；選題規則見 `選題prompt.md`。
```

### ops/template/WEEK/prompts/00_手動工序索引.md

```
<!-- 正本：ops/template/WEEK/prompts/00_手動工序索引.md｜手改優先｜2026-12-01 -->
# WEEK 手動工序索引（正路）

**原則（硬）：**

1. **每道工序＝獨立 `*prompt.md`**，直接編輯即可；**不依賴** Cursor、SDK、bundle 工人。
2. **`goods/week/<slug>/manual_ai/*_bundle.md`** ＝**選配**（一次貼齊省時間）；**產不出 bundle 照常做**——照下表手貼分檔。
3. **禁**把 `COMPOSED_FULL`／整包 `prompts/` 當唯一入口（易卡 token、難手改）。
4. **可**在 Google AI **上傳整包 `prompts/`** 模擬完整產線、產出**同路徑**檔文再匯入——見 `GoogleAI模擬產線prompt.md`（與 bundle 無關）。

---

## 工序 → 手貼檔（最少集）→ 產出

| 序 | 工序 | 口令／階 | **手動貼給外 AI 的檔**（依序） | 寫回本機路徑 |
|---|---|---|---|---|
| 0 | 共通 | — | `快訊產品通路prompt.md`（P00） | （腦內／備忘） |
| 1 | 選題 | **L01**／**L11** 外AI | `白名單prompt.md` → `選題prompt.md`｜bundle＝`匯報外AI選題` | `goods/week/<slug>/topic/CURRENT.md` |
| 2 | 寫稿 | **L03**／**L13** 外AI | `寫文稿prompt.md` → `禁詞prompt.md`｜bundle＝`匯報外AI寫稿` | `goods/week/<slug>/audio/narration_v2_hormone.txt` |
| 3 | 分鏡 | **L35** `匯報分鏡` | `分鏡prompt.md` → `short畫面佈局prompt.md` | `goods/week/<slug>/deliver/storyboard_memo_v14.md` |
| 4 | 歌詞／時軸 | P04 | `歌詞prompt.md`（文稿過過＋錄音後） | `deliver/lyrics_week.ass` 等（工人） |
| 5 | 封面 | M03 | `short封面佈局prompt.md` | `deliver/week_thumb.jpg`（工人） |
| 6 | 發佈 | L07 | `發佈prompt.md` | `deliver/week_yt_title_desc.txt` |

**附檔（選貼，不進 bundle 也行）：**

- `TOP10_PERSON_ALLOW.json`（K01 必知名單）
- 本集 `topic/CURRENT.md`／`narration_*.txt`（K03、P05 必帶現況）

---

## Google AI 全檔模擬（昨晚式）

1. 開 `GoogleAI模擬產線prompt.md` → 複製「開場殼」＋填入產品ID／工序。
2. 上傳 `prompts/` 分檔（或 `flash_prompt_io.py --export-dir` 匯出包）＋ TOP10 JSON。
3. 要 Gemini 用 **路徑標題** 輸出各檔；回本機覆寫 `goods/week/<slug>/…`。
4. 詳匯入檢查表＝該檔末節。

## 外 AI 一輪怎麼開（無 bundle｜省 token）

1. 新對話；第一段貼 **P00**（可先貼「本集產品ID=…」一句）。
2. **只做一工序**——例選題：貼 `白名單prompt.md`＋`選題prompt.md`＋（可選）現有 `CURRENT.md`；下指令：「產出 topic/CURRENT.md 版型」。
3. 寫稿：**另開對話**較穩；貼 `寫文稿prompt.md`＋`禁詞prompt.md`＋**已定** `CURRENT.md`。
4. 分鏡：**另開**；貼 `分鏡prompt.md`＋`short畫面佈局prompt.md`＋講稿全文或路徑內容。
5. 本機登記（可選）：`ai_stage_emit.py --stage topic|narration --slug … --note manual_ai`

---

## bundle.md（選配）

| 若… | 則… |
|---|---|
| O25 **執行產生 bundle**＋**在 Finder 顯示**（須 o25-exec） | 產生 `goods/week/<slug>/manual_ai/*_bundle.md`；上傳到 Google AI 瀏覽器 |
| 工人失敗／路徑錯／不想跑 | **忽略**；用本檔手貼表即可 |
| 想改規則 | **只改** `prompts/*.md`；bundle 下次產生會跟新正文（非反過來） |

CLI（選配）：`python3 ops/template/WEEK/flash_manual_ai_bundle.py --slug <id> --step K01|K03 --write`

**尚無：** `K05` 專用 bundle；分鏡用手貼 `分鏡prompt.md`＋`short畫面佈局prompt.md`。

---

## 分檔清單（全在 `ops/template/WEEK/prompts/`）

見 `../PROMPT.md` 表｜`PROMPT_MANIFEST.json`。  
**手動入口＝本檔**；門牌表＝索引。

## 產品口徑速記（2026-12-01）

- TOP10 大亨｜**階段性結果**才出片；無結果 SKIP。
- 文稿／分鏡：**階段章**；禁按日七鏡週記模板。
```

### ops/template/WEEK/prompts/選題寫稿外AI通路prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/選題寫稿外AI通路prompt.md｜bundle＝選配｜2026-12-01 -->
# 匯報外 AI｜bundle 與手動（並存）

## 正路（硬）

**`00_手動工序索引.md`** ＝手動全流程正本（分檔貼、無 bundle 也能做）。

## bundle.md（選配｜省組裝時間）

- **影片列表 O25** 工序格 **「執行（產生 bundle.md）」** 或  
  `flash_manual_ai_bundle.py --slug <id> --step K01|K03 --write`
- 成功 → 可整檔貼 `goods/week/<id>/manual_ai/K01_bundle.md` 或 `K03_bundle.md`
- **失敗／不跑** → 照 `00_手動工序索引.md` 手貼 `選題prompt.md`／`寫文稿prompt.md` 等

## 分檔 vs bundle

| | 手動分檔 | bundle |
|---|---|---|
| 改規則 | 直接改 `prompts/*.md` | 再產生 bundle 即跟新 |
| 依賴工人 | **無** | 要 Python／路徑正確 |
| token | 只貼必要幾檔 | 單檔較長 |

## 分鏡

- **無 K05 bundle**；手貼 **`分鏡prompt.md`** ＋ **`short畫面佈局prompt.md`**
- 產物：`deliver/storyboard_memo_v14.md`（階段章）

## 產品口徑（摘要）

TOP10｜階段性結果才做；無結果 SKIP；禁按日週記。
```

### ops/template/WEEK/prompts/選題prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/選題prompt.md｜匯報規格｜sync｜2026-12-01 階段閘 -->
# 選題

# PROMPT｜匯報｜P01 選題

前置：已讀 **P00**。本階產出鎖題表，**不寫口播正文**。

**外 AI：** 手動＝`00_手動工序索引.md` 貼本分檔；bundle **選配**（`manual_ai/K01_bundle.md`）。禁整包 `COMPOSED_FULL`。

## 題材（硬｜2026-12-01）

- **主角圈：** `ops/template/WEEK/TOP10_PERSON_ALLOW.json` 十人；`library_slug` 不在名單 → **SKIP**（禁 register）。
- **出片條件：** 該大亨有一個可命名的 **階段性結果** 才鎖題出版。例：董事會裁示、併購定案、辭職—復職落槌、監管處分落地、重大交易交割…（須可指認「本階段起點—收束點」）。
- **時間框：** 敘事可跨週；**瓶頸＝階段收束**，≠「最近一週日程密度」。
- **無結果：** 全 TOP10 掃過仍無合格階段 → **停（SKIP）**；禁硬湊長片、禁用流水帳頂上。

## 階段閘（硬）

| 合格 | 不合格（禁當主刀） |
|---|---|
| 已公開的定案、恢復職務、交易完成、表決結果、處分／和解落地 | 僅「將出席聽證」「調查中」「據傳」「股價漲跌」 |
| 主線＝**一個階段**＋帶走 1～2 件 | 按日五記流水、七日曆填滿 |
| 下階可一句「另篇再報」 | 把未發生聽證當 climax |

- 開鎖前自問：**若觀眾只記一件事，本階段「結果」是什麼？** 答不出 → SKIP。

## 行業打散

金融／能源／汽車／零售物流／航運航空／奢侈品／地產／軍工／政商與科技 **同權**。  
**禁**連續多集只做科技／AI；若近期科技已密 → **下一題優先非科技**（仍須階段閘＋TOP10）。

## 候選來源

公開新聞／監管披露／財報口徑／頻道近作。**熱度≠必選**；**階段收束＞榜單熱度**。

## 鎖題產出欄位

| 欄位 | 說明 |
|---|---|
| 主角 | 中英文名＋公司｜`library_slug` |
| **階段名稱** | 短標題式（例「辭職空窗→全票復職定錨」） |
| **階段起訖** | 可跨週；標「收束日」或「裁示日」（勿強綁週一～週日） |
| 主線一句 | 本階段「亮與收束」（體面詞；成品禁「刀」字） |
| 帶走候選 | 觀眾最後只記 **1～2 件**（與片尾一致） |
| 行業標籤 | 金融／能源／… |
| **階段要點清單** | **3～5 條**因果鏈（禁逐日 5～7 記模板） |
| gate | 門檻 ①②③④⑥ 自檢一行 |

## 人物門檻（後台自檢，勿唸進成片）

| 代號 | 含義 |
|---|---|
| ① | 帝國席（CEO／創辦人面孔） |
| ② | 路人日常離不開其產品／服務 |
| ③ | 華語熟臉（少科普即懂誰＋哪家） |
| ④ | 已有可用肖像 |
| ⑥ | 創辦人型敘事空間足（或降權實驗：管家型 CEO，**須人點名**） |

- 人工選題：候選 **寧可 0～3，禁湊滿 5 槽**。
- 降權實驗：**至多 1 人**；禁標「★1／#1 建議」。

## Top10 白名單

自動／手工選題 **必** 限 TOP10；無可鎖階段 → **停**，禁硬塞冷門或白名單外人。
```

### ops/template/WEEK/TOP10_PERSON_ALLOW.json

```
{
  "schema": "worldlens.flash.top10_allow/v1",
  "source": "runs/PUBLIC_VIEWS_BY_PERSON.md",
  "as_of": "2026-11-28",
  "note": "按人總 views 前十｜禁 K01 鎖白名單外｜換表＝同步報表後人手改本檔",
  "library_slugs": [
    "jensen-huang",
    "elon-musk",
    "tim-cook",
    "mark-zuckerberg",
    "satya-nadella",
    "jeff-bezos",
    "larry-ellison",
    "sam-altman",
    "sundar-pichai",
    "gwynne-shotwell"
  ],
  "display_zh": [
    "黃仁勳",
    "馬斯克",
    "庫克",
    "祖克柏",
    "納德拉",
    "貝佐斯",
    "埃里森",
    "奧特曼",
    "皮查",
    "肖特威爾"
  ]
}
```

### ops/system/docs/GROWTH_STRATEGY.md

```
# 成長策略（硬｜2026-11-20｜Studio 7 日樣本）

> 依據：Studio 主要指標 7 天觀看 **1,876**（↑）｜48h **404**｜**總訂閱 1**｜尖峰後急跌＋日產 4～6 支。  
> 判讀：**有進 Feed，無留下人**。缺的是可辨識頻道理由與訂閱轉換，不是缺產量。  
> YPP（1k 訂＋90 天 1,000 萬 Shorts）＝遠程；近程＝客戶／樣本＋訂閱轉換實驗。

## 兩週實驗窗（2026-11-20 → 2026-12-04）

成功定義（先驗證轉換，再衝量）：

| 指標 | 目標 |
|------|------|
| 日更 | **頻道目標 1～2 public／日**（2026-11-28 踩坑後）；C01 auto **≤1 槽／日**｜人工可補第二支（不同臉／仍過門檻）｜舊「多槽換人」已廢 |
| 週觀看 | 持平或升（對照 ~1.8k／7 天） |
| 新增訂閱 | **≥5～10／兩週**（有任一片帶來訂閱即算轉換啟動） |
| 題材 | 頭牌門檻為主；庫外新人 **每週 ≤1** |

失敗訊號：週觀看崩＋訂閱仍 0 → 停加速、重看尖峰片留存／來源（人工 Studio）。

## 五條策略（執行序）

1. **複製尖峰，別平均灑** — 火力給已驗證臉＋同類雙拍（算力／金權軸）。**寫稿四步＝** `PROMPT.txt`【Studio 尖峰對照】（對立開頭→綁觀眾荷包／產業→正反交鋒→金句＋治理二選一留言；樣本黃「復出與拒收」「忠誠與身價」）。  
2. **產量＝連載感＋換人覆蓋** — **同人當日 ≤2**（正名「日 2 槽」｜2026-11-23 糾錯：≠頻道總日產 2）。熱搜／頭牌可多槽換人；同人滿 2 → 換人。  
   **血淚｜2026-11-23：** 誤把「日≤2」寫成頻道總 cap＋壓 Mini 僅 12:30／22:30 → **錯**（頭牌／熱搜覆蓋不夠）。真過密＝**同人連砸＞2**＋冷門硬塞，不是「頻道一天只能兩支」。  


3. **訂閱要設計** — 口播止於 **⑦ 金句＋⑦′ 治理二選一留言一句**（禁開場問句／泛泛你怎麼看；禁「下集見／我是國際視野」）；**說明欄**仍固定輕 CTA＋系列名。盯 Studio「哪些片帶來訂閱／留言」。  
4. **盯留存不盯上傳數** — Engaged views／平均觀看比例／新增訂閱。  
5. **變現分層** — 近：產線穩定＋客戶；遠：YPP。

## 選題｜auto 頭牌門檻（實驗窗｜靜態｜2026-11-28｜不列人名）

**正本條文＝`ops/template/WEEK/PROMPT.txt`【1｜選題】**（一句選題＋弱題四禁＋**頭牌門檻四項**；**禁**選題每輪查成效表／按人 views）。

**無頭 auto／cron 只可鎖**同時過 **PROMPT 頭牌門檻**（帝國席／鎖喉帝國／華語熟臉／肖像已入庫）＋**創辦人狠⑥**者，且仍須 **一級刀**；職業經理人 CEO 僅例外見 PROMPT⑥；任一不過 → **SKIP**。

**自動選題禁冷門（硬｜2026-11-23｜血淚）：**  
血樣＝2026-11-22 Women×5 等 **views=0**。**auto 可鎖＝過門檻＋一級刀**；禁填槽／庫外硬塞。  
- **禁：** 未過門檻、弱題四禁、庫外**非重大突發**（`FORCE_PERSON` 除外）。  
- **過門檻集合皆無 ≈72h 合格新刀 →** 先 **庫外重大突發退路**（auto ≤1／日｜一級或熱搜＋來源｜詳 `PROMPT.txt`）；退路亦無 → **SKIP／失敗停**。  
- **人工「快訊選題」**仍可降權鎖臉生（須標「降權｜須人物解讀」）；**無頭 auto 禁借這條**。  
**庫外：** 人工每週最多 1（非熱搜擴庫）；**auto** 在庫內無新刀時可鎖重大突發 **≤1／日**（FULL 可 OpenArt＋intake；選題-only cron 不擴庫）；人工熱搜標來源或 `FORCE_PERSON` 仍可用。詳＝`PROMPT.txt`【1｜選題】。  
**行業打散：** 已廢（見 PROMPT）；實驗窗＝門檻＋一級刀。  
**對 public 比刀（硬｜與產量並行｜窗 12h｜2026-11-24）：** 過門檻者可同臉；鎖前必對近 12h／今日 public 刀面——禁換皮、禁重用近作雙拍關鍵字、尖峰臉禁換皮。操作 → `ops/template/WEEK/PROMPT.txt`。

掛點：**快訊產品正本**＝`ops/template/WEEK/PROMPT.txt`（選題硬規只認它；本檔＝它所掛成長窗附檔）。無頭 agent＝工人殼（只 Read PROMPT，禁另寫選題規）。

## 為何如此選題與節奏（踩坑｜燒錢｜2026-11-28）

**一句：** 高頻全自動 + 門檻自檢落空 → **tokens／quota／OpenArt 全燒**，線上堆成 **垃圾頻道**（批發感、快播感、低 views），不是「多花錢就多訂閱」。

| 踩到什么 | 實際損失 | 頻道後果 |
|----------|----------|----------|
| **選題** | 無頭 cron 同日多槽鎖弱臉（例 2026-11-28 **Collison**：支付新創共同創辦人；Cook 等連發）｜agent 自填「①–④過」但未過 PROMPT **型別快判／③華語熟臉**｜當時無 `topic_rule_miss`／`topic_auto_gate` | 每槽 **Cursor Standard tokens**（選題＋寫稿）＋新人 **OpenArt credits** ＋ TTS／製片 |
| **節奏** | `interval_hours=2`、多 extra_slots、`daily_cap` 20–24、同人≤2 → 一天可連上多支 public | 觀眾收到 **24h 新聞台式快播**；尖峰臉也被換皮連砸稀釋 |
| **基建 quota** | playlist 自動掛載、thumb／Studio API 觸頂 → `fire_alarm` | 修復與同步也 **燒 YouTube quota**；產線停擺仍已付 sunk cost |
| **判讀** | 日產 4–6、訂閱幾乎不動、尾端名人 **views≈0** | **花了錢（AI＋生成＋上載）頻道卻不像「頭牌熟臉快訊」** → 客戶樣本與訂閱實驗雙輸 |

**本輪對策（與上表對應）：**

1. **選題：** 只認 PROMPT **①–④⑥**＋候選 **門檻自檢**（禁「全過」糊弄）＋工人 **`topic_auto_gate`**；**禁**人名黑白名單；無刀 → **SKIP**（禁冷門填槽）。  
2. **節奏：** **沒有值得看的東西就別發**（0 支＝合法）；上限 **0～2 public／台北日**｜`daily_cap=2`｜同人≤1；非新聞台、禁批發／快播感。  
3. **止血：** C01 **停線**（`write.off`／B01）直到 gate 穩 + 人點名 **A02**；playlist 自動寫入關（省 quota）。  
4. **成效對照：** 刪低表現片 → **同步線上數據** → `runs/PUBLIC_VIEWS_BY_PERSON.md`（不靠選題時查表鎖人）。

> 血樣前置：2026-11-22 Women×5 **零觀看**（見 PROMPT【1｜選題】）＝同一邏輯——**產量 KPI 害死人**。

## 節奏（寫作 cron｜2026-11-28 落地）

- **頻道目標：** 台北日 **0～2 支 public**（**0＝合法**；上限 2）；非 24h 新聞台。  
- **全自動產線（C01）：** `HOST_JOBS` **`slots=10:00,18:00`**｜**`daily_cap=2`**｜**`same_person_daily_cap=1`**；`flash_auto_full_cron` 日硬閘（防 conf 漏改仍多跑）。
- **同人：** 自動線 **當日 ≤1 同人**；人工第二支可另日或不同臉（仍遵守 PROMPT 門檻）。  
- **重開 cron：** gate（`topic_auto_gate`＋PROMPT 門檻自檢）穩定後口令 **A02**；停線期間維持 **`write.off`**（B01）。  
- Mini `*/10` 清 queue **維持**（出庫）；入庫無頭選題＝`MINI_AUTO_*`（禁 Desktop）。

## 說明欄 CTA（輕｜非口播主菜）

`package_episode` 產【說明】時固定含：

- 說明尾：免責＋`系列：國際視野快訊`＋`歡迎訂閱。`（**禁**把策略句寫進說明，見 `BANNED_WORDS.md` §I）  

（僅前 80 行；共 101 行）

```

### ops/system/docs/BANNED_WORDS.md

```
# 禁詞本（唯一正本｜2026-11-18）

成品圈＝**口播、標題、說明、字幕、封面大標、標籤**（另註「僅大標」者只禁標題／封面）。  
後台／PROMPT／選題表／HANDOFF 可寫底牌；**勿唸給觀眾**。  
公式骨架仍見 `ops/template/WEEK/PROMPT.txt`；**詞表只認本檔**——改禁詞先改這裡，再視需要改公式一句指針。

---

## A. 產線／店規術語（魔術師｜成品全禁）

| 禁 | 可改／備註 |
|----|------------|
| 多棱鏡／多稜鏡 | 只做效果，不喊 |
| 王者／王者皮／表面王者／溫和王者 | 帝國／掌門／座位 |
| 學習王者／利用王者 | 禁 |
| 錢權色／鎖喉／臉熟／活人感 | 禁喊；效果可做 |
| 收穫三角／理解→學習→利用 | 禁喊 |
| 激素／激素標籤名／多巴胺／內分泌 | `[DA]` 等僅產線行首，勿念 |
| 碳基／食色 | 禁 |
| 皇帝的新衣 | 方法名；禁進口播／說明／封面 |
| 後宮 | 後台結構；成品禁唸 |
| **刀**、新刀、一級刀、比刀、刀面、一集一刀 | 產線內部選題語；**成品全禁**（含頻道簡介、說明、CTA、#標籤）。可改：一集一事／新進展／焦點／訂閱不錯過更新 |

## B. 野味／底層口號（成品全禁）

| 禁 | 可改 |
|----|------|
| 拉下座 | 身價抖／終於晃了 |
| 高大上 | 很體面／很亮 |
| 羨慕恨 | 只做成情緒，不唸 |
| 枕邊 | 感情風波／忠誠質疑／形象裂縫 |
| 子嗣 | 孩子／公開親子爭議／五兄妹 |
| 黃暴 | 不寫露骨細節 |
| 肉慾 | 做成故事胃口；禁喊口號 |
| 美人計 | 少用當大標；口播慎 |

## C. 定罪／陰謀腔（成品全禁｜2026-11-18）

| 禁 | 可改 |
|----|------|
| 犯罪／犯罪意圖 | 違法指控／被控／法庭對打（勿定罪） |
| 陰謀／陰謀論 | 公司案／檢方敘事／公開對打 |

## D. Neg 大標詞（標題／封面禁｜口播也少用當主詞）

審判、爭、債、違約、打臉、舊賬、套現、公開審  

體面對仗例：協議／通訊賬、五席／接班席、算力窗／算力帳、忠誠／身價。

## E. 工式套話／報幕（口播禁）

| 類 | 禁句／詞 |
|----|----------|
| 問觀眾（開場／泛泛） | 你比較想看／還是想看／你怎麼看？（**開場一律禁**） |
| 問觀眾（收尾｜允｜2026-11-29） | **唯全文最末、≤1 句**：承接本集董事會／治理對立，**二選一問句**（例：如果你是董事會，你會選短期的股價信心，還是長期的公司治理？）**止於問號**；**禁**選邊教學腔、禁開場問句、禁免責包在問句前 |
| 留言區 CTA（口播禁｜2026-11-29） | 留言區說說你的看法。／留言區說說／到留言區 |
| 開場報幕 | 哈囉，國際視野。／先問你一句：／先別急著回答。 |
| 口播免責 | 報導整理／非判決／非投資建議（說明欄可寫） |
| 工式對立 | 錢在／權在；一派讀／另一派讀／左邊甲右邊乙／有人認為／也可以說 |
| 產線腔 | 把刀轉到；再補一句相鄰：；繞回來： |
| 收尾報幕 | 我是國際視野。／下集見。／才是這集要你帶走的。 |
| 盯盤三條 | 只跟三條／盯文件／後續我們再跟／任何操作清單預告 |
| 選邊教學 | 框架教學／我在讓你選邊／選邊教學腔／操控／框架 |
| 論文腔詞 | 深度、廣度、機制、母題、作業、高中 |

## F. 連播／結構軟點（非單字，寫稿自检）

- 禁連播同構收束：「可以把…擦亮；…才真正刺眼／晃」
- 禁中段 IR 清單堆砌（零件漲／需求萎／敘事新衣一連串）
- 法庭段禁堆「無可爭議」法條腔；一句鐵證＋一句反咬

## H. 「一週」**標題禁**（硬｜2026-11-24｜**內文不禁**）

**一句：** 「一週」「××的一週」**只禁當標題／封面大標／系列名／清單名**；**口播、講稿、說明內文、字幕**可照常寫「這一週／同一週／最近一週／一週備忘」。

頻道已有快訊按人 Podcast → 無需「××的一週」**對外標題線**。

| 禁（僅標題圈） | 可改 |
|----|------|
| Studio【標題】、縮圖大標、播放清單名、系列名、說明欄「系列：」行主力、標籤當主標 | `××｜國際視野匯報`／`名｜雙拍`；Shorts＝`××｜國際視野快訊`＋Podcast |
| `××的一週`、`名人一週`、清單單字「一週」 | 見上 |

| **內文不禁（硬）** | 例 |
|----|------|
| 口播／講稿／narration | 這一週、同一週、最近一週、幫你念一週備忘 |
| 說明欄正文（非【標題】） | 本週公開日程條列、時間副詞 |
| 後台選題／PROMPT | 最近一週的公開日程 |

正本分工：`ops/template/WEEK/PROMPT.txt`（Podcast）｜`ops/template/WEEK/PROMPT.txt`（長片）｜`.cursor/rules/no-yizhou-brand.mdc`。

## I. 策略外洩（產線定位語｜成品全禁｜2026-11-28）

**一句：** 節奏、選題門檻、排異競品（快播／新聞台）等 **只存在後台**；簡介／說明／CTA **只講觀眾得到什麼** ＋ 免責。

| 禁（當口号或自介句） | 可改 |
|----|------|
| 熟臉、金權（說明欄定位句）、快播、新聞台、非快播、24h、一集一個焦點、精選上架、頭牌、門檻、底牌、湊數、批發感 | 具體題材或「幾分鐘看懂…」＋歡迎訂閱 |
| 對內比較句（不是××、我們不××） | 刪整句，改正面一句 |

## G. 自检（寫完掃一遍）

店規詞？野味口號？犯罪／陰謀？Neg 大標？報幕／問觀眾／三條？收束同構？**【標題】／封面**是否含「的一週」？（**內文、口播不禁**）
**外文原文缺／未緊鄰？（須〔華語〕〔原文〕成對；人名禁先堆中文再堆英文；見公式）**  
**同字對／拉丁貼拉丁？（禁〔X〕〔X〕；禁〔Gemini〕〔Neon〕無隔 → GitHubGitHub／GeminiNeon；見公式＋`ops/keep_markup.py`）**  
路人卡不卡？
```

### docs/PITFALLS.md

```
# 踩坑／血淚登記（正本｜2026-11-23）

**硬：** 本項目踩過的坑＝**必須記本案**。修完／驗完當輪 → **立刻**加一條（禁只改碼不登記；禁只留在 chat）。  
細節可寫在主題正本（HOST／PIPELINE／PROMPT…），**本案必有索引條**＋連結。  
HANDOFF 只留一句指針；禁把長錯因抄進交接當唯一真相。

## 怎麼記

| 欄 | 要 |
|----|----|
| 日｜短標 | `YYYY-MM-DD｜一句症狀` |
| 現象 | 人眼看到什麼（queue 堆／假 PASS／錯片…） |
| 錯因 | 根因一層（入口差／路徑過期／文案誤導…） |
| 修 | 改了哪檔／何硬規 |
| 防再發 | 驗什麼才算活（例：log＋event_log，禁只看軟開） |
| 細節 | 主題正本路徑（可空＝全文只在本案） |

## 登記（新→舊）

### 待辦｜2026-11-28｜Edge TTS 供應商風險（未改碼）

| 欄 | 內容 |
|----|------|
| 現象 | 製片主路唯 `edge-tts`（曉伊）；聯網、非付費 SLA；收費／封鎖則 M01→全鏈停 |
| 方向 | 備援：macOS `say`／Piper 離線（2014 Mini／2016 MBP 宜輕量）；可選 Azure 正式計量 |
| 細節 | `ops/template/WEEK/tts_chunks.py`｜`runs/HANDOFF.md`「待辦｜新 chat 兩題」 |

### 待辦｜2026-11-28｜快訊入隊時機（未改碼）

| 欄 | 內容 |
|----|------|
| 現象 | **何時 `intake_enqueue`／進 `queue[]`** 與文稿過、K05/K06、錄音／製片順序需釘死，免過早入隊或 Mini 空跑 |
| 方向 | 對照 `WEEK_CATALOG` stage、`queue_worker`、口令 K04→K06→M01；寫清 PROMPT／工人 |
| 細節 | `runs/HANDOFF.md`「待辦｜新 chat 兩題」｜`intake_enqueue.py` |

### 2026-11-24｜舊 products 包撤後 system 工人 import 斷

| 欄 | 內容 |
|----|------|
| 現象 | 上載／產片收尾 `catalog_report_emit` → `ModuleNotFoundError: flash_manifest`；`pipeline_status_print` 亦不能 import |
| 錯因 | 工人包已遷 `ops/template/WEEK`／`WEEK`，但 `ops/system/_paths.py` 仍掛舊 products 路徑（目錄已不存在） |
| 修 | `_paths.setup()` 改 `template/FLASH`、`template/WEEK`、`template/PORTABLE` |
| 防再發 | 遷產品包路徑＝必改 `_paths.py`；驗：`python3 -c "…from flash_manifest import load_catalog"`、`catalog_report_emit --no-refresh` |
| 細節 | `runs/HANDOFF.md` 下一動 #2 |

### 2026-11-23｜cron 外殼假 MISS ≠ 工人壞

| 欄 | 內容 |
|----|------|
| 現象 | Mini cron 每 10 分 tick，待出庫堆著；直踢「快訊出版｜MINI」有時仍能出 |
| 錯因 | cron＝`worldlens_queue_once`／`mbp_queue_once` **外殼閘**→再進工人；直踢略過外殼。工人已讀 `ops/template/WEEK/WEEK_CATALOG.json`；外殼仍查舊庫路徑（runs 下 FLASH，已廢）→ 假 `MISS WEEK_CATALOG`（文案還怪 Dropbox）→ 永不進工人 |
| 時間 | 末成功 ~01:44（buffett）後，自 02:10 連續 MISS |
| 修 | 兩支 once 閘門改新路；MISS 文案改「缺正本庫」；產線一覽加 Mini 心跳 |
| 防再發 | 遷 catalog 路徑＝工人＋once 殼同改；開出版後必掃 `$OUT_ROOT/cronlogs/worldlens_queue.log`；軟開≠心跳；真出庫看 `event_log` host=`Mini` |
| 細節 | `docs/HOST_AND_GLOBAL.md`（血淚段）｜殼註：`ops/launchd/worldlens_queue_once.sh`、`ops/cron/mbp_queue_once.sh` |

### 既有血淚（補索引｜細節仍在主題檔）

| 日｜標 | 細節正本 |
|--------|----------|
| 2026-11-23｜自動選題禁冷門 | `ops/system/docs/GROWTH_STRATEGY.md` |
| 2026-11-19｜無頭入庫單＝待產 checklist（portrait_gate） | `ops/system/docs/AUTOMATION_PIPELINE.md` |
| 2026-11-18｜OpenArt 標誌特徵／錯因歸檔 PROMPT | `ops/assets/portraits/OPENART_TOOLCHAIN.md` |
| 2026-11-14｜封面標題來源【標題】／禁英文 slug | `.cursor/rules/shorts-cover.mdc` |

（補登舊坑＝加上行＋必要時在主題檔標「已入 PITFALLS」。）
```

### docs/PRODUCT_SHEET.md

```
# 產品／資源（全系統唯一正本｜2026-11-19）

## 鐵律（一句）

**製片生存（硬｜2026-11-30）：** 工序＝**`goods/week/<產品ID>/` 部件檔**；刪光 `WEEK_CATALOG`、**事件 DB**、`CHANGES`、`UPLOAD_CATALOG` 等 **仍須能錄音／出片**（發佈無頻道指定時才需 `CHANNEL_CATALOG` 或 `--channel`＋secrets）。庫＝事後紀錄；寫失敗只 WARN。嚴格對帳＝`WORLDLENS_DB_STRICT=1`。

**產品、頻道、主機（host）皆是獨立自主的原子／plugin** — **不需要知道別人，只管好自己**（各讀寫自家正本庫；**禁**在庫內嵌他庫、**禁**原子程式跨庫推他者狀態）。**誰來組裝**＝`ops/system/` 工人（執行期讀多庫）＋`UPLOAD_CATALOG` 等**事件紀錄**（事後拼圖，≠任一原子的正本）。

## 三原子（硬｜2026-11-26）

| 原子 | 正本 | 只管自己 | 禁 |
|------|------|----------|-----|
| **產品** | `ops/template/<PRODUCT>/`＋`*_CATALOG` | 工序、queue、工人、入庫 | 不列頻道／host；不讀 `CHANNEL_CATALOG`／`HOST_CATALOG` 當正本 |
| **頻道** | `runs/CHANNEL_CATALOG.json` | `channel_key`、OAuth 路徑、本頻道上載閘（`upload_config` 僅 **product_uid 鍵**，不透明） | 不列產品包內容／不列 host |
| **主機** | `runs/HOST_CATALOG.json`＋`ops/host/<host_id>/` | `host_id`、暱稱、`HOST_JOBS.conf`、cron 自報 | 不列頻道／產品；O20 **不**對帳頻道 |

**組裝（非原子）**：上載工人讀產品 slug ＋`upload_config` ＋本機 `host_id` → 寫 `UPLOAD_CATALOG`。對頻道用 **O19**；對主機用 **O20**；要全景＝產線管理／工人，非讓原子互查。

**~~廢~~：** `out_env`／環境切換／原子「知道另一台在跑什麼頻道」。詳 `docs/HOST_AND_GLOBAL.md`。

**`ops/template/WEEK/`＝快訊全包**（門牌＋工人＋`WEEK_CATALOG.json`｜前綴 `flash_`｜禁 PRODUCT 舊名）。  
~~**`ops/template/WEEK/`**~~（匯報全包已移除 2026-11-30）。  
**`ops/system/`＝系統共用工人**（菜單／管家／通知／gate／庫一覽嵌產線管理…｜≠產品包）。  
**`runs/OPS_CATALOG.json`＝項目管理庫**（commands／roles／mail_lists｜口令 **菜單**／**角色列表**／**產線管理**）。  
**`runs/RD_CATALOG.json`＝靈感庫（臨時）**（口令 **待辦事項**／舊 **R&D**：idea → 產品／系統；**≠** 匯報正本；匯報已落地→`WEEK` 包）。  
**`reports/PROJECT_RESOURCES.md`＝給人看的全景**（根目錄 `PROJECT_RESOURCES.md`＝指標；大頭／片子／頻道／文件）。  
工序：事前讀對應 DB → 只開庫內 URI → 事後寫回。允許以上庫（清單＝口令 **產線管理** 畫面／`DB_CANON`；舊 **DB一覽** 已取消）；禁止再另造、禁止掃碟當庫。  
**為何給工人／程序用 DB：** 狀態與路徑已落盤 → 腳本直接讀庫執行；**少讓 AI 推論／廣掃／重盤**，省思考時間與 token。  
**AI 角色（硬）：** AI＝**編好程序／規則／庫結構**，讓 worker **無腦自動執行**；**不是**用來幹粗活。  
**粗活例（硬）：** 掃目錄、掃郵件、廣掃、重盤——**不可隨便叫 AI 做**；要做＝先寫好 worker／腳本（讀 DB 或定路徑），由程序跑，**以免燒 tokens**。AI 只在口令決策／改管線時出場。  
**少造工人（硬）：** 上載 multi targets、多頻道＝**改 `CHANNEL_CATALOG.upload_config` + 既有 upload**；勿另開 batch／distribution 腳本（邏輯塞 `channel_registry` 可重用函式）。  
**燒腦提醒（硬）：** AI 即將／正在燒腦（tokens）→ **先 1 句提醒人**：`⚠ 燒腦：<原因>｜可改：<worker／口令／停>`。選題／寫稿等口令決策也短標「本段會燒 token」。

## 兩層給誰看

| 檔 | 給誰 | 內容 |
|----|------|------|
| **`reports/PROJECT_RESOURCES.md`** | **人** | 全景：大頭庫路徑／來源／OpenArt id、各集 Studio、頻道圖、文件指針 |
| **`ops/template/WEEK/`** | **機器（快訊全包）** | 門牌＋工人＋`WEEK_CATALOG`（items／queue／portraits／channel／product_codes） |
| ~~`ops/template/WEEK/`~~ | — | 匯報包已移除 |
| **`ops/system/`** | **機器（系統工人）** | 菜單／管家／通知／門牌閘／列表工人 |
| **`runs/OPS_CATALOG.json`** | **機器（項目管理）** | **`commands`（口令）**／**`roles`**／`mail_lists`（鏡像）；工人＝`ops/system/ops_manifest.py` |
| **`runs/RD_CATALOG.json`** | **機器（靈感臨時）** | **`ideas`**＝idea→產品／系統；口令 **待辦事項**（舊 R&D）；匯報正本已遷 **WEEK** |

## 產品代號（硬｜2026-11-21）

| 代號 | 對應 | 跨 chat |
|------|------|---------|
| **快訊** | **快訊寫作**＝快訊選題→…→備資源（**匯報設計**橫板 **＞180s**；工序不變） | `快訊-xxx` |
| ~~**匯報**~~ | **已自本 OUT 物理移除（2026-11-30）**｜交接 `runs/WEEK_DECOMMISSION.md`；僅留快訊＋外攜 | — |
| **外攜短卡** | 外平台系統短卡（非單集；`PROMPT_PORTABLE`） | `外攜短卡` |

正本欄位：`WEEK_CATALOG.product_codes`＋`OPS_CATALOG.commands.*.product_code`。

### 命名三層（硬｜2026-11-30｜系統＝影片）

（僅前 55 行；共 423 行）

```

## 收尾（本機）

- 選題後寫入 `goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md` 並跑：
  `python3 ops/template/WEEK/flash_topic_register.py --slug 2026-12-01_celeb-slot-host-e1dc8a ...`
- 或手改 topic 對齊版型後：`python3 ops/template/WEEK/ai_stage_emit.py --stage topic --slug 2026-12-01_celeb-slot-host-e1dc8a --note manual_ai`
- 規範更新請改 `ops/template/WEEK/prompts/` 分檔，勿只改本包。
