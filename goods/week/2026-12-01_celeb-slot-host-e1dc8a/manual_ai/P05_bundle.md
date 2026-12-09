# 手工 AI 輸入包｜P05｜產品ID=2026-12-01_celeb-slot-host-e1dc8a
生成：2026-12-01 23:45 CST
## 怎麼用（選配｜非唯一入口）

**手動正本：** `ops/template/WEEK/prompts/00_手動工序索引.md` — 工人失敗也照表手貼分檔即可。

1. 可整檔貼本 bundle 給外 AI；或改用手動索引只貼單檔 `選題prompt.md` 等。
2. 依【任務】產出 → 寫入【須寫入】路徑。
3. 可選：`ai_stage_emit.py --stage topic|narration --slug … --note manual_ai`。
4. 分鏡：手貼 `分鏡prompt.md`＋`short畫面佈局prompt.md`（無 K05 bundle）。

**勿**把本包當口播。
## 須寫入（輸出｜跑完應有）
- goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/storyboard_memo_v14.md
- deliver/storyboard_openart_batches/*.md（手贴／外加｜目錄有啥算啥）
- 主路 CLI：flash_storyboard_openart.py --doc <該檔>
- （選配）ops/template/WEEK/export/manual_ai/2026-12-01_celeb-slot-host-e1dc8a/P05_bundle.md

## 任務（SDK 同等殼）

```
你是 Worldlens OUT「匯報」工人。任務＝**P05 分鏡正文 only**（產品ID＝`2026-12-01_celeb-slot-host-e1dc8a`）。

必讀：分鏡prompt.md＋short畫面佈局prompt.md（見本包下文）。
輸入：topic/CURRENT.md＋audio/narration_v2_hormone.txt（勿換題改稿）。
輸出：**整份** `goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/storyboard_memo_v14.md`（階段章｜禁按日七鏡）。
勿生圖、勿 ffmpeg、勿 OpenArt CLI。
回覆先給路徑標題區塊＋全文 markdown，方便我覆寫檔案。

```

## 本集現況（輸入｜已有檔）

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/topic/CURRENT.md｜選題正本

```
# 匯報選題｜2026-12-01_celeb-slot-host-e1dc8a

- **產品ID (`<slug>`)：** `2026-12-01_celeb-slot-host-e1dc8a`
- **主角：** 黃仁勳 Jensen Huang（輝達 NVIDIA）｜`library_slug`: `jensen-huang`
- **Studio【標題】：** `黃仁勳｜私人風波→辭職空窗與復職定錨`
- **階段名稱：** 私人風波→辭職空窗與復職定錨
- **階段起訖：** 2026-11-08 私人關係風波披露與董事會啟動獨立調查 → 2026-11-23 董事會正式宣佈復職並強化合規
- **主線一句：** 執掌萬億算力帝國的掌門人因私人感情風波與家族治理疑慮閃電辭職，經過十一天權力空窗與獨立調查後，董事會正式請回定錨並立下新合規紅線。
- **帶走候選（片尾兩件）：**
  1. 頂級企業領袖的私人生活與家族安排，一旦觸及公司治理與信託股權，就會直接引發董事會層級的權力震盪。
  2. 董事會最終選擇務實迎回掌舵人穩住算力大局，但創辦人的絕對光環已正式被放進制度監管框裡。
- **行業標籤：** 科技／AI 算力基礎設施（依指令取消行業打散限制）

## 階段要點清單（因果鏈）
1. **私人裂縫爆發（11/08）：** 向結縭逾四十年妻子坦承婚外情並向董事會披露更多感情風波後，外界焦點轉向家族信託與高層親屬任職的利益邊界，董事會隨即成立獨立調查委員會。
2. **閃電辭職交棒（11/12）：** 黃仁勳宣佈辭去執行長、總裁與董事職務，由財務長克雷斯出任臨時執行長，輝達首度設立獨立董事長進行權力切割。
3. **市場與供應鏈震盪：** 權力空窗期間全球科技業與投資人高度觀望，千億美元家族信託的穩定度與算力交付節奏成為市場焦點。
4. **復職落槌定案（11/23）：** 獨立調查告一段落後，董事會正式宣佈黃仁勳重返三大核心職務並同步收緊合規制度，單日股價強彈逾三成，本階段治理風波正式收束。

## 門檻自檢 (`gate`)
`①帝國席過｜②日常算力與投資鎖喉過｜③華語熟臉過｜④肖像入庫過｜⑥創辦人型過`

```

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/README.md｜集 README

```
# 黃仁勳｜私人風波→辭職空窗與復職定錨

- 產品ID：`2026-12-01_celeb-slot-host-e1dc8a`
- 標題：`黃仁勳｜私人風波→辭職空窗與復職定錨`
- 來源：1. **私人裂縫爆發（11/08）：** 向結縭逾四十年妻子坦承婚外情並向董事會披露更多感情風波後，外界焦點轉向家族信託與高層親屬任職的利益邊界，董事會隨即成立獨立調查委員會。
2. **閃電辭職交棒（11/12）：** 黃仁勳宣佈辭去執行長、總裁與董事職務，由財務長克雷斯出任臨時執行長，輝達首度設立獨立董事長進行權力切割。
3. **市場與供應鏈震盪：** 權力空窗期間全球科技業與投資人高度觀望，千億美元家族信託的穩定度與算力交付節奏成為市場焦點。
4. **復職落槌定案（11/23）：** 獨立調查告一段落後，董事會正式宣佈黃仁勳重返三大核心職務並同步收緊合規制度，單日股價強彈逾三成，本階段治理風波正式收束。
- 刀一句：執掌萬億算力帝國的掌門人因私人感情風波與家族治理疑慮閃電辭職，經過十一天權力空窗與獨立調查後，董事會正式請回定錨並立下新合規紅線。
- vs public：用戶匯入匯報-黃仁勳（firefox）｜可過
- 貼簽：`黃仁勳 · 輝達`
- 講稿：`audio/narration_v2_hormone.txt`
- 肖像：重用 `jensen-huang`
- 狀態表：WEEK_CATALOG.items["2026-12-01_celeb-slot-host-e1dc8a"]（部件格）
- 追蹤：口令 **快訊產品列表** O25

```

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/assets/portrait_library_slug.txt｜肖像庫 slug

```
jensen-huang

```

### goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt｜講稿正本（K06 選配）

```
# 匯報｜黃仁勳｜私人風波→辭職空窗與復職定錨｜聽眾＝家庭主婦／主男｜目標時長＞180s｜橫板長片
[DA]今天我們來幫大家理清楚一件科技圈剛剛告一段落的大事，主角是〔輝達〕的創辦人〔黃仁勳〕。|500
[CO]這半個月來，他經歷了一場從私人感情風波、閃電辭去執行長，到最後董事會全票請他回鍋的戲劇性轉折。|500
[TR]整件事可以分成三個關鍵段落來看：第一，私人生活與家族信託怎麼燒進董事會；第二，十一天權力空窗裡市場在怕什麼；第三，董事會最後為什麼還是決定迎回這位掌門人。|600
[TR]你可能覺得科技大老闆的私事離我們很遠，但其實〔輝達〕掌握了全球人工智慧運算的核心晶片。|450
[$$]你家手機裡的新功能、平常使用的雲端服務，甚至家裡退休金或基金裡買的科技股，背後都跟這家公司的算力供應和股價緊緊連在一起。|550
[DE]事情的起點要回到十一月初，一直以愛家和專注工程形象著稱的〔黃仁勳〕，向結縭超過四十年的妻子坦承了婚外情，並且向公司董事會披露了更多私人感情風波的細節。|550
[CO]表面上這是家庭內部的忠誠危機，但擺在千億美元級別的上市公司面前，這立刻變成一個嚴肅的公司治理考題。|500
[$$]因為他和妻子共同擔任家族信託的受託人，名下牽動著高達一千四百億美元的身價與〔輝達〕核心股權，一旦婚姻關係生變，龐大的股權結構就可能面臨對半分割的變數。|600
[AD]更讓外部投資人敏感的是，他的一對兒女和女婿都在公司內部擔任重要高管，私人風波一爆發，董事會立刻面臨極大壓力，必須釐清家族與公司之間的利益邊界。|550
[CO]於是董事會在十一月八日火速成立獨立調查委員會，緊接著在十一月十二日，〔黃仁勳〕宣佈正式辭去執行長、總裁以及董事職務，交由財務長〔克雷斯〕出任臨時執行長，公司也破天荒設立了獨立董事長。|650
[DE]這位一手把晶片帝國推上巔峰的靈魂人物突然退場，整個科技供應鏈和華爾街瞬間陷入一片觀望，大家都在問，沒有他的〔輝達〕還能不能穩住全球算力訂單。|550
[TR]就在外界猜測這家科技巨頭會不會就此群龍無首的時候，事情在十一天後迎來了大逆轉。|450
[DA]十一月二十三日，隨著獨立調查告一段落，董事會正式宣佈〔黃仁勳〕重返執行長、總裁和董事三大核心職位，市場信心瞬間回籠，股價單日強勢大漲超過三成。|550
[AD]不過這次回來跟過去已經不一樣了，董事會雖然務實地選擇用這位創辦人的號召力來穩住大客戶與訂單，但也同步立下了更嚴格的合規與內控紅線，不再讓創辦人光環完全凌駕於制度之上。|600
[CO]至於這場風波延伸出來的美國國會聽證與海外晶片出口審查，屬於接下來另一個階段的考驗，我們留到以後有結果再另開一篇慢慢聊。|500
[TR]今天這一段從辭職空窗到復職定錨的章節，幫大家整理到這裡，最後請你記住這兩件事。|500
[DA]第一，頂級企業領袖的私人生活與家族安排，只要牽動到股權信託與高層用人，就不再只是家務事，而是會直接引發董事會層級的權力震盪。|550
[CO]第二，商業世界終究非常現實，董事會為了穩住萬億算力大局選擇迎回掌舵人，但經歷過這十一天的空窗期，創辦人的絕對權威已經正式被放進制度監管的框框裡了。|600

```

### ops/template/WEEK/WEEK_CATALOG.json → items["2026-12-01_celeb-slot-host-e1dc8a"]

```json
{
  "run": "2026-12-01_celeb-slot-host-e1dc8a",
  "stage": "produced",
  "updated_at": "2026-12-01T15:34:59Z",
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
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261201T131446Z.txt",
      "saved_at": "2026-12-01T13:14:46Z",
      "note": "O25 out_source 匯入",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261201T131446Z.txt",
      "saved_at": "2026-12-01T13:14:46Z",
      "note": "O25 out_source 匯入",
      "kind": "write_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261201T131453Z.txt",
      "saved_at": "2026-12-01T13:14:53Z",
      "note": "external_ai_import",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/narration_v2_hormone.txt",
      "part": "narration"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/narration_v2_hormone_REV_20261201T131453Z.txt",
      "saved_at": "2026-12-01T13:14:53Z",
      "note": "external_ai_import",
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
  "audio_archive": [
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/ep_auto_1p2x_REV_20261201T151151Z.mp3",
      "saved_at": "2026-12-01T15:11:51Z",
      "note": "pre_tts",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/ep_auto_1p2x.mp3",
      "part": "audio"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/archive/ep_auto_1p2x_REV_20261201T151300Z.mp3",
      "saved_at": "2026-12-01T15:13:00Z",
      "note": "pre_tts",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/audio/ep_auto_1p2x.mp3",
      "part": "audio"
    }
  ],
  "video_archive": [
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/archive/yt_upload_REV_20261130T185501Z.mp4",
      "saved_at": "2026-11-30T18:55:01Z",
      "note": "pre_ffmpeg",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4",
      "part": "video"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/archive/yt_upload_REV_20261201T151610Z.mp4",
      "saved_at": "2026-12-01T15:16:10Z",
      "note": "pre_ffmpeg",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4",
      "part": "video"
    },
    {
      "uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/archive/yt_upload_REV_20261201T152924Z.mp4",
      "saved_at": "2026-12-01T15:29:24Z",
      "note": "pre_ffmpeg",
      "kind": "redo_snapshot",
      "source_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/yt_upload.mp4",
      "part": "video"
    }
  ],
  "portrait_run_archive": [],
  "last_error": null,
  "lifecycle": {
    "cur_no": 2,
    "cur_key": "narration",
    "topic_payload": {
      "studio_title": "黃仁勳｜私人風波→辭職空窗與復職定錨",
      "gate_check": "門檻自檢｜①帝國席②AI晶片③華語熟臉④肖像庫足⑥創辦人敘事",
      "vs_public": "用戶匯入匯報-黃仁勳（firefox）｜可過",
      "hooks": [],
      "risks": null,
      "k01_at": "2026-12-01T13:14:46Z",
      "k02_at": null,
      "slot_reserved_at": "2026-12-01T01:22:21.005678+08:00",
      "slot_note": "flash_open_product",
      "knife_summary": "執掌萬億算力帝國的掌門人因私人感情風波與家族治理疑慮閃電辭職，經過十一天權力空窗與獨立調查後，董事會正式請回定錨並立下新合規紅線。",
      "topic_brief": "1. **私人裂縫爆發（11/08）：** 向結縭逾四十年妻子坦承婚外情並向董事會披露更多感情風波後，外界焦點轉向家族信託與高層親屬任職的利益邊界，董事會隨即成立獨立調查委員會。\n2. **閃電辭職交棒（11/12）：** 黃仁勳宣佈辭去執行長、總裁與董事職務，由財務長克雷斯出任臨時執行長，輝達首度設立獨立董事長進行權力切割。\n3. **市場與供應鏈震盪：** 權力空窗期間全球科技業與投資人高度觀望，千億美元家族信託的穩定度與算力交付節奏成為市場焦點。\n4. **復職落槌定案（11/23）：** 獨立調查告一段落後，董事會正式宣佈黃仁勳重返三大核心職務並同步收緊合規制度，單日股價強彈逾三成，本階段治理風波正式收束。",
      "storyboard_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/storyboard_memo_v14.md",
      "work_order": "匯報-黃仁勳",
      "studio_title_display": "黃仁勳｜國際視野匯報",
      "p04_srt_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/lyrics_estimate.srt",
      "p06_cover_uri": "goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/thumb_prompt_p06.md"
    }
  },
  "product_code": "匯報",
  "topic_note": "O25 out_source 匯入",
  "title": "黃仁勳｜私人風波→辭職空窗與復職定錨"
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
讀 runs/HANDOFF.md｜chatlogs/2026-12-01_2137_DB閘門與門牌.md｜thinkings/2026-12-01_2137_DB閘門與門牌.md。
硬：DB＝紀錄≠閘門｜禁自動 DB→goods（須 --human／O25 人手）｜O25 刷表禁建夾｜表列只認 goods 樹。
本輪可續：e1dc8a 導入後庫刀／題彈層 goods 優先（若未完）｜外 AI 選題驗私情偏向｜分鏡中文＋禁外框。
口令：Davit Maker｜匯報選題｜菜單。
```

## 本 chat｜收口（DB閘門・門牌｜2026-12-01 21:37）

| 項 | 內容 |
|---|---|
| **問答** | `chatlogs/2026-12-01_2137_DB閘門與門牌.md` |
| **策略** | `thinkings/2026-12-01_2137_DB閘門與門牌.md` |
| **規則** | PRODUCT_SHEET／RULES_CANON／`no-db-to-goods-auto`（week＋flash） |
| **O25** | 禁 mkdir 假貨｜無樹不列｜清 stub 170 |
| **e1dc8a** | 標題＝講稿抬頭「私人風波→辭職空窗與復職定錨」 |
| **門牌** | 選題私情偏向｜廢行業打散｜分鏡中文｜禁外框（已備份） |

**下一動：** 強刷 O25；外 AI 用新選題／分鏡規；可補導入後 knife payload 覆寫。

## 本 chat｜收口（YT同步・執行log｜2026-12-01 15:28）

| 項 | 內容 |
|---|---|
| **問答** | `chatlogs/2026-12-01_1528_YT同步log.md` |
| **策略** | `thinkings/2026-12-01_1528_YT同步log.md` |
| **o25** | `0.13`｜`run_always_async`｜`job_cancel`｜admin jobs async |
| **程式** | `flash_yt_records_to_goods.py`｜`o25_local_exec.py`｜`flash_lifecycle_print.py`｜`flash_product_scaffold.py`（clone 略過實例分鏡） |

**下一動：** 實測頂欄同步（指定當日）；若要回滾 11 月誤同步庫列另開口令。

## 本 chat｜收口（Davit主頁・外AI bundle｜2026-12-01 12:23）

| 項 | 內容 |
|---|---|
| **問答** | `chatlogs/2026-12-01_1223_Davit主頁.md` |
| **策略** | `thinkings/2026-12-01_1223_Davit主頁.md` |
| **程式** | `flash_manual_ai_bundle.py`｜`flash_lifecycle_print.py`｜`command_menu_print.py`｜`video_ui_labels.py` |

（僅前 48 行；共 1814 行）

```

## 規範與 prompt 正文（本步必要｜已裁 PRODUCT_SHEET／整包門牌）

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

### ops/template/WEEK/prompts/00_手動工序索引.md

```
<!-- 正本：ops/template/WEEK/prompts/00_手動工序索引.md｜手改優先｜2026-12-01 -->
# WEEK 手動工序索引（正路）

**原則（硬）：**

1. **每道工序＝獨立 `*prompt.md`**，直接編輯即可；**不依賴** Cursor、SDK、bundle 工人。
2. **`ops/template/WEEK/export/manual_ai/<slug>/*_bundle.md`** ＝**選配中間產物**（template 內整合 `prompts/`＋本集現況；與分散上傳分檔**等價**）；產不出 bundle 照常手貼分檔。
3. **禁**把 `COMPOSED_FULL`／整包 `prompts/` 當唯一入口（易卡 token、難手改）。
4. **可**在 Google AI **上傳整包 `prompts/`** 模擬完整產線、產出**同路徑**檔文再匯入——見 `GoogleAI模擬產線prompt.md`（與 bundle 無關）。

---

## 工序 → 手貼檔（最少集）→ 產出

| 序 | 工序 | 口令／階 | **手動貼給外 AI 的檔**（依序） | 寫回本機路徑 |
|---|---|---|---|---|
| 0 | 共通 | — | `快訊產品通路prompt.md`（P00） | （腦內／備忘） |
| 0b | **開產品·外AI** | **K00 FULL** | O25 **bundle 來源逐檔**（不含 `GoogleAI模擬產線prompt.md`）→「生成 bundle」 | bundle＋**執行後**見 `GoogleAI模擬產線prompt.md` 匯入 |
| 1 | 選題 | **L01**／**L11** 外AI | `白名單prompt.md` → `選題prompt.md`（私情裂縫偏向｜廢行業打散）｜bundle＝`匯報外AI選題` | `goods/week/<slug>/topic/CURRENT.md` |
| 2 | 寫稿 | **L03**／**L13** 外AI | `寫文稿prompt.md` → `禁詞prompt.md`｜bundle＝`匯報外AI寫稿` | `goods/week/<slug>/audio/narration_v2_hormone.txt` |
| 3 | 分鏡 | **L35** `匯報分鏡` | `分鏡prompt.md` → `short畫面佈局prompt.md`（**中文 Prompt｜禁外框**）｜bundle＝`--step P05` | `goods/week/<slug>/deliver/storyboard_memo_v14.md` |
| 3b | 頭像（畫面） | **K06** | `AI頭像製作prompt.md`｜bundle＝`--step K06`（外AI頭像） | `assets/portrait.jpg` |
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
| O25 **執行產生 bundle**＋**在 Finder 顯示**（須 o25-exec） | 產生 `export/manual_ai/<slug>/*_bundle.md`；上傳 Gemini（或改貼 `prompts/` 分檔） |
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

### ops/template/WEEK/prompts/分鏡prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/分鏡prompt.md｜匯報 P05 分鏡正文｜2026-12-01 禁圖內歌詞區｜統一內容區 -->
# 分鏡

# PROMPT｜匯報｜P05b 分鏡正文（storyboard memo）

前置：**P01 已定題**（階段名）｜**P02 講稿已定或近定**。  
版面硬規（成片頂欄／中卡／底欄／**禁一切外框**）＝**另讀** `short畫面佈局prompt.md`（P05a）。  
本檔＝**寫 `storyboard_memo_v14.md` 章節與各鏡要點**（可手貼外 AI，**無需** bundle）。

## 本步產出

- **正本：** `goods/week/<slug>/deliver/storyboard_memo_v14.md`
- **鏡數：** 通常 **6～10 張**（一鏡一靜幀｜一鏡一靜圖）
- **命名習慣：** 鏡 1 開場｜2 日常連結（可省）｜3～(N-1) **階段段落**｜末鏡「帶走兩件」

## 口徑（硬｜與選題一致）

- **階段章**，**禁**「11/23 週一…」逐日一鏡流水（舊週記體廢止）。
- 每鏡 **對應講稿段落**（貼 `narration_*.txt` 該段或標 `[DA][CO]…` 行號區間）。
- OpenArt：只出**該段元素＋底色 `#F6F3EC`**；**歌詞／進度格／日曆＝成片合成，禁畫進靜幀**。
- **少文字、多圖表／數字（硬）：** 中卡以**圖表、節點、曲線、對比條、數字錨點**為主；要點＝**短詞＋數字**；**禁**長句堆滿卡。

## 靜幀畫布（硬｜2026-12-01｜修歌詞區＋內容區不統一）

- **統一畫布：** 每鏡皆 **1:1 滿幅**、底色 `#F6F3EC`（與產線 `storyboard_frames/shot_XX.jpg` 一致）。
- **統一內容區：** 主視覺置中，約佔邊長 **70～75%** 的內容盒；**各鏡同一比例**，禁忽大忽小、禁一鏡滿版一鏡小卡。
- **禁圖內底欄／歌詞區（硬）：** 禁在圖下方預留歌詞色帶、進度格、日曆條、空白底欄「給合成用」；成片歌詞＝ASS，由製片工人疊加。
- **禁一切外框：** 金／白／彩邊、矩形描邊、相框、卡片邊線、螢幕框、UI 金線皆禁。
- **必須中文 Prompt：** 每鏡「AI 視覺生成 Prompt」＝中文；可附專名原文一次；禁整段英文主稿。
- **圖表優先：** Prompt 須點名本段圖表／數字視覺；畫面內禁 AI 畫可讀長文（短數字標籤可當圖形元素）。

## 每鏡必寫欄位（複製用模板）

```markdown
## 分鏡 N｜〔階段段名〕（00:00 – 00:xx）
- **對應講稿**：`[標記]` …（一兩句）
- **UI 版面配置**：
  - **中卡標題**：…（短｜僅 memo 用；靜幀可不燒字）
  - **要點**：① 短詞＋數字 ② …（2～3 條｜禁長句）
  - **圖表／數字**：…（本段主視覺）
  - **右側／輔視覺**：…（可與圖表合一｜禁無關頭像）
  - **成片底欄**：（僅註階段名；**勿**寫進 AI Prompt）
- **AI 視覺生成 Prompt**：（中文｜1:1 滿幅 #F6F3EC｜內容區 70～75% 置中｜禁圖內歌詞／底欄／進度格｜禁外框｜少文字多圖表）
```

## 結尾鏡（硬）

- 標題「結尾｜帶走這兩件」
- 左右大區 **純文案意向** ①②（靜幀可只留左右色塊分界，字由後製／試聽對齊）；**禁**鏡內 icon
- 對齊 P02「記住這兩件」

## 手動操作（無工人）

1. 編輯本檔規則後，外 AI 對話貼：**本分鏡prompt** ＋ **short畫面佈局** ＋ **CURRENT.md** ＋ **講稿全文**。
2. 產出 markdown 覆寫 `deliver/storyboard_memo_v14.md`。
3. 生圖：`flash_storyboard_openart.py --doc <各集 batches 內檔>`；合成：`week_memo_video`／`week_capcut_worker`（`WEEK_MEMO_FIT=safe`）。

## 與 batch 檔

- 可選拆各集 `deliver/storyboard_openart_batches/*.md`（一鏡一批｜檔名隨意）；正本仍以 memo v14 為準。

```

### ops/template/WEEK/prompts/short畫面佈局prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/short畫面佈局prompt.md｜匯報規格｜sync｜2026-12-01 禁一切外框 -->
# 橫板備忘卡佈局 M10

# PROMPT｜匯報｜P05 畫面備忘卡（v14）

前置：**P04 試聽過關**。橫板 **1920×1080**；禁豎版短影音佈局混用。

## 總則

- 成片時長＝口播（＞180s）。
- 臉＝主角圓頭＋相關人 icon（新人頭須先入庫再重用）。
- 視覺類型：**橫板影片資訊訊層**（頂欄＋中章內容＋底欄歌詞日曆）。
- **全部畫面禁外框（硬｜2026-12-01）：** 禁金／白／彩邊、矩形描邊、相框、賀卡框、卡片邊線、螢幕框、UI 金線；滿幅內容＋底色，**無邊框裝飾**。

## 版面骨架（成片合成｜≠ OpenArt 靜幀）

| 區塊 | 規格 |
|---|---|
| **頂欄** | 成片層：主角小圓頭＋「〔名〕｜國際視野匯報」（禁「的一週」）；**靜幀可不畫頂欄** |
| **中卡** | 開場章 → **階段段落章**（3～4 段）→ **結尾章**；關鍵段可字重／淡底強調（**禁任何外框線**） |
| **章內容** | **少文字、多圖表／數字（硬）**：2～3 條**短詞＋數字**＋**圖表／曲線／對比／節點**為主視覺；禁長句堆卡 |
| **靜幀內容區（硬）** | **各鏡同一比例**：1:1 滿幅底 `#F6F3EC`，主視覺置中約 **70～75%**；禁忽大忽小 |
| **結尾兩件** | 左右大區純文案意向；①② **禁 icon**；**禁描邊外框** |
| **結尾標題字** | 「結尾｜帶走這兩件」（禁「刺」「收束」當大標） |
| **底欄（成片）** | **歌詞一行＝ASS（P04）**＋可選階段進度格；**禁畫進 OpenArt 靜幀** |
| **進度格** | 標階段名（例「空窗｜定錨｜帶走」）；**禁** 7 日曆按日亮燈 |

## Icon 規則

- 只放本段點到的人／品牌；無命中 → **主角頭像**。
- **禁一切外框線／描邊矩形**；內容勿貼螢幕邊。
- **歌詞＝合成層（硬）：** AI 靜幀 **禁**預留歌詞色帶／底欄空白／進度格；勿用「給歌詞留白」壓縮中卡。

## 時軸

- 章切換＝語音時間＋講稿 `|毫秒` 停頓。
- 歌詞翻頁＝同一句子內分頁時長（字數權重）。

## 資產

- 付費新頭像：記帳；同人 **只重用庫**。

- **工人（橫板）：** `package_episode` → `make_yt_video --lyrics`（**禁 `--vertical`**）或 run 內 `render_preview_memo.py`（備忘卡 v14；待每集腳本）。
- **參考：** `preview_memo_v14_full.mp4`｜`week_lyric_display.py`｜`keep_markup.py`

```

### ops/template/WEEK/prompts/選題寫稿外AI通路prompt.md

```
<!-- 正本：ops/template/WEEK/prompts/選題寫稿外AI通路prompt.md｜bundle＝選配｜2026-12-01 -->
# 匯報外 AI｜bundle 與手動（並存）

## 正路（硬）

**`00_手動工序索引.md`** ＝手動全流程正本（分檔貼、無 bundle 也能做）。

## bundle.md（選配｜省組裝時間）

- **Davit Maker（O25）** 工序格 **「執行（產生 bundle.md）」** 或  
  `flash_manual_ai_bundle.py --slug <id> --step K01|K03 --write`
- 成功 → 可整檔貼 `ops/template/WEEK/export/manual_ai/<id>/K01_bundle.md` 或 `K03_bundle.md`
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

## 收尾（本機）

- 分鏡→ `goods/week/2026-12-01_celeb-slot-host-e1dc8a/deliver/storyboard_memo_v14.md`
- 檢查：`python3 ops/template/WEEK/week_storyboard_cmd.py --slug 2026-12-01_celeb-slot-host-e1dc8a --check`
- 生圖：`python3 ops/template/WEEK/flash_storyboard_openart.py --run goods/week/2026-12-01_celeb-slot-host-e1dc8a`
- 規範更新請改 `ops/template/WEEK/prompts/` 分檔，勿只改本包。
